---
title: W-11 Cross-sell Workflow
id: W-11
status: brd-needed
criticality: medium
agentic-target: 60%
phase: Phase 10 — Cross-sell & Expansion
sow: BRD needed → SOW
date: 2026-05-04
pipeline: bridge-service-to-sales
tags: [zero-touch, workflow, cross-sell, expansion, renegade_roadmap, medium]
---

# W-11: Cross-sell Workflow

## Overview

The Cross-sell Agent drives the 2.5x policies-per-customer KPI by continuously scanning each account for coverage gaps and timing personalized recommendations to high-engagement moments. It operates as a **continuous background process**, not a one-time workflow — it re-scans and re-scores every account on a rolling schedule and fires recommendations when the timing is right.

**Critical constraint**: The Cross-sell Agent must **never** send a recommendation during negative moments — open claims, active complaints, non-payment situations, retention in progress, or within 7 days of a carrier non-renewal notice. Getting timing wrong damages the relationship and potentially worsens the primary issue.

**Revenue upside**: Moving the portfolio from an average 1.4 to 2.5 policies/customer represents a compounding revenue increase that exceeds any other single workflow optimization.

---

## Criticality & 3-Month Target

| Metric | Target |
|---|---|
| Cross-sell recommendation rate (accounts receiving at least 1 rec per quarter) | ≥40% of eligible accounts |
| Cross-sell conversion rate (recommendations → new policy) | ≥25% |
| False timing rate (recommendation sent during negative moment) | 0% |
| Suppression accuracy | 100% (all suppressed accounts correctly held) |
| Average policies per customer | Track quarterly (target: upward trend toward 2.5x) |

---

## Trigger Conditions

The Cross-sell Agent runs on multiple trigger types:

| Trigger | Event | Context |
|---|---|---|
| Post-bind Day 7 | `policy.post_bind_crosssell.queued.v1` | New policy just bound — customer engaged, good moment |
| Renewal review complete | `policy.renewal.workflow.completed.v1` with `outcome=RENEWED` | Customer just renewed — high satisfaction moment |
| Life event detected | `customer.life_event.detected.v1` | New home, new vehicle, new business, marriage, new child |
| Positive service interaction | `endorsement.applied.v1` (simple tier, quick resolution) | Customer just had good experience |
| Quarterly re-scan | cron (account-level scan every 90 days) | Standing check for all active accounts |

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

Step D4: Quote initiated → hand to W-04 + W-03
  → If customer clicks "Get a quick quote":
    → Pre-fill intake with account data (zero re-intake)
    → Skip W-04 intake (existing customer — just confirm cross-sell LOB details)
    → Trigger W-03 Quoting Agent (cross-sell mode)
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

| Event | When emitted | Consumed by |
|---|---|---|
| `crosssell.recommendation.sent.v1` | Phase C3 | ARIA analytics |
| `crosssell.quote_requested.v1` | Phase D4 | W-03 Quoting Agent |
| `crosssell.converted.v1` | Phase E1 | ARIA analytics, Commission Agent |
| `crosssell.no_conversion.v1` | Phase E2 | ARIA analytics |
| `customer.crosssell.suppressed.v1` | Phase E3 | Communication Throttle Store, ARIA |

---

## CRM Writes

| Write | When |
|---|---|
| `crosssell_scan_at`, `suppression_status` | Phase A1 |
| `recommendation_candidates`, `selected_recommendations` | Phase B2 |
| `recommendation_sent_at`, `recommendation_type` | Phase C3 |
| `followup_sent`, `producer_nudge_sent` | Phase D2-D3 |
| `crosssell_converted`, `new_policy_lob` | Phase E1 |
| `crosssell_outcome`, `crosssell_opted_out` | Phase E2-E3 |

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
