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

> [!important] Two master pipelines govern all 12 workflows
> See [[master-pipeline-overview]] before reading individual workflow specs. Sales pipeline (W-04 → W-03 → W-05 → W-06 → W-07) owns revenue acquisition. Service pipeline (W-02, W-01, W-08, W-10, W-12) owns revenue retention and expansion. W-03, W-04, W-05, W-06 are shared; W-07, W-09, W-11 are bridges.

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

### Sprint 1 (May – early June 2026) — Foundation + Renewal

| Priority | Workflow | Target | Dependency |
|---|---|---|---|
| 🔴 CRITICAL | [[w-02-renewal-workflow\|W-02 Renewal Workflow]] | ≥70% agentic | SOW-2 in progress |
| 🔴 CRITICAL | [[w-01-carrier-non-renewal-workflow|W-01 Carrier Non-Renewal]] | 100% (complete) | SOW-1 done |
| 🔴 CRITICAL | [[w-04-intake-workflow\|W-04 Intake Workflow]] | ≥70% agentic | BRD needed → SOW |

### Sprint 2 (June – early July 2026) — New Business Pipeline

| Priority | Workflow | Target | Dependency |
|---|---|---|---|
| 🔴 CRITICAL | [[w-03-quoting-workflow\|W-03 Quoting Workflow]] | ≥70% agentic | W-04 must be live |
| 🟠 HIGH | [[w-05-proposal-workflow\|W-05 Proposal Workflow]] | ≥70% agentic | W-03 must be live |
| 🟠 HIGH | [[w-06-bind-payment-workflow\|W-06 Bind + Payment Workflow]] | ≥70% agentic | W-05 must be live |

### Sprint 3 (July – early August 2026) — Service + Expansion

| Priority | Workflow | Target | Dependency |
|---|---|---|---|
| 🟠 HIGH | [[w-08-endorsement-workflow\|W-08 Endorsement Workflow]] | ≥70% agentic | Compliance rules spec |
| 🟡 MEDIUM | [[w-10-retention-workflow\|W-10 Retention Workflow]] | ≥60% agentic | W-02 must be live |
| 🟡 MEDIUM | [[w-11-cross-sell-workflow\|W-11 Cross-sell Workflow]] | ≥60% agentic | W-06 must be live |
| 🟡 MEDIUM | [[w-09-transition-coordinator-workflow|W-09 Transition Coordinator Workflow]] | ≥60% agentic | W-03 must be live |

### Post-3-Month (August+)

| Priority | Workflow | Target | Dependency |
|---|---|---|---|
| 🟢 LOWER | [[w-07-onboarding-workflow|W-07 Onboarding Workflow]] | Comms-driven | W-06 must be live |
| 🟢 LOWER | [[w-12-commission-workflow\|W-12 Commission Workflow]] | ≥60% agentic | No agent dependencies |

---

## Full Workflow Inventory

| ID | Workflow | Phase | Criticality | SOW/BRD | Agentic Target | Status |
|---|---|---|---|---|---|---|
| W-01 | [[w-01-carrier-non-renewal-workflow|Carrier Non-Renewal Workflow]] | Phase 07 sub-workflow | 🔴 Critical | SOW-1 ✅ complete | 100% | **LIVE** |
| W-02 | [[w-02-renewal-workflow\|Renewal Workflow]] | Phase 07 | 🔴 Critical | SOW-2 🔄 in progress | ≥70% | **In build** |
| W-03 | [[w-03-quoting-workflow\|Quoting Workflow]] | Phase 02 | 🔴 Critical | BRD needed | ≥70% | BRD required |
| W-04 | [[w-04-intake-workflow\|Intake Workflow]] | Phase 01 | 🔴 Critical | BRD needed | ≥70% | BRD required |
| W-05 | [[w-05-proposal-workflow\|Proposal Workflow]] | Phase 03 | 🟠 High | BRD needed | ≥70% | BRD required |
| W-06 | [[w-06-bind-payment-workflow\|Bind + Payment Workflow]] | Phase 04 | 🟠 High | BRD needed | ≥70% | BRD required |
| W-07 | [[w-07-onboarding-workflow|Onboarding (Welcome Sequence)]] | Phase 05 | 🟢 Lower | Comms-driven | N/A | Handled by Comms Agent |
| W-08 | [[w-08-endorsement-workflow\|Endorsement Workflow]] | Phase 06 | 🟠 High | BRD needed | ≥70% | BRD required |
| W-09 | [[w-09-transition-coordinator-workflow|Transition Coordinator]] | Phase 08 | 🟡 Medium | BRD needed | ≥60% | BRD required |
| W-10 | [[w-10-retention-workflow\|Retention Workflow]] | Phase 09 | 🟡 Medium | BRD needed | ≥60% | BRD required |
| W-11 | [[w-11-cross-sell-workflow\|Cross-sell Workflow]] | Phase 10 | 🟡 Medium | BRD needed | ≥60% | BRD required |
| W-12 | [[w-12-commission-workflow\|Commission Workflow]] | Phase 11 | 🟢 Lower | BRD needed | ≥60% | BRD required |

---

## Workflow Dependency Graph

```
W-04 Intake ──────────────────────────► W-03 Quoting ─────► W-05 Proposal ─► W-06 Bind/Pay
                                              │                                      │
                                              │ (remarket path)                      │
                                              └──────────────────► W-09 Transition   │
                                                                                     │
W-02 Renewal ──────────────────────────────────────────────────────────────────────► │
   │                                                                                  │
   └──► W-01 Non-Renewal (sub-workflow / Escalation tier)                            │
   └──► W-10 Retention (cancel request triggers)                                     │
                                                                                     ▼
W-06 Bind/Pay ────────────────────────────────────────────────────────────► W-07 Onboarding
                                                                                     │
                                                                                     ▼
                                                                             W-11 Cross-sell
                                                                             (Day 7 trigger)

W-08 Endorsement: Triggered independently from portal/events — any lifecycle phase
W-12 Commission:  Triggered by carrier statement events — no agent dependencies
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
- [[zero-touch/workflow-design-decisions]] — 8 binding workflow architecture decisions
- [[zero-touch/source-of-authority]] — Per-aggregate SoR ownership
- [[zero-touch/canonical-events-v0]] — Event taxonomy
- [[services/athena]] — Data enrichment substrate
- [[services/aria]] — Intelligence substrate, canonical read model
- [[services/renegade-helix]] — Indexing Automation / carrier RPA
- [[services/kaleidoscope]] — Document intelligence
- [[services/king-kong]] — API Gateway
