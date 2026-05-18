---
title: ARIA-as-Brain — Consolidated Decision Log
owner: parakram (PM)
updated: 2026-05-18
---

# Consolidated Decision Log

Every locked architectural / scope / process decision for ARIA-as-Brain, with date, rationale, and where the implementation lives.

## How to read this

- **Locked** = decision is final; supersedes prior discussion.
- **Revised** = decision was changed on the date noted; both pre- and post-revision rationale captured.
- **Open** = decision deferred; tracked in `engineering/backlog.md` until resolved.

When implementation surfaces a need to change a locked decision, **append a revision row** here rather than editing in place. Git history is the audit trail.

---

## Charter decisions (locked 2026-05-06, ratified 2026-05-18)

| # | Decision | Rationale | Implementation |
|---|---|---|---|
| C1 | **SF ingestion is hybrid.** ~10 hot-set CDC events + Bulk API 2.0 for everything else. No SF event-delivery add-on license. | SF 25K/day combined CDC + Platform Events cap is binding constraint; Bulk API 2.0 has separate 150M-records/day budget. Hybrid stays under cap with margin. | [[services/plans/aria-as-brain/engineering/ingestion|engineering/ingestion.md]] |
| C2 | **Agents are reactive functions on canonical events.** Request/response API serves stateful enrichment only — never polls. | Event-primary avoids 300K-call/day REST limit and matches workflow-agent triggering. Same wire schema across both transports. | [[services/plans/aria-as-brain/engineering/agent-api|engineering/agent-api.md]] |
| C3 | **Wire-schema family is hybrid — 3 wires only.** `policy-submission/v1` (existing) + `endorsement-event/v1` + `claim-event/v1`. Everything else flows as canonical Kafka events. | Wire schemas are for high-stakes / external-consumer flows. Adding a 4th wire schema requires a new decision. | [[services/plans/aria-as-brain/engineering/wire-schemas|engineering/wire-schemas.md]] |
| C4 | **Cosmos is already deprecated (2026-05-07).** No live data; no migration. canonical.asset / canonical.party project from SF + AH-Platform. | Cosmos service stack untouched 6+ months; user confirmed no live data. | n/a — out of scope |

## Architecture decisions

| # | Date | Decision | Rationale | Implementation |
|---|---|---|---|---|
| A1 | 2026-05-06 | **Three-layer model: wire → store → API.** Wire schemas are service-to-service contracts. Canonical store is purpose-built for analytical/agentic/temporal reads (not CRM-shaped). API layer recomposes from store. | Decouples vendor contracts from internal physical layout. Same store can recompose to wire-shape or per-aggregate views. | [[services/plans/aria-as-brain/engineering/architecture|engineering/architecture.md]] |
| A2 | 2026-05-06 | **Bi-temporal canonical store + history tables + matview rollups.** Every aggregate carries `effective_at` (when fact was true) + `known_at` (when ARIA learned it). | Time-travel via indexed seek, not event replay. Operationally tractable. | [[services/plans/aria-as-brain/engineering/canonical-store|engineering/canonical-store.md]] |
| A3 | 2026-05-06 | **Shared row format, separate physical indexes per (purpose, embedding model, dim).** Adding a RAG index = new index, not schema migration. | Embedding-model migrations become "drop old, write to new." | [[services/plans/aria-as-brain/engineering/canonical-store|engineering/canonical-store.md §RAG]] |
| A4 | 2026-05-06 | **Decision-trace as 3 linked aggregates** (decision → action_proposal → action_outcome) + `eval_run`. Hot/warm/cold retention tiering. | Renegade-owned moat; non-delegable to vendor. | [[services/plans/aria-as-brain/engineering/decision-trace|engineering/decision-trace.md]] |
| A5 | 2026-05-07 | **Analytics Agent is a distinct persona.** Agency-scoped MCP for trends, drilldowns, time-travel. Read-only; never crosses agency boundary. | Different auth posture and latency budget than workflow agents. | [[services/plans/aria-as-brain/engineering/agent-api|engineering/agent-api.md §Analytics Agent]] |
| A6 | 2026-05-07 | **5-enforcement-point authorization model.** Canonical reads, RAG retrieval, Analytics MCP, event subscriptions, decision-trace reads — all filter by JWT scope claims before serving data. Application-layer, not RLS. | RLS doesn't compose well with compound vendor scopes; application-layer is auditable. | [[services/plans/aria-as-brain/engineering/agent-api|engineering/agent-api.md §Authorization]] |
| A7 | 2026-05-11 | **GraphQL primary + thin REST shim.** Vendor agents code against GraphQL. REST shim for existing analytics + MCP. | GraphQL DataLoader batching matches joined-context reads. | [[services/plans/aria-as-brain/engineering/agent-api|engineering/agent-api.md]] |
| A8 | 2026-05-11 | **Prixa builds its own MCP**, with 3-month handoff from a Renegade-built bridge. | Prixa owns customer-of-customer experience; bridge MCP buys them ramp time. | [[services/plans/aria-as-brain/engineering/agent-api|engineering/agent-api.md §Prixa]] |
| A9 | 2026-05-11 | **SF hot-set CDC = 6 Phase A events** (policy.bound, policy.cancelled, policy.lapsed, endorsement.applied, quote.received, account.merged) + 4 Phase B events. | Stays under 25K/day combined cap with margin. | [[services/plans/aria-as-brain/engineering/ingestion|engineering/ingestion.md]] |

