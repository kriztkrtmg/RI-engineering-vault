---
title: ARIA-as-Brain — Ingestion
owner: parakram
updated: 2026-05-18
---

# Ingestion

How source-system data flows into the canonical store.

## Per-source strategy

| Source | Phase | Strategy |
|---|---|---|
| Salesforce | A | **Hybrid**: ~10 hot-set CDC events + Bulk API 2.0 5-min poll + 15-min Bulk reconciler |
| AgencyHeight-Platform | B | In-process `@TransactionalEventListener` adapter publishes to canonical event backbone after each transaction commit |
| AgencyHeight-legacy | B | Bridge from its existing internal event bus directly onto canonical backbone (throwaway code by design) |
| Cosmos | — | **Removed.** Cosmos deprecated 2026-05-07; no live data; no migration |

Phase A is **Salesforce-only** per ADR-021 pilot scope.

## Salesforce hybrid pattern

SF has three independent API budgets:

| Budget | Cap | Behavior |
|---|---|---|
| REST/SOAP API | 300K calls/day | every API call counts |
| **Bulk API 2.0** | **150M records/day separate budget** | counts in record-volume, not calls |
| CDC + Platform Events delivery | **25K/day combined cap** | every event × every subscriber |
| Concurrent CometD / Pub-Sub subscribers | 1,000 max | irrelevant at our scale |

The 25K/day cap is binding only if every change rides individual CDC events. **Hybrid avoids it.**

### Pattern A — CDC for the hot set (Phase A)

Subscribe to CDC for 6 SObject types where vendor agents or AI Receptionist need sub-minute reactions:

| SObject | CDC event types | Canonical event | Volume estimate |
|---|---|---|---|
| `VRNA__Policy__c` | bound / cancelled / lapsed | `policy.bound.v1`, `policy.cancelled.v1`, `policy.lapsed.v1` | ~50/day |
| `VRNA__Change_Request_Endorsement__c` | applied | `endorsement.applied.v1` | ~20/day |
| `VRNA__Quote__c` | received | `quote.received.v1` | ~200/day |
| `Account` | merged | `account.merged.v1` | <5/day |

Total ~275 events/day in Phase A. Well under 25K cap with margin.

**Phase B adds 4 more** CDC types (Phase B aggregate enablement): `claim.fnol_filed.v1`, `quote.bound.v1`, `policy.renewed.v1`, `endorsement.requested.v1`. Estimated additional ~150/day. Cumulative ~425/day. Still well under cap.

### Pattern B — Bulk API 2.0 puller (5-min cadence)

For everything not in the hot set:

```
sf-canonical-bridge (every 5 min):
  for each tracked SObject:
    SOQL: SELECT Fields(All) FROM <SObject>
          WHERE LastModifiedDate > :last_checkpoint
            AND LastModifiedDate <= :now
          LIMIT 10000
    for each record:
      publish canonical envelope to MSK
    update checkpoint = :now
```

Counts against Bulk budget (150M records/day) — effectively unlimited at our scale. Latency: 5–15 minutes.

### Pattern C — 15-min Bulk reconciler

Cheap drift repair. Queries `LastModifiedDate > (NOW - 1h)` and verifies all changes flowed through CDC + 5-min puller. Any miss → publish canonical event with `is_replay = true` flag.

### Cost gate G2 (end Phase A M2)

Measure real CDC event volume in pre-prod. If hot-set CDC trends past 20K/day, narrow hot set further (move borderline events to batched-PE) before procuring an add-on license.

## Canonical event envelope

Every event published to MSK has the same envelope:

```json
{
  "event_id": "uuid-v4",
  "event_type": "policy.bound.v1",
  "subject": {
    "aggregate_type": "canonical.policy",
    "aggregate_id": "uuid",
    "agency_id": "uuid",
    "wholesaler_id": "renegade"
  },
  "source": {
    "system": "salesforce",
    "source_id": "VRNA__Policy__c:a0X...",
    "occurred_at": "2026-08-15T14:32:01Z",
    "ingested_at": "2026-08-15T14:32:03Z"
  },
  "trace_id": "X-Ray-segment-id",
  "is_replay": false,
  "payload": { ... }   // either wire-schema-conformant or per-aggregate
}
```

Topic naming: `<domain>.<aggregate>` per `canonical-events-v0.md`. Partition key: `aggregate_id`.

