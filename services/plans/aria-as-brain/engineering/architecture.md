---
title: ARIA-as-Brain — Architecture
owner: parakram
updated: 2026-05-18
---

# Architecture

The orientation doc. Read this first.

## Three-layer model

```
┌──────────────────────────────────────────────────────────────────┐
│ Layer 3 — Agent API                                              │
│   GraphQL (primary) + SSE (event streams) + REST shim (legacy)   │
│   Scope-narrowing middleware + decision-trace logging            │
└────────────────────────────▲─────────────────────────────────────┘
                             │ recompose
┌────────────────────────────┴─────────────────────────────────────┐
│ Layer 2 — Canonical store (ARIA Postgres)                        │
│   Bi-temporal aggregates (effective_at + known_at) + history     │
│   Schemas: canonical.*, agent.*, rag.*                           │
│   Purpose-built for analytical / agentic / temporal reads        │
└────────────────────────────▲─────────────────────────────────────┘
                             │ decompose
┌────────────────────────────┴─────────────────────────────────────┐
│ Layer 1 — Wire schemas (JSON Schema family)                      │
│   policy-submission/v1, endorsement-event/v1, claim-event/v1     │
│   Service-to-service contracts; vendor consumes generated client │
└──────────────────────────────────────────────────────────────────┘
```

- **Wire schemas** are the service-to-service contract. Vendors (Prixa) and integrators code against generated clients, not raw JSON.
- **Canonical store** is purpose-built for analytical / agentic / temporal reads — NOT shaped like a CRM, NOT shaped like the wire format. Bi-temporal columns + per-aggregate history tables + matview rollups + purpose-built indexes.
- **Agent API** recomposes canonical rows on demand into either wire-shape (for service-to-service compatibility) or per-aggregate (for fine-grained agent reads).

The wire payload marshals **into** the canonical store via decomposition and **out of** it via recomposition. The store shape is independent.

## Topology — pull once, use multiple times

```
SOURCE SYSTEMS                            ADAPTERS publish canonical envelope
──────────────────                        (event_id, event_type, subject, payload)
  SF CDC (Phase A hot set)  ──┐
  SF Bulk API (5-min)       ──┤             ┌──────────────────────────────┐
  AH-Platform @TxnEL (Ph B) ──┼──► Adapters ─►  AWS MSK  (canonical bus)   │
  AH-Legacy Kafka (Phase B) ──┘             │  topic: <domain>.<aggregate> │
                                            │  partition_key: aggregate_id │
                                            │  retention: 7d hot + S3 cold │
                                            └──────┬───────────────────────┘
                          ┌─────────────────────┼──────────────────┐
                          ▼                     ▼                   ▼
              ┌────────────────────┐  ┌─────────────────┐  ┌──────────────────┐
              │  PROJECTOR SERVICE │  │  EVAL HARNESS   │  │  S3 EVENT ARCHIVE│
              │  aria-projector    │  │  (direct MSK)   │  │  (Parquet, daily)│
              │  stateless + dedup │  └─────────────────┘  └──────────────────┘
              └─────────┬──────────┘
                        │ idempotent fan-out writes
        ┌───────────────┼─────────────────────────┐
        ▼               ▼                         ▼
 ┌─────────────┐  ┌────────────────────┐  ┌───────────────────┐
 │ CANONICAL   │  │ VECTOR STORE       │  │ DECISION-TRACE    │
 │ STORE       │  │ pgvector (Ph A–B)  │  │ Postgres          │
 │ Postgres    │  │ → Qdrant if Ph C   │  │ partitioned by mo │
 │ canonical.* │  │ trigger fires      │  │ + S3+Parquet cold │
 │ + history   │  └────────────────────┘  └───────────────────┘
 │ + matviews  │
 └──────┬──────┘
        ▼
 ┌─────────────────┐
 │ AGENT GATEWAY   │
 │ events SSE +    │
 │ GraphQL/REST    │
 │ scope narrow +  │
 │ trace logging   │
 └─────────────────┘
```

