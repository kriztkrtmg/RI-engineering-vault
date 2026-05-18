---
title: ADR-003 Zero-Touch Customer Lifecycle — co-build model with outsourced agentic layer
status: proposed
date: 2026-04-29
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, zero-touch, agentic, ai-platform, outsourcing, vendor, aria, amplo, salesforce]
---

# ADR-003: Zero-Touch Customer Lifecycle — co-build model with outsourced agentic layer

## Context

Renegade is committing to a **Zero-Touch Customer Lifecycle** vision — AI agents orchestrate the full insurance customer lifecycle (intake → quote → bind → service → renewal → remarketing → retention → cross-sell → commission) with the customer portal as the execution surface and humans as advisors only. KPI targets: **90% zero-touch service · <5 min time to bind · 95% renewal retention · 2.5x policies per customer.** Full vision lives in `[[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]]`.

The agentic layer (11 primary agents + 8 sub-agents + agent runtime) is being **built by an outsourced vendor**, with **knowledge-transfer sessions to Renegade core engineering every 2 weeks**. This ADR addresses what core engineering must own, what we accept the vendor owning, how we prevent vendor lock-in via the KT cadence, and how prior in-flight work (ARIA, the agentic-CRM exploration captured under [[adrs/adr-002-claudemd-maintenance-strategy]] and the orphan note `Agentic CRM specialized in Insurance, Sales and Finance.md`) reconciles into the new frame.

Forces in play:

1. **Speed**: zero-touch is multi-year if Renegade builds end-to-end alone (~12–18 months for credible parity with comparable systems, 4–6 engineers). Outsourcing the agent layer compresses time-to-value.
2. **Domain expertise**: insurance-specific logic (ACORD, carrier appetite, commission reconciliation, E&O exposure) is irreducibly ours; vendor cannot internalize it without us.
3. **Vendor risk**: if Renegade owns no substrate, an outsourced build becomes operationally and strategically captive within 18 months. The KT ritual is the only mechanism preventing this.
4. **Existing assets**: ARIA (RAG quote chatbot + analytics + MCP server, 60K-policy pgvector substrate), Salesforce (`RenegadeVRNA`, tier-1, 62+ modules), Amplo AMS, and the engineering vault already cover ~30% of what zero-touch requires. Don't rebuild.
5. **Regulated industry**: claims, compliance/E&O, identity, and audit cannot be outsourced — legal exposure stays with Renegade.

## Decision

**Proposed (not yet accepted — pending leadership review and vendor SOW alignment).**

Adopt a **co-build model with a hard architectural boundary** between vendor-owned and Renegade-owned components, plus a **structured KT ritual** that turns biweekly transfers into auditable IP capture.

### What core engineering owns (non-negotiable Renegade IP)

| Layer | Rationale |
|---|---|
| **Event orchestrator / event bus** | The spine every agent reads/writes. Vendor ownership = permanent lock-in. |
| **Salesforce + Amplo adapters** + normalized event schemas | Insurance-domain truth. Vendor consumes the schema; doesn't need to know `VRNA__Policy__c` from `Account`. |
| **ARIA intelligence substrate** | Already ours. Agents call into it via MCP. Don't let vendor reimplement RAG. |
| **Customer Portal** | The customer's experience of Renegade. Strategic surface. |
| **Identity / authentication** | Foundational; spans all phases. Closes gap #7 in the source note. |
| **Audit trail + decision-trace capture** | The moat. Every agent recommendation → human accept/edit/reject → outcome lives in our store. Survives vendor churn; becomes training signal. |
| **Compliance / E&O guardrails** | Regulated industry. Closes gap #5. Legal partner involvement required. |
| **Claims (12th phase, missing from source note)** | Highest-stakes customer touchpoint. Closes gap #3. Renegade-built end-to-end. |

### What the vendor owns

