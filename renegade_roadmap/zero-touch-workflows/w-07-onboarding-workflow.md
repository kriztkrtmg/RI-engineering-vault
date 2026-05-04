---
title: W-07 Onboarding Workflow (Welcome Sequence)
id: W-07
status: comms-driven
criticality: lower
agentic-target: 100%
phase: Phase 05 — Onboarding & Welcome Experience
sow: Communication Agent (SOW-1) handles; no standalone BRD needed
date: 2026-05-04
pipeline: bridge-sales-to-service
tags: [zero-touch, workflow, onboarding, renegade_roadmap, lower]
---

# W-07: Onboarding Workflow (Welcome Sequence)

## Overview

W-07 is the post-bind welcome and onboarding experience. Unlike other workflows, it does not require its own primary agent — it is a structured communication sequence executed by the **Communication Agent** (already built in SOW-1) with a cross-sell scan from the **Cross-sell Agent** (W-11).

**Trigger**: Policy bound and confirmed (`policy.bound.v1` event from W-06 Bind Agent).

**Duration**: 14 days (Day 0 through Day 14 from bind date).

---

## Sales → Service Handoff

W-07 is the **bridge** between the Sales and Service master pipelines. It is the only workflow that belongs to both pipelines simultaneously — it closes Sales and opens Service.

```
W-06 Bind/Payment completes
  → policy.bound.v1 emitted
    → W-07 Onboarding starts (Sales pipeline still owns)
      → Day 0: "You're covered" confirmation sent          ← Sales pipeline closes
      → Day 1: policy.service_lifecycle.started.v1 fired  ← Service pipeline opens
      → Day 7: W-11 Cross-sell first scan queued
      → Day 14: satisfaction check + referral prompt
```

**`policy.service_lifecycle.started.v1`** is fired by W-07 at Day 1 (24 hours after bind). This event:
- Signals that Sales pipeline ownership has transferred to the Service pipeline
- Registers the policy in W-02's renewal monitor (cron watches for T-60 before first expiration)
- Enables W-11 Cross-sell scanning for this account
- Records the sales pipeline outcome in the decision-trace: producer, time-to-bind, source channel, quote-to-bind ratio

**Guard**: Do not trigger Service pipeline workflows (W-02, W-08, W-10) on a policy that has not yet received `policy.service_lifecycle.started.v1`. A policy with `policy.bound.v1` but no `policy.service_lifecycle.started.v1` is still in Sales pipeline ownership.

---

## Communication Sequence

All communications are executed by the Communication Agent. All are subject to Communication Throttle (max 3 non-payment comms per account per 14-day window — see throttle note below).

| Day | Channel | Content | Trigger |
|---|---|---|---|
| Day 0 | Email + SMS | "You're covered" — policy number, effective date, ID card, portal doc link | `policy.bound.v1` |
| Day 1 | Email | Portal setup guide — how to access documents, make payments, request changes | 24hr after Day 0 |
| Day 3 | Email | Coverage highlights — 3 most important things covered by your policy | 72hr after Day 0 |
| Day 7 | Email or SMS | Cross-sell nudge (if W-11 has a recommendation ready) | 7 days after bind |
| Day 14 | Email | Satisfaction check — "How was your experience? Leave a review" + referral prompt | 14 days after bind |

---

## Cross-sell Integration (Day 7)

At Day 7, W-11 Cross-sell Agent has already scanned the newly bound policy for coverage gaps (triggered by `policy.post_bind_crosssell.queued.v1` from W-06 at bind time). If W-11 has a recommendation:
- The Day 7 communication includes the personalized cross-sell recommendation
- If W-11 has no recommendation yet (scan still running): Day 7 send is a portal engagement message only

---

## Communication Throttle Note

The 14-day window starting at bind overlaps with the throttle window. With 5 sends across 14 days (Days 0, 1, 3, 7, 14), the throttle limit of 3 non-payment comms per 14-day window will be hit. Communication Agent handles this by:
- Days 0 (policy confirmation) is always sent — it is a policy delivery notification, treated as critical
- Day 1 and Day 3 are standard throttle-subject comms
- Days 7 and 14 may be held if the account is at throttle limit from other workflows (renewal, endorsement)
- Communication Agent resolves conflicts by priority: Day 14 (satisfaction) is lowest priority and most likely to be held

---

## CRM Writes

| Write | When |
|---|---|
| `onboarding_d0_sent`, `d0_channel` | Day 0 |
| `onboarding_d1_sent` | Day 1 |
| `onboarding_d3_sent` | Day 3 |
| `onboarding_d7_sent`, `crosssell_included` | Day 7 |
| `onboarding_d14_sent`, `satisfaction_survey_sent` | Day 14 |

---

## Failure Modes

| Failure | Compensating Action |
|---|---|
| Customer portal docs not yet available at Day 0 | Send confirmation without doc link; resend with link when docs available |
| Customer unsubscribed from email | SMS fallback for Day 0 (policy delivery critical); others held per preference |
| Throttle limit hit before Day 14 | Days 7/14 held; producer manually sends or holds entirely |

---

## References

- [[adrs/adr-006-agentic-workflow-agent-classification]] — Communication Agent (Tier 2 sub-agent, built SOW-1)
- [[renegade_roadmap/zero-touch-workflows/w-06-bind-payment-workflow]] — Upstream trigger
- [[renegade_roadmap/zero-touch-workflows/w-11-cross-sell-workflow]] — Day 7 cross-sell scan
