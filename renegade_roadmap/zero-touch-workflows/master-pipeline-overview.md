---
title: Zero-Touch Master Pipeline Overview — Sales & Service
status: accepted
date: 2026-05-04
tags: [zero-touch, workflows, renegade_roadmap, sales, service, master-pipeline, canonical]
---

# Zero-Touch Master Pipeline Overview — Sales & Service

The 12 Zero-Touch workflows are not 12 independent peers. They are children of **two master pipelines** — Sales and Service — plus four bridge or shared workflows that cross the boundary between them. This document is the definitive framing reference. Read it before reading any individual workflow spec.

---

## The Two Master Pipelines

### Sales Pipeline — Revenue Acquisition

**What it is**: The process of placing new coverage. It begins the moment a prospect exists and ends the moment coverage is active and the customer is onboarded.

**Trigger**: New lead, referral, inbound inquiry, or winback  
**End state**: Policy bound + customer onboarded → hands off to Service pipeline  
**Commission**: New business rate (highest in carrier agreement)  
**Customer status**: Prospect — no prior relationship with Renegade  
**Available data at entry**: Minimal — only what the lead contains + Athena enrichment  
**Escalation path**: Producer / sales team  
**Success metric**: Conversion rate, time-to-bind, quote-to-bind ratio

```
W-04 Intake → W-03 Quoting → W-05 Proposal → W-06 Bind/Payment → W-07 Onboarding
```

Each step triggers the next. Failure at any stage returns to the previous step or drops the lead. This is a **linear, sequential pipeline**.

---

### Service Pipeline — Revenue Retention & Expansion

**What it is**: The ongoing management of an active policy relationship. It begins when the Sales pipeline closes (end of W-07) and runs perpetually until the customer relationship ends.

**Trigger**: Policy is active — perpetual, event-driven, no fixed start  
**End state**: None — runs for the life of the customer relationship  
**Commission**: Renewal rate (lower than new business but recurring and compounding)  
**Customer status**: Existing client — trust established, full data history available  
**Available data at entry**: Rich — all prior policy, claim, payment, and interaction history  
**Escalation path**: Account Manager / service team  
**Success metric**: Renewal retention rate, NPS, policies-per-customer, silent churn rate

```
Active Policy ─────────────────────────────────────────────────────►
                │                │                │              │
           W-02 Renewal    W-08 Endorse    W-10 Retention   W-12 Commission
           + W-01 sub       (maintain)     (threatened)     (back-office)
```

Multiple streams run concurrently on the same customer. **Non-linear, event-driven**.

---

## The Sales → Service Handoff

This is the most important boundary in the entire lifecycle.

```
W-06 Bind/Payment
  → policy.bound.v1 emitted
    → W-07 Onboarding starts (Day 0)
      → Day 0: "You're covered" confirmation           ← Sales pipeline closes
      → Day 1: policy.service_lifecycle.started.v1     ← Service pipeline opens
      → Day 7: W-11 Cross-sell first scan queued
      → Day 14: satisfaction check
  → W-02 Renewal window: opens 60 days before first expiration
```

**The handoff event is `policy.service_lifecycle.started.v1`**, fired by W-07 at Day 1. This event:
- Signals that Sales pipeline ownership has transferred to Service pipeline
- Registers the policy in the W-02 renewal monitor (cron watches for T-60)
- Enables W-11 Cross-sell scanning for this account
- Records the sales pipeline outcome in the decision-trace (producer, time-to-bind, source)

---

## Shared Workflows (Invoked by Both Pipelines)

W-03 and W-06 are not owned by either pipeline — they are **shared execution workflows** invoked with different modes depending on the caller.

### W-03 Quoting — 4 Invocation Modes

| Mode | Triggered by | ACORD source | Customer context | Commission attribution |
|---|---|---|---|---|
| `new_business` | W-04 Intake | W-04 intake output | Prospect — first time | New business |
| `remarket` | W-02 Renewal, W-01 Non-Renewal | Existing policy on file | Existing client — carrier change | New business (rewrite) |
| `cross_sell` | W-11 Cross-sell | Existing account data | Existing client — new LOB | New business on new policy |
| `transition` | W-09 Transition Coordinator | Existing policy (same as remarket) | Existing client — forced switch | New business (rewrite) |

### W-05 Proposal — 3 Invocation Modes

