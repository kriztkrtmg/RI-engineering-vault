---
title: W-06 Bind + Payment Workflow
id: W-06
status: brd-needed
criticality: high
agentic-target: 70%
phase: Phase 04 — Bind & Payment
sow: BRD needed → SOW
date: 2026-05-04
pipeline: shared
tags: [zero-touch, workflow, bind, payment, renegade_roadmap, high]
---

# W-06: Bind + Payment Workflow

## Overview

W-06 spans two closely-coupled agents — the **Bind Agent** and the **Payment Agent** — that run in tight sequence after the customer makes a bind decision.

**Critical framing**: Renegade is an independent insurance agency. **Renegade submits bind orders — carriers bind.** The Bind Agent submits a bind order to the carrier (via API or formatted email) and receives carrier confirmation of coverage placement. Renegade does not execute the bind itself. Similarly, the **Payment Agent's role is follow-up monitoring**, not payment processing — for Direct Bill the customer pays the carrier directly; for Agency Bill (Ascend) Renegade manages the collection.

**Target**: <5 minutes from customer's bind decision to "you're covered" confirmation.

---

## Invocation Modes

W-06 is a **shared workflow** invoked by both the Sales and Service master pipelines.

| Mode | Triggered by | CRM write | Commission type |
|---|---|---|---|
| `new_business` | W-05 (customer selects coverage — new business) | New policy record created on new account | New business rate |
| `rewrite` | W-09 Transition / W-02 remarket path | New policy record; old policy linked for cancellation tracking | New business rate (rewrite) |
| `cross_sell` | W-11 → W-04 → W-03 → W-05 → customer decision | New policy record on existing account (new LOB) | New business rate on new LOB |

**Checkpoint key**: `{ workflow: "W-06", account_id, policy_id, invocation_mode, invoked_by_workflow }` — required so that a customer simultaneously renewing one policy and cross-selling another does not create checkpoint key collisions.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% bind cycles without producer touch |
| Time from bind decision to bind confirmation | <5 minutes (API carriers); <2 hours (email carriers) |
| Bind order error rate | <1% (carrier rejection) |
| Policy doc delivery time | <10 minutes from bind confirmation |
| Direct Bill payment verification latency | <24 hours from payment due |
| Agency Bill invoice delivery | <30 minutes from bind confirmation |
| Payment collection rate (non-payment escalations) | ≤5% of policies require escalation |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Primary | `policy.bind.requested.v1` | W-05 Proposal Agent (customer decision) |
| Renewal bind | `policy.renewal.accepted.v1` | W-02 Renewal Agent |
| Direct re-bind (coverage change) | `policy.endorsement.rebind_required.v1` | W-08 Endorsement Agent |

---

## Preconditions

1. Valid `quote_id` with carrier confirmation the quote is still live (not expired)
2. E-signature on application completed (Customer Portal)
3. Payment method captured (billing preference: Agency Bill or Direct Bill)
4. No outstanding AM hold on the submission
5. Audit/Compliance Bot: pre-bind validation passed

---

## BIND AGENT

### Full Workflow Execution Flow — Bind

#### Phase A: Pre-Bind Validation

```
Step A1: E-signature verification
  → CRM/Policy API: verify e-signature record from Customer Portal (DocuSeal)
  → If not signed: send reminder via Communication Agent; halt until signed
  → CRM write: esign_verified_at

Step A2: Quote validity check
  → Carrier Gateway API: verify quote is still live (has not expired, no rate revision)
  → If quote expired: abort bind; trigger W-03 partial re-quote for this carrier; notify customer
  → CRM write: quote_verified_at, quote_still_valid=true

Step A3: Pre-bind compliance validation
  → Audit/Compliance Bot: validate bind submission against state-specific rules
    → Agent licensing valid for LOB + state
    → Carrier appointment active for this producer
    → No prohibited exclusions or coverage combinations
    → ACORD application fields all present and valid
  → If validation fails: flag for AM/compliance review before proceeding
  → CRM write: compliance_check_result, compliance_checked_at
```

#### Phase B: Bind Order Submission