## Tech picks (locked 2026-05-11, ratified 2026-05-18)

| # | Pick | Rationale |
|---|---|---|
| T1 | **Event backbone — AWS MSK (Kafka)**, reusing AH-team's existing cluster | Zero new cluster; already operated; canonical-events-v0 already prescribes |
| T2 | **Schema registry — AWS Glue Schema Registry** (managed, JSON Schema) | Matches `policy-submission/v1` format; org choice; native MSK integration |
| T3 | **Canonical + analytical store — single Postgres**, additive `canonical` schema | 60K-policy corpus comfortably fits; logical separation via Postgres schemas |
| T4 | **Vector store — pgvector through Phase B**; Qdrant trigger at Phase C | <1M total vectors through Phase B; pgvector 0.7+ HNSW scope-pushdown works |
| T5 | **Decision-trace — Postgres partitioned by month**; S3 + Parquet cold tier | Native partition pruning; relational joins to decision/proposal/outcome stay relational |
| T6 | **Request/response API — GraphQL primary + REST shim** | DataLoader for joined-context reads; REST shim for legacy |
| T7 | **Stream consumer — existing Go/Python stack with Confluent Kafka client.** No Flink/Kafka Streams in Phase A | Lower operational cost; idempotency at app layer is sufficient |
| T8 | **Observability — AWS X-Ray + CloudWatch.** Event-envelope `trace_id` maps directly to X-Ray segment IDs | Existing org tooling; no new stack |

Cache layer (Q8): **deferred.** Re-evaluate at Phase C if read p99 exceeds budget; do not pre-build.

## Schema + namespace decisions

| # | Date | Decision | Rationale | Implementation |
|---|---|---|---|---|
| N1 | 2026-05-17 | **Postgres schemas as namespaces, not table-name prefixes.** Three schemas: `canonical.*`, `agent.*`, `rag.*`. | Cleaner SQL; finer-grained role grants; namespace collisions impossible. | [[services/plans/aria-as-brain/engineering/canonical-store|engineering/canonical-store.md §Schema namespaces]] |
| N2 | 2026-05-17 | **JSON Schema Draft 2020-12 for wire schemas**, AWS Glue `BACKWARD` compatibility mode, **6-month dual-publish window** for breaking changes. | Matches existing `policy-submission/v1`; mature tooling. | [[services/plans/aria-as-brain/engineering/wire-schemas|engineering/wire-schemas.md §Governance]] |
| N3 | 2026-05-17 | **Aggregate decomposition defaults.** `business` folded into `account` with discriminator; `mortgagee` / `life_insured` / GL / WC / trucking as JSONB; **single `canonical.endorsement`** with `lifecycle_state ENUM`, not separate request/applied tables. | Avoids aggregate sprawl; JSONB acceptable until Analytics Agent needs cross-policy filtering. | [[services/plans/aria-as-brain/engineering/canonical-store|engineering/canonical-store.md §Decomposition]] |

