---
title: ADR-008 Renegade Helix — Persistence Backend (Hybrid Mongo + Postgres)
status: proposed
date: 2026-05-05
deciders:
supersedes:
superseded_by:
tags: [adr, renegade-helix, persistence, mongodb, postgres, architecture]
---

# ADR-008: Renegade Helix — Persistence Backend (Hybrid Mongo + Postgres)

## ADR-007 Cascade Compliance

This ADR is downstream of [[adrs/adr-007-renegade-platform-vision]]. Before the design, three
platform principles are addressed directly:

- **P5 (Event-Driven Coupling)**: Helix completing a job publishes a canonical `helix.job.completed.v1`
  event to the platform event bus. Downstream substrates (ARIA projection, Salesforce sync) react to
  that event — they are not called by Helix. The `JobQueue` protocol is the publication point; no
  direct cross-service calls originate from the job runner.
- **P9 (Reversibility at Every Layer)**: The `WorkflowStore` and `JobQueue` protocol seams are the
  reversibility levers. The MongoDB implementation and the Postgres implementation are both hidden
  behind stable Python protocols. Swapping either backing store is a one-file change with no caller
  impact.
- **P3 (Decision Trace Non-Delegable)**: Helix's `jobs` table is **operational state** — which job
  is running, which step it is on, whether it succeeded. It is not the Renegade decision-trace store.
  The authoritative decision trace (agent recommendations, AM accept/edit/reject, outcomes) lives in
  the ARIA Postgres substrate per ADR-004. These are separate concerns; do not conflate them.

---

## 1. Context

### What Renegade Helix Stores

Helix is the carrier portal RPA service. Given a carrier and a policy number, it logs into the
carrier portal, navigates to the relevant section, and returns the requested document (dec page,
cancellation letter, endorsement) to the caller. The service has two distinct persistence concerns:

**Workflow definitions** — the proven Playwright action sequences for each `(carrier, flow_type)`
pair. After the first successful portal run, the full action sequence is templatized (credentials
and policy numbers replaced with `{placeholders}`) and persisted so subsequent requests replay
without LLM calls. If the portal UI changes, AI repair kicks in from the failing step and overwrites
the stored sequence on success. Prefix borrowing across flow types (e.g., login steps shared between
`cancellation` and `declarations` for the same carrier) is a first-class feature. The data shape
here is inherently hierarchical: one document per carrier, nested map of flow types to versioned
step arrays, with a `success_count` advisory counter.

**Job state machine** — the lifecycle of an in-flight or completed portal automation job: queued →
claimed → running → success/failure. At scale (hundreds of concurrent jobs), multiple Helix
workers race to claim jobs. This concern is relational and transactional: atomic claim semantics,
idempotency keys, state transitions with constraints, and a `AWAITING_CONFIRMATION` gate for MFA
flows where a second caller must supply a code before the job can continue.

### Current Persistence: S3 JSON via `core/carrier_config.py`

Today there is no database. Workflow definitions are stored as one JSON file per carrier in S3
(production) or `carrier_configs/<carrier>.json` (local). The `success_count` field is incremented
by a read-modify-write cycle with no locking — concurrent saves silently lose increments. There is
no job queue at all; callers block synchronously on `agent.run()`. There is no versioning of workflow
definitions, no idempotency on saves, and no concurrent-write protection.

This is adequate at one-carrier-at-a-time exploration scale. It does not hold at production scale.

### Target Scale

- 50–200 carrier portals, each with 3–8 distinct flow types (declarations, cancellation, endorsement,
  certificate, quoting, etc.)
- 20–40 task families (document-fetch, cancellation-bot, credential-validation, and future types)
- Hundreds of concurrent jobs across all carriers (single Render instance today; horizontal scaling
  expected)
- Mix of fast read-heavy flows (document fetch: ~5–30 seconds per run, high replay hit rate) and
  slower write/transactional flows (endorsement, quoting: may require confirmation gates, retry
  cycles, human-in-the-loop escalation per P8)

### Why the Two Concerns Have Different Fit Profiles

