---
title: W-10 Retention Workflow
id: W-10
status: brd-needed
criticality: medium
agentic-target: 60%
phase: Phase 09 — Cancellation & Retention
sow: BRD needed → SOW
date: 2026-05-04
pipeline: service
tags: [zero-touch, workflow, retention, cancellation, renegade_roadmap, medium]
---

# W-10: Retention Workflow

## Overview

The Retention Agent fires when a customer is at risk of leaving — either because they've filed a cancel request, received a carrier non-payment notice, or allowed their policy to lapse. It analyzes the cancellation reason, matches it to a save strategy, generates a personalized retention offer, and executes multi-channel outreach.

**Cancellation is expensive**: acquiring a replacement customer costs 5–7× retaining an existing one. At 95% renewal retention KPI target, preventing even marginal churn at scale compounds significantly.

**This agent is urgency-first**: unlike proactive workflows with days to act, retention often has a 24–72 hour window before the customer completes their switch.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥60% retention attempts without AM touch |
| Response time from cancel trigger to first outreach | <2 hours |
| Save rate (cancelled customers retained) | ≥35% (industry average 25–30%) |
| AM escalation rate | ≤30% |
| Cross-sell suppression during retention | 100% (never cross-sell while in retention) |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Cancel request filed | `policy.cancellation.requested.v1` | Customer Portal / AI Receptionist / Salesforce |
| Carrier non-payment notice | `carrier.nonpayment.notice.received.v1` | Renegade-Helix → Salesforce → event bus |
| Policy lapse detected | `policy.lapsed.v1` | Canonical event from policy status change |
| Renewal declined / no response at T-0 | `policy.renewal.workflow.completed.v1` with `outcome=NO_DECISION` | W-02 Renewal Agent |
| Mid-renewal cancel request | `policy.data.changed.v1` with `changed_fields=["cancel_request"]` | Salesforce → event bus |

---

## Cancellation Reason Classification

| Category | Indicators | Save Strategy |
|---|---|---|
| **Price** | "Too expensive", premium increase, competitor quote mentioned | Coverage adjustment or payment plan offer |
| **Switching** | Competitor name mentioned, "found a better deal", "going with [Carrier]" | Competitive re-quote + loyalty offer |
| **Non-payment** | NSF, missed payment, payment method expired | Installment plan, payment grace extension, direct billing switch |
| **Service dissatisfaction** | Complaint history, prior negative interactions, "bad experience" | AM escalation immediately; agent doesn't attempt save autonomously |
| **Life change** | Moving, selling asset (car/home), marriage, divorce | Acknowledge change; offer modified coverage; cross-sell suppressed |
| **Unknown / no reason given** | Cancel request with no stated reason | Outreach to determine reason; AM engaged at 24hr if no response |

---

## Full Workflow Execution Flow

### Phase A: Triage & Classification (<30 minutes from trigger)

```
Step A1: Receive cancellation event
  → Parse: trigger type, stated reason (if any), policy details
  → CRM write: retention_workflow_started_at, trigger_type, stated_reason

Step A2: Classify cancellation reason
  → LLM: analyze stated reason + context (recent interactions, claims, payment history, engagement)
  → ARIA decision-trace: query prior cancellation patterns for this customer profile
  → CRM write: cancel_reason_category, classification_confidence

Step A3: Risk-assess
  → Athena: cross-sell suppression check — if active claim, active complaint, or non-payment → suppress cross-sell immediately
  → Event: customer.crosssell.suppressed.v1 (cross-sell suppression flag set account-wide)
  → Calculate: customer LTV and value of retention (from ARIA account model)
  → CRM write: customer_ltv, retention_value_score

Step A4: Route by category
  → Service dissatisfaction → Step B_escalate immediately (skip save attempt; AM owns)
  → All other categories → Step B_save
```

### Phase B (Save Path): Generate & Deliver Retention Offer

