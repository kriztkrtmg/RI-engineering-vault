---
title: W-01 Carrier Non-Renewal Workflow
id: W-01
status: complete
criticality: critical
agentic-target: 100%
phase: Phase 07 sub-workflow (Escalation tier of Renewal Agent)
sow: SOW-1 (complete)
date: 2026-05-04
pipeline: service
tags: [zero-touch, workflow, non-renewal, renegade_roadmap, sow1, complete]
---

# W-01: Carrier Non-Renewal Workflow

## Overview

W-01 is the **Escalation tier sub-workflow of the Renewal Agent** — not a standalone primary agent. It fires whenever a carrier issues a non-renewal notice for an active Renegade-managed policy. W-01 was built as part of SOW-1 because it established the shared platform foundation (MCP adapter layer, Communication Throttle Store, Langfuse observability, deployment scaffold) that all subsequent workflows build on.

**Trigger**: Carrier sends non-renewal notice → Renegade-Helix downloads and processes it → Salesforce Platform Event → canonical event → W-01 fires.

**Criticality**: A carrier non-renewal is a hard deadline event with regulatory time constraints. The customer's policy will lapse unless Renegade either appeals the non-renewal or places coverage with an alternative carrier. Failure to respond within the carrier's non-renewal window (~30–90 days depending on state) results in a coverage gap — E&O exposure for Renegade.

**Status**: Complete and in production (SOW-1).

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Primary | `carrier.non_renewal.received.v1` | Renegade-Helix → Salesforce Platform Event → canonical event bus |
| Secondary (mid-Renewal-pipeline) | `policy.data.changed.v1` with `changed_fields=["carrier_non_renewal"]` | Salesforce → canonical event bus |

**Detection mechanism**: Renegade-Helix continuously monitors carrier portals and email inboxes. When a non-renewal notice is detected (via OCR on downloaded documents), it:
1. Downloads the document to S3
2. Creates/updates a Salesforce record (`Non_Renewal__c` or status field on Policy)
3. Salesforce fires a Platform Event
4. Event Orchestrator publishes `carrier.non_renewal.received.v1`

---

## Preconditions

1. Policy status is active (not already in cancellation or lapse)
2. Non-renewal notice includes: carrier ID, policy number, effective date of non-renewal, stated reason
3. If policy is in the Renewal Agent pipeline (W-02): W-01 is invoked as a sub-workflow; W-02 tier is overridden to Escalation

---

## Full Workflow Execution Flow

### Phase A: Detection & Triage (immediate on trigger)

```
Step A1: Receive and classify non-renewal
  → Carrier Parser Bot: parse non-renewal notice (reason, effective date, state-specific notice period)
  → Classify reason: underwriting (risk-based) / premium (uneconomical) / regulatory / market exit / other
  → Calculate: days until non-renewal effective date
  → Override: if inside W-02 Renewal pipeline → set tier = ESCALATION regardless of score
  → CRM write: non_renewal_received_at, non_renewal_reason, non_renewal_effective_date
  → Event: policy.non_renewal.classified.v1

Step A2: Immediate AM specialist notification (<30 minutes)
  → Identify AM assignment from ARIA canonical account model
  → Communication Agent: urgent notification to AM via Outreach/email/SMS
    → Payload: policy summary, non-renewal reason, days until effective, recommended action
  → Create Salesforce Task: AM_ACTION_REQUIRED with due date = today
  → CRM write: am_notified_at, am_assigned
```

### Phase B: Appeal Assessment

```
Step B1: Assess appealability
  → LLM analysis: is the non-renewal reason appealable given carrier's stated grounds?
    → Underwriting-based (misclassification, data error): HIGH appeal probability
    → Market exit / rate change: LOW (carrier decision, not policy-specific)
    → Claims/risk-based: MEDIUM (depends on severity and trajectory)
  → ARIA: query similar non-renewal cases from decision-trace; outcome distribution
  → Decision-trace: log appeal assessment with reasoning

Step B2: Generate appeal recommendation (if appealable)
  → Draft appeal letter with:
    → Refutation of stated underwriting grounds (if data error)
    → Customer loyalty data (years with carrier, claims-free period)
    → Supporting documentation request list
  → Present to AM for review and approval
  → CRM write: appeal_recommended=true/false, appeal_reasoning

Step B3: AM appeal decision
  → AM reviews appeal recommendation within 24hr (SLA enforced via Salesforce Task)
  → If AM approves appeal: agent submits appeal to carrier via Carrier Gateway API or email
  → CRM write: appeal_submitted_at, appeal_channel
```

### Phase C: Remarketing (parallel to appeal)

```
Step C1: Initiate remarket (immediate, regardless of appeal)
  → Do not wait for appeal outcome — overlap remarket with appeal
  → Invoke W-03 Quoting Agent in remarket mode with existing ACORD data
  → Event: policy.remarketing.initiated.v1
  → CRM write: remarket_initiated_at

Step C2: Prioritize market selection
  → Athena: carrier appetite scoring with current risk profile
  → Exclude non-renewing carrier from consideration
  → Prioritize: carriers with strongest appetite for this risk class + state
  → Communication Agent: notify customer that Renegade is working on alternatives
    → "We received your carrier's non-renewal notice. We're already finding you better options."
    → Check Communication Throttle Store

Step C3: Build comparison proposal
  → Comparison Engine: current carrier non-renewal vs. alternative market options
  → Deliver to customer via portal + email
  → Include: notice that current coverage continues until non-renewal effective date
```