| Property | Workflow Store | Job Queue |
|---|---|---|
| Data shape | Hierarchical JSON; nested arrays of step objects | Flat rows; status, timestamps, FK to carrier |
| Schema evolution | Frequent — new step action types, new carrier-specific fields, new prefix structures | Stable — job lifecycle columns don't change often |
| Write pattern | Infrequent, high-value (one write per successful AI discovery run) | High-frequency (one write per state transition, multiple per job) |
| Read pattern | One carrier doc per request; high cache hit rate after warmup | Point lookups by `job_id`; range scans for monitoring |
| Contention concern | Low — one writer per carrier at a time (serialized by `BrowserAgent`) | High — N workers racing to claim the next available job |
| Atomicity need | Optimistic — last-proven-sequence wins is acceptable | Strict — double-claim of a job is a production incident |
| Versioning | Candidate versions needed before promotion to replay path | N/A |
| Query pattern | Lookup by `(carrier, flow_type)` | Lookup by `job_id`; `SELECT ... WHERE status = 'queued'` |

Document databases (MongoDB) excel at the left column. Relational databases (Postgres) excel at the
right column. Choosing one store for both concerns forces compromises in one direction or the other.

### Ops Symmetry — The Assumption That Changed

The prior recommendation (All-Mongo) was made under the assumption that adding Postgres would
introduce a net-new infrastructure and operational tax — a second database engine requiring separate
expertise, on-call procedures, and backup/restore validation. That assumption was incorrect.
**Postgres is existing supported infrastructure at Renegade** (ARIA substrate, AH-Platform, ADR-004
canonical read store, decision-trace store all run on Postgres). The ops asymmetry argument is gone.
With both stores already operational, the decision reverts to pure technical fit.

---

## 2. Decision

Helix adopts a **hybrid persistence model**: MongoDB Atlas for the workflow store;
Postgres for the job queue and write-flow state machine. Both stores are accessed exclusively
through explicit protocol seams (`WorkflowStore` and `JobQueue`). Cross-store coupling is limited
to one async, idempotent operation: on job success, Postgres increments a denormalized
`success_count` in MongoDB via `$inc`. No other cross-store writes exist.

```
                          ┌─────────────────────────────────────┐
                          │         Helix Worker Process         │
                          │                                      │
  ┌───────────┐  acquire  │  ┌──────────┐   ┌────────────────┐  │
  │ BrowserPool│◄─────────┤  │ JobRunner│──►│ WorkflowStore  │  │
  └───────────┘           │  │          │   │  (protocol)    │  │
                          │  │          │   └───────┬────────┘  │
                          │  │          │           │ impl       │
                          │  │          │   ┌───────▼────────┐  │
                          │  │          │   │  MongoWorkflow  │  │
                          │  │          │   │  StoreImpl     │  │   ┌──────────────────┐
                          │  │          │   └───────────────┘  │   │  MongoDB Atlas    │
                          │  │          │     carriers coll.    │──►│  (workflow store) │
                          │  │          │     flow_versions coll│   └──────────────────┘
                          │  │          │                       │
                          │  │          │   ┌────────────────┐  │
                          │  │          │──►│  JobQueue       │  │
                          │  └──────────┘   │  (protocol)    │  │
                          │                 └───────┬────────┘  │
                          │                         │ impl       │
                          │                 ┌───────▼────────┐  │
                          │                 │  PgJobQueue     │  │   ┌──────────────────┐
                          │                 │  Impl          │──►│  Postgres           │
                          │                 └───────────────┘  │   │  (job queue +     │
                          │                   helix.jobs table  │   │   state machine)  │
                          │                                      │   └──────────────────┘
                          │        async bridge (on success):    │
                          │        Postgres → $inc success_count │
                          │        in MongoDB (idempotent,       │
                          │        best-effort, monitored)       │
                          └─────────────────────────────────────┘
                                           │
                                  on helix.job.completed.v1
                                           │
                                   ┌───────▼──────────┐
                                   │  Platform Event   │
                                   │  Bus (P5)         │
                                   └───────────────────┘
```

---

## 3. Alternatives Considered

### Option A — All MongoDB

Use a single MongoDB Atlas cluster for both workflow definitions and the job queue.

**Pros:**
- Single database engine; one operational target; simpler connection management.
- Document model accommodates both concerns without translation.
- MongoDB change streams could replace `LISTEN/NOTIFY` for job claim notifications.
- Was the prior recommendation — team may already have evaluated Atlas tier sizing.

