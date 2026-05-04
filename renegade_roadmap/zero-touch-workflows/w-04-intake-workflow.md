---
title: W-04 Intake Workflow
id: W-04
status: brd-needed
criticality: critical
agentic-target: 70%
phase: Phase 01 — Lead Capture & Intelligent Intake
sow: BRD needed → SOW
date: 2026-05-04
pipeline: shared
tags: [zero-touch, workflow, intake, renegade_roadmap, critical]
---

# W-04: Intake Workflow

## Overview

The Intake Agent is the entry point for every new customer and every re-engagement. It monitors application progress, fills data gaps using enrichment, follows up via multi-channel cadence, and hands off to the Quoting Agent only when the application is complete and data-validated.

**Current state (without agent):** Producers manually follow up with applicants via email and phone. Completion rates are variable. Data quality gaps reach the quoting stage and cause carrier rejections. Time-to-quote depends entirely on producer availability.

**Target state (with agent):** Every lead enters a standardized intake pipeline the moment it's created. Portal link fires within 60 seconds with pre-filled data. Agent monitors completion in real time, fills gaps autonomously, and follows up on a defined cadence. Producers are only involved when the application hits a complexity threshold or after 3 failed agent attempts.

**Why it's Critical:** Every downstream workflow (quoting, proposal, bind, cross-sell, renewal) depends on clean intake data. Poor intake data quality cascades as errors in ACORD submissions, carrier rejections, and re-keying costs.

---

## Invocation Modes

W-04 is a **shared workflow** invoked by both the Sales pipeline (new prospect) and the Service pipeline bridge path (cross-sell for existing customer).

| Mode | Triggered by | Intake scope | Customer context |
|---|---|---|---|
| `new_business` | Lead creation / W-04 portal trigger | Full intake — all ACORD fields for all applicable LOBs | Prospect — no prior data; Athena enrichment is the only prefill source |
| `cross_sell` | W-11 Cross-sell → customer clicks "Get a quote" | Partial intake — LOB-specific fields only; ARIA account data prefills all shared fields | Existing client — account, existing policies, and prior ACORD data already in ARIA |

**Key difference in `cross_sell` mode**: The Phoenix question engine skips all fields already present in the ARIA account record (name, address, prior policy history, relationship data). Only new LOB-specific fields are collected (e.g., vehicle VIN for auto, scheduled item list for inland marine).

**Downstream chain for cross_sell mode**:
```
W-11 gap detected → customer engages
  → W-04 (mode: cross_sell)   ← collect new LOB fields only
  → W-03 (mode: cross_sell)   ← market selection + ACORD submission
  → W-05 (mode: new_business) ← proposal framing: new coverage options
  → W-06 (mode: cross_sell)   ← bind new policy on existing account
  → W-07 (onboarding for new policy)
```

**Checkpoint key**: `{ workflow: "W-04", account_id, invocation_mode, invoked_by_workflow }`

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% intakes completed without producer touch |
| Application completion rate | ≥85% (vs. current baseline) |
| Avg completion time | <10 minutes (portal-assisted) |
| Producer touch rate | ≤15% |
| Time from lead creation to portal link delivered | <60 seconds |
| Data validation pass rate (into quoting) | ≥95% (no missing required ACORD fields) |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| New lead created | `lead.created.v1` | AgencyHeight / AH-Platform → canonical event bus |
| Referral received | `lead.created.v1` with `source=referral` | Same |
| Inbound inquiry (portal / web) | `lead.created.v1` with `source=inbound` | Customer Portal → canonical event bus |
| Winback sequence hit | `lead.winback.triggered.v1` | Cross-sell Agent or ARIA analytics |
| Partial application resumed | `application.resumed.v1` (customer returns to portal) | Customer Portal → canonical event bus |

---

## Preconditions

1. `renegade_party_id` resolved or creatable from lead data (identity service)
2. LOB determined from lead (auto / homeowners / commercial / life / umbrella) — determines question set
3. State of risk identified — drives regulatory question requirements (Phoenix question engine)
4. Communication channel available (at minimum: email or mobile)

---

## Full Workflow Execution Flow

