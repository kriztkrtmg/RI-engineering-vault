---
title: ARIA-as-Brain — Canonical Store
owner: parakram
updated: 2026-05-18
---

# Canonical Store

The ARIA Postgres substrate. Bi-temporal, purpose-built for analytical / agentic / temporal reads.

## Schema namespaces

Three top-level Postgres schemas. Postgres schemas, not table-name prefixes.

| Schema | Owns | Tables (Phase A onward) |
|---|---|---|
| `canonical.*` | Canonical aggregates + history + matview rollups | `policy`, `policy_history`, `account`, `account_history`, `contact`, `coverage`, `quote`, `endorsement`, `claim`, `submission`, `processed_events`, `agency_metrics_snapshot_v2` (matview) |
| `agent.*` | Decision-trace store | `decision`, `action_proposal`, `action_outcome`, `eval_run`, `gateway_access_log`, `decision_read_log` |
| `rag.*` | Embedding indexes (multi-purpose, multi-model) | `embedding`, `embedding_policy_v1`, `embedding_customer_profile_v1`, `embedding_carrier_appetite_v1`, etc. — one physical index per (purpose, model, dim) |

**Why schemas not prefixes?**
- Cleaner SQL: `SELECT * FROM canonical.policy` reads like a namespaced reference.
- Finer-grained role grants: `GRANT SELECT ON ALL TABLES IN SCHEMA canonical TO aria_canonical_reader`.
- Namespace collisions impossible: `agent.decision` and `canonical.decision` could coexist if needed.

**Postgres roles** (per ADR-017):
- `aria_canonical_reader` — SELECT on `canonical.*` and `rag.*`. Used by `aria-agent-gateway`.
- `aria_agent_writer` — SELECT + INSERT on `agent.*`. Used by gateway for decision-trace writes.
- `aria_compliance_reader` — SELECT on `agent.gateway_access_log` and `agent.decision_read_log`. Audit only.
- `aria_projector` — INSERT + UPDATE on `canonical.*` and `rag.*`. Used by `aria-projector`.

## Bi-temporal pattern

Every canonical aggregate carries:

| Column | Meaning |
|---|---|
| `effective_at` | When the fact was true in reality |
| `known_at` | When ARIA learned it |
| `version` | Monotonic version per aggregate_id |
| `source_system` | `salesforce` / `agencyheight_platform` / `agencyheight_legacy` |
| `source_id` | Natural ID in the source system |
| `event_id` | UUID of the canonical event that produced this version |
| `wholesaler_id` | Discriminator: `renegade` / `<other-wholesaler-id>` (per ADR-021 dual-wholesaler) |
| `agency_id` | Tenant scope; used for scope narrowing |
| `is_test_data` | filter flag for non-prod data |
| `deleted_at` | soft-delete (rare; usually superseded by version bump) |
| `metadata` | JSONB overflow for not-yet-promoted fields |

**Head row** = latest version per `aggregate_id`. **History table** = append-only `canonical.<aggregate>_history` with `(aggregate_id, version)` unique key.

**As-of query**: `SELECT * FROM canonical.policy_history WHERE aggregate_id = :id AND effective_at <= :asof ORDER BY version DESC LIMIT 1`. Time-travel via indexed seek, not event replay.

**Matview rollups**: heavy analytical queries materialized into `canonical.<thing>_snapshot` matviews; refreshed on a cadence; analytical queries read matview.

## Aggregate decomposition

Wire-schema entities → canonical aggregates. Decomposition defaults (locked 2026-05-18, ADR-021 §aggregate decomposition):