**Cons:**
- MongoDB lacks native `SELECT ... FOR UPDATE SKIP LOCKED` semantics. Simulating an
  atomic job claim requires either a `findAndModify` with a `status` filter (workable, but
  contention at scale degrades to polling loops) or an external distributed lock (Redlock or
  similar), which is net-new complexity.
- Unique-constraint idempotency keys for job deduplication are possible in Mongo (unique
  index on `idempotency_key`) but lack the row-level locking semantics that make Postgres
  constraints truly atomic under concurrent insert.
- `AWAITING_CONFIRMATION` state machine transitions (needed for MFA confirmation gates) are
  cleanest expressed as constrained state transitions in SQL; in Mongo they require application-level
  enforcement.
- Multi-document transactions exist in Mongo (since 4.0) but are heavier than row-level locking
  for the job-claim pattern and are a common source of performance surprises.

**Why not:** The ops asymmetry argument (one engine is simpler) disappears because Postgres is
already supported infrastructure. All-Mongo forces sub-optimal patterns onto the job queue concern
for no operational gain. This was the prior recommendation under the (incorrect) assumption that
Postgres was net-new infrastructure tax.

---

### Option B — Hybrid (MongoDB + Postgres) — **This Decision**

Detailed above. Each store does what it is best at; both behind protocol seams.

**Pros:**
- Best technical fit for each concern.
- Protocol seams give reversibility per P9.
- Postgres `SKIP LOCKED` is purpose-built for job queue claim semantics — no workarounds.
- Mongo natural document model for workflow definitions — no ORM impedance mismatch,
  schema evolution is additive without migrations.
- Both engines are existing supported infrastructure.

**Cons:**
- Two backing stores to operate, monitor, and back up (mitigated: both already exist in platform).
- Cross-store `success_count` bridge adds async coupling (mitigated: idempotent, best-effort,
  monitored; `success_count` is advisory only — replay correctness does not depend on it).
- Integration tests must spin up both stores (Docker Compose covers this).
- Engineers need familiarity with both engines (mitigated: both are already in use at Renegade).

---

### Option C — All Postgres

Use Postgres for both workflow definitions and the job queue. Workflow definitions stored as JSONB
columns in a `carrier_flows` table.

**Pros:**
- Single engine.
- JSONB provides decent document storage with GIN indexing.
- Schema migrations (Alembic) apply uniformly to both concerns.
- Strong consistency across all writes — no async bridge needed.

**Cons:**
- JSONB is a second-class citizen compared to Mongo's native document model. Deep nesting,
  array operations, and partial updates on the `proven_steps` array are awkward in JSONB;
  `jsonb_set` for nested array element updates is verbose and fragile.
- Schema evolution on the JSONB payload is un-enforced — same structural freedom as Mongo
  but without Mongo's first-class document tooling (schema validation, projection operators,
  `$addFields`, `$mergeObjects`).
- Every workflow read/write pays relational row overhead and WAL entries for what is essentially
  a blob store.
- Prefix-borrowing queries (find the most battle-tested flow for carrier X across all flow types)
  require JSONB array traversal, which is non-trivial and does not index well.
- The `proven_steps` arrays can be large (50–200 action objects per flow); storing and updating
  them in JSONB rows creates wide rows and bloated WAL.

**Why not:** All-Postgres provides a single engine but at the cost of forcing a document workload
into a relational engine. The JSONB workarounds accumulate into a maintenance burden that grows
with carrier count and flow complexity. The reversibility argument for Postgres-as-workflow-store
is weaker than for Mongo because the migration path away from JSONB is harder than the migration
path away from a clean Mongo collection.

---

### Summary Fit Matrix

| Criterion | All-Mongo | Hybrid (chosen) | All-Postgres |
|---|---|---|---|
| Job claim atomicity | Workaround needed | Native (`SKIP LOCKED`) | Native |
| Idempotency constraint | Possible, lighter | Native (unique index + constraint) | Native |
| State machine transitions | App-enforced | DB-enforced | DB-enforced |
| Workflow doc storage | Natural fit | Natural fit (Mongo) | Workable (JSONB) |
| Schema evolution (workflow) | First-class | First-class | Un-enforced |
| Prefix-borrowing queries | `$max` + aggregation | `$max` + aggregation | JSONB traversal (poor) |
| Ops complexity | Single engine | Two (both existing) | Single engine |
| Reversibility (P9) | Protocol seam | Protocol seam (both) | Protocol seam |
| ADR-007 P5 compliance | Yes | Yes | Yes |

