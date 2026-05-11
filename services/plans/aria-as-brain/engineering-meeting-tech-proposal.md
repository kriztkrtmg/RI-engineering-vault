---
title: ARIA-as-Brain — Engineering Meeting Tech Proposal
status: draft for engineering review
date: 2026-05-07
owner: parakram
tags: [proposal, aria, tech-stack, polyglot, engineering-meeting]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
  - "[[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]]"
---

# ARIA-as-Brain — Engineering Meeting Tech Proposal

> **For discussion at the upcoming engineering meeting.** Closes the *technical-choices* section of the master-plan's open-questions list. Decisions ratified here land back into the master plan and into ADR amendments. The architectural patterns themselves are locked elsewhere — this doc only debates tools.

## Source

Drafted from the `renegade:architect` agent's deliverable on 2026-05-07, in response to the user's question: *what could be the different canonical datastores as per different purposes of ARIA, pull once use multiple times model?*

## Meta-call: pull-once-use-multiple-times, staged adoption

Pull-once-use-multiple-times is the right model. Event backbone is source of truth; projections are disposable and purpose-built.

Staging is by **capability maturity and observed need**, not by team-size constraints. The unified-Postgres start in Phase A is about earning the right to add stores after we know the workload shape — not about FTE limits.

Phase-by-phase store inventory:

| Phase | Stores | Trigger to add the next |
|---|---|---|
| A (M1–M3) | Postgres (canonical + bi-temporal head/history + matviews + pgvector + decision-trace skeleton); MSK reused from AH team | — |
| B (M4–M6) | + dedicated columnar OLAP store *if* the Analytics Agent's drilldown / trend / time-travel workloads stress matview refresh windows | observed matview refresh > 15 min OR p95 analytics query > 3s |
| C (M7–M9) | + dedicated vector store *if* recall or scale demands | any vector index > 2M vectors or ANN recall < 80% → Qdrant |
| D (M10–M12) | + specialized event-store / OLAP for decision-trace at agent volume *if* gate G7 shows Postgres ceiling | hot-tier scan latency on 90M+ rows degrading eval-harness queries |

Polyglot adds are **conditional, observed, never scheduled.**

## Per-purpose datastore mapping (recommended picks)

