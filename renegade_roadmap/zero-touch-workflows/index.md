---
title: Zero-Touch Workflows — Master Index
status: active
date: 2026-05-04
tags: [zero-touch, workflows, renegade_roadmap, roadmap, agentic]
---

# Zero-Touch Workflows — Master Index

Canonical index of all agentic lifecycle workflows for the Renegade Zero-Touch Customer Lifecycle program. Each workflow has its own detailed spec file linked below.

**Program KPIs**: 90% zero-touch service · <5 min time to bind · 95% renewal retention · 2.5x policies per customer

**3-Month Target (by 2026-08-04)**: Critical workflows at ≥70% agentic transaction rate.

> [!important] Two master pipelines govern all 14 workflows
> See [[master-pipeline-overview]] before reading individual workflow specs. Sales pipeline (W-04 → W-03 → W-05 → W-06 → W-07) owns revenue acquisition. Service pipeline (W-02, W-01, W-08, W-10, W-12, W-13 Submission, W-14 Download) owns revenue retention and expansion. W-03, W-04, W-05, W-06 are shared; W-07, W-09, W-11 are bridges.

> [!note] API architecture brainstorm
> See [[api-architecture]] for the proposed 16-API capability-oriented catalog, the Source-of-Authority runtime registry, the callback URL pattern for opaque writes, and the **Agency Settings API** that solves the rigid-scoring problem. Status: draft — open engineering and product questions in Section 11.

---

## What "Agentic %" Means

> **Agentic % = transactions completed without human touch ÷ total transactions × 100**

A transaction is **agentic** when the agent made the decision, executed the action, and the outcome completed with zero AM intervention. Human touches that count against agentic %:
- AM manual override of an agent decision
- AM manual data entry that the agent failed to capture
- AM escalation triggered by agent failure (not by business rule)
- Manual correction of an agent-produced output

Human touches that do **not** count against agentic %:
- Business-rule-mandated escalation (e.g., Complex endorsement tier)
- AM-requested notification (the agent informed, the AM acted intentionally)
- Regulatory or compliance-mandated human review
- Quarterly calibration sessions (process, not workflow failure)

---

## 3-Month Sprint Plan

Priority order set by business on 2026-05-04. W-09 Transition is a sub-workflow of W-02 (fires automatically on remarket carrier switch) — no standalone sprint slot needed.

### Sprint 1 (May – early June 2026) — Core Service Foundation

| Business Priority | Workflow | Target | Dependency |
|---|---|---|---|
| #1 🔴 CRITICAL | [[w-02-renewal-workflow\|W-02 Renewal Workflow]] + [[w-01-carrier-non-renewal-workflow\|W-01 sub]] | ≥70% agentic | SOW-2 in progress |
| #2 🔴 CRITICAL | [[w-04-intake-workflow\|W-04 Intake Workflow]] | ≥70% agentic | BRD needed → SOW |
| #3 🔴 CRITICAL | [[w-08-endorsement-workflow\|W-08 Endorsement Workflow]] | ≥70% agentic | Compliance rules spec |

### Sprint 2 (June – early July 2026) — Expansion + Sales Pipeline

| Business Priority | Workflow | Target | Dependency |
|---|---|---|---|
| #4 🟠 HIGH | [[w-11-cross-sell-workflow\|W-11 Cross-sell / Winback / Nurturing]] | ≥60% agentic | W-02 + existing accounts |
| #5 🔴 CRITICAL | [[w-03-quoting-workflow\|W-03 Quoting Workflow]] | ≥70% agentic | W-04 must be live |
| #6 🟠 HIGH | [[w-13-submission-workflow\|W-13 Submission Workflow]] | ≥70% agentic | BRD needed → SOW |

### Sprint 3 (July – early August 2026) — Proposal + Download + Retention

| Business Priority | Workflow | Target | Dependency |
|---|---|---|---|
| #7 🟠 HIGH | [[w-05-proposal-workflow\|W-05 Proposal Workflow]] | ≥70% agentic | W-03 must be live |
| #8 🟡 MEDIUM | [[w-10-retention-workflow\|W-10 Retention Workflow]] | ≥60% agentic | W-02 must be live |
| #9 🟠 HIGH | [[w-14-download-workflow\|W-14 Download Workflow]] | ≥70% agentic | BRD needed → SOW |
| #10 🟠 HIGH | [[w-06-bind-payment-workflow\|W-06 Bind + Payment Workflow]] | ≥70% agentic | W-05 must be live |