---

## 4. Consequences

### What Becomes Easier

- **Concurrent job safety**: Workers can claim jobs with `SELECT ... FOR UPDATE SKIP LOCKED`
  — no race condition, no double-execution, no application-level locking library.
- **MFA confirmation gates**: `AWAITING_CONFIRMATION` → `RUNNING` transition is a constrained
  SQL `UPDATE WHERE status = 'AWAITING_CONFIRMATION'` — impossible to enter from a terminal
  state, impossible to be applied twice.
- **Workflow schema evolution**: Adding a new step action type (e.g., `drag_and_drop`) or a new
  carrier-specific field to a step object requires no migration — add the field to the document and
  update the reader. The Mongo collection validates schema via JSON Schema at the collection level,
  not at the application level.
- **Prefix borrowing at scale**: The `$max` aggregation over `success_count` across a carrier's
  flow documents is a first-class MongoDB aggregation pipeline operation with a compound index.
- **Versioned candidate promotion**: Flow versions can be stored as a subdocument array with a
  `status: candidate | active | retired` field, enabling shadow-testing a new action sequence
  before retiring the proven one — impossible with the current single-JSON-file model.
- **Job observability**: Postgres `helix.jobs` enables standard SQL dashboards, `pg_stat_activity`
  monitoring, and audit queries (show all jobs for carrier X in the last 30 days) without
  application-layer aggregation.

### What Becomes Harder

- **Local dev setup**: developers need both a Mongo instance and a Postgres instance running.
  Docker Compose with both services is the mitigation; this is a one-time setup cost.
- **Integration test infra**: test suite must spin up both stores. `pytest` fixtures with
  `mongomock` or `pymongo` + `testcontainers-python` for Mongo; `testcontainers-python` for
  Postgres. Both patterns exist in the Python ecosystem.
- **Cross-store `success_count` bridge**: the async increment must be monitored; a persistent
  failure silently lets `success_count` diverge from reality. Since `success_count` is advisory
  (it drives prefix-borrowing selection, not correctness), divergence degrades quality rather than
  causing failures — but it must be detected.
- **Operational runbooks**: on-call must understand both stores. Mitigated by the fact that
  both are already platform-supported with existing runbooks.

### Follow-up Work This Creates

- Define `WorkflowStore` and `JobQueue` Python protocols (see Section 5).
- Write Alembic migration for `helix.jobs` table (or a Helix-owned schema in the existing
  platform Postgres instance — see Open Question OQ-5).
- Write MongoDB Atlas collection setup (JSON Schema validator, indexes) as code
  (PyMongo `create_collection` with `validator=...`).
- Migrate existing S3 JSON files to MongoDB on first deploy (one-time script, idempotent).
- Instrument the `success_count` async bridge with a Prometheus counter and alert on
  sustained failure rate > 1%.
- Add pytest integration test fixtures for both stores.
- No migration timeline in this ADR — that is an implementation plan, authored separately.

### Blast Radius If We're Wrong

**If Mongo proves wrong for the workflow store:** The `WorkflowStore` protocol seam means the
migration is replacing one implementation class. The S3 JSON backend already exists as a proven
fallback. Moving data from Mongo to S3 JSON or to Postgres JSONB is a batch export script.

**If Postgres proves wrong for the job queue:** The `JobQueue` protocol seam means the migration
is replacing one implementation class. All-Mongo job queue (using `findAndModify`) becomes the
fallback without changing callers.

**If the hybrid approach proves operationally burdensome:** Both stores are platform-supported.
The hybrid is the harder direction to retreat from (two implementations to delete), but the
protocol seams ensure callers are insulated from the change. The migration path back to All-Mongo
or All-Postgres is a two-sprint effort, not a quarter.

---

## 5. Design Implications

### 5.1 Protocol Seams

The two protocols must be defined and stable before any implementation work begins. Callers
(`JobRunner`, `BrowserAgent`, task routers) depend on the protocols, not the implementations.