### Phase A: Lead Creation & Portal Launch (<60 seconds from trigger)

```
Step A1: Receive lead event
  → Parse: lead source, LOB, assigned producer, contact info
  → Identity service: resolve or create renegade_party_id
  → CRM write: lead status = INTAKE_INITIATED, intake_started_at = now

Step A2: Pre-fill enrichment (parallel, async)
  → Athena /prefill/auto (if auto LOB): VIN decode, MVR pre-check, prior carrier
  → Athena /prefill/property (if home LOB): property data, construction type, year built
  → Athena /prefill/business (if commercial LOB): entity info, revenue, employee count
  → Athena /lead/score: lead quality score for producer prioritization
  → ARIA canonical_party lookup: existing customer data, prior policies, preferences

Step A3: Generate portal intake link
  → Phoenix question engine: fetch question set for LOB + state
  → Pre-fill known fields from A2 enrichment
  → Customer Portal API: create intake session with pre-filled data
  → Generate personalized portal URL with session token

Step A4: Deliver portal link
  → Communication Agent: send Day 1 SMS (primary) with portal link
  → Check Communication Throttle Store before send
  → CRM write: portal_link_sent_at, channel=SMS
  → Event: lead.intake_portal.delivered.v1
```

### Phase B: Application Monitoring & Follow-up Cadence

```
Step B1: Monitor portal progress (continuous poll, every 15min while active)
  → Customer Portal API: application_completion_pct, sections_completed, time_on_page
  → If completion_pct > 0: customer is engaged; reset follow-up timer
  → If last_activity > 24h: trigger Day 2 follow-up

Step B2: Day 2 follow-up (if incomplete after 24h)
  → Communication Agent: email with pre-fill summary
    → "You're almost there — here's what we already know about you"
    → Show pre-filled data (address, vehicle, property) to reduce perceived effort
  → Check Communication Throttle Store
  → CRM write: followup_d2_sent

Step B3: Day 3 follow-up (if still incomplete after 48h)
  → Communication Agent: AI voice call
    → Script: acknowledge they started, offer to complete over the phone
    → If customer answers: collect missing fields verbally; AI Receptionist updates portal
    → If voicemail: leave personalized message with callback number
  → CRM write: followup_d3_sent, voice_outcome

Step B4: Escalation after 3 failed attempts
  → If completion_pct < 50% after Day 3 attempt with no engagement:
    → Assign to producer with context packet (what's missing, lead quality score, prior contact attempts)
    → Communication Agent: notify producer via Outreach
    → CRM write: escalated_to_producer=true, escalation_reason
    → Event: lead.intake.escalated_to_producer.v1
  → Agent continues to monitor — if customer returns to portal after producer contact, agent resumes
```

### Phase C: Data Gap Resolution

```
Step C1: Identify missing required fields
  → Compare completed portal fields against ACORD required fields for LOB + state + carrier requirements
  → Categorize: auto-fillable (via enrichment) vs. customer-required (must ask)

Step C2: Auto-fill gaps
  → For auto-fillable gaps: re-query Athena with available identifiers
    → VIN → vehicle year/make/model/trim
    → Address → property construction/square footage/roof year
    → Business name + state → entity type/revenue/employees
  → CRM write: auto_enriched_fields[]

Step C3: Request customer-required gaps
  → If missing fields require customer input: generate targeted follow-up
    → Example: "We just need your prior insurance expiration date to complete your quote"
    → Communication Agent: targeted SMS or email with 1-2 specific questions
    → If AI Receptionist picks up inbound call: can collect missing fields directly
  → CRM write: customer_gap_request_sent, fields_requested[]

Step C4: Producer data entry (last resort)
  → If gaps persist after C2 + C3: assign to producer with list of missing fields
  → This is an agentic failure mode — counts against agentic % metric
```

### Phase D: Data Validation & Handoff to Quoting

