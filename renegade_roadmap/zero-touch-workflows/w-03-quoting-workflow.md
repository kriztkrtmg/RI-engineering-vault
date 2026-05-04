---
title: W-03 Quoting Workflow
id: W-03
status: brd-needed
criticality: critical
agentic-target: 70%
phase: Phase 02 — Intelligent Quoting & Market Selection
sow: BRD needed → SOW
date: 2026-05-04
pipeline: shared
tags: [zero-touch, workflow, quoting, renegade_roadmap, critical]
---

# W-03: Quoting Workflow

## Overview

The Quoting Agent selects the optimal carrier markets, builds ACORD XML submissions, and routes quote requests to each carrier — via API for integrated carriers, via structured email for non-integrated carriers, and via RPA for portal-only carriers. It then ingests, normalizes, and scores all responses before triggering the Proposal Agent.

**Two operating modes:**
- **New business mode** (triggered by W-04 intake completion): fresh application
- **Remarket mode** (triggered by W-02 Renewal or W-01 Non-Renewal): existing ACORD data, zero re-intake, focus on finding better alternatives

**Current state (without agent):** Producers manually select markets based on experience and appetite guides. ACORD submissions are built by hand or via legacy rater. Quote turnaround depends on carrier SLAs plus producer availability to check portals.

**Target state (with agent):** Market selection is ML-driven using carrier win-rate history and appetite data from Athena. ACORD XML built automatically from intake data. All quote channels (API, email, RPA portal) executed in parallel. Results normalized within minutes of receipt.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% quote cycles without producer touch |
| Market selection quality | ≥3 bindable quotes per submission |
| ACORD submission error rate | <2% (carrier-rejected submissions) |
| Quote round-trip time (API carriers) | <2 hours |
| Quote round-trip time (portal carriers) | <24 hours |
| Quote normalization accuracy | ≥95% (verified vs. carrier source) |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| New business (intake complete) | `lead.intake.completed.v1` | W-04 Intake Agent |
| Remarket (renewal pipeline) | `policy.remarketing.initiated.v1` | W-02 Renewal Agent |
| Remarket (non-renewal) | `policy.remarketing.initiated.v1` | W-01 Non-Renewal sub-workflow |
| Remarket (customer request) | `policy.remarketing.requested.v1` | AI Receptionist or Customer Portal |
| Remarket (endorsement-triggered) | `policy.endorsement.remarket_required.v1` | W-08 Endorsement Agent |

---

## Preconditions

1. Complete ACORD data package available (all required fields validated by W-04 or existing policy)
2. LOB and state confirmed
3. At least one carrier credentialed with Renegade for this LOB + state
4. No outstanding AM hold on the submission (e.g., data quality flag from W-04)

---

## Full Workflow Execution Flow

### Phase A: Market Selection

```
Step A1: Load submission data
  → New business: read validated ACORD package from CRM (produced by W-04)
  → Remarket: read existing policy ACORD from CRM; skip re-intake entirely
  → Load: LOB, state, risk characteristics, prior carrier (for remarket: exclude current carrier or non-renewing carrier)

Step A2: Carrier appetite scoring
  → Athena /athena/api/v1/risk/score: risk profile compatibility per carrier
  → Athena /athena/api/v1/carrier/appetite: appetite rules for LOB + state + risk tier
    → Factors: prior claims, credit tier (if used), construction type (property), driver record (auto)
  → Internal win-rate history from ARIA: historical quote-to-bind rates per carrier for this risk profile
  → Score each potential carrier: appetite match × win-rate history × coverage breadth × pricing competitiveness (last 90 days)

Step A3: Select markets (3–5 carriers)
  → Select top 3–5 scored carriers
  → Ensure carrier mix: at least 1 standard market + 1 surplus lines (if risk warrants)
  → For remarket: compare against current carrier's renewal pricing
  → LLM reasoning: document why each carrier was selected (feeds decision-trace)
  → CRM write: markets_selected[], selection_reasoning
  → Decision-trace: log carrier selection with scores
```

### Phase B: ACORD Submission Building

```
Step B1: Build ACORD XML for each carrier
  → Generate ACORD 125 (Commercial Lines Application) or ACORD 127 (Business Auto) or
    ACORD 140 (Dwelling) or standard personal lines ACORD as applicable
  → Map CRM fields → ACORD XML schema per LOB
  → Apply carrier-specific supplements (each carrier has additional fields beyond standard ACORD)
  → Phoenix question engine: retrieve any remaining carrier-specific questions
  → CRM write: acord_package_id, submission_built_at

Step B2: Pre-submission validation
  → Audit/Compliance Bot: validate submission against carrier rules
    → Required fields presence
    → State-specific restrictions (e.g., certain exclusions not permitted in CA)
    → Carrier-specific eligibility rules (e.g., minimum years licensed, claim thresholds)
  → If validation fails: flag specific issues; attempt auto-resolution; if not auto-resolvable → AM task
```

### Phase C: Multi-Channel Quote Submission (parallel execution)

