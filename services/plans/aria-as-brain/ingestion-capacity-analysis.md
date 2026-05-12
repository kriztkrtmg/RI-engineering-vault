---
title: Ingestion capacity & limits — Salesforce VRNA and ARIA-side
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, capacity, salesforce, ingestion, limits, performance]
companion_to:
  - "[[services/plans/aria-as-brain/canonical-schema-v0]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[services/plans/aria-as-brain/master-plan]]"
---

# Ingestion capacity & limits

> Honest analysis of what binds us when pulling 779 VRNA custom fields × hundreds of thousands of records into the canonical model. Two perspectives: Salesforce platform limits (the hard ones) and ARIA-side / canonical-model system limits (the engineering ones).

## 1. Volume baseline

Concrete record counts as of 2026-05-12 (master plan + reasonable estimates; production audit confirms):

| Object | Record count (est.) | Custom fields | Approx row size | Total volume |
|---|---|---|---|---|
| `VRNA__Policy__c` | 60,000 | 255 + ~50 managed | ~30 KB | ~1.8 GB |
| `Account` | 100,000–300,000 (multi-record-type mix) | 310 + standard | ~25 KB | ~2.5–7.5 GB |
| `Property__c` | ~30,000 (≈1 per home policy) | 118 | ~15 KB | ~450 MB |
| `Contact` | ~90,000 | 25 + standard | ~5 KB | ~450 MB |
| `VRNA__Coverage__c` | ~300,000 (avg 5 per policy) | 2 + managed | ~3 KB | ~900 MB |
| `VRNA__Change_Request_Endorsement__c` | ~180,000 (3 per policy over lifetime) | 21 | ~5 KB | ~900 MB |
| `VRNA__PL_Vehicle__c` | ~50,000 | 2 + managed | ~5 KB | ~250 MB |
| `VRNA__PL_Schedule__c` | ~80,000 (drivers + scheduled items) | 5 + managed | ~3 KB | ~240 MB |
| `Underwriting_Submission__c` | ~60,000 | 21 | ~5 KB | ~300 MB |
| `Quote__c` | ~300,000 (5 carriers × 60K submissions) | 14 | ~3 KB | ~900 MB |
| `Carrier_Library__c` | ~5,000 (carrier × LOB × state matrix) | 7 | ~1 KB | ~5 MB |
| `VRNA__Claims__c` | ~8 today; growing post-Claims-build | 9 + managed | ~5 KB | <1 MB |
| **Total VRNA core domain** | **~1.3M–1.5M records** | — | — | **~10–15 GB** |

Steady-state change rate (conservative estimate, audit needed):