```
Step B1: Submit bind order to carrier
  → For API carriers (Briza, QuoteRush, direct):
    → Carrier Gateway API: POST bind order with quote_id, coverage_selection, effective_date
    → Async: await carrier confirmation event
  → For email carriers:
    → Communication Agent: send formatted bind order email to carrier underwriting
      → ACORD 125/127/140 formatted application
      → Renegade agency information + producer license number
      → Quote reference number
    → Renegade-Helix: monitor carrier inbox for bind confirmation
  → CRM write: bind_order_submitted_at, carrier_reference, bind_channel

Step B2: Await carrier confirmation
  → API carriers: receive webhook `carrier.bind.confirmed.v1`
  → Email carriers: Renegade-Helix parses confirmation email → `carrier.bind.confirmed.v1`
  → Timeout: 30min (API); 4hr (email)
  → If no confirmation within timeout: escalate to AM; retry outreach to carrier

Step B3: Parse carrier confirmation
  → Carrier Parser Bot: extract from confirmation
    → Policy number
    → Coverage effective date
    → Confirmed premium (must match quote — alert if delta >1%)
    → Carrier-issued policy reference
  → CRM write: policy_number, effective_date, confirmed_premium, carrier_policy_reference
  → Event: policy.bound.v1
```

#### Phase C: Post-Bind Actions

```
Step C1: Create policy record
  → CRM/Policy API: create full policy record
    → All coverage details, limits, deductibles, endorsements
    → Carrier info, policy number, effective/expiration dates
    → Producer assignment, AM assignment
  → AMS (AgencyHeight): create policy in agency management system
  → CRM write: policy_record_id, ams_policy_id

Step C2: Generate and deliver policy documents
  → Carrier Parser Bot: extract ID cards and declarations page from carrier
  → If carrier does not auto-deliver: Renegade-Helix downloads from carrier portal
  → Kaleidoscope: parse and validate policy documents (confirm coverage matches bind order)
  → Customer Portal API: attach documents to customer policy view
  → Communication Agent: welcome sequence kick-off (see W-07)
    → Day 0: "You're covered" confirmation + policy number + portal doc link
  → CRM write: policy_docs_delivered_at

Step C3: Cross-sell queue
  → Create cross-sell opportunity record for Day 7 review by W-11
  → CRM write: cross_sell_opportunity_created_at, cross_sell_review_date = now + 7 days
  → Event: policy.post_bind_crosssell.queued.v1

Step C4: Commission stub
  → CRM write: commission_expected_date, estimated_commission_amount
  → Tag for W-12 Commission Agent reconciliation

Step C5: Close Bind Agent instance
  → CRM write: bind_workflow_completed_at
  → Trigger Payment Agent (separate instance, runs in parallel from Step B3 onward)
```

---

## PAYMENT AGENT

### Full Workflow Execution Flow — Payment

#### Phase D: Payment Mode Setup (immediately after bind confirmed)

```
Step D1: Determine billing type
  → Read from proposal: customer's billing preference (Agency Bill via Ascend or Direct Bill to carrier)
  → CRM write: billing_type

Step D2: Agency Bill (Ascend) path
  → Ascend API: generate invoice with policy reference, premium amount, due date
  → Communication Agent: send invoice to customer + payment link
  → CRM write: ascend_invoice_id, invoice_sent_at
  → Set payment monitoring window: due date + 5 days grace period

Step D3: Direct Bill path
  → Communication Agent: send Direct Bill instructions to customer
    → Explain: "Your carrier will send payment instructions directly to you"
    → Include: carrier contact info, payment portal link (if available)
  → Set payment verification window: 10 days from effective date
  → Renegade-Helix: begin monitoring carrier portal for payment confirmation
```

#### Phase E: Payment Monitoring

```
Step E1: Agency Bill monitoring
  → Ascend webhook: listen for `ascend.payment.received.v1` or `ascend.payment.failed.v1`
  → If payment received by due date: CRM write: payment_received_at; close payment monitoring
  → If payment not received by due date + 5 days: spawn Payment Follow-up mini-workflow

Step E2: Direct Bill monitoring
  → Renegade-Helix: poll carrier portal for payment status (daily)
  → Carrier Portal API / RPA Agent: check payment confirmed on carrier side
  → If confirmed within 10 days: CRM write: payment_verified_at; close payment monitoring
  → If not confirmed within 10 days: spawn Payment Follow-up mini-workflow

Step E3: Close Payment Agent (on confirmation)
  → CRM write: payment_workflow_completed_at, payment_status=CONFIRMED
  → Event: policy.payment.confirmed.v1
```

#### Phase F: Payment Follow-up Mini-workflow (spawned on non-payment)