```
Step B1: Generate save offer by category
  → PRICE: 
    → Kaleidoscope: coverage gap analysis — is customer over-insured? Can we right-size?
    → Carrier Gateway: real-time re-rate with modified coverage (lower deductible options, coverage trim)
    → Offer: "We found a way to reduce your premium by $X/month while keeping your key coverage"
  → SWITCHING:
    → Athena: carrier appetite scoring — best alternative carriers for this risk profile
    → Trigger W-03 Quoting Agent (remarket mode, priority = urgent)
    → Offer: "Let us shop the market for you — we may find you better options than what you found"
  → NON-PAYMENT:
    → Ascend: payment installment plan options
    → Offer: "We can split your payment into 3 installments" or "Let's extend your due date 10 days"
  → LIFE CHANGE:
    → Modified coverage offer (e.g., "You're moving — here's a quote for your new address")
    → Do not cross-sell; acknowledge the change empathetically

Step B2: Deliver retention offer
  → Communication Agent: immediate outreach via preferred channel
    → Email: personalized retention offer with specific numbers
    → SMS: "We'd hate to see you go — we found a solution. Can we talk?" with portal link
    → AI Voice (Tier 4-5 LTV or non-payment): AI voice call
  → These are URGENT comms — NOT subject to standard 24h delays
  → Check Communication Throttle: retention comms have elevated priority but still check
  → CRM write: retention_offer_sent_at, offer_type, offer_details

Step B3: 24-hour follow-up (if no response)
  → Communication Agent: follow-up via alternative channel
  → CRM write: followup_sent_at

Step B4: AM escalation (48hr no response, or high LTV)
  → Prepare AM briefing: reason, offer made, engagement history, LTV
  → Communication Agent: notify AM via Outreach
  → CRM write: am_escalated_at
```

### Phase B (Escalate Path): Service Dissatisfaction

```
Step B_escalate: Immediate AM assignment
  → Create Salesforce Task: RETENTION_URGENT_SERVICE_COMPLAINT
  → Communication Agent: notify AM within 15 minutes
  → Brief: complaint history, interaction log, customer profile
  → Agent holds: do not send save offer; AM owns all outreach
  → CRM write: am_assigned_at, am_escalation_reason=SERVICE_DISSATISFACTION
```

### Phase C: Outcome Processing

```
Step C1: Customer accepts save offer
  → If coverage modification: spawn W-08 Endorsement Agent
  → If payment plan: Ascend updates payment schedule; CRM write
  → If remarket: customer proceeds through W-03 → W-05 → W-06 flow
  → CRM write: retention_outcome=SAVED, save_method
  → Event: policy.retention.saved.v1
  → Remove cross-sell suppression flag (unless claim or complaint still active)
  → Feed outcome to decision-trace for future model calibration

Step C2: Customer declines or does not respond after AM escalation
  → Process cancellation per customer request or non-payment carrier timeline
  → CRM write: retention_outcome=LOST, loss_reason
  → Event: policy.retention.lost.v1
  → If customer cancels but stays with Renegade for another policy: retain account; update LTV
  → Winback: queue for W-04 Intake Agent in 6 months (winback trigger)

Step C3: Non-payment resolution path
  → If customer pays: CRM write: payment_received, retention_outcome=SAVED
  → If non-payment escalates to carrier cancellation: Renegade does NOT initiate cancellation
    → Monitor carrier cancellation timeline via Renegade-Helix
    → Notify customer of carrier's non-payment timeline
    → AM final outreach before carrier-initiated cancellation effective date
```

---

## Sub-agent Invocations

### Communication Agent
- **When called**: Step B2 (retention offer), Step B3 (follow-up), Step B_escalate (AM notification), Step B4 (AM escalation)
- **Urgency**: retention comms are high-priority; Communication Agent sends without 24h delay
- **Throttle**: retention comms are subject to throttle for non-payment category; service/dissatisfaction/switching save offers check throttle but are prioritized