| Read pattern | Phase A pick | Reason | Future trigger to specialize |
|---|---|---|---|
| Analytical (9 reports, NL→SQL, rollups) | Postgres + matviews (extended from today's 6) | Already in prod; 60K-policy corpus sits comfortably | ClickHouse / DuckDB-over-Parquet if matview refresh > 15 min OR analytics p95 > 3s |
| **Analytics Agent** (trends, drilldowns, time-travel, RAG-narrated insight) | Postgres matviews + bi-temporal history tables + RAG indexes from Phase B; agency-scope filter on every query | Same physical store as canonical; logical separation via tooling and scope claims | Split via logical replication to a read replica if Analytics Agent query volume contends with workflow-agent reads |
| Agentic joined reads (<50ms p50, bi-temporal) | Postgres bi-temporal head + history tables + composite index `(aggregate_id, known_until DESC, effective_at DESC)` | Established pattern; achievable budget at corpus size | Postgres handles long-term at this corpus |
| RAG / vector search | pgvector | Already in prod; <1M total vectors through Phase B; co-located with canonical reads; pgvector 0.7+ pushes scope predicates into HNSW traversal — critical for agency scoping | Qdrant if any index > 2M vectors or recall < 80% (Phase C trigger) |
| Decision-trace (append-heavy) | Postgres partitioned by month, hot 90d / warm 1y indexed-dropped, cold S3+Parquet | Native partition pruning; FK joins to decision/proposal/outcome stay relational | ClickHouse only at Phase D gate G7 if eval-harness joins start scanning hot tier |
| Event subscription / replay | AWS MSK (reuse AH cluster) | AH already operates it; canonical-events-v0 already recommends; zero new cluster | n/a |
| Time-travel | Bi-temporal Postgres (same as joined reads) | History tables make as-of an indexed seek, not an event replay | n/a |

## Pull-once-use-multiple-times topology

```
SOURCE SYSTEMS                            ADAPTERS publish canonical envelope
──────────────────                        (event_id, event_type, subject, payload)
  SF CDC (hot)            ──┐
  SF Bulk API (5-min)     ──┤             ┌──────────────────────────────┐
  AH-Platform @TxnEL      ──┼──► Adapters ─►  AWS MSK  (canonical bus)   │
  AH-Legacy Kafka         ──┘             │  topic: <domain>.<aggregate> │
                                          │  partition_key: aggregate_id │
                                          │  retention: 7d hot + S3 cold │
                                          └──────┬───────────────────────┘
                          ┌─────────────────────┼──────────────────┐
                          ▼                     ▼                   ▼
              ┌────────────────────┐  ┌─────────────────┐  ┌──────────────────┐
              │  PROJECTOR SERVICE │  │  EVAL HARNESS   │  │  S3 EVENT ARCHIVE│
              │  (stateless;       │  │  (direct MSK)   │  │  (Parquet, daily)│
              │   event_id dedup)  │  └─────────────────┘  └──────────────────┘
              └─────────┬──────────┘
                        │ idempotent fan-out writes
        ┌───────────────┼─────────────────────────┐
        ▼               ▼                         ▼
 ┌─────────────┐  ┌────────────────────┐  ┌───────────────────┐
 │ CANONICAL   │  │ VECTOR STORE       │  │ DECISION-TRACE    │
 │ STORE       │  │ pgvector (Phase A) │  │ Postgres          │
 │ Postgres    │  │ → Qdrant if Phase C│  │ partitioned by mo │
 │ canonical_* │  │ trigger fires      │  │ + S3+Parquet cold │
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

**Idempotency.** Every canonical event carries a UUID `event_id`. Projector maintains `processed_events` dedup table (TTL=7d). Replay-safe.

**Replay.** `aria-replay --from-offset` or `--from-timestamp`. History tables absorb reapplied versions via `UNIQUE(aggregate_id, version)`. Head rows upsert with `WHERE version > excluded.version` monotonic guard.

**Schema evolution.** New optional fields land in `metadata JSONB` overflow first; promoted to typed columns via additive migration; projector updates field mapping. No projector downtime.

**Projection-correctness audit.** Scheduled job samples N aggregates every 15 min, recomputes from S3 archive, alerts on drift > 0.1%.

## Eight concrete picks for engineering meeting sign-off

Each closes one of the technical open questions in the master plan. Discuss, accept, or push back per pick.

1. **Event backbone — AWS MSK (Kafka), reusing AH-team's existing cluster.**
   - *Closes:* master-plan Q1.
   - *Why:* `canonical-events-v0.md` line 66 already recommends MSK; AH operates it; zero new cluster.

2. **Schema registry — AWS Glue Schema Registry (managed); JSON Schema preferred (matches `policy-submission/v1`).**
   - *Closes:* master-plan Q2.
   - *Why:* Already in the AWS org; native MSK integration; no self-hosted Confluent to operate.

3. **Canonical + analytical store — single Postgres, additive `canonical` schema alongside existing tables.**
   - *Closes:* part of master-plan Q3.
   - *Why:* Already in prod; matview pattern proven; ClickHouse only if matview refresh window blows out.

4. **Vector store — pgvector through Phase B; Qdrant evaluated at Phase C trigger.**
   - *Closes:* master-plan Q3 trigger threshold.
   - *Why:* <1M vectors through Phase B; pgvector 0.7+ scope-predicate pushdown is critical for agency scoping; avoid Qdrant ops cost until corpus warrants it.

5. **Decision-trace — Postgres partitioned by month; cold tier S3 + Parquet (queryable via Athena / DuckDB ad-hoc).**
   - *Closes:* master-plan Q7.
   - *Why:* Native partition pruning; FK joins to decision/proposal/outcome stay relational; ClickHouse only at Phase D gate G7 if eval-harness joins degrade.

6. **Request/response API — GraphQL primary (joined-context reads, DataLoader batching) + thin REST shim (existing analytics, MCP).** **Locked 2026-05-11** per [[adrs/aria-as-brain/adr-014-aria-agent-surface|ADR-014]].
   - *Closes:* master-plan Q4.
   - *Why:* Joined-context reads (policy + party + account + coverages + endorsements + last quote) become one round-trip without N+1; REST shim keeps existing surfaces unchanged.
   - *Scope:* **Vendor-facing primary** (Prixa consumes via GraphQL + gateway SSE) AND internal consumers (Analytics Agent, Customer Portal v2, internal admin tools). Same surface for internal + external; scope-narrowing middleware enforces `WHERE agency_id IN (caller_jwt.aria_agency)` at every resolver. Prixa builds and owns its own MCP layer on top of GraphQL for ~3 months; MCP transfers to Renegade per the ADR-014 handoff milestone.

7. **Stream consumer — existing Go/Python stack with Confluent Kafka client; no Flink / Kafka Streams in Phase A.**
   - *Closes:* master-plan Q5.
   - *Why:* Match existing ARIA Go orchestration layer; manual offset commit with idempotent projector; Flink optionality if stateful stream joins emerge in Phase D.

8. **Observability — AWS X-Ray for distributed tracing (event-envelope `trace_id` maps directly), CloudWatch for metrics/logs.**
   - *Closes:* master-plan Q6.
   - *Why:* Already in the AWS org; native MSK / Fargate / RDS integration; one tracing destination.

## Cache (Q8): defer

Architect did not propose a cache layer. Hot reads on Postgres + the event-driven model means cache invalidation is a tractable problem if it becomes one.

**Decision:** re-evaluate at Phase C if p99 read latency exceeds budget; do not pre-build in Phase A.

## Migration / cutover discipline

- Existing tables untouched in Phase A. Projector writes into a new `canonical` schema.
- Each canonical aggregate gets a feature flag (`CANONICAL_POLICY_ENABLED`, etc.). Default off; flip on per aggregate as projector parity confirmed.
- Existing reports flip over one at a time after 30-day parity window (within 0.5% of legacy values).
- ARIA chat continues reading `policy_embeddings`; new `canonical_policy_embeddings` populated in parallel; flip after recall metrics match against a 100-query golden set.
- MCP keeps existing 7 tools; intent-shaped tools register alongside.

## What this proposal does not cover

- **Aggregate decomposition strategy** (master-plan Q9) — which wire-schema entities become first-class aggregates vs JSONB blocks vs discriminator columns. Architectural call, not a tech-choice question.
- **Freshness SLOs** (Q10) and **read-latency budget** (Q11) — the team must agree on numbers; this proposal assumes <60s source→canonical p95 and <50ms p50 read budget but those are not yet ratified.
- **Decision-trace volume projection** (Q12) — needed for the Phase D scale call.
- **Vendor (Prixa) scope on the gateway** (Q13) — auth model question, addressed in [[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]] proposal.
- **Hiring posture** (Q14) — out of scope for the engineering meeting; leadership owns.
- **Auth tenancy claim shape** (Q15) — addressed in [[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]].

## References

- [[services/plans/aria-as-brain/master-plan]] — full plan; the 20 open questions
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — SF capacity model + hybrid CDC + Bulk
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — events-primary surface; Analytics Agent persona; auth model
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]] — three-aggregate trace model
- [[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]] — Analytics Agent + 5-enforcement-point authorization (proposed)
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — event taxonomy and envelope
- [[services/aria]] — current state
