---
title: ARIA-as-Brain canonical migrations — impact analysis + rollback
owner: parakram
updated: 2026-05-20
related_services: [aria]
related_plans:
  - "[[services/plans/aria-as-brain/engineering/canonical-store]]"
tags: [runbook, aria, aria-as-brain, migration, ddl, rollback]
---

# Canonical migrations — impact + rollback

How `aria/migrations/canonical/*.sql` get applied across environments, what each migration does, what locks it holds, and how to roll back if something goes wrong.

> **TL;DR.** All 22 canonical migrations are additive (CREATE schemas / tables / indexes / partitions). The one column-add (028) targets an empty table. No data in `canonical.*` / `agent.*` / `rag.*` in prod yet (real bridge → projector flow gated on Terraform apply). Safe to roll forward; safe to roll back via `DROP SCHEMA ... CASCADE`.

## Where they apply, and how

| Environment | Trigger | Runner | Tracking |
|---|---|---|---|
| Local dev | `make db-migrate-canonical` | `python3 scripts/migrate.py --dir migrations/canonical` | `schema_migrations` table in local Postgres |
| CI (every PR) | `validate-canonical-migrations` job — fires on `migrations/canonical/**` changes | raw psql (idempotency-only validation; no tracking — throwaway pg) | n/a |
| Staging | merge to `main` with `migrations/canonical/**` or `services/orchestration/migrations/**` changed | `migrate` job in `.github/workflows/deploy.yml` → ECS Fargate task running `migrate.py --dir /app/migrations-orch --dir /app/migrations-canonical` against staging RDS | `schema_migrations.filename` prefixed with `canonical/` |
| Prod | `workflow_dispatch` on `Deploy to Non-Prod` with `environment=production` | Same job, same image | Same |

**Auto-apply on container startup?** No. Migrations run as a one-shot ECS Fargate task before service deploys, not in the service container's startup. This is intentional — it keeps schema changes a single explicit operation that the deploy log captures, instead of N parallel races among service replicas all trying to `CREATE TABLE IF NOT EXISTS`.

## Idempotency contract (the safety net)

Every canonical migration is written so re-application is a no-op:

- `CREATE SCHEMA IF NOT EXISTS`
- `CREATE TABLE IF NOT EXISTS`
- `CREATE INDEX IF NOT EXISTS`
- `CREATE EXTENSION IF NOT EXISTS`
- `ALTER TABLE … ADD COLUMN IF NOT EXISTS` (for migration 028)
- Role creation wrapped in `DO $$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = …) THEN CREATE ROLE … END IF; END $$;`
- Default-privilege grants are idempotent by definition

`scripts/migrate.py` adds a second layer: it SHA-256-hashes each file and writes `schema_migrations(filename, checksum, applied_at)`. On re-run with the same checksum, the migration is skipped entirely. On checksum mismatch (someone edited an applied file), it re-applies and updates the row — which is safe given the idempotency above, but logs a `REAPPLY` warning so operators see the edit.

## Per-migration impact

Format: file → what it does → locks held → expected runtime against current data volume.

### 000_create_schemas.sql

- **What:** `CREATE SCHEMA canonical / agent / rag`; create four `NOLOGIN` roles (`aria_canonical_reader`, `aria_agent_writer`, `aria_compliance_reader`, `aria_projector`); `ALTER DEFAULT PRIVILEGES` so future tables auto-grant correctly.
- **Locks:** none on existing tables (the schemas are new).
- **Runtime:** <100 ms.
- **Rollback:** `DROP SCHEMA canonical CASCADE; DROP SCHEMA agent CASCADE; DROP SCHEMA rag CASCADE; DROP ROLE aria_canonical_reader; DROP ROLE aria_agent_writer; DROP ROLE aria_compliance_reader; DROP ROLE aria_projector;`

### 001–013 — canonical aggregate tables

`canonical.policy`, `canonical.account`, `canonical.contact`, `canonical.party`, `canonical.processed_events`, `canonical.quote`, `canonical.coverage`, `canonical.submission`, `canonical.endorsement`, `canonical.claim`, `canonical.driver`, `canonical.asset`, `canonical.location`, plus the `_history` companion table for each bi-temporal aggregate.

- **What:** `CREATE TABLE` + per-table indexes (mostly `(agency_id)`, the time-travel composite `(aggregate_id, effective_at DESC, version DESC)`, and a Radar partial index on `canonical.policy`).
- **Locks:** none on existing tables.
- **Runtime:** <2 s total for the whole set (no data to backfill).
- **Rollback:** included in `DROP SCHEMA canonical CASCADE`.

