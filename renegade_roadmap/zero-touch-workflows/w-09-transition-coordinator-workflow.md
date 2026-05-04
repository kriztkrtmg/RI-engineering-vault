---
title: W-09 Transition Coordinator Workflow
id: W-09
status: brd-needed
criticality: medium
agentic-target: 60%
phase: Phase 08 — Remarketing Transition
sow: BRD needed → SOW
date: 2026-05-04
pipeline: bridge-service-to-sales
tags: [zero-touch, workflow, transition, remarketing, renegade_roadmap, medium]
---

# W-09: Transition Coordinator Workflow

## Overview

When a customer decides to move to a new carrier — either because the renewal price increased significantly, or because of a carrier non-renewal — the Transition Coordinator Agent manages the handoff with **zero coverage gap**. It orchestrates the simultaneous cancellation of the old policy and binding of the new one, including return premium calculation, carrier notifications, and document updates.

**The critical constraint**: the customer must never have a moment without active coverage. Bind the new policy first; cancel the old only after the new effective date is confirmed.

**Trigger sources**: W-02 Renewal Agent (customer selects "Switch carrier"), W-01 Non-Renewal (carrier forces transition).

---

## Sales Pipeline Re-Entry

W-09 is a **bridge workflow**: triggered by a Service pipeline event but re-entering the Sales pipeline to execute the new carrier placement.

```
Service event (W-02 remarket decision OR W-01 carrier non-renewal)
  → W-09 initiated (Service context — existing customer, existing policy)
    → invokes W-03 (mode: transition or remarket)   ← Sales pipeline re-entry
    → invokes W-05 (mode: transition)               ← proposal: "Here's your new coverage"
    → invokes W-06 (mode: rewrite)                  ← new policy bound, old queued for cancel
  → W-09 resumes (Service context — manages zero-gap handoff)
    → confirms new policy effective date
    → submits cancellation to outgoing carrier
    → monitors return premium
    → closes transition
```

**Commission**: new business rate (rewrite) — attributed at W-06 bind with `invocation_mode = rewrite`, `invoked_by = W-09`.

**W-03 mode selection**:
- `transition` — mid-term carrier switch initiated by customer or carrier during active policy period
- `remarket` — end-of-term carrier change as part of renewal cycle (W-02 remarket path)

Both modes share the same W-09 execution path. The mode is passed through to W-03 and determines ACORD framing and carrier appetite filter applied during market selection.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥60% transitions without AM touch |
| Zero-gap coverage rate | 100% (no coverage gap allowed — ever) |
| Time from carrier selection to transition initiated | <30 minutes |
| Return premium processing time | <5 business days |
| Old policy cancellation confirmation | <2 business days from new policy effective |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Customer selects new carrier (renewal) | `policy.remarketing.carrier_selected.v1` | W-02 Renewal Agent |
| Customer selects new carrier (non-renewal) | `policy.remarketing.carrier_selected.v1` | W-01 Non-Renewal sub-workflow |
| Customer requests mid-term switch | `policy.transition.requested.v1` | Customer Portal / AI Receptionist |

---

## Preconditions

1. New carrier bind order is in progress or complete (W-06 must have started or completed bind)
2. New policy effective date is confirmed (cannot cancel old policy without this)
3. Old policy is active and within its term (not already expired or cancelled)
4. Return premium calculation methodology confirmed with AM (if mid-term cancellation)

---

## Full Workflow Execution Flow

### Phase A: New Policy Confirmation (wait for W-06)

```
Step A1: Verify new policy bind status
  → Monitor: `policy.bound.v1` event for the new policy
  → Do NOT initiate any cancellation steps until new policy is confirmed bound
  → Timeout: if new policy not confirmed within 48hr → escalate to AM
  → CRM write: transition_initiated_at, awaiting_new_bind=true

Step A2: Confirm zero-gap alignment
  → New policy effective date = old policy cancellation date
  → If carrier requires exact same-day: coordinate dates with both carriers
  → CRM write: new_effective_date, planned_cancellation_date
```

### Phase B: Old Policy Cancellation