**Idempotency:** every canonical event carries a UUID `event_id`. Projector maintains `canonical.processed_events` dedup table (TTL=7d). Replay-safe.

**Replay:** `aria-replay --from-offset` or `--from-timestamp`. History tables absorb reapplied versions via `UNIQUE(aggregate_id, version)`. Head rows upsert with `WHERE version > excluded.version` monotonic guard.

**Schema evolution:** new optional fields land in `metadata JSONB` overflow first; promoted to typed columns via additive migration; projector updates field mapping. No projector downtime.

**Projection-correctness audit:** scheduled job samples N aggregates every 15 min, recomputes from S3 archive, alerts on drift > 0.1%.

## Service boundaries

Five distinct concerns. Each is a module under `aria/services/` (monorepo per ADR-022).

| Service | Language | Concern |
|---|---|---|
| `aria/services/aria-projector/` | **Go** | Consume canonical events from MSK; write `canonical.*` rows; idempotent + version-monotonic. Stateless. Replay-safe. |
| `aria/services/aria-agent-gateway/` | **Go** (gqlgen) | GraphQL + SSE + REST shim. Scope-narrowing middleware. Decision-trace logging. Auth0 JWT validation. |
| `aria/services/sf-canonical-bridge/` | **Go** | SF CDC subscription (Pub/Sub gRPC API) + Bulk API 2.0 puller. Publishes canonical envelope to MSK. **Read-only against SF** (see `product/decisions.md §P3`). |
| Existing: `aria/services/embedding-pipeline/` | Python | Today's pipeline; keeps running. Eventually subsumed by `aria-projector` once parity is verified. |
| Existing: `aria/services/orchestration/` + `aria/services/mcp-server/` | Go | Today's HTTP/MCP surface. Eventually subsumed by `aria-agent-gateway`. |

