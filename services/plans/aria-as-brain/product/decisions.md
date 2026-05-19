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
| P3 | 2026-05-18 | **Salesforce is strictly READ-ONLY** for ARIA. No UPDATE/INSERT/UPSERT/DELETE via this codebase or claude sessions. SF mutations route through AH-Platform's command-router. Codified in aria's `CLAUDE.md`, enforced at runtime in `services/embedding-pipeline/salesforce_sync.py::_request` (raises `RuntimeError` on non-GET methods), and saved as a feedback memory. **Why:** SF is the regulated SoR for Renegade-wholesaled CAP data; wrong writes propagate immediately with no easy rollback and corrupt regulated data. |
| P4 | 2026-05-19 | **ARIA-as-Brain branching model: `develop` as long-lived integration branch.** All ARIA-as-Brain implementation work commits directly to `develop` in the aria repo (no per-task PR overhead). One consolidated PR `develop → main` lands after Phase A validation completes. CI runs on push/PR to both branches; deploy still triggers only from `main`. **Why:** per-task PR review created friction without proportional safety on a substrate that is additive-only and behind feature flags. Long-lived `develop` lets parallel agent batches integrate continuously; final `develop → main` PR is the single high-stakes review checkpoint. |

## Tech-pick revisions

| # | Date | Decision | Rationale |
|---|---|---|---|
| TR1 | 2026-05-18 | **All three new services in Go**, not mixed Go/Python. `aria-projector` flipped from Python (architect's original recommendation) to Go. Existing `embedding-pipeline` stays Python (not rewriting). | **Gain:** single skill set + CI/Docker pattern across new services; ~30–50 MB resting RAM vs Python's 150–300 MB (matters for 3+ Fargate tasks); sub-second cold start (Python is 5–10s — critical for projector scale-out on event bursts); first-class gRPC for SF Pub/Sub API; confluent-kafka-go is solid; compile-time type safety catches schema-evolution mistakes. **Lose with Python on projector:** ergonomic JSON/dict wrangling for JSONB — but wire-schema clients are generating Go structs anyway via `clients/go/`; projector consumes generated types. **Over-engineering risk in all-Go:** Go struct definitions for every wire variant — free (codegen). Schema evolution: `json.RawMessage` + `map[string]any` handles unknown fields cleanly. **Bottom line:** single-language operational simplicity outweighs Python's data-shape edge. |

## P0 lock-ins from SF describes (2026-05-18)

After running P0-010 (`VRNA__Claims__c`) + P0-012 (`VRNA__Change_Request_Endorsement__c`) describes against production org, several wire-schema enums tightened to match SF reality. Detail in [[services/plans/aria-as-brain/engineering/field-mappings/p0-describes-2026-05-18|p0-describes-2026-05-18.md]].

| # | Lock-in |
|---|---|
| SD1 | **EndorsementState collapsed to `requested \| applied`** (was `requested \| approved \| applied \| declined`). SF has no `approved` or `declined` states — endorsements either reach `Finished`/`Completed by System` or they don't. |
| SD2 | **`endorsement-event/v1` projector filters SF rows to `Type IN ('Endorsement', 'Change Request', 'Audit', 'Reinstatement')`**. The SF object also holds Cancellation / Non-Renewal — those flow as canonical Kafka events (`policy.cancellation_requested.v1`, `policy.non_renewal_requested.v1`), NOT as wire-schema events. |
| SD3 | **`ClaimLossType` enum is `auto \| property \| liability \| work_comp \| other`** — direct map from SF `VRNA__Claim_Type__c`'s 4-value picklist + null fallback. |
| SD4 | **Phase A `claim-event/v1.lifecycle_state` is just `fnol_filed`.** Raw SF status preserved in `phase12_placeholder.sf_lifecycle_status` (`First_Report \| Open \| Closed \| Closed No Pay \| Withdrawn`) so Phase 12 can promote full lifecycle without a wire-schema breaking change. |
| SD5 | **`VRNA__Amount_Paid__c` does NOT exist on `VRNA__Claims__c`** (PR #4 confirmed correct). Use `VRNA__Total_Amount_Paid__c` for `preliminary_amount_paid` and `VRNA__Reserve__c` for `preliminary_amount_reserved`. |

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