### Phase D: Customer Communication

```
Step D1: Customer notification (within 2 hours of detection)
  → Communication Agent: primary notification
    → Acknowledge non-renewal; explain coverage continuity until effective date
    → State that Renegade is working on alternatives
    → Do NOT alarm customer unnecessarily; frame as "we're handling this"
    → Include: expected timeline for new options
  → Check Communication Throttle Store
  → CRM write: customer_notified_at

Step D2: Progress updates
  → T+2 days: update on alternative markets identified
  → T+5 days: proposal ready (or status update if delayed)
  → T+14 days (if no customer action): AM escalation call

Step D3: Customer decision
  → Customer selects alternative carrier: invoke W-09 Transition Coordinator
  → Customer requests further options: re-run quoting with broader market
  → Customer accepts (rarely): if carrier reverses non-renewal after appeal
  → Customer cancels: create cancellation record; close W-01
```

### Phase E: Resolution & Close

```
Step E1: Resolution paths
  → Path A (Appeal success): carrier reverses non-renewal → standard renewal continues
    → CRM write: non_renewal_reversed=true, reversal_at
    → Resume W-02 Renewal pipeline at current step
  → Path B (Alternative carrier selected): transition to W-09
    → CRM write: transitioned_to_carrier, transition_initiated_at
  → Path C (Coverage gap — failed to place): 
    → High-severity alert to AM + AM team lead
    → E&O exposure tracking record created
    → All available options exhausted — customer informed and documented

Step E2: Close W-01 instance
  → CRM write: w01_status=RESOLVED, outcome, resolved_at
  → Langfuse: trace closed with outcome tag
  → Event: policy.non_renewal.resolved.v1 {outcome}
  → Feed into decision-trace for AM performance measurement
```

---

## Sub-agent Invocations

### Communication Agent
- **When called**: A2 (AM notification), D1 (customer notification), D2 (updates), D3 (decision follow-up)
- **Non-renewal comms are NOT subject to throttle** — non-renewal is an urgent regulatory matter; throttle exemption applies
- **Channel**: urgent email + SMS simultaneously for D1; AM notification via Outreach

### Carrier Parser Bot
- **When called**: A1 (parse non-renewal notice)
- **Document type**: `NON_RENEWAL_NOTICE`
- **Critical fields**: non-renewal reason, effective date, state-specific cure period

### Comparison Engine
- **When called**: C3 (current vs. alternatives)
- **Context**: existing policy + all available alternative quotes from W-03

---

## Sub-workflows Spawned

### W-03 Quoting Agent (Remarket Mode)
- **Triggered at**: Step C1
- **Mode**: remarket (zero re-intake; uses existing ACORD data)
- **Runs independently** from W-01 but outcome feeds back into W-01 Step C3

### W-09 Transition Coordinator
- **Triggered at**: Step D3 (customer selects alternative carrier)
- **Manages**: zero-gap transition from non-renewing carrier to new carrier

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Detection to AM notification latency | >30 minutes | Platform on-call |
| Detection to customer notification latency | >2 hours | Renewal team |
| Non-renewal effective date within 15 days | Immediate | AM team lead (SLA breach risk) |
| Appeal response from carrier | >10 business days | Carrier relations |
| Alternative carrier options found | 0 options within 5 days | AM specialist |
| Coverage gap outcome | Any | E&O alert; AM director |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| Non-renewal received | `non_renewal_received_at`, `non_renewal_reason`, `non_renewal_effective_date` | Step A1 |
| AM notification | `am_notified_at`, `am_assigned` | Step A2 |
| Appeal assessment | `appeal_recommended`, `appeal_reasoning` | Step B1-B2 |
| Appeal submission | `appeal_submitted_at`, `appeal_channel` | Step B3 |
| Remarket initiated | `remarket_initiated_at` | Step C1 |
| Customer notified | `customer_notified_at` | Step D1 |
| Resolution | `non_renewal_resolved`, `outcome`, `resolved_at` | Step E1-E2 |

---

## Success Metrics (SOW-1 Baseline)

| Metric | Target |
|---|---|
| Detection to AM notification | <30 min |
| Detection to customer notification | <2 hours |
| Coverage gap rate (policy expires without replacement) | <1% |
| Alternative carrier placement rate | ≥90% |
| Appeal success rate | Measure (carrier-dependent) |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — W-01 classification as sub-workflow of Renewal Agent
- [[zero-touch/workflow-design-decisions]] — Decision 4 (Helix → CRM → canonical event), Decision 6 (mini-workflows)
- [[services/renegade-helix]] — Non-renewal notice detection
- [[renegade_roadmap/zero-touch-workflows/w-02-renewal-workflow]] — Parent workflow
- [[renegade_roadmap/zero-touch-workflows/w-03-quoting-workflow]] — Remarket path
- [[renegade_roadmap/zero-touch-workflows/w-09-transition-coordinator]] — Transition path