| Mode | Triggered by | Proposal framing | Customer context |
|---|---|---|---|
| `new_business` | W-03 (new_business quotes ready) | "Here are your options" — first time | Prospect |
| `renewal_remarket` | W-02 + W-03 (remarket quotes ready) | "Stay vs. Switch" — savings highlighted | Existing client |
| `transition` | W-09 + W-03 (transition quotes ready) | "Here's your new coverage" — carrier forced | Existing client |

### W-06 Bind/Payment — 3 Invocation Modes

| Mode | Triggered by | CRM write | Commission type |
|---|---|---|---|
| `new_business` | W-05 (customer selects coverage) | New policy record created | New business rate |
| `rewrite` | W-09 Transition / W-02 remarket path | New policy record; old policy linked for cancellation | New business rate (rewrite) |
| `cross_sell` | W-11 → W-05 → customer decision | New policy record on existing account | New business rate on new LOB |

**Architectural requirement (Prixa)**: The checkpoint store key for W-03, W-05, and W-06 must include `invocation_mode` and `invoked_by_workflow` so that concurrent instances on the same account are correctly isolated and commission is attributed correctly.

---

## Bridge Workflows

### W-07 Onboarding — Bridge: Sales → Service
The only workflow that belongs to both pipelines simultaneously. It closes Sales and opens Service.

- **Receives from**: Sales pipeline (W-06 Bind)
- **Fires at Day 1**: `policy.service_lifecycle.started.v1` — the handoff event
- **Opens**: W-11 Cross-sell scanning (Day 7), W-02 renewal monitoring (T-60 before expiration)

### W-09 Transition Coordinator — Bridge: Service → Sales
Triggered by a service event; re-enters the Sales pipeline to execute a carrier switch.

```
Service event (W-02 remarket OR W-01 non-renewal)
  → W-09 initiated (Service context — existing customer, existing policy)
    → invokes W-03 (mode: transition or remarket)
    → invokes W-05 (mode: transition)
    → invokes W-06 (mode: rewrite)  ← Sales execution
  → W-09 resumes (Service context — manages zero-gap transition)
    → cancels old policy
    → confirms new bind
    → return premium tracking
```

### W-11 Cross-sell — Bridge: Service → Sales
Triggered by service lifecycle events; re-enters Sales pipeline for new LOB placement.

```
Service event (post-bind Day 7, renewal review, life event, quarterly scan)
  → W-11 scans for coverage gaps (Service context)
    → if gap found + suppression clear + timing good:
      → recommends to customer
      → customer clicks "Get a quote"
        → invokes W-03 (mode: cross_sell)
        → invokes W-05 (mode: new_business — same as new business proposal for new LOB)
        → invokes W-06 (mode: cross_sell)  ← Sales execution
      → new policy bound → W-07 Onboarding for new policy
```

---

## Full Pipeline Map

