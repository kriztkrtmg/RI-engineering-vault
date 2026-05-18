---
title: ARIA-as-Brain — 12-Month Roadmap
owner: parakram (PM)
horizon: 12 months (M0 = May 2026, M12 = May 2027)
updated: 2026-05-18
---

# 12-Month Roadmap

> **M0 = 2026-05-18 (Phase 0 kickoff). M12 = 2027-05-31.**

The roadmap is four 3-month phases. Each phase has an acceptance gate. Substrate phases (A, D) are operationally invisible; capability phases (B, C) ship something a stakeholder can see.

| Phase | Window | Theme | Visible to business? |
|---|---|---|---|
| 0 | 2026-05-18 → 2026-06-01 | Pre-flight: charter ratifications, scaffolding, SF describes | no |
| A | 2026-06-02 → 2026-08-31 (M1–M3) | Substrate v0 — projection works end-to-end for SF; 3 wire schemas live; gateway v0 in pre-prod | demo-able at end M3 |
| B | 2026-09-01 → 2026-11-30 (M4–M6) | Renewal canary + RAG plurality + selective AH integration (3 aggregates) | yes — first agent doing work |
| C | 2026-12-01 → 2027-02-28 (M7–M9) | Command router v1 + full GraphQL/SSE + wire-shape API + time-travel | yes — 2-3 workflow agents in pre-prod |
| D | 2027-03-01 → 2027-05-31 (M10–M12) | Scale, eval, optionality, operational handoff | no — making it boring |

## Phase 0 — Pre-flight (active, 2-week window)

**Goal:** all charter ratifications and scaffolding done so Phase A coding can start 2026-06-02.

**Status:** P0-001 through P0-009 ✅ (engineering meeting 2026-05-18). P0-010 through P0-038 remaining.

Detail tracker → [[services/plans/aria-as-brain/engineering/backlog|engineering/backlog.md §Phase 0]].

## Phase A — Substrate v0 (M1–M3)

**Goal:** prove projection works end-to-end for two SF aggregates (policy + lead-or-quote) with replay. Three wire schemas committed and registered.

### Deliverables

- `aria/libs/renegade-domain/` module created; all 3 wire schemas (`policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`) committed; clients generated; Glue Schema Registry entries created.
- Canonical schema namespaces (`canonical.*`, `agent.*`, `rag.*`) live in Postgres; first canonical aggregate (`canonical.policy` + history) populated.
- SF CDC bridge — 6 Phase A hot-set events projecting (policy.bound, policy.cancelled, policy.lapsed, endorsement.applied, quote.received, account.merged).
- SF Bulk API 2.0 puller — 5-min cadence for long-tail changes.
- Projector service — stateless, idempotent (`processed_events` dedup), version-monotonic upsert.
- Agent gateway v0 — GraphQL with `policy(id)`, `policyContext(policyId)`, scope-narrowed; SSE for canonical events.
- Decision-trace skeleton — `agent.decision` / `agent.action_proposal` / `agent.action_outcome` / `agent.eval_run` tables exist; first dummy decision logged.

### Acceptance gate (end M3, 2026-08-31)

1. Projector replays a 5-event window from MSK archive; 10 random policies match SF VRNA within freshness SLO.
2. `endorsement-event/v1` + `claim-event/v1` schemas in `renegade-domain`, registered in Glue. ARIA + AH-Platform sign off.
3. GraphQL `policy(id)` and `policyContext(policyId)` return scope-narrowed data; cross-agency leakage test fails.
4. SSE delivers 5 Phase A canonical events to a test endpoint within p95 latency.
5. `is_test_data` filter active: known test policy does not appear in any non-test-reader JWT result.

### What ships to business

Demo-able pre-prod flow for leadership. Nothing visible to AMs yet. **This is the patience valley.**

## Phase B — RAG plurality + Renewal canary + selective AH (M4–M6)

**Goal:** unblock Prixa Renewal Agent (W-02) against canonical; ship 2 new RAG indexes; selective AH integration on 3 aggregates per dual-wholesaler model.

### Deliverables

- Identity service v1 (manual review queue + reversibility) — <0.1% false-merge live; >95% coverage.
- `canonical.quote` + `canonical.endorsement` projections.
- RAG #3 — `customer_profile_embeddings`.
- RAG #4 — `carrier_appetite_embeddings`.
- AH integration — two tracks per ADR-021 revised:
  - Track 1: AH-unique aggregates (`canonical.agent_profile`, `canonical.onboarding_progress`, `canonical.lead`)
  - Track 2: non-Renegade-wholesaled CAP + billing + commissions + market from AH-Platform
- `canonical.renewal` synthetic + cron emitter — renewal events firing 60d before expiration.
- Decision-trace v1 with full read-context — Renewal canary's first 100 decisions traced.
- SF hot-set expansion — 4 additional CDC event types.
- GraphQL `Endorsement` + `Claim` types.

### Acceptance gate (end M6, 2026-11-30)

1. Renewal Agent canary makes 100 decisions in pre-prod against canonical; every decision traced with full read-context.
2. AH-Platform `crm.leads` accepts writes from command-router; `canonical.lead` projects within freshness window.
3. Two new RAG indexes populated and queryable via MCP intent tools.
4. End-to-end demo: AM submits endorsement in SF → CDC fires → projector updates → Prixa test agent receives SSE → GraphQL returns updated state.

### What ships to business