All three new services in Go (revised 2026-05-18 from architect's original mixed Go/Python recommendation). See `product/decisions.md §TR1` for the rationale.

**Identity-resolver and command-router are owned by AH-Platform**, not ARIA (per ADR-004 §6). ARIA consumes them over the network.

## Monorepo structure (ADR-022, accepted 2026-05-18)

All ARIA-as-Brain code lives in the existing `aria` repo:

```
aria/
├── services/
│   ├── aria-api/                  # existing
│   ├── embedding-pipeline/        # existing
│   ├── aria-projector/            # NEW (Phase A M2)
│   ├── aria-agent-gateway/        # NEW (Phase A M2–M3)
│   └── sf-canonical-bridge/       # NEW (Phase A M2)
├── libs/
│   └── renegade-domain/           # NEW (Phase A M1)
│       ├── schemas/
│       │   ├── policy-submission/v1.json
│       │   ├── endorsement-event/v1.json
│       │   └── claim-event/v1.json
│       └── clients/
│           ├── jvm/
│           ├── ts/
│           ├── go/
│           └── python/
├── migrations/                    # NEW central DB migrations
│   ├── public/                    # existing tables (kept untouched in Phase A)
│   └── canonical/                 # NEW canonical / agent / rag schemas
├── .github/workflows/             # paths-filter@v3 selective CI
└── CODEOWNERS                     # libs/renegade-domain/ → core eng
```

- **Each service** has its own Dockerfile, ECR image, ECS task def, ECS service.
- **paths-filter@v3** in CI runs only the module(s) whose paths changed.
- **CODEOWNERS** enforces core-eng review on `libs/renegade-domain/`.
- **Wire schema clients** are published to external registries (npm / Maven / PyPI / Go modules) on every merge from a path-filtered job watching `libs/renegade-domain/**`.

Rationale for monorepo over polyrepo:
- **Co-evolution decisive.** Wire-schema change + projector mapping + GraphQL resolver land atomically in one PR.
- **paths-filter provides isolation.** CI cost stays per-service.
- **CODEOWNERS provides permission boundaries.** Different teams own different paths.
- **Avoids cosmos-schema fate** (JVM-only library, narrow adoption).

## Tech picks (locked 2026-05-11, ratified 2026-05-18)

| Concern | Pick | Rationale |
|---|---|---|
| Event backbone | AWS MSK (Kafka), reusing AH cluster | Zero new cluster; org-operated |
| Schema registry | AWS Glue Schema Registry (JSON Schema) | Matches `policy-submission/v1`; native MSK integration |
| Canonical + analytical store | Single Postgres (additive `canonical` schema) | 60K-policy corpus fits; logical separation via schemas |
| Vector store | pgvector (Phase A–B); Qdrant trigger at Phase C | <1M total vectors through Phase B; HNSW scope-pushdown works in pgvector 0.7+ |
| Decision-trace | Postgres partitioned by month; S3 + Parquet cold tier | Native partition pruning; relational joins stay relational |
| Request/response API | GraphQL primary + REST shim | DataLoader batching for joined-context reads |
| Stream consumer | Existing Go/Python + Confluent Kafka client | No Flink/Kafka Streams in Phase A; idempotency at app layer is sufficient |
| Observability | AWS X-Ray + CloudWatch | Existing org tooling; event-envelope `trace_id` maps to X-Ray |
| Cache layer | **deferred** | Re-evaluate at Phase C if read p99 exceeds budget |

## SF capacity model (the binding constraint)

Three independent SF API budgets:

| Surface | Limit | How we use it |
|---|---|---|
| REST/SOAP API | 300K calls/day | on-demand stateful reads, hourly admin/audit jobs |
| **Bulk API 2.0** | **150M records/day separate budget** | bulk pull every 5 min; nightly reconciler; one-time hydration |
| CDC + Platform Events delivery | **25K/day combined cap** | hot state changes only |
| Concurrent CometD/Pub-Sub subscribers | 1,000 max | fine for our bridge |

Add-on event-delivery license: +100K/license; only if hybrid proves insufficient.

**The hybrid pattern** (CDC for ~10 hot events + Bulk for long tail + 15-min Bulk reconciler) stays under all three caps without add-on licensing. See `ingestion.md` for detail.

## Multi-tenancy + scope narrowing

Salesforce agencies / agents must access only their own data through the canonical surface. Five enforcement points:

1. **Canonical reads (REST / GraphQL)** — gateway applies `WHERE agency_id IN (:aria_agency)` before SQL hits the store
2. **RAG retrieval** — pgvector `WHERE agency_id = ... AND embedding <=> :query_vec` (predicate pushed into HNSW)
3. **Analytics Agent MCP tools** — first action is `narrow_scope(jwt) → agency_set`
4. **Event subscriptions (SSE)** — gateway filters MSK consumer output by `aggregate.subject.agency_id`
5. **Decision-trace reads** — same scope narrowing

Application-layer enforcement, not database-layer RLS — compound vendor scopes don't map cleanly to per-connection session vars. See `agent-api.md §Authorization` for detail.

## Migration discipline for current ARIA

- **Strictly additive for ~6 months.** New canonical aggregates land alongside existing tables; nothing existing is altered until the replacement is verified.
- **Each canonical aggregate gets a feature flag** (`CANONICAL_POLICY_ENABLED`, etc.). Default off; flip on per aggregate as projector parity confirmed.
- **Existing reports flip over one at a time** after 30-day parity window (within 0.5% of legacy values).
- **ARIA chat continues reading `policy_embeddings`**; new `canonical_policy_embeddings` populated in parallel; flip after recall metrics match against 100-query golden set.
- **MCP keeps existing 7 tools**; intent-shaped tools register alongside.

## References

- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md]] — schemas + aggregates detail
- [[services/plans/aria-as-brain/engineering/ingestion|ingestion.md]] — SF ingestion detail
- [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] — 3 wires detail
- [[services/plans/aria-as-brain/engineering/agent-api|agent-api.md]] — API surface + authz detail
- [[services/plans/aria-as-brain/engineering/pilot-scope|pilot-scope.md]] — Phase A SF-only scope
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md]] — every locked decision