```python
# core/protocols.py

from typing import Protocol, Optional
from dataclasses import dataclass
from datetime import datetime

# ── WorkflowStore ──────────────────────────────────────────────────────────────

class WorkflowStore(Protocol):
    async def load_flow(
        self, carrier: str, flow_type: str
    ) -> Optional[dict]: ...

    async def save_flow(
        self,
        carrier: str,
        url: str,
        flow_type: str,
        instructions: list[str],
        proven_steps: list[dict],
        fmt_vars: dict,
    ) -> None: ...

    async def load_navigation_prefix(
        self, carrier: str
    ) -> Optional[list[dict]]: ...

    async def promote_candidate(
        self, carrier: str, flow_type: str, candidate_id: str
    ) -> None: ...


# ── JobQueue ───────────────────────────────────────────────────────────────────

@dataclass
class JobRecord:
    job_id: str
    carrier: str
    flow_type: str
    policy_number: str
    status: str                   # QUEUED | CLAIMED | RUNNING | AWAITING_CONFIRMATION
                                  #   | SUCCESS | FAILED | CANCELLED
    idempotency_key: str
    created_at: datetime
    claimed_at: Optional[datetime]
    completed_at: Optional[datetime]
    result_payload: Optional[dict]
    error_detail: Optional[str]
    worker_id: Optional[str]

class JobQueue(Protocol):
    async def enqueue(
        self, carrier: str, flow_type: str, policy_number: str,
        idempotency_key: str, payload: dict
    ) -> str: ...             # returns job_id

    async def claim_next(self, worker_id: str) -> Optional[JobRecord]: ...

    async def transition(
        self, job_id: str, from_status: str, to_status: str,
        result_payload: Optional[dict] = None,
        error_detail: Optional[str] = None,
    ) -> bool: ...            # False if transition was not valid (already in terminal state)

    async def supply_confirmation(
        self, job_id: str, confirmation_code: str
    ) -> bool: ...

    async def get(self, job_id: str) -> Optional[JobRecord]: ...
```

### 5.2 MongoDB Collection Shape

Two collections in a `helix` database.

**`carriers` collection** — one document per carrier, metadata only (no step data here):

```json
{
  "_id": "universalpc",
  "portal_url": "https://www.atlasbridge.com",
  "active_flow_types": ["cancellation", "declarations", "endorsement"],
  "created_at": "2026-05-05T00:00:00Z",
  "updated_at": "2026-05-05T00:00:00Z"
}
```

**`flow_versions` collection** — one document per `(carrier, flow_type, version)`:

```json
{
  "_id": "universalpc::cancellation::v7",
  "carrier": "universalpc",
  "flow_type": "cancellation",
  "version": 7,
  "status": "active",
  "instructions": ["..."],
  "proven_steps": [
    {
      "instruction": "Enter policy {policy_number}",
      "actions": [{"action": "fill", "selector": "#policy", "value": "{policy_number}"}]
    }
  ],
  "success_count": 14,
  "last_success_at": "2026-05-04T18:22:00Z",
  "created_at": "2026-04-10T14:00:00Z",
  "promoted_from_candidate_at": "2026-04-10T15:00:00Z"
}
```

**Indexes:**

```python
# Compound index for the primary lookup (carrier + flow_type, active only)
flow_versions.create_index(
    [("carrier", 1), ("flow_type", 1), ("status", 1)],
    name="carrier_flowtype_status"
)

# Index for prefix-borrowing aggregation (max success_count across active flows for a carrier)
flow_versions.create_index(
    [("carrier", 1), ("status", 1), ("success_count", -1)],
    name="carrier_status_successcount"
)
```

### 5.3 Postgres Job Table

```sql
CREATE SCHEMA IF NOT EXISTS helix;

CREATE TYPE helix.job_status AS ENUM (
    'QUEUED', 'CLAIMED', 'RUNNING', 'AWAITING_CONFIRMATION',
    'SUCCESS', 'FAILED', 'CANCELLED'
);

CREATE TABLE helix.jobs (
    job_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    carrier           TEXT NOT NULL,
    flow_type         TEXT NOT NULL,
    policy_number     TEXT NOT NULL,
    status            helix.job_status NOT NULL DEFAULT 'QUEUED',
    idempotency_key   TEXT NOT NULL,
    worker_id         TEXT,
    input_payload     JSONB NOT NULL DEFAULT '{}',
    result_payload    JSONB,
    error_detail      TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    claimed_at        TIMESTAMPTZ,
    completed_at      TIMESTAMPTZ,
    expires_at        TIMESTAMPTZ
);

-- Idempotency: prevent duplicate enqueue for the same logical request
CREATE UNIQUE INDEX jobs_idempotency_key_idx
    ON helix.jobs (idempotency_key);

-- Job claim: only unclaimed QUEUED rows; oldest first
CREATE INDEX jobs_claim_idx
    ON helix.jobs (created_at ASC)
    WHERE status = 'QUEUED';

-- Monitoring and audit queries
CREATE INDEX jobs_carrier_status_idx
    ON helix.jobs (carrier, status, created_at DESC);
```