### Data Enrichment Bots (via Athena)
- **When called**: Step A3 (cross-sell suppression check), Step B1 (carrier appetite for switching)

### Carrier RPA Agent (Renegade-Helix)
- **When called**: Step C3 (non-payment carrier timeline monitoring)

### Kaleidoscope
- **When called**: Step B1 (coverage gap / over-insurance analysis for price saves)

---

## Sub-workflows Spawned

### W-03 Quoting Agent (Remarket Mode, Urgent)
- **Trigger**: Step B1 for SWITCHING category
- **Priority**: flagged as urgent; carrier response SLA reduces from 5 days to 48hr

### W-08 Endorsement Agent
- **Trigger**: Step C1 (customer accepts modified coverage offer)

---

## Cross-sell Suppression

The moment retention workflow starts:
- `customer.crosssell.suppressed.v1` event fires
- W-11 Cross-sell Agent reads this flag and halts any pending cross-sell for this account
- Suppression remains until: retention resolved as SAVED + all negative signals cleared (no claim, no complaint, payment current)
- Suppression must be explicitly lifted via `customer.crosssell.suppression.lifted.v1`

---

## Communication Throttle Compliance

- Retention outreach is elevated priority but all customer comms still check throttle store
- Exception: non-payment retention comms (PAYMENT-related) are exempt from throttle
- Service dissatisfaction path: AM sends directly; agent does not generate customer comms

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `customer.crosssell.suppressed.v1` | Step A3 | W-11 Cross-sell Agent |
| `policy.retention.saved.v1` | Step C1 | ARIA analytics, decision-trace |
| `policy.retention.lost.v1` | Step C2 | ARIA analytics, winback queue |
| `customer.crosssell.suppression.lifted.v1` | Step C1 (after clearance) | W-11 Cross-sell Agent |

---

## CRM Writes

| Write | When |
|---|---|
| `retention_workflow_started_at`, `trigger_type`, `stated_reason` | Step A1 |
| `cancel_reason_category`, `classification_confidence` | Step A2 |
| `customer_ltv`, `retention_value_score` | Step A3 |
| `retention_offer_sent_at`, `offer_type`, `offer_details` | Step B2 |
| `followup_sent_at` | Step B3 |
| `am_escalated_at`, `am_escalation_reason` | Step B4 / B_escalate |
| `retention_outcome`, `save_method` / `loss_reason` | Step C1 / C2 |

---

## AI Receptionist Boundary

| Customer Action | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "I want to cancel my policy" | Open retention assessment; present offer if available | Always also create AM task |
| "I can't afford my premium" | Present payment plan options (Ascend installments) | — |
| "I found it cheaper elsewhere" | Offer to re-shop; trigger W-03 | — |
| "I had a bad experience" | Acknowledge; create AM task immediately | Yes — service complaint |
| "My payment bounced" | Provide payment portal link; explain timeline | — |
| "I'm moving and don't need coverage here" | Update address; check if coverage applicable at new location | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Response time to cancel trigger | >2 hours | On-call / platform |
| Save rate | <30% | Retention team (review offer strategy) |
| Service dissatisfaction escalation AM response | >1 hour | AM management |
| Cross-sell suppression lift rate | Review quarterly | ARIA analytics |
| Non-payment carrier cancellation approaching <7 days | Immediate | AM team |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Retention Agent classification
- [[zero-touch/workflow-design-decisions]] — Decision 2 (account-scope cross-sell suppression), Decision 6 (mini-workflows)
- [[services/aria]] — LTV, decision-trace for save rate analytics
- [[services/kaleidoscope]] — Coverage gap / over-insurance analysis
- [[renegade_roadmap/zero-touch-workflows/w-02-renewal-workflow]] — Renewal cancel trigger
- [[renegade_roadmap/zero-touch-workflows/w-03-quoting-workflow]] — Remarket on switch saves
- [[renegade_roadmap/zero-touch-workflows/w-11-cross-sell-workflow]] — Cross-sell suppression