| Wire entity | Canonical aggregate | Decomposition |
|---|---|---|
| `submission` | `canonical.submission` | provenance + audit envelope (source, agent_code, channel, submittedAt) |
| `account` | `canonical.account` | discriminator: `account_kind ∈ {individual, commercial}`. **`business` folded in** as `business_attrs JSONB` + flag — not its own aggregate. |
| `contact[]` | `canonical.contact` | `role` discriminator; `isPrimary` boolean |
| `policies[]` | `canonical.policy` | `lineOfBusiness` discriminator |
| `policy.drivers[]` | `canonical.driver` | natural key = `licenseNumber` |
| `policy.vehicles[]` | `canonical.asset` (asset_type=vehicle) | natural key = `vin` |
| `policy.property` | `canonical.asset` (asset_type=dwelling) | natural key = address+yearBuilt |
| `policy.locations[]` | `canonical.location` | commercial multi-location |
| `policy.coverages[]` | `canonical.coverage` | per-policy line items; type discriminator |
| `policy.lifeInsured` | **JSONB on `canonical.policy`** | not its own aggregate |
| `policy.beneficiaries[]` | `canonical.beneficiary` | life-only; percentages total 100 |
| `policy.mortgagee?` | **JSONB on `canonical.policy`** | not its own aggregate |
| `policy.umbrella.underlyingPolicies[]` | `canonical.policy_underlying` | relationship table |
| `policy.truckingOperations` | **JSONB on `canonical.policy`** | not its own aggregate |
| `policy.generalLiability` | **JSONB on `canonical.policy`** | not its own aggregate |
| `policy.workersComp` | **JSONB on `canonical.policy`** | not its own aggregate |
| `policy.quotedCarriers[]` | `canonical.quote` | one row per carrier per submission |
| `policy.carrier` | `canonical.carrier` (reference data) | code + name; SoR for carrier directory |

**Override rule**: a JSONB block becomes its own aggregate only if the Analytics Agent needs cross-policy filtering on those fields. Until that's a measured need, keep them as JSONB.

**Endorsement decomposition** (ADR-019, locked 2026-05-18): **single `canonical.endorsement` with `lifecycle_state ENUM`** discriminator (`requested` / `approved` / `applied` / `declined`), NOT separate request/applied tables.

## RAG row format

Per ADR-011 charter decision A3: **shared row format, separate physical indexes per (purpose, embedding model, dim)**.

```sql
CREATE TABLE rag.embedding (
    embedding_id      UUID PRIMARY KEY,
    purpose           TEXT NOT NULL,         -- 'policy_search', 'customer_profile', etc.
    aggregate_type    TEXT NOT NULL,         -- 'canonical.policy', 'canonical.account', etc.
    aggregate_id      UUID NOT NULL,
    embedding_model   TEXT NOT NULL,         -- 'text-embedding-3-small', etc.
    embedding_dim     INTEGER NOT NULL,      -- 1536, 768, etc.
    source_text_ref   TEXT,                  -- pointer to source text (S3, DB, etc.)
    metadata          JSONB,
    agency_id         UUID NOT NULL,         -- scope narrowing target
    created_at        TIMESTAMPTZ NOT NULL,
    updated_at        TIMESTAMPTZ NOT NULL
);

-- Per-(purpose, model, dim) physical index:
CREATE TABLE rag.embedding_policy_v1 (
    embedding_id    UUID REFERENCES rag.embedding(embedding_id),
    vector          VECTOR(1536) NOT NULL,
    agency_id       UUID NOT NULL  -- denormalized for HNSW predicate pushdown
);
CREATE INDEX ON rag.embedding_policy_v1 USING hnsw (vector vector_cosine_ops);
CREATE INDEX ON rag.embedding_policy_v1 (agency_id);
```

**Scope narrowing on retrieval** uses pgvector 0.7+ HNSW predicate pushdown:
```sql
SELECT embedding_id, vector <=> :query_vec AS distance
FROM rag.embedding_policy_v1
WHERE agency_id = :aria_agency
ORDER BY distance
LIMIT 10;
```

Adding a new RAG purpose or model = new table + index, not a migration of existing.

Dimension migrations (e.g., 1536d → 768d) = drop old `rag.embedding_*_v1` table, create `_v2`, dual-populate, switch readers, drop old.

## Decision-trace tables

Three linked aggregates + eval_run:

```sql
CREATE TABLE agent.decision (
    decision_id          UUID PRIMARY KEY,
    agent_kind           TEXT NOT NULL,           -- 'renewal' / 'quoting' / 'endorsement' / 'analytics' / ...
    agent_identity       TEXT NOT NULL,           -- JWT sub / client_id
    subject_aggregate    TEXT NOT NULL,           -- 'canonical.policy:<uuid>'
    read_context         JSONB NOT NULL,          -- pointers to rows + RAG retrievals consumed
    recommendation       JSONB NOT NULL,          -- what the agent recommended
    confidence           NUMERIC(5,4),
    agency_id            UUID NOT NULL,           -- scope narrowing target
    created_at           TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE agent.action_proposal (
    proposal_id     UUID PRIMARY KEY,
    decision_id     UUID REFERENCES agent.decision(decision_id),
    proposed_at     TIMESTAMPTZ NOT NULL,
    presented_to    TEXT NOT NULL,                -- human or downstream agent
    response        TEXT,                         -- 'accepted' / 'edited' / 'rejected' / 'pending'
    response_at     TIMESTAMPTZ
);

CREATE TABLE agent.action_outcome (
    outcome_id      UUID PRIMARY KEY,
    proposal_id     UUID REFERENCES agent.action_proposal(proposal_id),
    outcome_event   JSONB NOT NULL,               -- what actually happened (bind, reply, save, churn, etc.)
    occurred_at     TIMESTAMPTZ NOT NULL,
    correctness     TEXT                          -- 'correct' / 'incorrect' / 'unknown'
);

CREATE TABLE agent.eval_run (
    run_id          UUID PRIMARY KEY,
    agent_kind      TEXT NOT NULL,
    eval_set        TEXT NOT NULL,                -- 'synthetic' / 'replay_2026_q2' / etc.
    metrics         JSONB NOT NULL,               -- accuracy, hallucination rate, latency, etc.
    decision_window TSTZRANGE,
    created_at      TIMESTAMPTZ NOT NULL
);
```

**Partitioning**: `agent.decision` partitioned by month. Hot tier (last 90 days) indexed; warm tier (90d–1y) indexes dropped except agency_id + decision_id; cold tier archived to S3+Parquet (queryable via Athena).

## Migration directory layout

Per ADR-022 monorepo: central, not per-service.

```
aria/migrations/
├── public/                        # existing tables, kept untouched in Phase A
│   ├── 0001_initial.sql
│   └── ... (existing migrations)
└── canonical/                     # NEW canonical / agent / rag schemas
    ├── 000_create_schemas.sql     # CREATE SCHEMA canonical; agent; rag; + role grants
    ├── 001_canonical_policy.sql
    ├── 002_canonical_policy_history.sql
    ├── 003_canonical_account.sql
    ├── 004_processed_events.sql
    ├── 010_agent_decision.sql
    ├── 020_rag_embedding.sql
    └── ...
```

Migration runner: existing `aria` migration tool, extended to also run `canonical/` directory.

## Time-travel pattern detail

```sql
-- "What did this policy look like 90 days ago?"
SELECT *
FROM canonical.policy_history
WHERE aggregate_id = :policy_id
  AND effective_at <= (NOW() - INTERVAL '90 days')
ORDER BY effective_at DESC, version DESC
LIMIT 1;
```

Indexes:
```sql
CREATE INDEX idx_policy_history_asof
  ON canonical.policy_history (aggregate_id, effective_at DESC, version DESC);
CREATE INDEX idx_policy_history_known
  ON canonical.policy_history (aggregate_id, known_at DESC, version DESC);
```

The `(known_at)` index lets you ask "what did ARIA know at this point in time?" — different question from "what was true." Both supported.

## Existing ARIA tables (kept untouched in Phase A)

Existing `public.*` tables stay where they are. Listed for awareness:
- `public.policy_embeddings`, `public.opportunity_embeddings` — current RAG
- `public.policy_reporting` — current analytics flat view
- `public.aria_sessions` — current chat history
- `public.audit_log`, `public.audit_events` — current audit
- `public.agency_metrics_snapshot` — current Radar matview

These are migrated to `canonical.*` / `rag.*` in Phase B–C with feature-flag flips per aggregate.

## References

- [[services/plans/aria-as-brain/engineering/ingestion|ingestion.md]] — how rows get into canonical
- [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] — wire entities that decompose
- [[services/plans/aria-as-brain/engineering/decision-trace|decision-trace.md]] — agent.* detail
- [[services/plans/aria-as-brain/engineering/field-mappings/vrna-policy|field-mappings/vrna-policy.md]] — SF describes
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md §Schema decisions]]