### Post-3-Month (August+)

| Business Priority | Workflow | Target | Dependency |
|---|---|---|---|
| #11 🟢 LOWER | [[w-12-commission-workflow\|W-12 Commission Workflow]] | ≥60% agentic | No agent dependencies |
| — 🟢 LOWER | [[w-07-onboarding-workflow\|W-07 Onboarding Workflow]] | Comms-driven; auto-runs once W-06 live | W-06 must be live |
| — 🟡 SUB | [[w-09-transition-coordinator-workflow\|W-09 Transition Coordinator]] | Sub-workflow of W-02 remarket path | W-02 + W-03 must be live |

---

## Full Workflow Inventory

| Biz #  | ID   | Workflow                                                         | Pipeline | Criticality | SOW/BRD              | Agentic Target | Status                 |     |
| ------ | ---- | ---------------------------------------------------------------- | -------- | ----------- | -------------------- | -------------- | ---------------------- | --- |
| #1     | W-02 | [[w-02-renewal-workflow\|Renewal Workflow]]                      | service  | 🔴 Critical | SOW-2 🔄 in progress | ≥70%           | **In build**           |     |
| #1 sub | W-01 | [[w-01-carrier-non-renewal-workflow\|Carrier Non-Renewal]]       | service  | 🔴 Critical | SOW-1 ✅ complete     | 100%           | **LIVE**               |     |
| #2     | W-04 | [[w-04-intake-workflow\|Intake Workflow]]                        | shared   | 🔴 Critical | BRD needed           | ≥70%           | BRD required           |     |
| #3     | W-08 | [[w-08-endorsement-workflow\|Endorsement Workflow]]              | service  | 🔴 Critical | BRD needed           | ≥70%           | BRD required           |     |
| #4     | W-11 | [[w-11-cross-sell-workflow\|Cross-sell / Winback / Nurturing]]   | bridge   | 🟠 High     | BRD needed           | ≥60%           | BRD required           |     |
| #5     | W-03 | [[w-03-quoting-workflow\|Quoting Workflow]]                      | shared   | 🔴 Critical | BRD needed           | ≥70%           | BRD required           |     |
| #6     | W-13 | [[w-13-submission-workflow\|Submission Workflow]]                | service  | 🟠 High     | BRD needed           | ≥70%           | BRD required           |     |
| #7     | W-05 | [[w-05-proposal-workflow\|Proposal Workflow]]                    | shared   | 🟠 High     | BRD needed           | ≥70%           | BRD required           |     |
| #8     | W-10 | [[w-10-retention-workflow\|Retention Workflow]]                  | service  | 🟡 Medium   | BRD needed           | ≥60%           | BRD required           |     |
| #9     | W-14 | [[w-14-download-workflow\|Download Workflow]]                    | service  | 🟠 High     | BRD needed           | ≥70%           | BRD required           |     |
| #10    | W-06 | [[w-06-bind-payment-workflow\|Bind + Payment Workflow]]          | shared   | 🟠 High     | BRD needed           | ≥70%           | BRD required           |     |
| #11    | W-12 | [[w-12-commission-workflow\|Commission Workflow]]                | service  | 🟢 Lower    | BRD needed           | ≥60%           | BRD required           |     |
| —      | W-07 | [[w-07-onboarding-workflow\|Onboarding (Welcome Sequence)]]      | bridge   | 🟢 Lower    | Comms-driven         | N/A            | Handled by Comms Agent |     |
| sub    | W-09 | [[w-09-transition-coordinator-workflow\|Transition Coordinator]] | bridge   | 🟡 Sub-wf   | BRD needed           | ≥60%           | Sub-workflow of W-02   |     |

---

## Workflow Dependency Graph