```
Step C1: Route each carrier by channel type
  → API carriers (Briza, QuoteRush, direct carrier APIs):
    → Carrier Gateway API → structured API call with ACORD XML
    → Async: register webhook for response
  → Email carriers (formatted application):
    → Communication Agent: send formatted ACORD app to carrier underwriting
    → Register response monitoring via Renegade-Helix email inbox monitoring
  → Portal carriers (carrier web portal):
    → Carrier RPA Agent: login → navigate → enter ACORD fields → submit → extract quote
    → Backed by Renegade-Helix

Step C2: Monitor for responses (per carrier, async)
  → For each outstanding carrier:
    → API: receive webhook event `carrier.quote.received.v1`
    → Email: Renegade-Helix parses carrier email response → `carrier.quote.received.v1`
    → Portal: RPA Agent polls portal → `carrier.quote.received.v1`
  → Timeout: 48hr for API carriers; 5 business days for email/portal
  → If no response within timeout: spawn Quote-Monitoring mini-workflow (see below)
```

### Phase D: Response Ingestion & Normalization

```
Step D1: Parse carrier response (per carrier as responses arrive)
  → Carrier Parser Bot: extract from quote PDF, email, portal response, or API JSON
    → Fields: premium (annual + monthly), deductibles, limits, exclusions, AM Best rating,
      coverage effective dates, carrier reference number
    → Normalize to canonical quote schema (carrier-specific fields mapped to canonical)
    → Flag: low-confidence extraction (<80%) for AM review
  → CRM write: carrier_quote_{carrier_id} with all extracted fields
  → Event: carrier.quote.normalized.v1

Step D2: Coverage gap analysis (per quote)
  → Kaleidoscope: compare quote coverage vs. current policy (remarket) or segment benchmark (new business)
  → Flag: any coverage reductions, new exclusions, deductible changes
  → CRM write: coverage_delta_{carrier_id}

Step D3: Comparative scoring
  → Comparison Engine: score each quote on:
    → Premium competitiveness (vs. current and vs. alternatives)
    → Coverage breadth (limits, deductibles, included endorsements)
    → Carrier financial strength (AM Best rating)
    → Carrier service quality (historical service complaints, portal quality)
  → Generate "recommended" badge for top option with plain-language rationale
  → CRM write: comparison_matrix, recommended_carrier, recommendation_reason
```

### Phase E: Handoff to Proposal Agent

```
Step E1: Readiness gate
  → Minimum 2 quotes normalized (cannot propose with <2 options — triggers AM review)
  → All available quotes ingested (or timeout reached for outstanding carriers)
  → CRM write: quoting_completed_at, quotes_count

Step E2: Trigger W-05 Proposal Agent
  → Event: policy.quotes.ready.v1 {quote_ids[], recommended_carrier, comparison_matrix_id}
  → Close quoting workflow instance
```

---

## Sub-agent Invocations

### Carrier Parser Bot
- **When called**: Step D1 (every carrier response)
- **Document types**: `QUOTE_RESPONSE`, `QUOTE_PDF`, `CARRIER_EMAIL`
- **Low-confidence handling**: pause, flag in CRM, create AM review task

### Carrier RPA Agent
- **When called**: Step C1 (portal-only carrier submission and retrieval)
- **Backed by**: Renegade-Helix
- **Calling context**: `{carrier_id, portal_credentials, acord_fields_map, action=SUBMIT_QUOTE}`

### Audit/Compliance Bot
- **When called**: Step B2 (pre-submission validation)
- **Rule source**: Renegade-defined compliance rules (state regulations, carrier eligibility)

### Comparison Engine
- **When called**: Step D3
- **Calling context**: `{quotes[], current_policy?, customer_preferences, lob}`

### Data Enrichment Bots (via Athena)
- **When called**: Step A2 (carrier appetite scoring)
- **Endpoints**: `/athena/api/v1/risk/score`, `/athena/api/v1/carrier/appetite`
- **All calls carry**: `X-Workflow-Source: quoting-agent`

---

## Sub-workflows / Mini-workflows Spawned

### Quote-Monitoring Mini-workflow
- **Trigger**: carrier has not responded within timeout (48hr API, 5 business days portal)
- **Sequence**: T+0 portal RPA retry (portal carriers) → T+72hr AM alert (carrier not responding) → T+5d: exclude carrier from proposal if still no response
- **Auto-close**: carrier response received; or carrier excluded from proposal

---

## Remarket Mode — Key Differences

| Aspect | New Business Mode | Remarket Mode |
|---|---|---|
| ACORD source | W-04 intake output | Existing policy ACORD on file |
| Re-intake required | No — W-04 already done | No — zero re-intake |
| Carrier exclusions | None | Exclude: current carrier (if non-renewing) or current carrier if price increase >15% still options |
| Premium context | No baseline | Must show delta vs. current renewal premium |
| Timeline urgency | Standard | Urgent — non-renewal effective date is a hard deadline |
| Proposal format | New business comparison | "Stay vs. Switch" framing with savings highlighted |

---

## Data Dependency Map (Selective Re-execution)