```
Step D1: Run data quality gate
  → Validate all required ACORD fields present and plausible
  → Athena risk score: check for data anomalies (impossible age, mismatched VIN/address)
  → Flag: any field confidence below threshold → AM review before quoting
  → CRM write: data_quality_score, validation_issues[]

Step D2: Carrier submission readiness check
  → For each intended carrier: verify all carrier-specific required fields are present
  → Generate ACORD XML preview; validate schema
  → Flag any carrier-specific gaps for resolution before submission

Step D3: Handoff to Quoting Agent
  → All required fields present + data quality gate passed → trigger W-03
  → Event: lead.intake.completed.v1 {policy_id, lob, validated_fields_hash, enrichment_sources[]}
  → CRM write: intake_completed_at, handoff_to_quoting_at
  → Close intake workflow instance
```

---

## Sub-agent Invocations

### Communication Agent
- **When called**: A4 (portal link delivery), B2 (Day 2 email), B3 (Day 3 voice), B4 (producer notification), C3 (gap request)
- **Calling context**: `{party_id, template_id, pre_fill_summary, missing_fields[], portal_url}`
- **Throttle**: every outbound checked against Communication Throttle Store; Day 3 voice call is attempt #3 and is the maximum before escalation

### Data Enrichment Bots (via Athena)
- **When called**: A2 (parallel pre-fill), C2 (gap resolution)
- **Endpoints used**:
  - Auto: `/athena/api/v1/prefill/auto`, `/athena/api/v1/dri`
  - Property: `/athena/api/v1/prefill/property`
  - Commercial: `/athena/api/v1/prefill/business`
  - Lead quality: `/athena/api/v1/lead/score`
- **All calls carry**: `X-Workflow-Source: intake-agent`
- **Cache TTL**: 1h for most prefill data; 24h for property data

---

## Sub-workflows / Mini-workflows Spawned

### Application Resumption Listener
- **Not a mini-workflow** — the Intake Agent itself maintains a listener for `application.resumed.v1`. When the customer returns to the portal at any point (Day 5, Day 14), the Intake Agent resumes, re-assesses completion, and restarts the gap-resolution flow from Step C1.

### Producer Assignment
- **Trigger**: 3 failed contact attempts with no engagement
- **Not a spawned workflow** — this is a CRM task created for the producer. The Intake Agent continues to monitor the application and can take back ownership if the customer re-engages without the producer.

---

## Data Dependency Map (Selective Re-execution)

| Data change | Affected intake steps | Re-enrichment needed? |
|---|---|---|
| VIN change (customer corrects vehicle) | Re-run Athena auto prefill (Step A2/C2); re-validate ACORD auto fields | Yes |
| Address change | Re-run Athena property prefill; re-validate property fields | Yes |
| LOB change (e.g., customer adds umbrella) | Re-run Phoenix question engine for new LOB; add question set | Yes |
| Contact info change (email/phone) | Update channel preference; no re-enrichment | No |
| Producer change (re-assigned) | Update producer assignment; re-send context packet to new producer | No |

---

## Human-in-the-Loop Gates

| Gate | Threshold | Producer Action Required |
|---|---|---|
| 3 failed contact attempts + <50% completion | After Day 3 with no engagement | Producer takes over; agent provides context packet |
| Data quality gate failure | Critical ACORD fields missing, anomalous data detected | Producer reviews flagged fields before quoting |
| Carrier-specific required field gap | Cannot be auto-filled, customer did not respond | Producer contacts customer for specific field |
| High-value lead (lead quality score >85) | Immediate Tier 1 producer assignment alongside agent | Producer co-engages from Day 1 |
| Commercial lines complexity | Any commercial lead with >10 employees or >$2M revenue | Producer assigned at entry (commercial complexity threshold) |

---

## Communication Throttle Compliance