Retention: 7 days hot in MSK; daily S3 + Parquet archive (queryable via Athena / DuckDB) for replay beyond 7 days.

## sf-canonical-bridge service

New module under `aria/services/sf-canonical-bridge/`. Responsibilities:

- **CDC subscription** via Pub/Sub API (Salesforce's gRPC-based event API, successor to CometD).
- **Bulk API 2.0 polling** on a 5-min cron.
- **Reconciliation** on a 15-min cron.
- **Field mapping** from VRNA SObject shape → canonical event payload (uses generated client from `aria/libs/renegade-domain/clients/`).
- **Idempotency at producer**: events carry `event_id` UUID; duplicates from CDC + Bulk overlap deduplicate at the projector.
- **Publish to MSK** with `event_id` as message key for dedup + `aggregate_id` as partition key.

Tech: Go service (matches existing ARIA SF webhook listener stack). Confluent Kafka client. Confluent Salesforce Pub/Sub API client.

## aria-projector service

New module under `aria/services/aria-projector/`. Responsibilities:

- **Consume from MSK** with consumer group `aria-projector`. Per-partition single consumer for ordering guarantee.
- **Idempotency**: maintain `canonical.processed_events(event_id, processed_at)` with TTL=7d. If event_id already present, skip.
- **Version-monotonic upsert** into canonical head:
  ```sql
  INSERT INTO canonical.policy (...) VALUES (...)
  ON CONFLICT (aggregate_id) DO UPDATE
  SET ...,
      version = EXCLUDED.version,
      known_at = EXCLUDED.known_at
  WHERE canonical.policy.version < EXCLUDED.version;
  ```
- **Append to history**:
  ```sql
  INSERT INTO canonical.policy_history (...) VALUES (...)
  ON CONFLICT (aggregate_id, version) DO NOTHING;
  ```
- **Fan-out**: one canonical event can write to multiple aggregates. `policy.bound.v1` writes to `canonical.submission`, `canonical.account`, `canonical.contact[]`, `canonical.policy`, `canonical.quote[]`, `canonical.coverage[]`.
- **Schema evolution**: new optional wire fields land in `metadata JSONB`. Promote to typed column when usage warrants (additive migration; no projector downtime).
- **Trace**: every projection logs `trace_id` so the X-Ray graph shows source → MSK → projector → canonical row.

Tech: Python service (FastAPI worker pattern or pure asyncio consumer). Confluent Kafka client. SQLAlchemy or psycopg3 for Postgres.

## Replay

`aria-replay --from-offset <N>` or `--from-timestamp <T>`:
- Reads MSK from offset/timestamp.
- Projector consumes as normal; idempotency table absorbs already-processed events.
- History table absorbs reapplied versions via `UNIQUE(aggregate_id, version)`.

`aria-replay --from-archive <S3-path>`:
- Reads from S3 + Parquet archive (older than MSK 7d retention).
- Publishes back to MSK with `is_replay = true`.
- Projector consumes as normal.

## Idempotency contract summary

| Stage | Mechanism |
|---|---|
| SF → bridge | source LastModifiedDate checkpoint per SObject; CDC + Bulk overlap intentional |
| Bridge → MSK | `event_id` UUID; MSK message key |
| MSK → projector | consumer group offset; per-partition ordering |
| Projector → canonical | `canonical.processed_events` dedup table (TTL=7d); version-monotonic upsert + history `(aggregate_id, version)` unique |

## Freshness SLOs (locked 2026-05-18, P0-007)

| Path | p95 latency target |
|---|---|
| SF CDC hot-set → canonical row visible | <10s |
| SF Bulk long-tail → canonical row visible | <8 minutes |
| MSK → projector → canonical row | <2s |
| Canonical row → SSE delivered to subscriber | <1s |

## Projection-correctness audit

Scheduled job every 15 minutes:
1. Sample N (50) aggregates at random.
2. Recompute from S3 archive (replay events for that aggregate_id).
3. Compare to canonical head row.
4. Alert if drift > 0.1%.

Job writes to `agent.eval_run` with `agent_kind = 'projection_audit'`.

## References

- [[services/plans/aria-as-brain/engineering/architecture|architecture.md §SF capacity]]
- [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] — payload shapes
- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md]] — destination schema
- [[services/plans/aria-as-brain/engineering/field-mappings/vrna-policy|field-mappings/vrna-policy.md]] — SF field describes