- The 11 primary lifecycle agents (Intake, Quoting, Proposal, Bind, Payment, Endorsement, Renewal, Retention, Cross-sell, Commission, Transition Coordinator) — minus Claims.
- The 8 sub-agents (Communication, Carrier Parser, Carrier RPA, Data Enrichment, Coverflow, Comparison, Audit/Compliance bot, Revenue Attribution).
- Agent runtime / orchestration framework.
- Agent-internal prompts, policies, and eval harness — **subject to KT and code transfer**.

### Substrate contracts must be defined BEFORE vendor scales build

The source note's self-identified gap analysis is core engineering's immediate backlog. Sequenced by what blocks vendor work:

| Gap | Owner | Urgency |
|---|---|---|
| Data normalization layer (#1) | Core eng | **Before vendor codes any agent** |
| Carrier connectivity abstraction (#2) | Core eng | **Before vendor codes Phase 02/04/07** |
| Identity / auth (#7) | Core eng | **Before customer portal touches real data** |
| Document storage abstraction (#6) | Core eng | Before Phase 04/06 |
| Human handoff protocol (#4) | Core eng + vendor jointly | Before any "escalate" path ships |
| Compliance / E&O guardrails (#5) | Core eng + legal | Before bind/endorsement agents ship |
| Claims (#3) | Core eng | Phase 12 — Renegade-owned, parallel build |
| Feedback / continuous learning loop (#8) | Core eng | Built into decision-trace capture from day 1 |
| Multi-tenant / multi-agency (#9) | Core eng + leadership | Defer until productization decision (12+ months) |
| Commercial-lines intake (#10) | Vendor + Renegade SME | Phase 01 enhancement; non-blocking |

### Knowledge-transfer ritual (load-bearing — failure mode is vendor lock-in)

Biweekly KT = ~26 sessions/year. Without structure, drifts to "vendor demos, we nod." Therefore:

- **One vault note per KT session**: `zero-touch/kt-YYYY-MM-DD.md`
- **Required sections**: Components transferred · Architectural decisions (why this prompt, why this model, why this fallback) · Eval data (tested, results, gaps) · IP boundary (vendor-owned vs. Renegade-owned in this delivery) · Ownership transition timeline (when does Renegade operate this independently?)
- **Shadow assignment**: one core engineer shadows each session, writes the note within 48 hours
- **Quarterly architecture snapshot**: roll up KT notes into `adrs/adr-NNN-zerotouch-Q<N>-architecture-state.md`
- **Failure modes the ritual prevents**: black-box agents we can't modify, vendor-only operability in prod, code drift from KT artifacts, undocumented prompt-engineering tribal knowledge

### Structured handoff milestones (added 2026-05-11)

Specific code-transfer milestones layer on top of the biweekly KT cadence:

- **Prixa MCP layer handoff (~3 months from first GraphQL integration).** Prixa builds and owns the MCP shim on top of ARIA's GraphQL surface during the build period; MCP code transfers to Renegade by ~Phase C M8 (per [[services/plans/aria-as-brain/engineering/agent-api|ADR-014]] 2026-05-11 decision). KT cadence covers MCP tool-design review every 2 weeks during the build window so Renegade has reviewed the shape by handoff. KT notes for the MCP-design sessions must include the tool surface diff vs. prior 2 weeks.
- **Future handoffs follow the same pattern**: per-agent code transfer at the end of each phase gate, with KT notes covering the design decisions for that agent.

### Reconciliation with prior work

- **ARIA**: continues, with roadmap explicitly in service of zero-touch. Phases 02 (Quoting Agent), 03 (Comparison Engine), 10 (Cross-sell Agent) all extend ARIA via MCP rather than rebuilding. ARIA Phase 7 (accuracy measurement job) becomes part of the decision-trace capture layer.
- **Agentic-CRM exploration** (`Agentic CRM specialized in Insurance, Sales and Finance.md`): the actively.ai buy-vs-build framing is **superseded** by zero-touch. Actively.ai is per-account sales agents for B2B SaaS; zero-touch is per-customer/per-policy operations agents for an insurance agency. Different product, different scope. Buy/build/use-actively decision is moot.
- **Amplo**: data source via the carrier-downloads adapter. Not a competitor. The "RPA-to-carriers as alternative to Amplo" alternative remains rejected — fragile, expensive, strategic distraction.

## Alternatives considered

- **Pure outsourcing (vendor builds and operates everything)** — vendor owns runtime, agents, *and* substrate. **Rejected.** Permanent lock-in; if vendor folds, pivots, or raises pricing, Renegade has no fallback. KT cannot fully recover IP that was never architected to be portable.
- **Pure in-house build** — Renegade core eng builds all 11 agents + sub-agents + runtime + substrate. **Rejected.** 12–18 months minimum, 4–6 engineers fully booked, no shipping for a year. Renegade's competitive window is now.
- **Buy actively.ai (or equivalent agentic GTM platform)** — purchase a per-account agent SaaS, integrate with Salesforce. **Rejected.** Wrong product shape: GTM/sales agents, not customer-lifecycle operations agents. No Amplo/AMS/ACORD/carrier-API understanding. Generic insurance overlay would be needed anyway.
- **Hybrid with vendor owning substrate** (vendor builds event bus + adapters + agents; Renegade only owns customer-facing surfaces) — **Rejected.** Same lock-in failure mode as pure outsourcing, dressed differently. The substrate is precisely what must stay Renegade-owned.

## Consequences

**Easier:**
- Time-to-value: agents shipping in months not years, while Renegade focuses on insurance domain logic.
- Renegade engineering capacity stays focused on substrate, claims, compliance, and customer portal — the parts that are our actual differentiation.
- Decision-trace capture builds a proprietary dataset that compounds and cannot be replicated by any vendor or competitor.
- ARIA continues to pay back its existing investment, now as the intelligence substrate for the broader platform rather than a single-workflow product.

**Harder:**
- Vendor management discipline: contracts, IP boundaries, code-transfer mechanics, eval-data ownership all need legal + engineering rigor up front. SOW must mandate code, weights/configs, prompts, and eval harness be transferable.
- KT shadowing is real headcount: ~1 engineer at ~10–20% capacity dedicated to KT capture and review for the duration of the engagement.
- Substrate-first sequencing means Renegade ships substrate work before vendor ships anything visible — leadership patience required during the "no visible agent" period.
- Claims being built in parallel by Renegade adds scope to internal roadmap.
- Coordinating contract changes across two builds (vendor agent layer + Renegade substrate) requires architectural authority centralized in core engineering — not split across vendor PM + Renegade PM.

**Follow-up work:**
- Define and publish the **event schema spec** (v0) for the orchestrator before vendor SOW finalizes. Critical path.
- Define and publish the **carrier-connectivity abstraction spec** (v0) — adapter interface for API carriers, RPA carriers, and Amplo-fed carriers.
- Define **identity model** (customer SSO, magic link, OTP; agent permissions; audit boundary).
- Define **document-store abstraction** (S3 / SharePoint / AMS-native).
- Stand up the **decision-trace capture** schema in Postgres (extend ARIA's `aria_sessions` model).
- Negotiate **KT mechanics** into the vendor SOW: required artifacts, transfer cadence, ownership-transition milestones, escape clause if KT artifacts are inadequate.
- Stand up `zero-touch/` folder in vault with KT note template (`templates/zero-touch-kt.md`).
- Assign KT shadow rotation among core engineering.
- Decide **claims architecture** — Phase 12 design doc owned by Renegade.
- Re-evaluate the "platform-agnostic" goal pragmatically. Build adapters, not abstractions-of-abstractions. Multi-tenant / portability is a 2027 problem; agency throughput is 2026.

**Blast radius if wrong:**
- **Medium-high.** Outsourcing is a one-way door once the vendor has built and operates production agents. The mitigation is exactly the substrate-ownership + KT ritual described above. If both hold, Renegade can swap agent implementations (vendor change or in-house migration) within ~6 months. If either fails (substrate quietly creeps to vendor, or KT ritual lapses), migration cost balloons to 12–24 months and may be effectively prohibitive.
- The single highest-leverage risk control is the **event-schema spec**, finalized BEFORE the vendor codes its first agent. Everything else cascades from it.

---

# Engineering review (draft — to be locked after principal/senior brainstorm)

This section is the agenda for the principal + senior engineering review. ADR remains `proposed` until items below are decided and recorded.

## Decision criteria — what would change the answer

- **Choose pure outsourcing** if: vendor commits in writing to deliver all agent IP transferable (code + prompts + weights/configs + eval harness + decision-trace data); AND we accept ~3–5× higher monthly fee for that guarantee.
- **Choose pure in-house** if: market window relaxes (≥18 months runway with no competitive urgency); OR we hire a senior agentic-systems lead within 60 days who can own the build.
- **Pause the engagement** if: vendor refuses to consume canonical contracts (per [[adrs/adr-004-canonical-domain-model]]); OR vendor cannot demonstrate prior decision-trace capture in a reference deployment; OR vendor demands ownership of the event bus or canonical model.
- **Revisit the boundary** if: after Phase 1 (Renewal Agent pilot), KT artifacts repeatedly fail audit, OR vendor delivery quality is below the gate criteria below.
- **Terminate engagement** if: any phase gate fails twice consecutively (one slip is normal; two is a pattern).

## Vendor due-diligence checklist

Required artifacts and commitments before SOW signature.

| # | Item | Why |
|---|---|---|
| 1 | Reference customer in regulated industry (insurance preferred; fintech/health acceptable) with ≥12 months in production | Demonstrates the model survives compliance reality |
| 2 | Code samples: agent runtime, decision-trace capture, eval harness | We must be able to read the code we'll inherit |
| 3 | IP transferability — explicit clause covering code + prompts + configs + eval data + model weights or config-equivalent | Non-negotiable; the lock-in firewall |
| 4 | Eval methodology — how vendor measures agent correctness, hallucination, drift | Sets the bar for our own gates |
| 5 | Incident response process — what happens when an agent makes a costly prod mistake | Defines our co-response playbook |
| 6 | Pricing transparency — per-agent / per-decision / fixed; pricing at our specific scope | Avoid surprise scaling costs |
| 7 | Compliance posture — SOC 2 Type II, PII handling, BAA capability if needed | Regulator-facing |
| 8 | Data residency commitment — agent state and decision traces stored in Renegade-controlled AWS account | Hard requirement |
| 9 | Multi-region failover, RTO/RPO commitments | Production-readiness |
| 10 | Largest concurrent customer count + largest single deployment | Capacity reference |
| 11 | Anticipated team continuity — named engineers staying on engagement minimum 12 months | Avoid mid-engagement vendor team churn |

## Engineering capacity & cost

### Renegade-side capacity required

| Role | Allocation | Duration | Notes |
|---|---|---|---|
| Architectural lead (single named senior) | 30–50% | Full engagement | Sole authority on substrate decisions; vendor cannot override |
| KT shadow engineer (rotating among core eng) | 10–20% per session | Full engagement | One named per session; writes the KT note within 48h |
| Substrate sprints engineering | 4–6 engineers | ~12 weeks (Sprints 1–3 from ADR-004) before vendor starts; 2–3 sustained thereafter | ARIA, AH-Platform, SF Platform Events bridge teams |
| Claims domain build (Phase 12, missing from source vision) | 2–3 engineers | ~6 months parallel to vendor | Renegade-owned end-to-end |
| QA / eval engineering | 1–2 engineers | Sustained | Builds Renegade-owned eval harness for agent acceptance |
| Legal partner (compliance/E&O review) | 10% | Phase gates 1–4 | Required before any binding/endorsement agent ships |

### Cost framework (placeholders to fill from procurement + finance)

- **Vendor engagement**: $TBD fixed-scope per phase (strongly prefer over T&M); total $TBD across Phases 1–4.
- **Renegade engineering opportunity cost**: ~6 FTE-equivalents for ~6 months on substrate + claims = ~3 engineer-years.
- **Operational cost** (agent compute, LLM bills, infra): separate line; expect to ramp from $TBD/mo at pilot to $TBD/mo at full lifecycle. Set budget caps per agent at outset.
- **Renegade infra increment**: AWS MSK (incremental topics on existing AgencyHeight cluster), ARIA RDS Postgres scale-up (likely +1 instance class), S3 event archive (negligible at projected volume), Anthropic / Bedrock spend for ARIA + agent reasoning.
- **Auth0 license tier increase** (B2B Organizations + extra MAUs from unification): $TBD.

Detailed sizing in [[feasibility-analysis]].

## Phase gates (vendor build)

Each phase ends with a go/no-go review. Failure twice → terminate.

| Phase | Vendor deliverable | Pass criteria | What Renegade keeps if no-go |
|---|---|---|---|
| 1. Renewal Agent pilot | One agent in pre-prod consuming canonical events, decision traces captured | ≥80% recommendation acceptance rate on producer review; <5% hallucination on Renegade-owned test set; KT artifacts complete; transferable code reviewed by core eng | All substrate (event bus, canonical model, ARIA extensions, identity, command router); vendor disengages; we have one reference agent + the KT to build remaining 10 ourselves |
| 2. Cross-sell + Communication agents | 2 more agents pre-prod | Same as Phase 1 plus integration with Customer Portal and Communication substrate | Same — substrate plus one production-quality agent |
| 3. Bind + Endorsement agents (high-stakes) | Regulated-action agents | Same plus: zero compliance incidents in eval; legal sign-off on guardrails; E&O insurance review | Same |
| 4. Full lifecycle | All 11 primary + 8 sub-agents in production | Production KPIs trending toward zero-touch targets (90% zero-touch, <5min bind, 95% renewal retention, 2.5x policies/customer) within ±25% | Full ownership transition; durable end-state |

## Off-ramps

At every off-ramp: substrate is Renegade-owned and operational. Vendor exit does not break customer-facing surfaces.

- **Pre-Sprint 4 (vendor onboarding before code)**: terminate at SOW kickoff fee only.
- **Post-Phase 1**: substrate fully ours; one production-grade reference agent; rebuild remaining 10 in-house over 9–12 months at 2–3 engineers (~25–35 engineer-months).
- **Post-Phase 2**: substrate + 2 agents (incl. Communication, the most-invoked sub-agent); rebuild scope shrinks accordingly.
- **Post-Phase 3**: high-stakes regulated agents done; remaining work is lower-priority; consider in-house finish.
- **Post-Phase 4**: durable end-state.

## Risk register

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| 1 | Vendor produces black-box agents we can't modify or eval | Med | High | KT discipline + SOW IP-transfer clauses + Renegade-owned eval harness | Architectural lead |
| 2 | KT ritual lapses; sessions become "vendor demos, we nod" | High (without enforcement) | High | Mandatory shadow assignment + 48h note SLA + quarterly architecture snapshot review | Eng leadership |
| 3 | Substrate Sprints 1–3 overrun, delaying vendor onboarding | Med | Med | Strict phase gates; vendor doesn't start Sprint 4 until 1–3 ship; sprint-level padding | Architectural lead |
| 4 | Vendor pivots, raises pricing, or churns staff mid-engagement | Med | High | Off-ramp at every phase + IP-transferability clause + named-staff continuity in SOW | Procurement + architectural lead |
| 5 | Agents make costly errors (over-credit, missed renewal, wrong endorsement) | Med | Very High | Decision-trace audit + human-in-the-loop on high-stakes actions + per-phase eval gates | Architectural lead + legal |
| 6 | LLM cost balloons unsustainably | Med | High | Per-agent budget caps; Haiku for triage / Sonnet for reasoning / Opus high-stakes only; quarterly cost review | Eng leadership |
| 7 | Scope creep — vendor adds capabilities we didn't ask for | High | Med | Fixed-scope phase contracts; changes require ADR | Architectural lead + procurement |
| 8 | Regulatory exposure from agent decisions (E&O, state DOI complaints) | Low (with guardrails) | Very High | Legal review at every phase gate; compliance/E&O guardrails (gap #5) shipped before bind/endorsement | Legal + architectural lead |
| 9 | Identity-resolution false merges damage customer trust | Low | High | Conservative confidence threshold (0.85+) + manual review queue + reversible merges (per [[identity-resolution]]) | Identity service owner |
| 10 | Auth unification disruption — users can't log in during cutover | Med | High | Phased token-bridged migration; staging cutover + rollback runbooks | Identity service owner |
| 11 | Decision-trace storage cost scales beyond expectation | Low–Med | Med | Tiered retention (hot Postgres, warm S3, cold Glacier); decision summarization rather than raw transcripts at scale | ARIA team |
| 12 | Vendor's eval harness disagrees with ours; debate over "is the agent good enough" | High | Med | Renegade eval is authoritative for go/no-go; vendor eval informs but does not gate | Architectural lead |

## Open questions for engineering review

- Who is the **architectural lead**? (Single named person required — this is the most important staffing decision.)
- Who owns the **identity service**? AH-Platform team is implied, needs explicit named owner.
- Is **Claims (Phase 12)** sized correctly at 2–3 engineers / ~6 months? Regulatory complexity may demand more.
- Should we **bring vendor in earlier** (Sprint 2 or 3) to influence canonical contracts, or strictly hold them out until Sprint 4? Tradeoff: their input vs. their influence.
- What's the **decision-trace storage strategy** — append to ARIA Postgres, dedicated event store (Timestream / DynamoDB), or hybrid?
- Do we have **internal Kafka / MSK SMEs** in numbers, or do we need to hire?
- Is the **6–9 month auth unification timeline** realistic given scope, or should we descope to "Auth0 for canonical surfaces only" initially and leave Cosmos+old-AH on Keycloak?
- Have we **briefed legal** on agentic decisions in regulated workflows? When do they formally engage?
- What's the **eval dataset** — synthetic, replay of historical decisions, or both? Who builds and maintains it?
- Are there **comparable insurtech implementations** we should reference for sanity-checking our timeline and risk model? (See [[feasibility-analysis]].)
- Should the **vendor SOW** include a **"canary agent"** clause — a low-stakes agent in production for 30 days before any high-stakes agent ships?

## Decisions log

Append decisions made during/after the engineering review here. Each entry: date · decider(s) · decision · rationale. When all open questions are resolved, flip frontmatter `status: proposed → accepted` and add a final "Accepted on YYYY-MM-DD by …" entry.

| Date | Decider(s) | Decision | Rationale / context |
|---|---|---|---|
| | | | |

(no decisions recorded yet — review pending)

## References

- [[RENEGADE INSURANCE — ZERO-TOUCH CUSTOMER LIFECYCLE]] — source vision document, including the 10-item gap analysis driving the substrate backlog
- [[Agentic CRM specialized in Insurance, Sales and Finance]] — superseded framing (actively.ai-style per-account agents), retained for context
- [[adrs/adr-001-adopt-obsidian-vault]] — institutional memory layer that backs the KT ritual
- [[adrs/adr-002-claudemd-maintenance-strategy]] — sibling decision on context-as-code; same "incremental, captured, audited" philosophy applied to AI context
- [[services/aria]] — intelligence substrate; Phases 02/03/10 of zero-touch extend ARIA via MCP
- [[services/salesforce]] — system of record (`RenegadeVRNA`); source of opportunity/policy/account events
- External:
  - [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  - [Actively.ai — context graph + per-account agent architecture (referenced in source note)](https://www.actively.ai/)
