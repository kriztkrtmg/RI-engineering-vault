---
title: W-05 Proposal Workflow
id: W-05
status: brd-needed
criticality: high
agentic-target: 70%
phase: Phase 03 — Proposal Building & Coverflow
sow: BRD needed → SOW
date: 2026-05-04
pipeline: shared
tags: [zero-touch, workflow, proposal, renegade_roadmap, high]
---

# W-05: Proposal Workflow

## Overview

The Proposal Agent converts normalized quotes into a compelling, interactive customer-facing proposal delivered through the Customer Portal and via email. It tracks engagement in real time and drives the customer toward a bind decision — either by nurturing engagement via follow-up or by escalating to a producer when the customer is idle.

**This is the conversion engine.** All the work of W-04 (intake) and W-03 (quoting) is wasted if the customer never acts on the proposal. The Proposal Agent's job is to maximize the conversion rate from "proposal delivered" to "bind decision made."

**Current state (without agent):** Producers manually prepare comparison spreadsheets or use generic PDF templates. Follow-up is producer-dependent and inconsistent. No visibility into whether the customer opened or read the proposal.

**Target state (with agent):** Every proposal is a consistent, personalized, interactive portal experience. Engagement is tracked to the second. Follow-up fires automatically at defined triggers. AMs see proposal analytics before they reach out, so their first contact is informed by actual customer behavior.

---

## Invocation Modes

W-05 is a **shared workflow** invoked by both the Sales and Service master pipelines.

| Mode | Triggered by | Proposal framing | Customer context |
|---|---|---|---|
| `new_business` | W-03 (new_business quotes ready) | "Here are your options" — first time seeing coverage choices | Prospect — no prior relationship with Renegade |
| `renewal_remarket` | W-02 + W-03 (remarket quotes ready) | "Stay vs. Switch" — savings highlighted, incumbent carrier vs. alternatives | Existing client — renewal decision |
| `transition` | W-09 + W-03 (transition quotes ready) | "Here's your new coverage" — carrier forced or selected mid-term | Existing client — carrier switch in progress |

**Checkpoint key**: `{ workflow: "W-05", account_id, policy_id, invocation_mode, invoked_by_workflow }` — required to isolate concurrent instances on the same account (e.g., renewal proposal and cross-sell proposal running simultaneously).

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Agentic transaction rate | ≥70% proposals that result in a decision without producer touch |
| Proposal delivery time (from quotes ready) | <30 minutes |
| Proposal open rate | ≥65% |
| Decision rate (within 7 days of delivery) | ≥60% |
| Producer escalation rate | ≤25% |

---

## Trigger Conditions

| Trigger | Event | Source |
|---|---|---|
| Primary (new business) | `policy.quotes.ready.v1` | W-03 Quoting Agent |
| Primary (renewal) | `policy.renewal.terms.ready.v1` | W-02 Renewal Agent |
| Re-trigger (additional quote received) | `carrier.quote.normalized.v1` (after initial delivery) | W-03 |
| Re-trigger (customer requests re-proposal) | `customer.proposal.revision.requested.v1` | Customer Portal / AI Receptionist |

---

## Preconditions

1. At least 2 normalized quotes with full coverage data
2. Customer contact info valid (email at minimum)
3. Customer portal session creatable for this policy/party

---

## Full Workflow Execution Flow

### Phase A: Proposal Assembly (<30 minutes from quotes ready)

```
Step A1: Load quote data
  → Read: all normalized quotes from CRM (canonical quote schema)
  → Read: recommended carrier + recommendation reasoning from Comparison Engine
  → Read: coverage_delta per carrier from Kaleidoscope
  → Read: customer profile from ARIA (LTV tier, prior interactions, communication preferences)

Step A2: Generate personalized proposal content
  → LLM: write personalized cover summary
    → Reference customer's specific situation: LOB, key assets, coverage history
    → Explain recommendation in plain language: "We recommend Carrier X because..."
    → Acknowledge any coverage improvements vs. prior policy (remarket) or segment benchmark (new)
    → Flag any coverage reductions clearly (never hide)
  → Generate carrier comparison table:
    → Columns: premium (annual + monthly), deductible, key limits, AM Best, Renegade notes
    → Visual: "Recommended" badge on top option
  → Kaleidoscope coverage gap output: include as "Coverage Highlights" section
  → Decision-trace: log proposal content generation with LLM reasoning

Step A3: Build Coverflow interactive view
  → Coverflow Engine: create portal session with:
    → All carrier options as interactive sliders (limit, deductible, endorsements)
    → Real-time premium recalculation per carrier as customer adjusts
    → Bundle builder: if multi-policy eligible, show discount with bundle
    → "Get Covered" CTA per carrier option
  → CRM write: proposal_id, coverflow_session_id

Step A4: Generate static PDF version
  → Render proposal as branded PDF for download
  → Include: all carriers, coverage summary, recommendation, Renegade contact info
```