| Data change | Affected quoting steps | Re-submission needed? |
|---|---|---|
| Risk factor change (new claim, address change) | Re-score carrier appetite (Step A2); re-select markets (Step A3); re-submit to carriers | Yes — material risk change |
| Customer preference change (coverage level) | Rebuild ACORD (Step B1); re-submit | Yes |
| Carrier withdrawal from market | Remove from markets list; find replacement carrier | Partial |
| Quote received from previously outstanding carrier | Ingest into comparison (Step D1–D3); update proposal | Additive — no re-run |

---

## Human-in-the-Loop Gates

| Gate | Threshold | Producer Action Required |
|---|---|---|
| <2 quotes received at deadline | Fewer than 2 normalized quotes available | Producer contacts additional carriers manually |
| Low-confidence parser result on critical field | Parser confidence <80% on premium or limit | AM reviews before including in proposal |
| Pre-submission validation failure (not auto-resolvable) | Eligibility rule violation flagged | Producer resolves before re-submission |
| Commercial lines >$2M revenue or complex risk | Any commercial submission above threshold | Producer co-reviews market selection |
| Remarket with <10 days to non-renewal effective | Urgent timeline | Producer escalated immediately alongside agent |

---

## Communication Throttle Compliance

The Quoting Agent itself does not send customer communications directly. All customer-facing comms in this phase are sent by the Proposal Agent (W-05) upon quote completion. The only communication from W-03 is:
- Carrier outreach (submission emails) — not customer comms; not throttled
- AM/producer notifications — not customer comms; not throttled

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `carrier.quote.normalized.v1` | Step D1 (per carrier) | Comparison Engine, ARIA analytics |
| `policy.quotes.ready.v1` | Step E2 | W-05 Proposal Agent |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| Market selection | `markets_selected[]`, `selection_reasoning` | Step A3 |
| ACORD package | `acord_package_id`, `submission_built_at` | Step B1 |
| Per-carrier quote | `carrier_quote_{id}`, `coverage_delta_{id}` | Step D1-D2 |
| Comparison | `comparison_matrix`, `recommended_carrier`, `recommendation_reason` | Step D3 |
| Quoting complete | `quoting_completed_at`, `quotes_count` | Step E1 |

---

## AI Receptionist Boundary

| Customer Action | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "How many quotes do you have?" | Read quotes_count from CRM | — |
| "I want to add a carrier" | Flag preference; create AM task to add specific carrier | Yes — carrier selection |
| "I only want quotes from Carrier X" | Flag preference in quoting context; agent will include; AM informed | — |
| "Can I get a commercial lines quote?" | Initiate remarket for commercial if existing customer; for new: trigger W-04 | If >$2M revenue |
| "Why didn't you quote Carrier Y?" | Read selection_reasoning from decision-trace | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Market selection: avg carriers quoted | <3 per submission | Review appetite data |
| API carrier response time | >2 hours | Carrier Gateway team |
| Portal carrier response time | >5 business days | RPA / Helix team |
| ACORD submission error rate (carrier rejection) | >2% | Data quality / compliance |
| Parser low-confidence rate | >5% of responses | Carrier Parser Bot team |
| Quote normalization accuracy | <95% vs. carrier source | Carrier Parser Bot team |
| Minimum quote threshold failures | >10% of submissions receive <2 quotes | Market/producer team |

---

## Success Metrics

| Metric | Baseline | 3-Month Target |
|---|---|---|
| Agentic transaction rate | Measure | ≥70% |
| Avg quotes per submission | Measure | ≥3 bindable options |
| Quote round-trip (API) | Measure | <2 hours |
| Quote round-trip (portal) | Measure | <24 hours |
| ACORD error rate | Measure | <2% |
| Normalization accuracy | Measure | ≥95% |

---

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `lead.intake.completed.v1` canonical event | From W-04 | W-04 BRD needed |
| `policy.remarketing.initiated.v1` canonical event | From W-02/W-01 | Defined in canonical events |
| Carrier Gateway API | Renegade platform | Active ✅ |
| Athena (carrier appetite, risk score) | Intelligence substrate | Active ✅ |
| Carrier Parser Bot | Sub-agent | Built ✅ (SOW-1) |
| Carrier RPA Agent / Renegade-Helix | Sub-agent / substrate | Active ✅ |
| Comparison Engine | Sub-agent | Partial (SOW-2) |
| Audit/Compliance Bot (rules) | Sub-agent | Rules spec needed |
| Phoenix (carrier-specific questions) | Intelligence substrate | Active ✅ |
| Kaleidoscope (coverage gap) | Intelligence substrate | Active ✅ |
| W-05 Proposal Agent | Downstream workflow | BRD needed |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Quoting Agent classification; Carrier Parser Bot, Comparison Engine
- [[zero-touch/workflow-design-decisions]] — Decision 4 (Helix/event coupling), Decision 5 (Renegade is agency — submits, not binds)
- [[services/athena]] — Carrier appetite, risk scoring
- [[services/renegade-helix]] — Portal RPA
- [[services/kaleidoscope]] — Coverage gap analysis
- [[services/phoenix]] — Question engine
- [[renegade_roadmap/zero-touch-workflows/w-04-intake-workflow]] — Upstream: intake handoff
- [[renegade_roadmap/zero-touch-workflows/w-05-proposal-workflow]] — Downstream: proposal
