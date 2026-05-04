---
title: W-11 Cross-sell / Winback / Nurturing Workflow
id: W-11
status: brd-needed
criticality: high
agentic-target: 60%
phase: Phase 10 — Cross-sell, Winback & Nurturing
sow: BRD needed → SOW
date: 2026-05-04
pipeline: bridge-service-to-sales
tags: [zero-touch, workflow, cross-sell, winback, nurturing, expansion, renegade_roadmap, high]
---

# W-11: Cross-sell / Winback / Nurturing Workflow

## Overview

W-11 is the revenue expansion and recovery engine. It operates across three distinct customer states:

1. **Cross-sell** — active customer with additional coverage opportunities (coverage gaps on existing accounts)
2. **Winback** — former customer who left Renegade (cancelled, non-renewed, or moved to another agency)
3. **Nurturing** — prospect or stalled lead who got a quote but never bound, or has been in the pipeline for an extended period without converting

All three paths share the same suppression logic, the same downstream quoting pipeline (W-04 → W-03 → W-05 → W-06), and the same outcome tracking. They differ in trigger conditions, communication tone, timing, and the data available for personalization.

**Critical constraint**: W-11 must **never** contact any account during negative moments — open claims, active complaints, non-payment, retention in progress, or within 7 days of a carrier non-renewal notice. This applies to all three paths.

**Revenue upside**: Cross-sell moves the portfolio from 1.4 to 2.5 policies/customer. Winback recovers revenue that has already left. Nurturing converts pipeline value that is already paid for (leads were already acquired).

---

## Criticality & 3-Month Target

| Metric | Path | Target |
|---|---|---|
| Cross-sell recommendation rate | Cross-sell | ≥40% of eligible active accounts receive ≥1 rec/quarter |
| Cross-sell conversion rate | Cross-sell | ≥25% of recommendations → new policy |
| Winback outreach rate | Winback | ≥80% of lost accounts contacted within 45 days of departure |
| Winback conversion rate | Winback | ≥15% of contacted lost accounts re-bind within 90 days |
| Nurturing cadence compliance | Nurturing | ≥90% of stalled leads receive touchpoint within 90 days |
| Nurturing conversion rate | Nurturing | ≥10% of nurtured leads convert within 12 months |
| False timing rate | All | 0% — no contact during suppression |
| Suppression accuracy | All | 100% |

---

## Trigger Conditions

### Cross-sell Triggers (active customer)

| Trigger | Event | Context |
|---|---|---|
| Post-bind Day 7 | `policy.post_bind_crosssell.queued.v1` | New policy just bound — customer engaged |
| Renewal review complete | `policy.renewal.workflow.completed.v1` with `outcome=RENEWED` | Customer just renewed — high satisfaction moment |
| Life event detected | `customer.life_event.detected.v1` | New home, new vehicle, new business, marriage, new child |
| Positive service interaction | `endorsement.applied.v1` (simple tier) | Customer just had a fast, positive experience |
| Quarterly re-scan | cron (account-level, every 90 days) | Standing check for all active accounts |

### Winback Triggers (former customer)

| Trigger | Event | Context |
|---|---|---|
| Policy cancelled by insured | `policy.cancelled.v1` with `reason=insured_request` | Customer actively left — start winback timer |
| Policy lapsed (non-renewal, not carrier-initiated) | `policy.lapsed.v1` | Customer did not renew — may be price-shopped |
| Book transfer identified prior relationship | `book_transfer.prior_renegade_match.v1` | Customer was with Renegade before, transferred away |
| 30-day winback window opens | cron (30 days after `policy.cancelled.v1`) | Cooling period elapsed — safe to re-engage |

### Nurturing Triggers (prospect / stalled lead)

| Trigger | Event | Context |
|---|---|---|
| Intake abandoned (no quote initiated) | `application.abandoned.v1` | Lead entered intake but never completed |
| Quote delivered, never bound (30 days) | `policy.quotes.delivered.no_bind.v1` (30 days post-delivery) | Had quotes, went cold |
| Quote expired without bind | `policy.quote.expired.v1` | Quotes stale — may be ready to reconsider |
| Prospect in pipeline >90 days | cron (prospect accounts with no policy activity >90 days) | Long-stall — check if still viable |
| Life event on prospect | `customer.life_event.detected.v1` on prospect account | Event creates new need even if prior quote rejected |