**Atomic claim query** (Python `asyncpg` / `psycopg`):

```sql
UPDATE helix.jobs
SET    status = 'CLAIMED',
       claimed_at = now(),
       worker_id = $1
WHERE  job_id = (
    SELECT job_id
    FROM   helix.jobs
    WHERE  status = 'QUEUED'
    ORDER  BY created_at ASC
    LIMIT  1
    FOR UPDATE SKIP LOCKED
)
RETURNING *;
```

This returns exactly one row (or zero rows if the queue is empty). No two workers can claim the
same job, and a locked row is skipped atomically rather than blocked on — critical for
horizontal scale.

### 5.4 Async Bridge — `success_count` Increment

After a job transitions to `SUCCESS` in Postgres, a background task issues an idempotent
`$inc` to MongoDB:

```python
async def _increment_success_count(
    carrier: str, flow_type: str, version: int, job_id: str
) -> None:
    """
    Best-effort, idempotent increment of success_count in MongoDB.
    Uses the job_id as an idempotency guard (custom field on the document)
    to ensure a retry does not double-count.
    """
    await flow_versions_collection.update_one(
        {
            "carrier": carrier,
            "flow_type": flow_type,
            "version": version,
            "status": "active",
            "counted_job_ids": {"$ne": job_id},
        },
        {
            "$inc": {"success_count": 1},
            "$push": {"counted_job_ids": job_id},
            "$set": {"last_success_at": datetime.now(timezone.utc)},
        },
    )
```

`counted_job_ids` is a bounded set; cap it at 1000 entries with a `$slice` modifier to prevent
unbounded growth on long-lived flow documents.

**Retry semantics:** The bridge is called via `asyncio.create_task`. On failure, it retries with
exponential back-off (3 attempts, 1s / 2s / 4s). On persistent failure it emits a structured log
entry and increments a `helix_success_count_bridge_failures_total` Prometheus counter. Monitoring
alert fires if this counter grows by more than 5 in a 10-minute window. Since `success_count` is
advisory (affects prefix-borrowing quality, not job correctness), failures degrade intelligence
without breaking operations.

### 5.5 TTL and Retention

| Record type | Active retention | Tombstone | Cleanup mechanism |
|---|---|---|---|
| `helix.jobs` — terminal states (SUCCESS, FAILED, CANCELLED) | 30 days | 90 days (`expires_at` column) | Nightly `DELETE WHERE expires_at < now()` |
| `helix.jobs` — idempotency window | 90 days | Hard delete after tombstone | Same nightly job |
| `flow_versions` — `retired` status | Indefinite (small volume) | Manual archival per carrier offboarding | Operator-triggered |
| `flow_versions` — `active` / `candidate` | Indefinite | N/A | Never auto-deleted |

The 30-day active window is sufficient for operational dashboards. The 90-day idempotency tombstone
ensures that a caller who retries a job after 29 days (e.g., a scheduled batch that was delayed)
gets a deterministic response rather than triggering a new run. Jobs older than 90 days are safe
to hard-delete.

---

## 6. Open Questions

The following questions must be answered by the engineering team before this ADR moves from
`proposed` to `accepted`. Each open question has an owner (to be assigned) and a deadline tied to
the implementation plan.

---

**OQ-1: Nightly batch peak throughput**

> What is the expected peak job submission rate during nightly batch windows (e.g., renewal
> document fetch runs, overnight endorsement syncs)? Specifically: jobs/minute at peak, and
> expected p95 job duration.