**Renewal Agent canary in pre-prod** — first visible "agent doing work" — plus a decision-trace dashboard. Patience-valley exit.

## Phase C — Command router v1 + GraphQL/SSE + time-travel (M7–M9)

**Goal:** wrap substrate in normalized read API; ship 2–3 more workflow agents; time-travel live.

### Deliverables

- Command router v1 — full surface: `createQuote`, `qualifyLead`, `bindPolicy`, `requestEndorsement`, `requestCancellation`, `mergeParty`.
- Wire-shape REST API — `GET /v1/wire/policy-submission/{submissionId}` returns `policy-submission/v1`-conformant JSON.
- Time-travel v1 — `policy(id, asOf: <timestamp>)` returns historically-correct state, ±60s reproducibility past arbitrary timestamp.
- `canonical.asset` (vehicle + dwelling) live.
- RAG #5 — `claims_similarity_embeddings`.
- Eval Phase 7 accuracy job — weekly accuracy report on Renewal + Quoting + Cross-sell agents.
- Source-agnostic frozen — MCP "canonical mode"; vendor agents cannot bypass.

### Acceptance gate (end M9, 2027-02-28)

1. Joined-context query (policy + party + account + coverages + recent endorsements + last quote) returns within p50 read budget.
2. Time-travel verified against SF audit history for 3 test policies.
3. Vendor-agent stream subscription delivers next N canonical events for an agency without polling.
4. Weekly accuracy report: Renewal Agent acceptance ≥80%, hallucination <5%.

### What ships to business

Bind Agent + Endorsement Agent in pre-prod. Customer Portal v2 reads canonical via GraphQL. First time-travel "what did this policy look like 90 days ago" view.

## Phase D — Scale, eval, optionality, handoff (M10–M12)

**Goal:** stop building substrate; harden and instrument; make it boring.

### Deliverables

- Decision-trace at agent volume — partitioned by month, S3 cold archive.
- RAG #6 — `cross_sell_propensity_embeddings`.
- Trace-store scale decision: Postgres-only or Timestream/ClickHouse hybrid?
- Multi-tenant readiness review (productization optionality).
- Phase 12 claims canonical model — design only; `canonical.claim` aggregate spec'd.
- Operational handoff — runbook + on-call + SLO dashboard.

### Acceptance gate (end M12, 2027-05-31)

1. Decision-trace volume curve at projected agent count — current store holds OR migration to a specialized event-store is complete with bake test.
2. Operational runbook covers projection lag, replay, identity merge, command-router DLQ, decision-trace archive, RAG re-embed.
3. SLO dashboard shows agreed freshness, read latency, trace-write latency targets.
4. Productization decision (yes / no / defer) recorded.

## End-state verification (M12)

One operator can answer "what does ARIA do" by running an end-to-end demo that exercises every surface — canonical read, time-travel, event subscription, MCP intent tool, decision-trace query, eval report — without invoking SF, AH-Platform, or AH-legacy directly. **The brain stands alone in front of agents.**

## Aggregate priority

| Phase | Aggregates |
|---|---|
| A (M2–3) | canonical.policy, canonical.party, canonical.account, canonical.lead |
| B (M4–6) | canonical.quote, canonical.endorsement, canonical.renewal (synthetic), canonical.opportunity, canonical.pipeline_stage_transition, canonical.producer, canonical.agency, canonical.agent_profile, canonical.onboarding_progress |
| C (M7–9) | canonical.quote_request, canonical.cancellation (synthetic), canonical.payment, canonical.subscription, canonical.asset (vehicle + dwelling), canonical.communication, canonical.document_ref |
| D (M10–12) | canonical.commission (minimal), canonical.claim (design only) |

Not built in v1: marketing campaigns, HR/org chart, internal GL, internal product analytics.

## RAG index priority

| Phase | Index | Consumer |
|---|---|---|
| Today | policy_embeddings, opportunity_embeddings | ARIA chat, analytics |
| B (M4) | customer_profile_embeddings | Renewal context, Cross-sell |
| B (M5) | carrier_appetite_embeddings | Quoting Agent |
| C (M8) | claims_similarity_embeddings | preps Phase 12 |
| D (M10) | cross_sell_propensity_embeddings | W-11 |

**Cap of 1–2 new indexes per phase** to avoid embedding-cost runaway.

## Critical path

```
M1: renegade-domain ──┐
M1: schema namespace ─┼──► M2: canonical store + SF bridge ─► M2: canonical.policy
M1: identity schema ──┘                                              │
M2: identity bootstrap ─► M4: identity v1 ─► canonical.account ─────► M3: projector + gateway v0
                                          \                            │
M3: AH-legacy adapter (deferred to B) ───► (Phase B) ─────────────────┤
M5: AH-Platform crm fill (track 2) ───► canonical.pipeline ───────────┤
                                                                       ▼
                                              M5: decision-trace v1 ─► M5: Renewal canary ─► M9: eval Phase 7 ─► M10–M12: scale
```

**Longest critical path:** ~9 months. **Biggest non-engineering risk:** leadership patience M0–M4.

## References

- [[services/plans/aria-as-brain/product/decisions|decisions.md]] — every locked decision
- [[services/plans/aria-as-brain/engineering/backlog|engineering/backlog.md]] — actionable tasks by phase
- [[services/plans/aria-as-brain/engineering/pilot-scope|engineering/pilot-scope.md]] — Phase A SF-only + dual-wholesaler