---

## Suppression Conditions (Always checked before any outreach)

Cross-sell is **suppressed** for any account with ANY of the following:

| Condition | Suppression Event | Lifted When |
|---|---|---|
| Active claim | `claim.opened.v1` (Phase 12 — future) | `claim.closed.v1` + 30 days |
| Active complaint | `complaint.filed.v1` in CRM | Complaint resolved + 30 days |
| Non-payment active | `carrier.nonpayment.notice.received.v1` | Payment confirmed + 14 days |
| Retention workflow in progress | W-10 started | W-10 resolved (SAVED or LOST) |
| Carrier non-renewal active | `carrier.non_renewal.received.v1` | Non-renewal resolved |
| Less than 7 days since any negative event | Any of the above, recency check | 7-day buffer elapsed |
| Customer opted out of cross-sell | CRM preference flag | Customer opts back in |

Suppression is **account-level**, not policy-level. One suppression event blocks cross-sell across all policies on the account.

---

## Full Workflow Execution Flow

### Phase A: Account Eligibility Check

```
Step A1: Check suppression status
  → Read: Communication Throttle Store + CRM suppression flags
  → Read: active claim, complaint, non-payment, retention status from ARIA
  → If any suppression condition active: abort; log suppression reason; reschedule scan in 30 days
  → CRM write: crosssell_scan_at, suppression_status

Step A2: Load account context
  → ARIA canonical account model: all active policies, LTV tier, demographics
  → CRM: cross-sell history (prior recommendations, outcomes, opt-outs)
  → Athena /lead/score: cross-sell propensity score for this account
  → ARIA analytics: segment benchmark (what does a customer with this profile typically carry)
```

### Phase B: Coverage Gap Analysis

```
Step B1: Identify missing coverage by segment
  → Compare current policies vs. segment benchmark:
    → Homeowner without umbrella: flag if net worth indicators suggest >$500K exposure
    → Auto without rental reimbursement: flag for renters/younger demographics
    → Business owner without cyber/E&O: flag for professional service businesses
    → Single-policy auto without home (renter): flag if property ownership detected
    → High-value home without jewelry/art endorsement: flag if Athena property data shows high-value assets
    → Auto with teen driver without good student discount: flag based on age of listed driver
  → Athena enrichment: verify current coverage status and detect life event signals
    → County records: new property purchase?
    → DMV: new vehicle registered?
    → Secretary of State: new business entity registered?
    → Athena /prefill/life: life event signals (marriage, new child)

Step B2: Score and rank recommendations
  → Score each gap by:
    → Revenue potential (estimated cross-sell premium)
    → Customer propensity (Athena cross-sell score for this LOB)
    → Carrier availability (carrier appetite for this risk + LOB + state)
    → Timing quality (high-engagement trigger vs. scheduled scan)
  → Select top 1–2 recommendations (never send more than 2 at once)
  → LLM: generate personalized recommendation rationale
    → "Since you have a home worth $X, an umbrella policy adds $1M+ protection for less than $20/month"
  → CRM write: recommendation_candidates, selected_recommendations
```

### Phase C: Recommendation Delivery

```
Step C1: Pre-delivery timing check
  → Recheck suppression (may have changed since Phase A)
  → Check Communication Throttle Store: account at or near limit? If 2 slots remain → proceed
  → If post-bind (Day 7): include in W-07 Onboarding email
  → If standalone: select optimal send time from ARIA (day/time with highest open rate for this account)

Step C2: Generate proposal preview
  → Athena: carrier appetite → get preliminary pricing indication for recommended LOB
  → ARIA MCP: coverage gap severity and recommendation strength
  → Build: brief coverage preview (not a full quote — a preview to drive interest)
    → Estimated premium range (not a quote)
    → Key coverage benefit in plain language
    → CTA: "Get a quick quote" → pre-fills portal with account data

Step C3: Deliver recommendation
  → Communication Agent: send via preferred channel
    → Email: personalized recommendation with coverage preview
    → SMS: brief with portal link (for mobile-first customers)
  → Check Communication Throttle Store (final check before send)
  → CRM write: recommendation_sent_at, recommendation_type, delivery_channel
  → Event: crosssell.recommendation.sent.v1
```