```
This mini-workflow runs independently of the parent bind workflow.

T+0 (day payment due + grace period):
  → Communication Agent: notify customer + AM/producer
    → Customer: "Your payment is due — please complete it to keep your coverage active"
    → Producer: "Payment not confirmed for Policy #X — please follow up"
  → These comms are EXEMPT from Communication Throttle (payment-related)
  → CRM write: followup_t0_sent

T+3:
  → Communication Agent: reminder to customer
    → "Coverage is active but payment is past due. Please pay now to avoid cancellation."
  → CRM write: followup_t3_sent

T+7:
  → Communication Agent: escalation to AM
    → AM briefing: policy, premium amount, customer contact history
    → AM assigned as primary contact
  → CRM write: am_escalation_at

T+15 (if still unpaid):
  → Communication Agent: carrier notification (Agency Bill: Ascend handles; Direct Bill: notify carrier underwriting)
  → CRM write: carrier_notified_at, non_payment_status
  → Note: Renegade does NOT cancel the bind for payment delay.
    Carrier handles cancellation for non-payment on their own timeline.
    Renegade continues to monitor and escalate but does not initiate cancellation.

Auto-close conditions:
  → Payment confirmed by Ascend webhook or Helix RPA: close with status=RESOLVED
  → Max T+15 reached: close with status=CARRIER_NOTIFIED; carrier handles from here
  → CRM write: followup_workflow_status, resolved_at
```

---

## Sub-agent Invocations

### Audit/Compliance Bot
- **When called**: Step A3 (pre-bind validation)
- **Critical path**: bind cannot proceed if compliance check fails
- **Rule source**: Renegade-defined state licensing + carrier appointment rules

### Carrier Parser Bot
- **When called**: Step B3 (parse bind confirmation), Step C2 (policy document extraction)
- **Document types**: `BIND_CONFIRMATION`, `POLICY_DECLARATIONS`, `ID_CARDS`

### Carrier RPA Agent (Renegade-Helix)
- **When called**: Step B2 (email carrier monitoring), Step C2 (document download), Step E2 (Direct Bill payment verification)
- **Calling context**: `{carrier_id, portal_action, policy_reference}`

### Communication Agent
- **When called**: Step A1 (e-sign reminder), Step B1 (email bind order), Step C2 (welcome/doc delivery), D2 (invoice), D3 (Direct Bill instructions), F (payment follow-up)
- **Payment comms**: exempt from Communication Throttle

### Kaleidoscope
- **When called**: Step C2 (validate policy docs against bind order)
- **Verification**: confirm coverage on received policy matches what was bound

---

## Sub-workflows Spawned

### W-07 Onboarding (Welcome Sequence)
- **Trigger**: Step C2 (policy docs delivered)
- **Sequence**: Day 0 confirmation → Day 1 portal setup → Day 3 coverage highlights → Day 7 cross-sell nudge → Day 14 satisfaction check

### Payment Follow-up Mini-workflow
- **Trigger**: payment not confirmed within grace period (Step E1 or E2)
- **Sequence**: T+0 → T+3 → T+7 → T+15 as documented in Phase F above
- **Independence**: runs independently from main bind workflow

---

## Data Dependency Map (Selective Re-execution)

| Data change | Affected bind steps | Re-execution needed? |
|---|---|---|
| Quote expires during bind process | Step A2 fails → trigger W-03 partial re-quote | Yes — must get fresh quote |
| Customer changes coverage after bind initiated | Abort current bind; return to W-05 Coverflow | Yes — new bind order needed |
| Payment method change | Step D1 re-evaluated; invoice regenerated | Partial — payment path only |
| Carrier rejects bind (underwriting decline) | Step B2 timeout → escalate + trigger W-03 remarket | Yes — find alternative carrier |

---

## Human-in-the-Loop Gates

| Gate | Threshold | AM Action Required |
|---|---|---|
| Compliance check failure | Any pre-bind rule violation | AM + compliance review required before proceeding |
| Quote price delta >1% on confirmation | Carrier confirmed different premium than quoted | AM reviews; customer must re-confirm if material change |
| Carrier bind rejection | Carrier rejects bind order | AM triages reason; triggers remarket |
| Bind confirmation >4hr (email carrier) | Carrier not responding | AM escalation; direct carrier contact |
| Non-payment T+7 | Payment 7 days past due | AM assigned as primary collection contact |
| High-value policy (>$10K premium) | Any | AM co-review of bind submission before sending |

---

## Communication Throttle Compliance