## Scope decisions

| # | Date | Decision | Rationale | Implementation |
|---|---|---|---|---|
| S1 | 2026-05-18 | **Phase A = Salesforce-only pilot.** AH-Platform integration deferred to Phase B. | Reduces Phase A surface area; lets SF ingestion + projector mature on one source. | [[services/plans/aria-as-brain/engineering/pilot-scope|engineering/pilot-scope.md]] |
| S2 | 2026-05-18 (revised same day) | **Dual-wholesaler model.** Renegade is one of N wholesalers. AH agencies may use other wholesalers. Canonical aggregates carry `wholesaler_id` discriminator. Phase B AH integration runs on two tracks: (1) AH-unique aggregates; (2) non-Renegade-wholesaled CAP + billing + commissions + market from AH-Platform. | Initial framing ("SF-only forever, AH as subset") was wrong; Renegade-as-one-of-N is reality. | [[services/plans/aria-as-brain/engineering/pilot-scope|engineering/pilot-scope.md §Dual-wholesaler]] |

## Repo / structure decisions

| # | Date | Decision | Rationale | Implementation |
|---|---|---|---|---|
| R1 | 2026-05-18 | **ARIA monorepo, multi-module.** All new ARIA-as-Brain deployables (`aria-agent-gateway`, `aria-projector`, `sf-canonical-bridge`) land as modules under `aria/services/`. Wire schemas at `aria/libs/renegade-domain/`. Central `aria/migrations/{public,canonical}/`. Each service: own Dockerfile + ECR image + ECS task def + ECS service. paths-filter@v3 selective CI. | Co-evolution decisive (schemas + projector + gateway change together); paths-filter provides isolation; CODEOWNERS provides permission boundaries. | [[services/plans/aria-as-brain/engineering/architecture|engineering/architecture.md §Monorepo]] |

## Process decisions

| # | Date | Decision | Rationale |
|---|---|---|---|
| P1 | 2026-05-18 | **Commit-message discipline.** Every commit on `aria-as-brain` branch references task ID(s): `<type>(aria-as-brain): [P0-NNN \| A-NNN] description`. Git log becomes audit trail. |
| P2 | 2026-05-18 | **Two-folder vault structure.** `services/plans/aria-as-brain/product/` for PM-hat artifacts; `engineering/` for build-hat artifacts. ADRs consolidated into the engineering docs they govern. |

## Open / deferred decisions

These are tracked in `engineering/backlog.md` until resolved. Repeating here so PM-hat readers see what's pending.

| #   | Question                                                               | Blocking?                 | Target                 |
| --- | ---------------------------------------------------------------------- | ------------------------- | ---------------------- |
| O1  | Producer identity in dual-wholesaler model — ADR-004 §6 clarification  | not blocking Phase A      | Phase B M4             |
| O2  | Renegade-wholesale-books-in-SF — product + finance ratification        | not blocking Phase A      | Phase B M4             |
| O3  | Lead-gen platform design — new service vs SF Lead extension vs fan-out | not blocking Phase A      | Phase B M4             |
| O4  | Cache layer — pre-build or defer?                                      | not blocking              | re-evaluate at Phase C |
| O5  | Trace-store scale — Postgres-only or hybrid?                           | not blocking              | Phase D M10            |
| O6  | Phase A staffing — full hires or contractors?                          | yes — gates Phase A start | by 2026-06-01          |
| O7  | Productization — public-facing canonical schema docs + SDK?            | not blocking              | Phase D decision gate  |

## References

- [[services/plans/aria-as-brain/product/roadmap|roadmap.md]] — phasing + acceptance criteria
- [[services/plans/aria-as-brain/engineering/README|engineering/README.md]] — implementation entry point
- [[services/plans/aria-as-brain/engineering/backlog|engineering/backlog.md]] — actionable tasks