```
NEW LEAD / INQUIRY
      │
      ▼
╔═══════════════════════════════════════════════════╗
║            SALES MASTER PIPELINE                  ║
║                                                   ║
║  W-04 Intake                                      ║
║      │ lead.intake.completed.v1                   ║
║      ▼                                            ║
║  W-03 Quoting (mode: new_business)                ║
║      │ policy.quotes.ready.v1                     ║
║      ▼                                            ║
║  W-05 Proposal (mode: new_business)               ║
║      │ policy.bind.requested.v1                   ║
║      ▼                                            ║
║  W-06 Bind + Payment (mode: new_business)         ║
║      │ policy.bound.v1                            ║
║      ▼                                            ║
║  W-07 Onboarding ──────────────────────────────── ║ ─► policy.service_lifecycle.started.v1
╚═══════════════════════════════════════════════════╝
                                │
                                ▼ (Day 1 of W-07)
╔═══════════════════════════════════════════════════════════════════╗
║                  SERVICE MASTER PIPELINE                          ║
║                                                                   ║
║  ┌──────────────────────────────────────────────────────────┐    ║
║  │ RETAIN (keep existing coverage active and accurate)      │    ║
║  │                                                          │    ║
║  │  W-02 Renewal ────────────────────────────────────────►  │    ║
║  │      │ non-renewal/price spike                           │    ║
║  │      └──► W-01 Non-Renewal sub-workflow                  │    ║
║  │               │ remarket needed                          │    ║
║  │               └──► W-09 Bridge ──► W-03/W-05/W-06       │    ║
║  │                                                          │    ║
║  │  W-08 Endorsement (maintain policy accuracy)             │    ║
║  │  W-10 Retention (respond to cancellation threat)         │    ║
║  └──────────────────────────────────────────────────────────┘    ║
║                                                                   ║
║  ┌──────────────────────────────────────────────────────────┐    ║
║  │ EXPAND (grow premium on same customer)                   │    ║
║  │                                                          │    ║
║  │  W-11 Cross-sell ──► W-03/W-05/W-06 ──► new policy      │    ║
║  │      └──► new policy → W-07 → back into Service         │    ║
║  └──────────────────────────────────────────────────────────┘    ║
║                                                                   ║
║  W-12 Commission (back-office, always running)                    ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

## Workflow Classification Table

| Workflow | Master Pipeline | Role | Shares steps with |
|---|---|---|---|
| W-04 Intake | Sales | Entry point — prospect to validated application | — |
| W-03 Quoting | **Shared** | Market selection + ACORD submission | Sales (new biz), Service (remarket, cross-sell, transition) |
| W-05 Proposal | **Shared** | Quote-to-decision conversion | Sales (new biz), Service (remarket, transition) |
| W-06 Bind/Payment | **Shared** | Coverage placement + payment setup | Sales (new biz), Service (rewrite, cross-sell) |
| W-07 Onboarding | **Bridge** (Sales → Service) | Closes Sales; opens Service | Marks `policy.service_lifecycle.started.v1` |
| W-02 Renewal | Service | Core retention — 60-day pipeline | W-03, W-05 (remarket path) |
| W-01 Non-Renewal | Service (sub-workflow of W-02) | Escalation tier — carrier-forced | W-09 (transition path) |
| W-08 Endorsement | Service | Policy maintenance | W-02 (data change notifications) |
| W-09 Transition | **Bridge** (Service → Sales) | Carrier switch execution | W-03, W-05, W-06 |
| W-10 Retention | Service | Cancellation threat response | W-03 (remarket save offer) |
| W-11 Cross-sell | **Bridge** (Service → Sales) | Coverage expansion | W-03, W-05, W-06 |
| W-12 Commission | Service | Back-office reconciliation | — |

---

## Implications for BRD Authors

**Writing a Sales pipeline BRD (W-04, pure W-05, W-07):**
- Assume prospect context — customer has no history with Renegade
- Data at entry is limited to lead fields + Athena enrichment
- Escalation path goes to producer/sales team
- Commission = new business rate

**Writing a Service pipeline BRD (W-02, W-08, W-10, W-12):**
- Assume existing client context — full policy, payment, claim, interaction history available
- ARIA canonical account model is populated and queryable
- Escalation path goes to AM / account service team
- Commission = renewal rate (W-02, W-08) or new business rate on new policies (W-10 remarket save)

**Writing a Shared workflow BRD (W-03, W-05, W-06):**
- Must explicitly handle every invocation mode (new_business, remarket, cross_sell, transition)
- Checkpoint store key must include `invocation_mode` + `invoked_by`
- Commission attribution must be derived from `invocation_mode`, not assumed
- Context window assembled differently per mode (prospect profile vs. existing client history)

**Writing a Bridge workflow BRD (W-07, W-09, W-11):**
- Document which pipeline triggers it and which pipeline it executes within
- State explicitly which Sales workflows are invoked (W-03? W-05? W-06?) and in which mode
- Document the lifecycle event that marks the boundary crossing

---

## References

- [[renegade_roadmap/zero-touch-workflows/index]] — Full workflow inventory, 3-month sprint plan
- [[adrs/adr-006-agentic-workflow-agent-classification]] — 4-tier agent taxonomy
- [[adrs/adr-007-renegade-platform-vision]] — Platform vision; architecture principles
- [[zero-touch/workflow-design-decisions]] — 8 binding workflow decisions
- All individual workflow specs: [[w-01-carrier-non-renewal-workflow]] · [[w-02-renewal-workflow]] · [[w-03-quoting-workflow]] · [[w-04-intake-workflow]] · [[w-05-proposal-workflow]] · [[w-06-bind-payment-workflow]] · [[w-07-onboarding-workflow]] · [[w-08-endorsement-workflow]] · [[w-09-transition-coordinator-workflow]] · [[w-10-retention-workflow]] · [[w-11-cross-sell-workflow]] · [[w-12-commission-workflow]] · [[w-13-submission-workflow]] · [[w-14-download-workflow]]