### 014_canonical_renewal.sql

- **What:** synthetic-aggregate table + history for the renewal-emitter pipeline (B-004).
- **Locks:** none on existing tables.
- **Runtime:** <200 ms.
- **Rollback:** `DROP TABLE canonical.renewal_history; DROP TABLE canonical.renewal;`

### 020–025 — `agent.*` decision-trace tables

`agent.decision`, `.action_proposal`, `.action_outcome`, `.eval_run`, `.gateway_access_log`, `.decision_read_log`. All except `eval_run` are partitioned by month; each ships 3 monthly partitions (`*_2026_06`, `*_2026_07`, `*_2026_08`) covering the Phase A window.

- **What:** `CREATE TABLE … PARTITION BY RANGE (created_at)` plus child partitions and indexes.
- **Locks:** none on existing tables.
- **Runtime:** <500 ms.
- **Rollback:** `DROP SCHEMA agent CASCADE`.
- **Operational followup:** a future ops cron must create additional monthly partitions as the window advances. Out of scope for these migrations.

### 026_agent_party_match_review.sql

- **What:** identity-resolver manual-review queue (B-001).
- **Locks:** none.
- **Runtime:** <200 ms.
- **Rollback:** `DROP TABLE agent.party_match_review;`

### 027_agent_command_audit.sql

- **What:** command-router audit table (C-001), partitioned by month with the `(caller_identity, idempotency_key, created_at)` unique idempotency index. Three monthly partitions for the Phase C window.
- **Locks:** none.
- **Runtime:** <200 ms.
- **Rollback:** `DROP TABLE agent.command_audit;` (cascades to partitions).

### 028_canonical_policy_submission_link.sql — the one ALTER

**This is the only migration that ALTERs an existing canonical table.**

- **What:** `ALTER TABLE canonical.policy ADD COLUMN IF NOT EXISTS submission_aggregate_id UUID;` plus the same on `canonical.policy_history`; partial index on the new column.
- **Locks:** `ACCESS EXCLUSIVE` on `canonical.policy` and `canonical.policy_history` for the duration of the ADD COLUMN. **Adding a nullable column without a default is metadata-only in Postgres ≥ 11** — no table rewrite, no row scan. Lock is held only for the catalog update.
- **Runtime against current data:** <50 ms (`canonical.policy` is empty in prod — the real projector flow is gated on MSK Terraform apply, so no rows have been written yet). When data is present, lock duration scales with the catalog update only, NOT with row count — still sub-second.
- **Concurrent reads/writes during the lock window:** blocked. In a busy production scenario this would require a maintenance window or pg_repack-style approach. Today it's a non-issue.
- **Rollback:** `ALTER TABLE canonical.policy DROP COLUMN IF EXISTS submission_aggregate_id; ALTER TABLE canonical.policy_history DROP COLUMN IF EXISTS submission_aggregate_id;` (also `ACCESS EXCLUSIVE`).

### 030–034 — `rag.*` embedding tables