```
Step B1: Submit cancellation to old carrier
  → For API carriers: Carrier Gateway API → cancellation request with effective date
  → For email carriers: Communication Agent → formatted cancellation notice
  → For portal carriers: Carrier RPA Agent → portal cancellation submission
  → Required fields: policy number, named insured, effective cancellation date, reason (REWRITE)
  → CRM write: cancellation_submitted_at, cancellation_reason=REWRITE

Step B2: Calculate and track return premium
  → If mid-term cancellation: calculate pro-rata return premium
    → Formula: (annual premium ÷ 365) × remaining days
  → CRM write: return_premium_expected, return_premium_calculation
  → If Agency Bill (Ascend): trigger Ascend credit against next invoice
  → If Direct Bill: monitor carrier for return premium check / credit

Step B3: Obtain cancellation confirmation
  → Carrier Parser Bot: parse cancellation confirmation (cancellation effective date, return premium amount)
  → If return premium amount differs from calculated: flag for AM review
  → CRM write: cancellation_confirmed_at, actual_return_premium, carrier_cancellation_reference
```

### Phase C: Document Update & Notification

```
Step C1: Update policy records
  → CRM/Policy API: mark old policy as CANCELLED with effective date
  → CRM/Policy API: mark new policy as ACTIVE (if not already)
  → AMS: update agency management system

Step C2: Deliver updated documents
  → Communication Agent: transition completion notification to customer
    → "Your transition is complete. Your new policy with Carrier X is now active."
    → "If a return premium is owed, expect it within 10–15 business days from Carrier Y."
    → Attach new policy ID card and declarations
  → Check Communication Throttle Store

Step C3: Return premium follow-up
  → Spawn Return Premium Monitoring mini-workflow (if return premium expected)
```

### Phase D: Return Premium Monitoring Mini-workflow

```
T+0: Note return premium expected amount and carrier
T+10 business days: Check if return premium received by customer
  → Agency Bill: Ascend credits applied?
  → Direct Bill: Customer received check or credit?
T+15 business days: If not received → AM notification to follow up with carrier
T+30 business days: If still not received → escalate to carrier relations
Auto-close: Return premium confirmed received; or maximum follow-up reached
```

---

## Sub-agent Invocations

### Communication Agent
- **When called**: Phase B1 (cancellation notice to carrier), Phase C2 (customer notification)
- **Customer comms**: subject to throttle

### Carrier RPA Agent (Renegade-Helix)
- **When called**: Phase B1 (portal carrier cancellation submission)

### Carrier Parser Bot
- **When called**: Phase B3 (parse cancellation confirmation and return premium)

---

## Human-in-the-Loop Gates

| Gate | Threshold | AM Action Required |
|---|---|---|
| Return premium discrepancy | Actual vs. calculated >$50 | AM reviews before customer notification |
| Same-day bind + cancel not achievable | Technical/carrier limitation | AM coordinates manual timing |
| Mid-term transition (customer-initiated, not remarket) | Always | AM reviews appropriateness (E&O risk if coverage gap) |
| Carrier refuses cancellation | Rare — carrier disputes cancellation request | AM handles directly with carrier |

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `policy.transition.completed.v1` | Phase C1 | ARIA analytics, W-12 Commission |

---

## CRM Writes

| Write | When |
|---|---|
| `transition_initiated_at`, `awaiting_new_bind` | Phase A |
| `new_effective_date`, `planned_cancellation_date` | Phase A2 |
| `cancellation_submitted_at` | Phase B1 |
| `return_premium_expected`, `return_premium_calculation` | Phase B2 |
| `cancellation_confirmed_at`, `actual_return_premium` | Phase B3 |
| Old policy status = CANCELLED | Phase C1 |
| `transition_notification_sent_at` | Phase C2 |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Transition Coordinator classification
- [[zero-touch/workflow-design-decisions]] — Decision 5 (agency model — bind orders, not binding)
- [[renegade_roadmap/zero-touch-workflows/w-01-carrier-non-renewal]] — Non-renewal trigger
- [[renegade_roadmap/zero-touch-workflows/w-02-renewal-workflow]] — Renewal remarket trigger
- [[renegade_roadmap/zero-touch-workflows/w-06-bind-payment-workflow]] — New policy bind (prerequisite)