- **All intake comms are subject to throttle** (not payment-related)
- Day 1 SMS + Day 2 email + Day 3 voice = 3 attempts = the maximum allowed in a 14-day window at the account level
- If account already has 2 comms from another workflow (e.g., renewal), the Day 3 voice call may be held or delivered as email

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `lead.intake_portal.delivered.v1` | Step A4 | Customer Portal, AI Receptionist |
| `lead.intake.escalated_to_producer.v1` | Step B4 | AM notification, CRM task |
| `lead.intake.completed.v1` | Step D3 | W-03 Quoting Agent (primary consumer) |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| Intake initiated | `lead_status=INTAKE_INITIATED`, `intake_started_at` | Step A1 |
| Portal link sent | `portal_link_sent_at`, `initial_channel` | Step A4 |
| Follow-up tracking | `followup_d2_sent`, `followup_d3_sent`, `voice_outcome` | Steps B2-B3 |
| Producer escalation | `escalated_to_producer=true`, `escalation_reason`, `escalation_at` | Step B4 |
| Auto-enriched fields | `auto_enriched_fields[]`, `enrichment_sources[]` | Step C2 |
| Data quality result | `data_quality_score`, `validation_issues[]` | Step D1 |
| Handoff to quoting | `intake_completed_at`, `handoff_to_quoting_at` | Step D3 |

---

## AI Receptionist Boundary

| Customer Action (inbound call) | AI Receptionist May Execute | Must Create Producer Task |
|---|---|---|
| "I want to start a quote" | Launch portal intake session; send portal link via SMS | — |
| "I need help filling out my application" | Walk through missing fields verbally; update portal session | — |
| "What information do you need?" | Read missing fields list from portal session | — |
| "I want to add my spouse to the policy" | Add to portal session; tag as additional insured | — |
| "I want to add a commercial policy" | Collect basic info; if >10 employees → create producer task | If commercial complexity |
| "I want to cancel my application" | Update portal status to ABANDONED; create follow-up task | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Portal link delivery latency | >60 seconds from lead creation | Platform |
| Application completion rate (Day 3) | <70% | Intake/producer team |
| Enrichment failure rate (Athena calls) | >5% | Platform |
| Day 3 voice call success rate (answered) | <30% | Review channel strategy |
| Producer escalation rate | >20% | Review enrichment quality |
| Data quality gate failures (invalid ACORD) | >10% reaching quoting | Data quality team |
| Workflow timeout (no activity for 30 days) | Auto-archive lead; create AM re-engagement task | CRM housekeeping |

---

## Failure Modes & Compensating Actions

| Failure | Compensating Action |
|---|---|
| Athena prefill unavailable | Proceed with empty pre-fill; customer fills manually; retry enrichment at C2 |
| Customer Portal session creation fails | Retry 3×; fallback to email with direct question list (no portal) |
| Communication Agent SMS delivery failure | Retry via email; retry voice after 4h |
| Identity service: duplicate party found | Present merge candidates to producer for resolution; hold intake pending |
| Phoenix question engine unavailable | Use static ACORD question fallback set for LOB; alert platform |
| Lead created with no contact info | Assign to producer immediately; agent cannot execute without contact channel |

---

## Success Metrics

| Metric | Baseline | 3-Month Target |
|---|---|---|
| Agentic completion rate | Measure | ≥70% |
| Application completion rate | Current (TBD) | ≥85% |
| Avg completion time | Current (TBD) | <10 min |
| Producer touch rate | Current (TBD) | ≤15% |
| Time to portal link delivery | Current (TBD) | <60 seconds |
| ACORD validation pass rate (no missing required fields) | Measure | ≥95% |

---

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `lead.created.v1` canonical event | Renegade platform | Needs implementation (AH-Platform → event bus) |
| Phoenix question engine | Renegade service | Active ✅ |
| Athena prefill (auto, property, commercial) | Intelligence substrate | Active ✅ |
| Identity service (`renegade_party_id`) | Platform infra | AH-Platform team — in progress |
| Customer Portal API (intake sessions) | Platform infra | Renegade core |
| Communication Throttle Store | Platform infra | Built ✅ (SOW-1) |
| W-03 Quoting Agent | Downstream workflow | BRD needed (this BRD unblocks W-03) |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Intake Agent classification; Data Enrichment Bots
- [[zero-touch/workflow-design-decisions]] — Decision 2 (policy scope), Decision 8 (AI Receptionist boundary)
- [[services/athena]] — Pre-fill endpoints, lead scoring
- [[services/phoenix]] — Question engine
- [[services/aria]] — Prior customer context
- [[renegade_roadmap/zero-touch-workflows/w-03-quoting-workflow]] — Downstream handoff



**Comments**
- Intake agent can be invoked for new customers as well as during renewals or servicing
- 