```
W-04 Intake ──────────────────────────► W-03 Quoting ─────► W-05 Proposal ─► W-06 Bind/Pay
   ▲                                          │                                      │
   │ (cross_sell mode — LOB-specific          │ (remarket path)                      │
   │  intake for existing customer)           └──────────────► W-09 Transition sub   │
   │                                                                                  │
W-11 Cross-sell/Winback/Nurturing                                                    │
   │                                                                                  │
W-02 Renewal ──────────────────────────────────────────────────────────────────────► │
   │                                                                                  │
   └──► W-01 Non-Renewal (sub-workflow / Escalation tier)                            │
   └──► W-10 Retention (cancel request triggers)                                     │
                                                                                     ▼
W-06 Bind/Pay ────────────────────────────────────────────────────────────► W-07 Onboarding
                                                                                     │
                                                                                     ▼
                                                                    W-11 Cross-sell/Winback/Nurturing
                                                                         (Day 7 post-bind trigger)

W-08 Endorsement:  Triggered by portal/AI Receptionist/W-14 Download — any lifecycle phase
W-13 Submission:   Triggered by producer manual entry or book transfer upload — independent
W-14 Download:     Triggered by IVANS/Amplo carrier data → routes to W-01/W-02/W-08/W-10
W-12 Commission:   Triggered by carrier statement events — no agent dependencies
```

---

## Shared Sub-agents (All Workflows)

| Sub-agent | Built? | Fan-out |
|---|---|---|
| Communication Agent | ✅ SOW-1 Week 1 | 9 of 11 primaries |
| Carrier Parser Bot | ✅ SOW-1 Week 2 | 5 primaries |
| Carrier RPA Agent | ✅ Adapter (SOW-1); Helix active | 3 primaries |
| Data Enrichment Bots | ✅ Adapter (SOW-1 Week 2); Athena active | 2 primaries |
| Proposal / Coverflow Engine | BRD needed | 1 primary |
| Comparison Engine | Partial SOW-2 | 3 primaries |
| Audit/Compliance Bot | Rules spec needed | 2 primaries |
| Revenue Attribution Engine | BRD needed | 1 primary |

---

## Cross-Cutting Platform Requirements (All Workflows)

All workflows must comply with:
1. **Communication Throttle**: max 3 non-payment comms per account per 14-day window — checked before every outbound send via Communication Throttle Store
2. **Idempotent CRM writes**: every write carries `X-Idempotency-Key`
3. **Decision-trace capture**: every agent decision written to CRM/Policy API + Langfuse trace
4. **Selective re-execution**: data changes → affected steps re-run; dependency map defined per-workflow
5. **Version-frozen entry**: workflow logic frozen at entry; sub-agent implementations evolve
6. **AI Receptionist boundary**: each BRD specifies what AI Receptionist may execute directly vs. must create AM Task

---

## Substrate Readiness Gate

Prixa cannot build any workflow until the following Renegade substrates are ready:

| Substrate | Needed By | Status |
|---|---|---|
| `renegade-domain` v0 + event taxonomy | All workflows | Defined in ADR-004; build needed |
| Canonical read store (ARIA) | W-02, W-03, W-04 | ARIA active; canonical projections needed |
| Command router v0 | W-06 (Bind) | AH-Platform team |
| Communication Throttle Store | All comms workflows | ✅ Built SOW-1 |
| Athena (enrichment) | W-04, W-02, W-11 | ✅ Active |
| Renegade-Helix | W-06, W-02, W-08 | ✅ Active |

---

## References

- [[adrs/adr-003-zero-touch-co-build-model]] — Co-build model, phase gates, KT ritual
- [[adrs/adr-004-canonical-domain-model]] — Canonical events, ARIA substrate, command router
- [[adrs/adr-005-prixa-vendor-contract]] — Vendor contract, PROP program, IP boundaries
- [[adrs/adr-006-agentic-workflow-agent-classification]] — 4-tier agent taxonomy, interaction matrix
- [[adrs/adr-007-renegade-platform-vision]] — Platform vision, architecture principles
- [[workflow-design-decisions]] — 8 binding workflow architecture decisions
- [[source-of-authority]] — Per-aggregate SoR ownership
- [[canonical-events-v0]] — Event taxonomy
- [[services/athena]] — Data enrichment substrate
- [[services/aria]] — Intelligence substrate, canonical read model
- [[services/renegade-helix]] — Indexing Automation / carrier RPA
- [[services/kaleidoscope]] — Document intelligence
- [[services/king-kong]] — API Gateway