- **Active mutation:** ~1–3% of records change per day = ~13K–45K record updates/day across all objects.
- **Hot-set events** (per ADR-013's 6 Phase A events): ~525 events/day in Renegade's current activity (per ADR-013 §"Volume estimate").
- **Field-level changes:** if every record update touches 1–5 fields on average, ~50K–225K field-level deltas/day.

These numbers are not big-data. The challenges are not raw volume — they are **API delivery economics** (the 25K/day cap) and **field-level history fidelity** (SF's 20-tracked-field limit).

---

## 2. Salesforce platform limits

Sourced from Enterprise license — confirmed for Renegade's VRNA org. Add-on licenses can lift some caps but are recurring cost.

### 2a. API call budgets (per org, per 24h rolling)

| Surface | Limit | Cost per use | Hard or soft |
|---|---|---|---|
| **REST/SOAP API** | ~300,000 calls/day | every API call | Hard cap (returns 429) |
| **Bulk API 2.0** | 15,000 batches/day × ≤10,000 records per batch = **~150M records/day** | record-count separate budget from API call budget | Hard cap |
| **CDC + Platform Events delivery (combined)** | **25,000/day** | every event × every subscriber | **Most binding cap** |
| **Pub/Sub API (gRPC, replaces CometD)** | Same 25K/day delivery cap | per event × subscriber | Hard cap |
| **Concurrent CometD / Pub-Sub subscribers** | 1,000 max | per active subscription | Hard cap |
| **Custom Platform Event payload max** | ~256 KB | per event delivery | Hard limit |
| **Add-on event-delivery license** | +100K/license/day; ~$$/month recurring | per license tier | Procurement decision |

### 2b. Query limits

| Limit | Value | Workaround |
|---|---|---|
| **SOQL rows returned per query** | 50,000 | Pagination via `OFFSET` (max 2000) or `WHERE Id >` (preferred) |
| **SOQL nested subquery rows** | 200 per parent record | Separate query for children |
| **SOQL query timeout** | ~120 seconds | Bulk API for large pulls |
| **Apex governor — SOQL queries** | 100 per transaction | N/A — not in our path; we use REST/Bulk |
| **Bulk API records per job** | 150M/day total | Already huge headroom |

### 2c. Field History Tracking — the hard ceiling on PCH

| Limit | Value | Implication |
|---|---|---|
| **Max fields tracked with Field History per object** | **20** | Of 255 Policy custom fields, only 20 can have field-level history via SF Field History Tracking |
| **Field History retention** | 18 months (free) / unlimited (paid add-on) | Compliance considerations |
| **Field History event delivery** | Counts against 25K/day cap | Field changes can flood the bus |

This is **the single biggest SF constraint on canonical history fidelity.** We cannot project field-level history for all 255 Policy fields via Field History Tracking. Workarounds:

1. Pick the 20 most-critical Tier 1 fields per object for SF Field History (production audit Q30).
2. For the other ~370 Tier 1 fields across objects: derive history at the canonical-projection layer (every CDC or Bulk-pull row becomes a new `canonical.<entity>_history` version row).
3. Custom audit objects (`Compliance_Audit__c`, `Finance_Audit__c`, `Payment_Confirmation_History__c`) capture domain-specific audit trails that supplement Field History.

### 2d. Compound types — SF quirks

- `Address`, `Location` compound fields cannot be filtered with SOQL `WHERE` directly. Must use sub-fields (`BillingState`, `Latitude`).
- Bulk API returns them as separate fields anyway. Not a runtime block; just shape-handling.

### 2e. Managed package (VRNA) constraints

- Cannot add custom indexes on managed `VRNA__*` fields. Query performance for SOQL filtering by those fields is fixed.
- Cannot modify managed-package field types or names. Source-of-truth shape is locked.
- Some managed fields are not in the SFDX project directory but visible at runtime. Use `make sf-describe` to enumerate complete field list.

### 2f. Storage

- SF charges per data record stored. VRNA already running, so projection-out has zero added SF storage cost. Not a binding constraint.

---

## 3. ARIA-side / canonical-model system limits

### 3a. Postgres

| Concern | Limit | Mitigation |
|---|---|---|
| **Practical row size** | TOAST'd at 2KB; recommend keep core row < 8KB | Normalize Tier 2 out to separate tables (already done per d6518ce) |
| **Index count per table** | No hard limit; each adds write overhead ~5–10% | Index only Tier 1 query-path columns; avoid speculative indexes |
| **Single-table row count** | Practical: ~1B rows before partitioning needed | Decision-trace partitioned by month; policy-history with 5-yr retention ~60K × 100 versions = 6M rows — fine |
| **History table growth** | Append-only; grows monotonically | TTL policies + S3 archive past 1 year (per ADR-015 retention tiering) |
| **Connection pool exhaustion** | Default 100 connections; need pooler | PgBouncer in front of Postgres; ECS tasks share pool |
| **Vacuum / autovacuum on big tables** | Lag if writes are bursty | Tuned `autovacuum_*` per table; explicit VACUUM for archival ops |
| **pgvector index build** | HNSW build is single-threaded, hours for 1M+ vectors | Build during low-traffic windows; rebuild only on dimension changes |

### 3b. Projector throughput

- **Single projector instance:** limited by Postgres write throughput (~5K writes/sec on a typical RDS instance) and Kafka consumer concurrency.
- **Parallelism:** Kafka topic partitioning by `aggregate_id` allows horizontal projector scaling. Per-aggregate ordering preserved within partition.
- **Idempotency:** every event carries `event_id` UUID; dedup via `processed_events` table (TTL 7d). Re-processing same event is no-op.
- **Initial seed (Phase A):** 1.5M records × all 9 objects via Bulk API → projector → canonical. Budget: ~6–12 hours total initial seed. One-time cost.

### 3c. MSK (Kafka) capacity

- **Reusing AH-team's existing cluster.** Sizing currently fits AH's needs (~70 internal consumers, 125 commits/6mo).
- **Topic partitioning** by `aggregate_id` allows parallel consumption.
- **Retention:** 7 days hot in MSK + indefinite S3 Parquet archive.
- **Throughput risk:** if canonical bus volume + agent decision-trace volume + ARIA event subscriptions saturate the cluster, AH-team needs notification. Their workload sets the floor; our incremental ask is modest.

### 3d. pgvector / embedding capacity

- **Through Phase B:** pgvector. Estimated <1M total embeddings across `policy_embeddings`, `opportunity_embeddings`, `customer_profile_embeddings` (Phase B), `carrier_appetite_embeddings` (Phase B). Each 1536D vector × 4 bytes = ~6 KB stored; index overhead ~2× = ~12 KB per embedding.
- **At 1M embeddings:** ~12 GB storage. Postgres handles this comfortably.
- **Phase C trigger:** Qdrant (or other dedicated vector store) if any index > 2M vectors OR ANN recall < 80%.
- **Re-embed cost (OpenAI / Anthropic API spend):** 60K policies × `text-embedding-3-small` at $0.02/1M tokens × ~500 tokens per policy = ~$0.60 per full re-embed. Each Bookroll-style bulk change could be $1–$2. Per-event re-embed gated by `content_hash` change.

### 3e. Identity service capacity

- **Bootstrap step 2 seed:** ~100K–300K accounts to crosswalk. Pending-match queue capped at 25K rows / day (per identity-resolution.md) to avoid alert noise. Auto-link threshold 0.85 confidence.
- **Steady-state resolve calls:** every CDC event hits the resolver. Caching critical (Redis 5-min TTL per identity-resolution.md "Risks" section).
- **Manual review burden:** if 2–10% of bootstrap rows go to `pending_match` (per identity-resolution.md estimate), that's 2K–30K rows for ops triage. Significant labor — needs operator roster (per Item 4 of brainstorm).

### 3f. Decision-trace at agent fleet scale

- Phase A skeleton: low volume (Renewal canary, 100 decisions).
- Phase B onwards: scales with agent activity.
- Master plan Q12 (decision-trace volume projection) still open.
- **If 10 agents × 100 decisions/day each × 100 read_context_refs per decision = 100K trace inserts/day** — Postgres handles fine. But scales as Phase D fleet grows.
- Gate G7 (Phase D) evaluates whether to specialize hot tier into ClickHouse / Timestream.

### 3g. Schema migration cost

- ~91 tables at Phase D maturity. Each has `_history` shadow table.
- ALTER TABLE on a multi-million-row table can take minutes and lock writes.
- Phase A: greenfield additive migrations are cheap. Phase B+ ALTERs (adding columns to existing canonical tables for newly-triaged fields) need careful planning — use `pg_repack` or online migrations.
- Postgres 14+ supports `ALTER TABLE ... ADD COLUMN` with default values as a metadata-only operation (no rewrite), which helps significantly.

### 3h. Initial bulk seed timing

For Phase A initial canonical bootstrap (one-time cost):

1. Bulk API 2.0 pull all VRNA records: ~1.5M rows / 10K per batch = 150 batches. Well under 15K/day cap. Wall-clock: ~2–4 hours throttled.
2. Projector consumes archive → canonical: ~5K writes/sec × 1.5M = ~5 minutes pure write time. Realistic with crosswalk lookups and identity resolution: ~2–6 hours.
3. Initial embedding seed: 60K policies × ~1 second per embedding via OpenAI rate-limited API = ~16 hours. Parallelizable with concurrent requests.

**Total Phase A initial seed: ~1 weekend wall-clock,** preferably during low-traffic window. Idempotent — failed runs can be replayed safely.

---

## 4. Binding bottlenecks — what actually constrains us

Of all the limits above, only these actually bind in our use case:

### Bottleneck 1 (highest leverage): 25,000/day CDC delivery cap

- Hard SF Enterprise limit. Counts per event × per subscriber.
- ADR-013's 6 Phase A events × 3 subscribers = 1,215/day. **20× headroom — fine.**
- Phase B expansion to 10 hot events × 3 subscribers = ~1,575/day. **16× headroom.**
- **Where it bites:** if anyone adds "field changed" events to the hot-set, or if subscribers proliferate (eval harness, archive, projector, agent gateway = 4+ subscribers), the multiplier shrinks fast.
- Pattern A (Batched Custom Platform Event carrying many record IDs in one event) is the standard workaround. **Already deferred per ADR-013** as fallback if Gate G2 shows >15K/day.

### Bottleneck 2 (operational): SF Field History 20-field-per-object limit

- Cannot be raised. Hard platform constraint.
- 20 fields × ~12 objects with Field History tracking = ~240 fields max with native SF field-level history.
- We have ~390 Tier 1 fields. **Coverage gap of ~150 fields** that won't have SF Field History.
- **Workaround:** rely on CDC delta-detection + canonical `_history` tables. Every change-event becomes a new version row. Acceptable for analytical history; loses native field-level granularity (we get row-level not field-level history for those 150 fields).
- **Phase A action:** audit which 20 fields are currently tracked per object. Likely a subset of our Tier 1 list. Prioritize regulator-required fields (status, premium, effective_date, cancellation_date) for SF Field History; other Tier 1 fields get canonical-side history only.

### Bottleneck 3 (engineering effort, not platform): identity-service capacity

- 2–10% pending-match rate × 100K–300K accounts = potentially 30K pending-match rows.
- Operator triage capacity needs explicit roster + tooling.
- This is a people/ops constraint, not a platform constraint.

### NOT bottlenecks (have headroom):

- **Bulk API 2.0:** 150M records/day vs ~1.5M total dataset. ~100× headroom.
- **REST/SOAP API:** 300K/day vs ~1K/day on-demand reads. ~300× headroom.
- **Postgres write throughput:** 5K writes/sec available vs ~1–3 writes/sec steady-state. ~1500× headroom.
- **Storage:** ~15 GB raw VRNA dataset on RDS (already large enough for ARIA today). Minimal incremental cost.
- **Network egress:** SF→AWS pull at Bulk API record rate of ~10K records/min = minimal AWS ingress cost.

---

## 5. Risk mitigations already baked into the plan

| Risk | Mitigation source |
|---|---|
| 25K/day CDC cap | ADR-013 hot-set enumeration (10 events) + Bulk API 2.0 long-tail + Pattern A fallback |
| Bulk API misses field changes (LastModifiedDate quirk) | 15-min Bulk reconciler against `LastModifiedDate > :checkpoint - 15min` overlap |
| Projection-correctness drift | Scheduled job samples 15-min, recomputes from S3 archive, alerts on >0.1% drift (per tech proposal) |
| Out-of-order event delivery | Aggregate `version` monotonic guard on upserts: `WHERE excluded.version > current.version` |
| Duplicate event delivery | `processed_events` UUID dedup (TTL 7d) |
| Re-embed cost spikes | `content_hash` gate; only re-embed when material fields change; per-run cap |
| pgvector recall degradation | Phase C trigger evaluates Qdrant if >2M vectors or recall <80% |
| Decision-trace volume balloon | Phase D Gate G7 evaluates specialized store; partitioned by month from day 1 |
| Identity false-merge | Conservative 0.85 auto-link threshold + reversible merges + `merge_log` audit |

---

## 6. Operational decisions still needed (engineering meeting)

| # | Decision | Driven by |
|---|---|---|
| 30 (per earlier) | **Which 20 fields per object get SF Field History tracking?** Tier 1 prioritization needed. | §2c |
| 31 | **Per-subscriber budget allocation under 25K/day cap.** If 4+ subscribers (projector, eval harness, archive, agent gateway) each consume from CDC, headroom shrinks. Maybe limit gateway subscribers to a 1-subscriber "broadcaster" that fans out internally. | §2a |
| 32 | **Bulk API 2.0 vs Pattern A custom Batched Platform Event.** Both work; Pattern A is more SF-native + works under hot-set umbrella. Pattern recommendation? | §2a |
| 33 | **Identity-service operator triage roster + tooling.** 30K pending-match rows is significant manual work — who owns triage? | §3e |
| 34 | **MSK capacity contract with AH team.** What's our incremental topic + retention + throughput ask? Coordinate with AH-team sizing. | §3c |
| 35 | **Initial seed wall-clock window.** Phase A initial seed is ~1 weekend; what window minimizes business disruption? Coordinate with ARIA chat downtime tolerance. | §3h |
| 36 | **Postgres connection pool sizing.** PgBouncer config — pool size, statement timeout, idle-in-transaction timeout. Capacity-plan against projector + matview refresh + read gateway concurrency. | §3a |

---

## Bottom line

VRNA volume is **modest** (1.5M records, ~15 GB). The SF API budgets have **20–100× headroom** for our steady-state workload. The two constraints that actually bind are:

1. **25K/day CDC cap** — managed by hot-set scoping (ADR-013) with healthy margin until subscriber count proliferates.
2. **20-field-per-object Field History cap** — a coverage gap of ~150 Tier 1 fields. Workaround: canonical-side `_history` tables give row-level (not field-level) history for those fields. Acceptable for analytical workloads; not acceptable for regulator-grade field-level audit on those fields.

ARIA-side, the engineering work fits in commodity Postgres + RDS + MSK + pgvector at Phase A–B scale. Phase C may need Qdrant (vectors) or ClickHouse (analytics) — both triggered observationally, not pre-built.

**Phase A is not bottlenecked.** Phase B onwards depends on bottlenecks 1 and 2 being managed with active operational monitoring (Gate G2, periodic audits).