- Bind confirmation (Day 0) and welcome communications: subject to throttle
- ALL payment follow-up communications: **EXEMPT from throttle** (payment-related)
- Policy document delivery: always sent regardless of throttle state

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `policy.bound.v1` | Step B3 | W-12 Commission Agent, W-07 Onboarding, ARIA analytics |
| `policy.post_bind_crosssell.queued.v1` | Step C3 | W-11 Cross-sell Agent |
| `policy.payment.confirmed.v1` | Step E3 | ARIA analytics, commission tracking |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| E-sign verified | `esign_verified_at` | Step A1 |
| Quote verified | `quote_verified_at`, `quote_still_valid` | Step A2 |
| Compliance check | `compliance_check_result`, `compliance_checked_at` | Step A3 |
| Bind order submitted | `bind_order_submitted_at`, `carrier_reference`, `bind_channel` | Step B1 |
| Bind confirmed | `policy_number`, `effective_date`, `confirmed_premium`, `carrier_policy_reference` | Step B3 |
| Policy record | `policy_record_id`, `ams_policy_id` | Step C1 |
| Docs delivered | `policy_docs_delivered_at` | Step C2 |
| Billing setup | `billing_type`, `ascend_invoice_id`, `invoice_sent_at` | Steps D2-D3 |
| Payment | `payment_received_at` / `payment_verified_at` | Steps E1-E2 |
| Payment follow-up | `followup_t0_sent`, `followup_t3_sent`, `am_escalation_at`, `carrier_notified_at` | Phase F |

---

## AI Receptionist Boundary

| Customer Action | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "Is my coverage active?" | Read policy status from CRM | — |
| "I haven't received my policy documents" | Resend via Communication Agent; check Helix download status | — |
| "I want to pay now" (Agency Bill) | Provide Ascend payment portal link | — |
| "When is my payment due?" | Read invoice due date from CRM | — |
| "I can't afford the payment — can I defer?" | Create AM task for payment plan negotiation | Yes — payment plan |
| "I want to cancel my coverage" | Create AM task (cancellation requires AM review) | Yes — always |
| "I didn't authorize this bind" | Urgent: create AM task; flag potential error | Yes — urgent |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Bind submission to confirmation (API) | >30 minutes | Platform/Carrier team |
| Bind submission to confirmation (email) | >4 hours | AM/Carrier team |
| Policy docs delivered | >15 minutes from bind | Platform |
| Payment confirmation (Agency Bill) | >5 days past due | Payment/AM team |
| Payment confirmation (Direct Bill) | >10 days from effective | Payment/AM team |
| Compliance check failures | >1% | Compliance team |
| Carrier bind rejection rate | >2% | Underwriting team |
| Bind workflow failures (unhandled exception) | Any | Platform on-call |

---

## Success Metrics

| Metric | Baseline | 3-Month Target |
|---|---|---|
| Time to bind confirmation | Measure | <5 min (API); <2 hr (email) |
| Agentic transaction rate | Measure | ≥70% |
| Bind error rate | Measure | <1% |
| Policy doc delivery | Measure | <10 min from bind |
| Payment non-escalation rate | Measure | ≥95% |

---

## Dependencies

| Dependency | Type | Status |
|---|---|---|
| `policy.bind.requested.v1` event | From W-05 | W-05 BRD needed |
| Carrier Gateway API (bind orders) | Renegade platform | Active ✅ |
| Audit/Compliance Bot (rules spec) | Sub-agent | Rules spec needed before W-06 builds |
| Ascend API (Agency Bill invoicing) | External payment | Renegade integration |
| Renegade-Helix (email carrier monitoring, portal payment) | Intelligence substrate | Active ✅ |
| Carrier Parser Bot | Sub-agent | Built ✅ (SOW-1) |
| DocuSeal (e-signature) | External | Active ✅ |
| W-07 Onboarding | Downstream | Comms Agent handles |
| W-11 Cross-sell Agent | Downstream (Day 7) | BRD needed |
| W-12 Commission Agent | Downstream (commission stub) | BRD needed |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Bind Agent, Payment Agent classifications
- [[adrs/adr-007-renegade-platform-vision]] — P4 (agency model — we submit bind orders; carrier binds)
- [[zero-touch/workflow-design-decisions]] — Decision 5 (bind semantics), Decision 6 (payment follow-up mini-workflow)
- [[services/renegade-helix]] — Document download, payment verification RPA
- [[services/kaleidoscope]] — Policy document validation
- [[renegade_roadmap/zero-touch-workflows/w-05-proposal-workflow]] — Upstream
- [[renegade_roadmap/zero-touch-workflows/w-07-onboarding]] — Downstream (welcome sequence)
- [[renegade_roadmap/zero-touch-workflows/w-11-cross-sell-workflow]] — Day 7 cross-sell
- [[renegade_roadmap/zero-touch-workflows/w-12-commission-workflow]] — Commission tracking