**Why it matters:** This determines whether a single Postgres `helix.jobs` table with a
`SKIP LOCKED` claim pattern is sufficient, or whether a dedicated job queue service (Celery,
Temporal, or similar) is warranted. At < 500 jobs/minute with < 5-minute p95 duration, the
Postgres queue pattern scales comfortably. At > 2000 jobs/minute sustained, a purpose-built
queue system should be evaluated.

**Status:** OPEN — pending engineering input

**Answer:** < 500 

---

**OQ-2: `AWAITING_CONFIRMATION` — push or poll?**

> For MFA confirmation-gate flows, how does the caller (king-kong gateway, or the human operator)
> supply the confirmation code? Option A: the original HTTP call blocks (long-poll, up to 90s
> timeout) and the code is supplied via a second `POST /jobs/{job_id}/confirm` endpoint that
> transitions the job to `RUNNING`. Option B: the original call returns a `202 Accepted` with a
> `job_id`, and the caller polls `GET /jobs/{job_id}` until terminal state. Option C: Postgres
> `LISTEN/NOTIFY` on the jobs table drives a push notification to a connected worker.

**Why it matters:** Option A is simplest but ties up an HTTP connection and a browser instance
for the full MFA wait window. Option B is correct at scale but requires callers to implement
polling or webhook registration. Option C is elegant but requires king-kong (or the caller) to
maintain a persistent connection or use a notification bus. The `JobQueue.supply_confirmation`
protocol method above is agnostic to the delivery mechanism — this question decides the transport
contract exposed via the FastAPI router.

**Status:** OPEN — pending engineering input

**Answer:**

---

**OQ-3: Cross-carrier query requirements**

> Do any current or planned features require querying workflow state *across* carriers? For
> example: "show all carriers where `cancellation` flow has `success_count < 3`" (for
> reliability monitoring), or "find the three most reliable carriers for `declarations` retrieval"
> (for load-balancing future requests). These queries are trivially expressible in MongoDB
> aggregation pipelines or SQL joins.

**Why it matters:** If cross-carrier queries are needed for operational dashboards or intelligent
routing, the MongoDB `flow_versions` collection must have the `carrier_status_successcount` index
and the aggregation pipeline must be designed upfront. If queries are always single-carrier
point lookups, the index design can be simplified and the aggregation pipeline deferred.

**Status:** OPEN — pending engineering input

**Answer:** NO 

---

**OQ-4: Existing async task infrastructure**

> Does Renegade already run Celery, Temporal, Kafka consumers, or any other async task
> infrastructure that Helix could enqueue jobs into rather than owning its own Postgres job queue?
> Specifically: does king-kong or any platform service publish job requests to MSK (per ADR-004's
> canonical event bus), and could Helix be a consumer of that topic?

**Why it matters:** If MSK already carries job requests to Helix-like services, a Postgres job
queue inside Helix is redundant — Helix becomes a consumer of a canonical `helix.job.requested.v1`
topic, and the Postgres table becomes a local status-tracking store only (not a queue). This would
simplify the `JobQueue` protocol significantly and align with P5 more naturally. If no such
infrastructure exists, the Postgres queue is the right pragmatic choice.

**Status:** OPEN — pending engineering input

**Answer:** There is KAFKA available as infra and could be considered for implementation

---

**OQ-5: Postgres instance ownership and sizing**

> Should `helix.jobs` live in the same Postgres instance as ARIA's canonical read store (the
> existing platform Postgres per ADR-004), in a separate Helix-owned RDS instance, or in the
> existing AgencyHeight Postgres instance? Additionally: what RDS instance class is appropriate
> for the expected job volume (see OQ-1)?

**Why it matters:** Co-locating in the ARIA Postgres instance is operationally simple (no new
infra) but couples Helix's operational workload (high-frequency job status updates) to the ARIA
read store (used by agents for every recommendation query). A write-heavy job queue can degrade
ARIA read latency under load. A separate instance isolates blast radius but adds an infra target.
The answer to OQ-1 (job volume) materially affects this decision.

**Status:** OPEN — pending engineering input

**Answer:** Separate from ARIA

---

**OQ-6: Versioned candidate promotion model**

> The `flow_versions` schema supports `status: candidate | active | retired` to allow shadow-
> testing a newly AI-discovered action sequence before retiring the proven one. Should candidate
> promotion be: (A) automatic after N consecutive successes on the candidate, (B) manual via an
> operator API call, or (C) deferred — ship without candidate support initially and add it in a
> future iteration?