### Phase B: Proposal Delivery

```
Step B1: Push to Customer Portal
  → Customer Portal API: publish proposal to customer's portal view
  → Set portal notification: new proposal available

Step B2: Deliver notification to customer
  → Communication Agent: deliver based on channel preference
    → Email: "Your insurance options are ready — compare and choose" with portal link
    → SMS: "Your quotes are ready — tap here to compare" (mobile-optimized portal link)
    → If remarket: "We found better options for you — see how much you could save"
  → Check Communication Throttle Store
  → CRM write: proposal_delivered_at, delivery_channel
  → Event: policy.proposal.delivered.v1
```

### Phase C: Engagement Monitoring

```
Step C1: Track real-time engagement
  → Customer Portal API: poll every 15min while proposal is active
    → proposal_opened (boolean + first_opened_at)
    → time_on_page (running total)
    → sections_viewed (which carriers did they look at)
    → coverflow_interactions (did they adjust sliders)
    → carrier_detail_expanded (which carriers they clicked into)
  → CRM write: engagement_data (JSON)

Step C2: Detect high-intent signals
  → Signals: coverflow interactions + time_on_page >3 min + carrier expanded = HIGH intent
  → Signals: proposal opened + no coverflow = LOW intent
  → Signals: return visit (opened proposal multiple times) = MEDIUM-HIGH
  → Adjust follow-up cadence based on intent signal
```

### Phase D: Follow-up Cadence

```
Step D1: 48-hour follow-up (if opened but no decision)
  → If proposal was opened (time_on_page >0) but no bind action:
    → Communication Agent: personalized follow-up
      → Reference which carriers they looked at: "You spent time comparing Carrier X and Carrier Y..."
      → Provide direct link to each option
      → Offer: "Have questions? Reply to this email or call us"
    → Check Communication Throttle Store

Step D2: 72-hour follow-up (if not opened)
  → If proposal not opened after 72 hours:
    → Communication Agent: re-deliver with different subject line
    → Alternative channel: if email primary, try SMS
    → Check Communication Throttle Store

Step D3: 7-day producer notification (if no decision)
  → If customer has not made a decision 7 days after delivery:
    → Prepare producer briefing: engagement analytics, carrier they looked at longest, last portal activity
    → Communication Agent: notify assigned producer via Outreach with briefing packet
    → CRM write: producer_notified_at, engagement_summary

Step D4: Proposal expiry handling
  → After 14 days with no decision:
    → If quotes are still valid (check carrier quote validity periods): re-send with "quotes expire soon" urgency
    → If quotes expired: trigger W-03 refresh (new quote run)
    → CRM write: proposal_status=EXPIRING / EXPIRED
```

### Phase E: Decision Processing

```
Step E1: Customer selects "Get Covered" (bind decision)
  → Customer Portal: customer selects carrier, confirms coverage selection, signs e-application
  → CRM write: selected_carrier, selected_coverage, bind_decision_at
  → Event: policy.bind.requested.v1 {carrier_id, quote_id, coverage_selection}
  → Trigger W-06 Bind Agent
  → Close proposal workflow

Step E2: Customer requests changes
  → Customer adjusts coverage via Coverflow
  → If changes require new carrier submission: trigger W-03 partial re-quote for affected carriers
  → If changes are within existing quote options: update proposal with new selection
  → CRM write: coverage_revised, revised_at

Step E3: Customer declines or selects competitor
  → CRM write: proposal_outcome=DECLINED, decline_reason (if provided)
  → Event: policy.proposal.declined.v1
  → If declined after remarket: trigger W-10 Retention Agent
  → Cross-sell suppression: if complaint/frustration indicated → suppress cross-sell
```

---

## Sub-agent Invocations

### Coverflow Engine
- **When called**: Step A3 (build interactive view) and any time customer uses Coverflow (real-time)
- **Calling context**: `{quotes[], customer_profile, bundle_options[]}`
- **Real-time behavior**: premium recalculates instantly as customer adjusts sliders — synchronous call to Quoting Engine API