### Phase D: Engagement Monitoring & Follow-up

```
Step D1: Track engagement
  → Customer Portal API: did they click through? Did they open a quote session?
  → Outreach: email opened? Link clicked?

Step D2: 7-day follow-up (if clicked but no quote initiated)
  → Communication Agent: "Have questions about adding umbrella coverage? We can answer in 5 minutes."
  → Check throttle
  → CRM write: followup_sent

Step D3: 14-day producer nudge (if no engagement)
  → If no engagement after 14 days: notify producer with "soft" cross-sell mention for next interaction
  → Do NOT send another automated message — let producer organically weave into next touchpoint
  → CRM write: producer_nudge_sent

Step D4: Quote initiated → invoke W-04 (cross_sell mode) → W-03
  → If customer clicks "Get a quick quote":
    → W-04 Intake (mode: cross_sell) — ARIA prefills all shared fields; Phoenix collects new LOB fields only
    → W-03 Quoting Agent (mode: cross_sell) — market selection + ACORD submission for new LOB
    → W-05 Proposal (mode: new_business) — proposal framing for new coverage
    → W-06 Bind (mode: cross_sell) — new policy on existing account
    → Event: crosssell.quote_requested.v1
```

### Phase E: Outcome Tracking

```
Step E1: Cross-sell converts (new policy bound)
  → `policy.bound.v1` event for new LOB on this account
  → CRM write: crosssell_converted=true, new_policy_lob, conversion_date
  → Event: crosssell.converted.v1
  → Feed to ARIA decision-trace → future recommendation calibration
  → Update: avg policies per customer metric

Step E2: Cross-sell does not convert after 30 days
  → CRM write: crosssell_outcome=NO_CONVERSION, recommendation_id
  → Event: crosssell.no_conversion.v1
  → Reschedule: quarterly re-scan in 90 days

Step E3: Customer opts out
  → Set CRM flag: crosssell_opted_out=true for this LOB (or account-wide if broad opt-out)
  → Event: customer.crosssell.suppressed.v1
  → Do not re-recommend this LOB for 12 months
```

---

## Phase F: Winback Execution Flow

### F1: Departure Analysis

On `policy.cancelled.v1` (insured_request) or `policy.lapsed.v1`:

```
Step F1: Determine why the customer left
  → ARIA: check W-10 Retention history — was retention attempted? What reason was logged?
  → CRM: last interaction log — any complaints, service issues, AM notes
  → W-10 outcome: if retention was PRICE, use competitive quote as winback hook
                  if retention was SERVICE_DISSATISFACTION: AM must be involved before outreach
                  if retention was LIFE_CHANGE (moved state, sold property): note — may re-engage later
                  if retention was NOT_ATTEMPTED: no context — use neutral re-engagement

Step F2: 30-day cooling period
  → Set: winback.window.opens.at = cancelled_date + 30 days
  → No contact during cooling period (relationship needs space)
  → Exception: if customer proactively reaches out, respond immediately — bypass cooling

Step F3: Cooling period elapses → trigger winback outreach
```

### F2: Winback Outreach

```
Step F4: Check suppression (same suppression rules as cross-sell apply to winback)
  → If account has active claim, complaint, etc. — delay winback until clear

Step F5: Personalize outreach angle based on departure reason
  → PRICE: "We've re-evaluated the market — here's what we found for you"
              → Athena: get new carrier appetite + pricing indication for their prior LOBs
              → Include preliminary pricing (not a quote — an indication to drive engagement)
  → UNKNOWN / NO_CONTEXT: "We miss you — would you like to see what's available?"
              → Soft re-engagement, no price claims
  → LIFE_CHANGE: "If your situation has changed, we'd love to help you get covered again"
              → Acknowledge the change; position as new start

Step F6: Deliver winback communication
  → Communication Agent: email (primary) + SMS if prior consent on file
  → Subject line must NOT feel automated — AM name used as sender
  → CTA: "See what we can find for you" → portal with pre-filled prior risk data
  → CRM write: winback_outreach_sent_at, winback_outreach_type
  → Event: winback.outreach.sent.v1
```