**Why it matters:** Option A adds complexity to the `WorkflowStore` implementation (a promotion
background task that monitors candidate success rates) but is the most powerful long-term pattern
for safe carrier UI change recovery. Option B is simpler but requires operator action after every
AI repair. Option C is the most pragmatic for the initial build but foregoes safe rollout of
repaired flows. The answer determines whether `promote_candidate` in the `WorkflowStore` protocol
needs to be implemented in the first iteration or can be a no-op stub.

**Status:** OPEN — pending engineering input

**Answer:**

---

**OQ-7: MongoDB Atlas tier sizing and network topology**

> What Atlas tier (M10, M20, M30) and cloud/region configuration is appropriate? Helix is
> deployed on Render (Docker, current region TBD). Atlas clusters must be in the same cloud
> provider and region as Render to avoid cross-provider egress latency and costs. Is Atlas
> already provisioned for any other Renegade service, or is this a new Atlas account?

**Why it matters:** If Atlas is net-new for Renegade, the ops setup cost (Atlas account,
network peering or VPC endpoint to Render, backup configuration, Atlas user management) is a
meaningful onboarding task. If Atlas is already in use, Helix can share the organization and
billing. M10 is sufficient for < 50 carriers at current scale; M20 provides comfortable headroom
for 200 carriers with index-heavy aggregation patterns. The tier decision also affects the Atlas
serverless vs. dedicated cluster choice (serverless has per-operation pricing that can be
surprising at batch-scale).

**Status:** OPEN — pending engineering input

**Answer:**

---

## 7. Status and Next Steps

**This ADR is `proposed`.** It moves to `accepted` when all seven open questions above have
recorded answers and the following conditions are met:

| Condition | Owner | Gate |
|---|---|---|
| OQ-1 answered (batch throughput) | Engineering lead | Required before schema finalization |
| OQ-2 answered (confirmation-gate transport) | Engineering lead + king-kong team | Required before `JobQueue` protocol is frozen |
| OQ-3 answered (cross-carrier queries) | Product + engineering | Required before MongoDB index design is finalized |
| OQ-4 answered (existing async infra) | Platform / infrastructure team | Required; may change `JobQueue` implementation significantly |
| OQ-5 answered (Postgres instance) | Infrastructure / DBA | Required before Alembic migration is written |
| OQ-6 answered (candidate promotion) | Engineering lead | Determines scope of first implementation sprint |
| OQ-7 answered (Atlas tier + topology) | Infrastructure / engineering | Required before any Atlas provisioning |
| ADR-007 P5 compliance confirmed | Architectural lead | Canonical event schema (`helix.job.completed.v1`) must be defined before implementation |
| Protocol signatures reviewed and frozen | Engineering lead | `WorkflowStore` and `JobQueue` protocols must be reviewed before implementation begins |

Once all open questions are answered, the deciders field in the frontmatter should be populated,
the status flipped to `accepted`, and a decisions-log entry appended below:

| Date | Decider(s) | Decision | Rationale |
|---|---|---|---|
| | | | |

---

## 8. References

- [[services/renegade-helix]] — service note; architecture diagram; security findings; current S3
  persistence model documented
- [[adrs/adr-007-renegade-platform-vision]] — platform principles P3, P5, P9 directly constrain
  this ADR; P5 governs the job-completion event; P9 mandates the protocol seams; P3 separates
  Helix operational state from the Renegade decision-trace store
- [[adrs/adr-004-canonical-domain-model]] — establishes ARIA Postgres as the platform's canonical
  read store and decision-trace substrate; relevant to OQ-5 (Postgres instance ownership) and P3
  (Helix `jobs` table is not a decision-trace store)
- `core/carrier_config.py` in `renegade-helix` — the current S3 JSON persistence implementation
  this ADR supersedes at the operational layer (the `WorkflowStore` protocol replaces its public
  API surface: `load_flow`, `save_flow`, `load_navigation_prefix`, `hydrate_flow`)
- MongoDB documentation: `findAndModify` vs. `$inc` atomicity guarantees; `$slice` modifier for
  bounded array growth
- Postgres documentation: `SELECT ... FOR UPDATE SKIP LOCKED` — job queue patterns; `LISTEN/NOTIFY`
  for confirmation-gate push (relevant to OQ-2)
