---
title: Feasibility analysis — Zero-Touch substrate + co-build engagement
status: draft
date: 2026-04-29
tags: [zero-touch, feasibility, sizing, build-vs-buy, precedent]
---

# Feasibility analysis — Zero-Touch substrate + co-build engagement

Companion to [[adrs/adr-003-zero-touch-co-build-model]] and [[adrs/adr-004-canonical-domain-model]]. This document is the **deeper sizing, build-vs-buy, and comparable-precedent material** for the principal/senior engineering review. ADRs hold the decisions; this doc holds the analysis behind them.

## 1. Engineering capacity audit

What we have, what's already spoken for, what's available.

### Active teams (from the engineering vault service catalog)

| Team / area | Active repos | Approx. velocity | Free capacity for this program |
|---|---|---|---|
| Salesforce | 1 (`salesforce`) | Extreme — 1218 commits / 6mo | Low — heavy SF roadmap; can free 0.5 FTE for Platform Events bridge |
| AgencyHeight (old, SB 2.7) | 1 (`agencyheight`) | High — 125 commits / 6mo | Med — feature freeze on CRM domain (per ADR-004) frees 1–2 FTE for adapter work |
| AgencyHeight Platform (new, SB 3.5) | 1 (`agencyheight-platform`) | TBD (skeleton) | High — `identity` + `crm` schemas need to be built anyway; this aligns with their roadmap |
| AgencyHeight FE / Agency-Next | 2 frontends | Very high — 376 + 295 commits / 6mo | Low — both frontends in active rewrites; portal work bumps in |
| ARIA (intelligence substrate) | 1 (`aria`) | High (109 commits / 6mo) | Med — they already own most of the substrate; canonical read store is a logical Phase 8 |
| Cosmos | 1 (`cosmos`) | Dormant (2 commits / 6mo) | High — but team allocation may have moved on; needs explicit owner |

### Total expected substrate FTE-equivalents

- Sprints 1–3 (~12 weeks): **5–6 FTE** sustained.
- Sustained post-launch: **2–3 FTE** across ARIA + AH-Platform.
- Claims build (Phase 12 from ADR-003): **2–3 FTE** parallel for 6 months.
- KT shadow rotation: 0.2 FTE distributed across core eng.
- Architectural lead: 0.4 FTE.

**Total program FTE peak: ~9–11 FTEs for ~3 months, then ~5–6 FTEs sustained for ~6 months.**

This is feasible if AgencyHeight (old) CRM development is frozen and ARIA team takes ownership of canonical read store.

## 2. Skills gap analysis

| Capability | Required | Current state | Action |
|---|---|---|---|
| Event-sourcing / CQRS patterns | High | Limited — most teams have Kafka exposure but not full event-sourcing experience | Bring in senior consultant or hire 1 senior; budget 4–6 weeks pairing time |
| Identity / MDM (Master Data Management) | High | Limited | Hire or partner with consultancy; this is the customer-trust hot zone |
| Kafka / MSK operations at scale | Med | AgencyHeight team runs MSK successfully | Cross-train ARIA + AH-Platform; document patterns |
| Salesforce Platform Events at high volume | Med | SF team has experience | Adequate; verify governor-limit headroom |
| pgvector + Postgres scale | Med | ARIA team is the SME | Adequate |
| Auth0 B2B Organizations + SAML federation | Med | AH-Platform team has Auth0 chops; SAML to SF is new | Auth0 implementation partner for federation |
| Agentic systems eval (correctness, hallucination, drift) | High | New space for everyone | Hire / contract — eval is the moat per ADR-003; cannot be vendor-owned |
| Insurance regulatory expertise (E&O, state DOI) | High | Domain SMEs in product / leadership | Loop legal in formally at every phase gate |

**Recommended hires (ordered by leverage):**

1. **Senior agentic-systems / eval engineer** — 1 hire, owns Renegade-side eval harness; 60-day fill target.
2. **Senior data architect (event-sourcing)** — 1 hire or 90-day consultant engagement; gets us through Sprints 1–3.
3. **MDM / identity-resolution engineer** — 1 hire; supports identity service launch + bootstrap; can be filled internally if we have someone with MDM background.