### F3: Winback Engagement

```
Step F7: 14-day follow-up (if no response to initial outreach)
  → One follow-up only — no aggressive winback cadence
  → "Just checking in — the offer is still open"
  → CRM write: winback_followup_sent

Step F8: Customer re-engages
  → Customer clicks → portal pre-filled with prior risk data → W-04 Intake (cross_sell mode)
  → W-03 Quoting → W-05 Proposal → W-06 Bind
  → On rebind: commission = new business rate (won-back customer treated as new business)
  → CRM write: winback_converted=true, rebind_date
  → Event: winback.converted.v1

Step F9: No engagement after 45 days
  → CRM write: winback_outcome=NO_RESPONSE
  → Schedule: Athena life-event monitoring on this account for 12 months
              → If life event detected: trigger winback outreach again (new context)
  → Event: winback.no_response.v1
```

---

## Phase G: Nurturing Execution Flow

### G1: Prospect Qualification

```
Step G1: Assess why prospect stalled
  → ARIA: intake completion status, quote delivery status, last interaction date
  → W-03 output: were quotes delivered? What carriers, what price points?
  → CRM: AM notes on why prospect went cold
  → Athena: lead score for this prospect — still qualified, or has profile changed?

Step G2: Qualify for nurturing vs. disqualify
  → If Athena lead score <20 (very low propensity): mark as cold lead; no further nurturing
  → If quote is <90 days old and still relevant: re-surface quote (not a new cadence)
  → If >90 days: quote is stale — nurturing cadence begins
```

### G2: Nurturing Cadence

Nurturing is **value-first, not sales-first**. The goal is to remain relevant until the timing is right.

```
Step G3: Quarterly touchpoint — value-add content (not a quote push)
  → Communication Agent: educational/helpful content relevant to their risk profile
    → Homeowners: "5 things your home policy might not cover" + portal link
    → Auto: "How to lower your rate after a clean driving year" + portal link
    → Commercial: "Is your business covered for cyber?" + quick-check portal link
  → CRM write: nurture_touchpoint_at, nurture_content_type
  → Event: nurture.touchpoint.sent.v1

Step G4: Life event detection — escalate nurturing to active outreach
  → Athena monitors prospect account for life events
  → Life event detected (new home, new vehicle, new business):
    → Immediately escalate from passive nurturing to active cross-sell / winback path
    → "We noticed you recently [life event] — now is a great time to review your coverage"
    → Trigger: W-04 Intake if they engage → standard sales pipeline

Step G5: Annual re-quote offer
  → Once per year: "A lot has changed — let us get you updated quotes"
  → If prospect engages: trigger W-04 Intake (new_business mode) → fresh pipeline
```

### G3: Nurturing Outcomes

```
Step G6: Nurturing converts
  → Prospect engages and completes intake → standard sales pipeline
  → CRM write: nurture_converted=true, conversion_trigger (life_event / annual_requote / organic)
  → Event: nurture.converted.v1

Step G7: Prospect disengages (opts out or 12 months with no engagement)
  → Mark: prospect_status=cold, nurturing_active=false
  → Event: nurture.ended.v1
  → AM notification: "[Name] has been in nurturing for 12 months without engagement — review and close or keep open"
```

---

## Sub-agent Invocations

### Data Enrichment Bots (via Athena)
- **When called**: Phase B1 (life event detection, segment gap analysis)
- **Endpoints**: `/athena/api/v1/prefill/auto`, `/athena/api/v1/prefill/property`, `/athena/api/v1/prefill/life`, `/athena/api/v1/lead/score`

### Communication Agent
- **When called**: Phase C3 (recommendation delivery), Phase D2 (follow-up)
- **Throttle**: all cross-sell comms are subject to throttle

---

## Sub-workflows Spawned

### W-03 Quoting Agent (Cross-sell Mode)
- **Trigger**: Step D4 (customer clicks "Get a quick quote")
- **Mode**: cross-sell (existing customer data pre-filled; only new LOB ACORD fields needed)