### Communication Agent
- **When called**: B2 (delivery), D1 (48hr follow-up), D2 (72hr re-delivery), D3 (producer notification)
- **Throttle**: all customer-facing proposal comms are subject to throttle; producer notifications are not

### Comparison Engine
- **When called**: (indirectly, via Step A1 — reads Comparison Engine output from W-03)

---

## Sub-workflows Spawned

### W-03 Partial Re-quote
- **Trigger**: Customer requests coverage change that requires new carrier submissions (Step E2), or quotes expire (Step D4)
- **Mode**: re-quote specific carriers only, not full market selection
- **Outcome**: updated quotes flow back into proposal as new `carrier.quote.normalized.v1` events

### W-10 Retention Agent
- **Trigger**: Customer declines proposal after remarket (Step E3)
- **Context**: passed — reason for decline, carriers reviewed, engagement history

---

## Human-in-the-Loop Gates

| Gate | Threshold | Producer Action Required |
|---|---|---|
| No decision after 7 days | Regardless of engagement | Producer notified with briefing packet |
| Customer engagement = 0 (never opened) | After 72hr and re-send attempt | Producer direct outreach |
| High-complexity coverage request | Customer requests coverage above standard limits | Producer reviews and approves coverage extension |
| Customer expresses confusion or complaints | Sentiment detected in portal message or AI Receptionist call | Producer or AM follow-up immediately |
| Large premium (>$10K annual) | High-value prospect | Producer co-reviews and personalizes outreach |

---

## Communication Throttle Compliance

- Proposal delivery + Day 2 follow-up + Day 3 re-send = 3 customer comms = at the throttle limit for a 14-day window
- Producer notifications do not count against customer throttle
- If account has already received 2 comms from another workflow (e.g., renewal), proposal delivery may be the only comm allowed — agent prioritizes delivery over follow-ups

---

## Canonical Events Published

| Event | When emitted | Consumed by |
|---|---|---|
| `policy.proposal.delivered.v1` | Step B2 | Customer Portal, AI Receptionist, ARIA analytics |
| `policy.bind.requested.v1` | Step E1 | W-06 Bind Agent |
| `policy.proposal.declined.v1` | Step E3 | W-10 Retention Agent, ARIA analytics |

---

## CRM Writes

| Write | Field(s) | When |
|---|---|---|
| Proposal created | `proposal_id`, `coverflow_session_id` | Step A3 |
| Proposal delivered | `proposal_delivered_at`, `delivery_channel` | Step B2 |
| Engagement tracking | `proposal_opened`, `time_on_page`, `coverflow_interactions` | Step C1 (continuous) |
| Follow-ups | `followup_48h_sent`, `followup_72h_sent`, `producer_notified_at` | Steps D1-D3 |
| Decision | `selected_carrier`, `selected_coverage`, `bind_decision_at` | Step E1 |
| Outcome | `proposal_outcome`, `decline_reason` | Step E3 |

---

## AI Receptionist Boundary

| Customer Action | AI Receptionist May Execute | Must Create AM Task |
|---|---|---|
| "Can you explain my options?" | Read proposal summary; explain each carrier in plain language | — |
| "I want to go with Carrier X" | Write `bind_decision` to Salesforce; trigger W-06 | — |
| "Can I lower my deductible?" | Open Coverflow session; show premium impact | — |
| "Why is Carrier Y cheaper?" | Read recommendation_reasoning from decision-trace | — |
| "I want a higher liability limit" | If within Coverflow range: adjust; if above: create AM task | If above standard limits |
| "I found it cheaper elsewhere" | Acknowledge; offer comparison; create Retention follow-up | — |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| Proposal delivery latency | >30 min from quotes ready | Platform |
| Proposal open rate | <50% (review delivery channel) | Marketing/Producer team |
| 7-day decision rate | <40% | Producer team |
| Coverflow session errors | >1% | Platform |
| Quote validity expiry before decision | >15% | Quoting/Producer team |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Proposal Agent, Coverflow Engine, Comparison Engine
- [[services/kaleidoscope]] — Coverage gap flagging
- [[services/aria]] — Customer profile, prior interactions
- [[renegade_roadmap/zero-touch-workflows/w-03-quoting-workflow]] — Upstream
- [[renegade_roadmap/zero-touch-workflows/w-06-bind-payment-workflow]] — Downstream
- [[renegade_roadmap/zero-touch-workflows/w-10-retention-workflow]] — Decline path