If hires aren't realistic, the alternative is a 90-day consultancy engagement on event-sourcing + MDM patterns. Cheaper than full hires for time-bounded skill transfer.

## 3. Build vs. buy on substrate components

Detailed rationale beyond the summary in ADR-004.

### Event bus

| Option | Pros | Cons | Cost frame |
|---|---|---|---|
| **Build on existing AgencyHeight MSK** (recommended) | We already run MSK; team has operational expertise; full control over partitioning, retention, replay | Operational cost (cluster sizing, broker patching); MSK is regional | Marginal — incremental topics on existing cluster |
| AWS EventBridge | Managed serverless; pay-per-event; cleaner ops | No native replay (requires Kinesis or DDB streams layered on); event size limits; less mature for high-volume use | Higher per-event at scale |
| Confluent Cloud | Managed Kafka; richest tooling | Dependency on third party; cost premium | High |
| Kinesis Data Streams | AWS-native, simpler than MSK | Different programming model; less Kafka tooling | Med |

**Recommendation: build on MSK.** Reuses what we already pay for and operate.

### Schema registry

| Option | Pros | Cons | Cost frame |
|---|---|---|---|
| AWS Glue Schema Registry | Managed; integrates with MSK; cheap | Less feature-rich than Confluent | Negligible |
| Confluent Schema Registry (self-hosted) | Best-in-class features, Avro/JSON Schema/Protobuf | Operational burden | Med |
| Confluent Cloud Schema Registry | Managed, fully featured | Cost; Confluent dependency | Med-high |
| In-codebase versioning (no registry) | Simplest | Brittle at scale; no runtime validation | Low |

**Recommendation: AWS Glue.** Lower ops; integrates with our infra.

### Identity service (master ID + crosswalks)

| Option | Pros | Cons | Cost frame |
|---|---|---|---|
| **Build in-house in AH-Platform `identity` schema** (recommended) | Custom MDM logic; matching algorithm we control; integrates with auth and command router | Build effort; matching is hard | Med — ~6 engineer-weeks |
| Auth0 B2B Organizations + custom MDM extension | Auth handled; orgs as native concept | Doesn't solve the matching problem; we still build MDM | Auth0 license bump + custom build |
| Reltio / Tamr / vendor MDM | Off-the-shelf MDM | Six-figure annual; integration burden; vendor lock-in for a function we can build | High |
| Keycloak + custom MDM | We have Keycloak instances | Migration target is Auth0; doubling down on Keycloak conflicts with auth unification | Med |

**Recommendation: build, integrate with Auth0.** Auth0 owns auth identity; we own the master ID and crosswalks.

### Canonical domain library (`renegade-domain`)

| Option | Pros | Cons | Cost frame |
|---|---|---|---|
| **Build via cosmos-schema fork + sanitization** (recommended) | Existing pattern; ~80% of work is rename + remove legacy debt | Vetting every type for currency | Low — ~2 engineer-weeks for v0 |
| Greenfield design from current domain | Clean slate | Reinvents what cosmos-schema already got right | Med — 4–6 engineer-weeks |
| Adopt Vertafore VRNA schema as canonical | Aligns with SF system of record | Ties us to Vertafore evolution; doesn't include AgencyHeight or Cosmos concepts | Negative — would need to extend Vertafore types |

**Recommendation: build via cosmos-schema fork.**

### Decision-trace storage

| Option | Pros | Cons | Cost frame |
|---|---|---|---|
| **Extend ARIA Postgres** (recommended initial) | ARIA already has the pattern (`audit_log`, `audit_events`, `aria_sessions`); cheap; queryable via SQL | Single-region; scaling ceiling for very high volume | Low |
| AWS Timestream (time-series) | Purpose-built for time-series; cheap at scale | New service to operate; query model differs | Med |
| AWS DynamoDB | Highly scalable; multi-region native | Less queryable; aggregations require streams | Med |
| Vendor (Datadog, OpenTelemetry collector) | Drop-in observability | Decision traces are the moat — don't put in vendor | High and risky |

**Recommendation: extend ARIA Postgres for v1; revisit at scale (>10M traces/day) when Timestream becomes attractive.**