---

## Account vs. Policy Scoping

Per [[zero-touch/workflow-design-decisions]] Decision 2:
- Cross-sell recommendations are **account-level** (what coverage does this customer need across all their policies)
- But the resulting **new policy** will be a separate policy-scoped workflow instance (W-04 → W-03 → W-05 → W-06)
- Cross-sell suppression is **account-scoped** (one claim on one policy suppresses cross-sell across all)

---

## Canonical Events Published

| Event | Path | When emitted | Consumed by |
|---|---|---|---|
| `crosssell.recommendation.sent.v1` | Cross-sell | Phase C3 | ARIA analytics |
| `crosssell.quote_requested.v1` | Cross-sell | Phase D4 | W-03 Quoting Agent |
| `crosssell.converted.v1` | Cross-sell | Phase E1 | ARIA analytics, W-12 Commission |
| `crosssell.no_conversion.v1` | Cross-sell | Phase E2 | ARIA analytics |
| `customer.crosssell.suppressed.v1` | All | Phase E3 / suppression | Communication Throttle Store, ARIA |
| `winback.outreach.sent.v1` | Winback | Phase F2 (F6) | ARIA analytics |
| `winback.converted.v1` | Winback | Phase F3 (F8) | ARIA analytics, W-12 Commission |
| `winback.no_response.v1` | Winback | Phase F3 (F9) | ARIA analytics |
| `nurture.touchpoint.sent.v1` | Nurturing | Phase G2 (G3) | ARIA analytics |
| `nurture.converted.v1` | Nurturing | Phase G3 (G6) | ARIA analytics |
| `nurture.ended.v1` | Nurturing | Phase G3 (G7) | ARIA analytics |

---

## CRM Writes

| Write | Path | When |
|---|---|---|
| `crosssell_scan_at`, `suppression_status` | Cross-sell | Phase A1 |
| `recommendation_candidates`, `selected_recommendations` | Cross-sell | Phase B2 |
| `recommendation_sent_at`, `recommendation_type` | Cross-sell | Phase C3 |
| `followup_sent`, `producer_nudge_sent` | Cross-sell | Phase D2-D3 |
| `crosssell_converted`, `new_policy_lob` | Cross-sell | Phase E1 |
| `crosssell_outcome`, `crosssell_opted_out` | Cross-sell | Phase E2-E3 |
| `winback.window.opens.at`, `winback_departure_reason` | Winback | Phase F1 |
| `winback_outreach_sent_at`, `winback_outreach_type` | Winback | Phase F2 |
| `winback_followup_sent` | Winback | Phase F3 |
| `winback_converted`, `rebind_date` | Winback | Phase F3 |
| `winback_outcome` | Winback | Phase F3 |
| `nurture_touchpoint_at`, `nurture_content_type` | Nurturing | Phase G2 |
| `nurture_converted`, `conversion_trigger` | Nurturing | Phase G3 |
| `prospect_status=cold`, `nurturing_active=false` | Nurturing | Phase G3 |

---

## Monitoring & Alerts

| Metric | Alert Threshold | Owner |
|---|---|---|
| False timing rate (recommendation sent during suppression) | Any | Immediate investigation |
| Suppression check failure | Any | Platform on-call |
| Quarterly scan coverage | <95% of eligible accounts scanned | Platform |
| Recommendation send rate | <30% of eligible (may indicate over-suppression) | Review suppression logic |
| Cross-sell conversion rate | <20% | Review recommendation quality |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Cross-sell Agent classification; Data Enrichment Bots
- [[adrs/adr-007-renegade-platform-vision]] — 2.5x policies/customer KPI
- [[zero-touch/workflow-design-decisions]] — Decision 2 (account-scope for cross-sell suppression)
- [[services/athena]] — Cross-sell propensity, life event detection
- [[services/aria]] — Account model, analytics
- [[renegade_roadmap/zero-touch-workflows/w-10-retention-workflow]] — Suppression events
- [[renegade_roadmap/zero-touch-workflows/w-07-onboarding]] — Day 7 cross-sell delivery