- **What:** `CREATE EXTENSION IF NOT EXISTS vector;` followed by the shared `rag.embedding` row format + per-`(purpose, model, dim)` physical tables (`rag.embedding_policy_v1`, `embedding_customer_profile_v1`, `embedding_carrier_appetite_v1`, `embedding_claims_similarity_v1`) with HNSW indexes.
- **Locks:** none on existing tables. The `CREATE EXTENSION` requires superuser OR the RDS-extensions parameter group to permit `vector`. Verify before applying (`SHOW shared_preload_libraries` won't list it because pgvector is per-DB; `SELECT * FROM pg_available_extensions WHERE name = 'vector'` should show it).
- **Runtime:** extension install <2 s; per-table CREATE + HNSW build on empty tables <500 ms each.
- **Rollback:** `DROP SCHEMA rag CASCADE; DROP EXTENSION IF EXISTS vector;` (DROP EXTENSION needs zero remaining `vector` columns anywhere in the DB — `DROP SCHEMA rag CASCADE` first).
- **Pre-deploy check:** RDS instance must have the pgvector parameter-group setting OR be on a recent-enough RDS-Postgres minor that has pgvector available. Local CI uses `pgvector/pgvector:pg15`.

## Pre-deploy checklist

Before merging `develop → main` for the first time (when canonical migrations actually deploy to staging/prod):

- [ ] **RDS pgvector availability** — `SELECT * FROM pg_available_extensions WHERE name = 'vector';` returns a row on the target instance. If not, request the parameter-group change from devops before merge.
- [ ] **schema_migrations table** exists on the target — if you've ever run the orch migrate job against this DB it does. Otherwise migrate.py creates it on first run.
- [ ] **No competing `vector` extension** in a non-`rag` schema. The migrations install `vector` at the default location (usually `public`), then create `rag.*` tables referencing the `vector(N)` type. If another schema already owns the extension, the type reference still works — but flag it.
- [ ] **No prior `CREATE SCHEMA canonical / agent / rag`** with conflicting objects. `IF NOT EXISTS` makes this safe, but a partial prior install could leave half-built tables; spot-check via `\dt canonical.*` before running.
- [ ] **Backup snapshot** of the RDS instance taken within the last 24h. RDS automated backups cover this; verify the latest snapshot timestamp.
- [ ] **Watch the migration ECS task log** in CloudWatch group `/ecs/aria-staging/pipeline` (or `aria-production/pipeline`) under stream prefix `migrate`. Look for "Done. Applied: N, Skipped: M".

## Rollback procedure

**You almost never need to roll back, because the migrations are additive and nothing reads from `canonical.*` / `agent.*` / `rag.*` in prod yet.** But if you do:

### Scenario A — abort during ECS task

The task ran some files and failed mid-way. Each file is in its own transaction (or autocommit for `CONCURRENTLY` blocks, which the canonical migrations don't use). Partial state is whatever was committed before the failure. `schema_migrations` tracks what made it.

To resume: fix the broken migration, re-run the ECS task. Idempotency makes already-applied files no-ops.

To roll back: see scenarios B and C.

### Scenario B — roll back ALL canonical migrations (nuclear)

Safe today because there's no data yet in `canonical.*` / `agent.*` / `rag.*`. Connect to the DB and:

```sql
BEGIN;

-- Remove tracking rows so re-deploy starts clean.
DELETE FROM schema_migrations WHERE filename LIKE 'canonical/%';

-- Drop everything.
DROP SCHEMA IF EXISTS rag       CASCADE;
DROP SCHEMA IF EXISTS agent     CASCADE;
DROP SCHEMA IF EXISTS canonical CASCADE;

-- Drop the four roles (no-op if they have no other objects).
DROP ROLE IF EXISTS aria_canonical_reader;
DROP ROLE IF EXISTS aria_agent_writer;
DROP ROLE IF EXISTS aria_compliance_reader;
DROP ROLE IF EXISTS aria_projector;

-- Optionally drop the extension (only if no other schema uses it).
-- DROP EXTENSION IF EXISTS vector;

COMMIT;
```

After this, the next deploy will re-apply everything from scratch.

### Scenario C — roll back ONE migration

Pick the per-migration rollback statement from the "Per-migration impact" section above. Then remove its tracking row:

```sql
DELETE FROM schema_migrations WHERE filename = 'canonical/<file>.sql';
```

Apply via the standard runner on the next deploy.

### What you cannot easily roll back

Once `bridge → MSK → projector` flows real data into `canonical.*` (after Terraform applies), Scenario B becomes destructive. At that point the rollback playbook changes from "DROP SCHEMA" to "preserve data, fix the migration, ship a corrective migration." We are not there yet — currently all `canonical.*` data in any environment is either testcontainers fixture data (CI), local seed (`make aria-as-brain-seed`), or absent (staging/prod).

## What this runbook intentionally does NOT cover

- **Pre-existing `services/orchestration/migrations/*.sql`** — those are part of ARIA's production substrate and have their own implicit invariants (the embedding pipeline relies on them). Not in scope here.
- **Future canonical migrations** — when the first real-data migration lands (e.g., a backfill or a column rename on a non-empty table), this runbook needs an explicit per-migration impact + a more careful rollback playbook for that file.
- **PG version upgrade** — orthogonal concern; RDS minor-version bumps handled by AWS.

## References

- Migration runner: `scripts/migrate.py`
- Migration image: `scripts/Dockerfile.migrate`
- Deploy job: `.github/workflows/deploy.yml § migrate`
- Local make target: `make db-migrate-canonical`
- Engineering spec: [[services/plans/aria-as-brain/engineering/canonical-store]]
- Architecture: [[services/plans/aria-as-brain/engineering/architecture#Migration discipline]]