### Eval harness

**Build in-house — non-negotiable.** Per ADR-003, eval is the gate; vendor cannot own it.

| Component | Build/Buy | Notes |
|---|---|---|
| Test dataset | Build | Synthetic + replay of historical decisions |
| Eval runner | Build | Existing eval frameworks (DeepEval, Promptfoo) as scaffolding |
| Hallucination metrics | Build | Domain-specific (insurance correctness checks) |
| Drift detection | Build | Compare current outputs to historical baselines |

## 4. Migration cost — bootstrap canonical model

Population in scope:

- **60K policies** in SF (47K active per ARIA's Radar filter)
- **N agencies** — likely 1K–5K range (verify with AgencyHeight team)
- **M agents/producers** — likely 5K–20K range (NPN-licensable)
- **Customers** — derived from policies; likely 30K–50K unique people/orgs

Effort & risk:

| Step | Effort | Risk |
|---|---|---|
| Bootstrap producers from Auth0 + NPN registry | 1 week | Low — Auth0 is clean; NPN is regulator-issued |
| Bootstrap from Cosmos `party` (insureds) | 2 weeks | Med — name/DOB/email matching, possible duplicates |
| Crosswalk to SF Account+Contact | 2 weeks | Med — verified-email match high confidence; fuzzy fallback for rest |
| Crosswalk to AgencyHeight Account+Contact | 2 weeks | Med — same |
| Manual review queue for low-confidence matches (~5–10% of records) | 4–6 weeks elapsed (ops team, ~3K–5K records) | Low if process is right |
| Reconciliation report — confirm no orphans | 1 week | Low |
| **Total** | **~3 months elapsed; ~6 engineer-weeks + ~30 ops-weeks** | Manageable |

## 5. Tech debt impact

### AgencyHeight (SB 2.7) CRM feature freeze

- **Required for**: ~6 months while canonical model is online and AH-Platform `crm` schema fills in.
- **Cost**: any new lead/opportunity/pipeline feature blocks until canonical is live.
- **Mitigation options**:
  - Allow critical-only fixes via expedited ADR
  - Define a parallel-track exception path with explicit "this will need to migrate to canonical when ready" tag
  - Most likely: communicate freeze + product roadmap absorbs the delay
- **Open question for product/eng**: is this acceptable, or do we need a parallel-track exception?

### Cosmos modernization

- Currently dormant (2 commits / 6mo).
- Java 11 → 17, Spring Boot 2.4.3 → 3.x is required eventually regardless.
- Carrier-specific JSONB blobs (`safeco_jb`, `mercury_jb`, `encompass_jb`) are dead weight; document any active read paths before drop.
- **Recommendation**: separate ADR within Sprint 1 — embrace Cosmos as canonical Party/Asset SoR (modernize stack) OR migrate data into ARIA-canonical and freeze Cosmos. Either way, no more new features in Cosmos until decided.

### AH-Platform `crm` schema

- Currently empty.
- Becomes the home for new CRM features. Risk: not yet validated at scale; first real schema work is part of this program.

## 6. Comparable industry precedent

References for sanity-checking the approach. Public material; treat as patterns not commitments.

### Insurtech canonical-event spines

- **Bold Penguin** (commercial lines marketplace): public engineering posts describe a canonical lead/quote/policy event spine on top of carrier APIs. Roughly 12 months from inception to first agent-driven workflow.
- **Coterie** (small commercial): event-driven spine documented at industry conferences; emphasizes idempotency keys and replay primitives.
- **Insurify** (personal lines comparison): published architecture references describe a canonical schema with carrier-specific projections.

These suggest 6–12 months to MVP for similar scope is industry-realistic; our Option C target of ~3 months for substrate is aggressive but not unprecedented because we leverage ARIA.

### Salesforce-as-SoR + canonical projection

Pattern is well-documented in financial services:

- **Stripe**: SF for sales / customer accounts is shadowed by Stripe's internal canonical store; commands route to SF via API; idempotency keys carry across.
- **Plaid**: similar pattern for institutional contacts.

The consensus pattern is: **SF stays SoR for the regulated truth; commands carry idempotency keys; projections are caches.** This validates Option C.

### Identity / MDM in financial services

- **Stripe**, **Brex**, **Mercury** have all described publicly: confidence-thresholded matching with human review queue. Threshold typically 0.85–0.90.
- Our model aligns. Threshold of 0.85 with manual review for lower confidence is industry-standard.

### Agentic systems with regulated decisions

- **Replicant** (regulated customer service): explicit decision-trace logging; per-decision traceability mandatory.
- **Decagon** (enterprise CX): same pattern.
- **Sierra** (customer service in regulated verticals): human-in-the-loop on high-stakes actions.

Our model (per ADR-003) aligns. The decision-trace + HITL pattern is the regulated-industry baseline.

## 7. Regulatory & legal touchpoints

Required reviews.

| Trigger | Review type | Owner |
|---|---|---|
| Vendor SOW signature | Contract + IP review | Legal + procurement |
| First high-stakes agent (Bind, Endorsement, Cancellation) | Compliance review; E&O insurance posture | Legal + compliance |
| Cross-state agent deployments | State DOI considerations (especially CA, NY, TX) | Legal + state-licensing |
| Customer-data deletion / portability | GDPR-equivalent data subject rights flow | Legal + privacy |
| Producer NPN crosswalk seeded from registry | License-data use compliance | Legal |
| Decision-trace storage (PII implications) | Data retention + access controls | Legal + security |
| Agent communication content (email, SMS, voice) | TCPA, CAN-SPAM, state-specific consent | Legal + compliance |

## 8. Risk-weighted confidence per option

| Option | Time to first agent in prod | Engineering risk | Strategic risk (lock-in / wrong bet) | Confidence we can execute |
|---|---|---|---|---|
| A — SF as fully canonical | 3–4 months | Low (SF is mature) | High — Vertafore lock-in deepens; productization closed | High |
| B — Greenfield event-sourced | 9–12 months | High — most ambitious | Low — best architectural shape, but execution risk | Med (skill gap is the bottleneck) |
| C — Hybrid (recommended) | 3–4 months | Med — dual-write complexity is real | Low–Med — preserves optionality | High |

## 9. Phase-gate measurement details

For ADR-003 phase gates, the specific things core eng commits to measuring.

### Phase 1 (Renewal Agent pilot)

- **Recommendation acceptance rate**: % of producer reviews that accept the agent's recommendation without major edit. Threshold ≥80%. Sample size: ≥200 recommendations.
- **Hallucination rate**: % of recommendations containing factual errors about policy state. Threshold <5%. Measured via Renegade-built eval harness on test set.
- **KT artifact completeness**: required sections in [[templates/zero-touch-kt]] all populated; code transferred and reviewed by ≥1 core engineer; eval data delivered.
- **Operational readiness**: agent can be debugged in prod by Renegade core eng without vendor escalation for ≥30 days.

### Phase 2–3 same shape, plus:

- Phase 2: integration with Customer Portal verified end-to-end.
- Phase 3: zero compliance incidents; legal sign-off on guardrails for binding/endorsement decisions; E&O insurance review concluded.

### Phase 4:

- Production KPIs (90% zero-touch service · <5 min bind · 95% renewal retention · 2.5x policies/customer) trending toward targets within ±25% within 6 months of full deployment.

## 10. Open feasibility questions for the team

These go on the brainstorm agenda alongside ADR open questions.

- Is the **3-month substrate window** realistic given the skills gap? If we hire, do we lose 30–60 days of fill time?
- Are we **comfortable freezing AgencyHeight (SB 2.7) CRM** for 6 months? What's the parallel-track exception path?
- **Cosmos**: modernize or freeze-and-migrate? This needs an answer in Sprint 1.
- Is **Auth0 B2B Organizations** a budget concern at our user count? Procurement input needed.
- **Eval harness staffing**: 1 hire or 2? Eval cost compounds with agent count.
- **Decision-trace retention**: how long is enough? Hot 90 days, warm 1 year, cold 7 years (regulatory)? Privacy law might force shorter.
- **Vendor SOW** — should we run an RFP or single-source? Speed vs. price.
- Do we have an **architectural authority** that can credibly say no to product, vendor, AND leadership when scope creeps?
