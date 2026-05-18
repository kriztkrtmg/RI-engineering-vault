---
title: ARIA as the Brain of Renegade — Master Plan
status: approved
owner: parakram
date: 2026-05-06
horizon: 12 months (M0 = May 2026, M12 = May 2027)
tags: [plan, aria, canonical, agentic, master]
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-012-cosmos-disposition]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
  - "[[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]]"
  - "[[adrs/aria-as-brain/adr-017-canonical-schema-namespace]]"
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
  - "[[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-020-claim-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model]]"
related_proposals:
  - "[[services/plans/aria-as-brain/engineering-meeting-tech-proposal]]"
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
execution_tracking:
  - "[[services/plans/aria-as-brain/execution-backlog]]"
  - "[[services/plans/aria-as-brain/phase-0-pre-flight]]"
related_services:
  - "[[services/aria]]"
  - "[[services/agencyheight-platform]]"
  - "[[services/cosmos]]"
  - "[[services/salesforce]]"
predecessor_adrs:
  - "[[adrs/adr-003-zero-touch-co-build-model]]"
  - "[[adrs/adr-004-canonical-domain-model]]"
  - "[[adrs/adr-007-renegade-platform-vision]]"
---

# ARIA as the Brain of Renegade — Master Plan

> **Status:** Approved 2026-05-06 by parakram
> **Owner:** parakram
> **Horizon:** 12 months (M0 = May 2026, M12 = May 2027)
> **Companion ADRs (accepted/locked):** [[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011 charter]] · [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012 cosmos]] · [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013 sync]] · [[adrs/aria-as-brain/adr-014-aria-agent-surface|ADR-014 surface]] · [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention|ADR-015 trace]] · [[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization|ADR-016 analytics+auth]]
> **Phase A pre-flight ADRs (accepted 2026-05-18):** [[adrs/aria-as-brain/adr-017-canonical-schema-namespace|ADR-017 schema namespace]] · [[adrs/aria-as-brain/adr-018-wire-schema-family|ADR-018 wire family]] · [[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema|ADR-019 endorsement-event]] · [[adrs/aria-as-brain/adr-020-claim-event-wire-schema|ADR-020 claim-event]]
> **Pilot scoping (accepted 2026-05-18):** [[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model|ADR-021 Phase A SF-only + Renegade-wholesaler model]] — narrows Phase A to SF-only; AH integration deferred to Phase B (3 aggregates) ; revises ADR-013
> **Repo structure (accepted 2026-05-18):** [[adrs/aria-as-brain/adr-022-monorepo-multi-module-structure|ADR-022 ARIA monorepo, multi-module]] — all new ARIA-as-Brain deployables live as modules under `aria/services/`; wire schemas under `aria/libs/renegade-domain/`; central `aria/migrations/{public,canonical}/`
> **Planning artifacts:** [[services/plans/aria-as-brain/engineering-meeting-tech-proposal]] · [[services/plans/aria-as-brain/three-wire-implementation-plan]]
> **Execution tracking:** [[services/plans/aria-as-brain/execution-backlog|master backlog]] · [[services/plans/aria-as-brain/phase-0-pre-flight|Phase 0 pre-flight checklist]]



## Context

ARIA today is a single-product platform — pgvector RAG quote chatbot + 9-report analytics + MCP server, layered over a 60K-policy Salesforce mirror that refreshes hourly via EventBridge. It works, but it's not why we'd want ARIA to exist long-term.

The user's vision is to expand ARIA into the **central data + intelligence substrate of Renegade** — the canonical source every agentic workflow consumes, with the underlying CRMs (Salesforce, AgencyHeight-Platform, AgencyHeight-legacy, Cosmos) abstracted away from the agent layer. ARIA-as-Brain owns the canonical store, multiple purpose-built RAG indexes, near-realtime ingestion from heterogeneous sources, time-travel snapshots, the agentic API surface (GraphQL/REST/SSE), and the decision-trace store that becomes the long-term moat.

Several existing ADRs already point in this direction (ADR-003, ADR-004, ADR-007), but they treat the canonical store as an *extension* of ARIA. This plan upgrades that framing: **ARIA-as-Brain is the program** — canonical store, multi-RAG, agent API, decision-trace, analytics all under one architectural umbrella.

The intended outcome at M12: vendor agents (Prixa) and internal services consume ARIA as a uniform read+stream surface; SF stays SoR for regulated truth; AH-Platform owns identity + command-router; Cosmos has a disposition; decision-trace is a Renegade-owned moat at agent volume; and 18 of 21 canonical aggregates are live.

---

## Recommended architecture (synthesis)

### Three-layer framing — wire / store / API

User revealed 2026-05-06 that the team has already published a standardized inter-service wire schema for CAP (Contact, Account, Policy) submissions across LOBs: `https://api.renegadeinsurance.com/schemas/policy-submission/v1`. This **supersedes the cosmos-schema fork concept from ADR-004** (cosmos-schema-the-library is JVM-only and was never adopted broadly; the new JSON Schema is what services actually use). The right framing is now three layers, not two.

- **Layer 1 — wire schemas (JSON Schema family).** The contract services use to talk to each other. `policy-submission/v1` already covers 10 LOBs: personal_auto, homeowners, life, commercial_auto, bop, workers_compensation, umbrella, general_liability, commercial_property, trucking. Bundles a transactional payload: `submission` + `account` + `contacts[]` + `business?` + `policies[]` (with per-LOB nested `drivers[]`, `vehicles[]`, `property?`, `locations[]`, `coverages[]`, `lifeInsured?`, `beneficiaries[]?`, `umbrella.underlyingPolicies[]?`, `truckingOperations?`, `generalLiability?`, `workersComp?`, `quotedCarriers[]`, `mortgagee?`). Codegen target: `renegade-domain` library — JVM, TypeScript, Go, Python clients all generated from the JSON Schemas, not hand-written. cosmos-schema-the-library is sunset; do not invest more in it.
- **Layer 2 — canonical store in ARIA Postgres.** The wire schema is a *bundled submission*; the canonical store is *normalized aggregates*. ARIA's projector decomposes a wire payload into per-aggregate rows: account, contact[], business?, policy[*], driver[*], vehicle[*], property?, location[*], coverage[*], beneficiary[*], life_insured, mortgagee, quoted_carrier[*], etc. Cross-references via natural keys (license number, VIN, DOT, policy number) AND canonical UUIDs (`renegade_party_id`, `aggregate_id`). Bi-temporal columns + version tables + purpose-built indexes.
- **Layer 3 — agent API.** REST/GraphQL/SSE recompose canonical rows on demand. Two response shapes available: (a) wire-shape — return a `policy-submission/v1`-conformant object for service-to-service compatibility; (b) per-aggregate — return single canonical entities for fine-grained agent reads. Same store, two views.

**The ARIA store is NOT shaped like a CRM and NOT shaped like the wire format.** SF is the CRM (write-optimized, regulated, OLTP, Apex governor limits). The wire format is a transactional bundle. ARIA's store is read-optimized for analytical/agentic/temporal access patterns:
  - Joined agentic context queries (policy + party + account + coverages + recent endorsements + last quote, one round-trip)
  - Time-travel ("show this policy as of 90 days ago")
  - Multiple RAG indexes by purpose
  - Decision-trace writes at agent volume
  - Cross-source projection (SF + AH-legacy + AH-Platform + Cosmos eventually merged into one read view)

The wire payload marshals *into* the canonical store via decomposition and *out of* it via recomposition. The store shape is independent; it can denormalize, partition, embed JSONB metadata, carry bi-temporal columns wherever ARIA's read patterns benefit — as long as the wire round-trips losslessly.

**Cosmos is deprecated and out of use** (confirmed 2026-05-07). No live data sitting in Cosmos awaiting migration. ADR-012 remains as a record but the disposition is effectively complete — Cosmos service is gone from the active source-system list. canonical_party / canonical_asset / canonical_vehicle / canonical_dwelling now project from Salesforce (via `policy-submission/v1` payloads + VRNA objects) and AgencyHeight-Platform identity. Three source systems, not four: SF, AH-Platform, AH-legacy.

### What the wire schema covers vs what's missing

`policy-submission/v1` is the **submission** flow (new business / quote / bind). It covers a lot — but not the full lifecycle. Aggregates and events ARIA needs that are NOT in the current wire schema:

| Lifecycle stage | In `policy-submission/v1`? | Needs separate wire schema? |
|---|---|---|
| Submission, quote, bind | ✅ Yes | — |
| Endorsement (post-bind change) | ❌ No | `endorsement-event/v1` |
| Cancellation | ❌ No (status only) | `cancellation-event/v1` |
| Renewal (window opening, proposal, decision) | ❌ No | `renewal-event/v1` |
| Claim FNOL / lifecycle | ❌ No | `claim-event/v1` (greenfield) |
| Commission statement / reconciliation | ❌ No | `commission-event/v1` |
| Payment events (collected, failed, refunded) | ⚠️ Billing config only | `payment-event/v1` |
| Communication (sent, delivered, opened, replied) | ⚠️ Consent prefs only | `communication-event/v1` |
| Notes / tasks / goals | ❌ No | `activity-event/v1` |
| Identity merge / crosswalk events | ❌ No | `party-event/v1` |
| Agent decision trace | ❌ No (internal-only) | `agent-decision/v1` (Renegade-only, not vendor-facing) |

Open question for the user: does the team plan to publish this family of wire schemas (one per lifecycle event class), or are everything-besides-submission carried as canonical Kafka events only (per `canonical-events-v0.md` line 87 onward)? The two paths converge at the canonical store but differ in vendor/service ergonomics.

### Aggregates revealed by `policy-submission/v1` that sharpen the canonical model

The wire schema names entities the original 21-aggregate list undercounts or folds. Post-this-revelation list:

| Wire entity | Canonical aggregate | Note |
|---|---|---|
| `submission` | new — `canonical_submission` | provenance + audit envelope (source, agent_code, channel, submittedAt) |
| `account` | `canonical_account` | discriminator: `account_kind ∈ {individual, commercial}` |
| `contact[]` | `canonical_contact` (or `canonical_party` member projection) | `role ∈ {primary_insured, spouse, dependent, business_owner, officer, employee, authorized_representative, other}`; `isPrimary` boolean |
| `business?` | new — `canonical_business` | commercial-only; fein, naics, entityType; OR fold into `canonical_account` with `account_kind=commercial` and `business_attrs JSONB` |
| `policies[]` | `canonical_policy` | `lineOfBusiness` discriminator; per-LOB child entities |
| `policy.drivers[]` | new — `canonical_driver` (or sub-projection of `canonical_party`) | natural key = `licenseNumber`; `relationship`, `licenseClass` (CDL for trucking) |
| `policy.vehicles[]` | `canonical_asset` (asset_type=vehicle) | natural key = `vin`; `vehicleType`, `gvwr`, `vehicleClass` for trucking |
| `policy.property` | `canonical_asset` (asset_type=dwelling) | natural key = address+yearBuilt |
| `policy.locations[]` | new — `canonical_location` | commercial multi-location (BOP, commercial_property, trucking); per-location `buildingLimit` etc. |
| `policy.coverages[]` | `canonical_coverage` | per-policy line items; type discriminator |
| `policy.lifeInsured` | new — folded into `canonical_party` extension or `canonical_life_insured` view | tobaccoUse, healthClass, BMI inputs |
| `policy.beneficiaries[]` | new — `canonical_beneficiary` | life-only; percentages must total 100 |
| `policy.mortgagee?` | new — `canonical_mortgagee_ref` | homeowners, paymentMethod=mortgagee_pay |
| `policy.umbrella.underlyingPolicies[]` | relationship table — `canonical_policy_underlying` | umbrella → underlying policies |
| `policy.truckingOperations` | new — `canonical_trucking_operations` | DOT, MC, fleet size, commodities |
| `policy.generalLiability` | new — `canonical_general_liability_profile` | revenue, sqft, employees, ops description |
| `policy.workersComp` | new — `canonical_workers_comp_classification` | NCCI codes + payroll splits |
| `policy.quotedCarriers[]` | `canonical_quote` (one row per carrier per submission) | `status ∈ {bound, quoted, failed}`; failureReason |
| `policy.carrier` | `canonical_carrier` (reference data) | code + name; SoR for carrier directory |

This expands the original 21-aggregate count to ~28–30 once the wire schema is fully decomposed. **Not all need to be first-class aggregates** — several can fold into discriminator columns or JSONB blocks on the parent (life_insured into party, gl_profile into policy.metadata, mortgagee_ref into policy block, etc.). Decomposition strategy is itself an open design call, but the wire schema is the authoritative input.

### Service shape (boundaries, not implementations)
ARIA grows from "one service with internal modules" into ARIA-the-program with five distinct concerns. Service-vs-module is a packaging choice we'll make at build time; what matters now is the boundaries:

- **Canonical store** — bi-temporal aggregates + version history; the read substrate.
- **Projector** — consumes canonical events, writes the store; isolated from the request path so its restart/replay/scaling is independent.
- **Multi-RAG layer** — purpose-built embedding indexes; isolated from the request path for the same reason.
- **Agent gateway** — read API + event subscriptions for vendors and internal agents; carries scope narrowing and decision-trace logging.
- **Decision-trace store** — separate concern, separate retention policy, separate scaling profile.

**Identity-resolver and command-router are owned by AH-Platform**, not ARIA (per ADR-004 §6 — `identity` schema is already skeletoned there). ARIA consumes them over the network.

Whether each concern is its own deployable or a module inside one process is a deployment-shape decision we defer.

### Canonical data model (Layer 2 — patterns)
- Single canonical namespace in ARIA's relational store, **purpose-built for analytical/agentic/temporal reads, not CRM-normalized writes**. Every aggregate carries bi-temporal columns (`effective_at` — when the fact was true in reality; `known_at` — when ARIA learned it), provenance (`source_system`, `source_id`, `event_id`), monotonic version, and soft-delete. An append-only history projection per aggregate enables as-of queries.
- Time-travel pattern: **bi-temporal head + append-only history + periodic snapshot rollups for fast time-series.** Chosen over pure event-replay (operationally hostile for casual as-of queries) and pure history tables (loses the effective/known distinction).
- Existing optimizations preserved: the canonical "active policy" filter that powers Radar today (per `services/aria.md` line 42) carries forward as a purpose-built index on the canonical_policy aggregate.

### Salesforce capacity model (binding constraints by surface)

Researched 2026-05-06. Three independent budgets, not one:

| Surface                                   | Enterprise limit                                         | What it costs                  | How we use it                                                                                |
| ----------------------------------------- | -------------------------------------------------------- | ------------------------------ | -------------------------------------------------------------------------------------------- |
| REST/SOAP API                             | ~300K calls/day                                          | every API call                 | on-demand stateful reads, hourly admin/audit jobs                                            |
| **Bulk API 2.0**                          | **15,000 batches/day × 10K records = ~150M records/day** | **separate budget**            | bulk pull of changed records on a 5-min cadence; nightly full reconciler; one-time hydration |
| CDC + Platform Events delivery (combined) | **25,000/day**                                           | every event × every subscriber | hot state changes only                                                                       |
| Concurrent CometD/Pub-Sub subscribers     | 1,000 max                                                | across all channels            | fine for our bridge architecture                                                             |
| Custom Platform Event payload             | ~256KB                                                   | per published event            | carries IDs in batches; subscribers fetch detail via Bulk API                                |
| Add-on event-delivery license             | +100K/license; monthly aggregation = 4.5M/month          | $$ recurring                   | only if hybrid below proves insufficient                                                     |

**The 25K/day event-delivery cap is the binding constraint only if every change rides individual CDC events.** Two patterns avoid the constraint without paying for an add-on license:

**Pattern A — Custom Batched Platform Event.** Apex scheduled job runs every N minutes, queries records changed since last checkpoint, publishes ONE custom `BatchPolicyChange__e` event carrying up to ~256KB of changed IDs in JSON. **One event delivery against the 25K cap, regardless of how many records changed.** Subscribers fetch detail via Bulk API. Latency: ~N minutes.

**Pattern B — Bulk API 2.0 puller.** ARIA polls `LastModifiedDate > :checkpoint` every N minutes via Bulk API 2.0; pulls the changed slice; publishes canonical events to MSK directly. **Doesn't touch the SF event budget at all.** Counts against the 150M-records/day Bulk budget — effectively unlimited at our scale. Latency: 5–15 minutes.

**Recommended: Hybrid (Pattern C).**
- **CDC for the hot set** (~10 sObject types where the AI Receptionist or vendor agents need sub-minute reactions): Policy bind/cancel/lapse, Endorsement applied, Quote received, Account merge. Volume stays under 25K/day cap with margin.
- **Batched-PE or Bulk-API pull for the long tail** (LastModifiedDate touches, picklist tweaks, premium recalcs that don't need sub-minute response): every 5 minutes.
- **15-min Bulk API reconciler for drift repair**: cheap; counts against Bulk budget.
- **On-demand SOQL for one-time hydration** of a new aggregate type: a few hundred REST calls; negligible.

**Cost gate G2 in Phase A:** at end M2, measure real CDC event volume in pre-prod. If hot-set CDC trends past 20K/day in pre-prod, narrow the hot set further (move borderline events to batched-PE) before procuring an add-on license.

**Why this matters for the user's "is it viable" question:** yes — bulk + batched-PE is fully supported by Salesforce, costs nothing extra in licensing, and shifts the latency tradeoff from "all 25K events/day in real-time, eventually requiring add-on licensing" to "10 hot event types in real-time + everything else at 5-min cadence." For a workflow-driven agent fleet, 5-min is fine almost everywhere. The only carve-outs are the AI Receptionist (sub-minute reads) and Bind confirmation (the customer is on the phone). Those are the hot set.

### Sync / ingestion (mixed-cadence) — per source

- **Salesforce — Hybrid (locked above):** Salesforce streaming for ~10 hot event types, batched/bulk pull every 5 minutes for everything else, 15-min bulk reconciler for drift, on-demand SOQL only for one-time hydration.
- **AgencyHeight-Platform** — its in-process `@TransactionalEventListener` boundary is the natural emit point; an adapter publishes onto the canonical event backbone after each transaction commit. Tenant `agencyId` is resolved to a canonical ID via identity-resolver before publish.
- **AgencyHeight-legacy** — bridge from its existing internal event bus directly onto the canonical backbone. Do not wait for AH-Platform `crm` cutover. Throwaway code by design.
- **Cosmos — REMOVED.** Cosmos is deprecated and out of use as of 2026-05-07. No ingestion path needed.
- **Streaming push (SSE/WebSocket/etc.) is consumer-facing only.** Agents and UIs subscribe to streams from ARIA's gateway; ingestion between source systems and ARIA happens on the canonical backbone.

### Event backbone — capability requirements (technology TBD)

We need a backbone that supports:

- **Durable append log** — events are the source of truth, projections are disposable.
- **Replay** — projector can rebuild canonical state from history; backfill new aggregates without re-querying source systems.
- **Per-aggregate ordering** — events for the same `aggregate_id` arrive in order.
- **Multi-subscriber fan-out** — projector, agent gateway, eval harness, archive all consume independently.
- **Schema registry + evolution** — additive changes safe; breaking changes require dual-publish during migration.
- **DLQ + idempotency** — poison messages don't block the stream; consumers handle exactly-once via event-ID dedup.
- **Topic-per-domain partitioning** — `<domain>.<aggregate>` family naming per `canonical-events-v0.md`; partition by aggregate_id.

Several technologies satisfy these (Kafka, Pulsar, Kinesis, Confluent Cloud, EventBridge with replay layered, etc.). **The choice is deferred until the build phase**, when we evaluate against current org infrastructure, AWS spend, and operational team capacity. ADR-004 line 99 expressed a preference but did not lock it; this plan does not lock it either.

The agent gateway converts canonical events from the backbone into consumer-facing streams (SSE today; subject to change). Vendors don't get backbone credentials; they consume through the gateway.

### Agent surface — events primary, queries secondary (locked above)

Agents are **reactive functions on canonical events**, with the canonical store as a stateful side surface they consult when an event payload doesn't carry enough context. Stateful queries (current state, history, joined context) are served by a request/response API. Both transports speak the same wire-schema family.

**Primary — event subscriptions:**
- Agents subscribe to canonical event streams scoped by agency / policy / party.
- Two consumer modes: gateway-fronted streams for vendors (auth, scope narrowing, decision-trace logging applied) and direct backbone consumption for high-throughput internal consumers (projector, eval harness, archive).
- Event payloads conform to the wire-schema family — `policy-submission/v1` for submissions, plus whatever future schemas the family adds (open question Q3).

**Secondary — request/response API** for stateful gets:
- Per-aggregate reads (current and as-of-timestamp).
- Joined-context reads (policy + party + account + coverages + recent endorsements + last quote in one round-trip).
- Scope narrowing applied per request based on caller identity.
- **Does NOT poll for changes** — that's what events are for.

**MCP server expansion: intent-shaped tools, not CRUD.** New tools to surface: `find_renewal_candidates`, `summarize_party`, `compare_quote_to_history`, `detect_coverage_gaps`, `propose_cross_sell`. Backed by canonical reads under the hood. The existing tool set + `run_sql` escape hatch are preserved.

The choice between REST, GraphQL, both, or something else for the request/response surface is a tech choice deferred to the build phase. What's locked is: event-driven primary, request/response secondary, same wire schema across both, no polling.

### Analytics Agent — agency-scoped MCP for trends, drilldowns, time-travel

A first-class consumer persona on top of ARIA's surface (added 2026-05-07 per user clarification). The Analytics Agent is exposed via MCP tools that an SF agency / agent uses to explore *their own* data through natural language. It is distinct from the workflow-agent fleet (Renewal, Endorsement, etc.) — those are decision-makers; this is an analytical assistant.

**Capabilities:**

- **Trends** — time-series rollups over canonical aggregates (renewals/month, bind rate by carrier YoY, premium delta cohort analysis, retention save rate by branch). Backed by matviews (Phase A) + the canonical store's `*_history` tables.
- **Drilldowns** — agency rollup → branch → producer → policy → coverage. Pivots on dimensions the agent picks (LOB, carrier, age cohort, claim history).
- **Time-travel analytics** — "show me how renewal pipeline looked 90 days ago vs today." Bi-temporal head + history projection means as-of analytical queries are indexed seeks, not reconstructed from events.
- **RAG over analytics** — natural-language queries return narrated insight ("Your auto book is 12% over benchmark on premium increase; the top driver is three carriers raising rates 8–14% on properties built before 1980 in your CO branches"). Backed by `customer_profile_embeddings` + `carrier_appetite_embeddings` (Phase B) + canonical analytics matviews.

**Surface:**

- MCP tools: `analytics_trend(metric, dimension, time_range)`, `analytics_drilldown(rollup, dimension, filters)`, `analytics_compare(period_a, period_b, metric)`, `analytics_explain(observation)`, `analytics_natural_language(question)`.
- Each tool is **strictly agency-scoped** — the JWT carries the caller's `aria_agency` claim(s); the MCP tool's first action is scope narrowing; no tool returns cross-agency data.
- Reuses ARIA's existing analytics platform (the 9 reports + NL→SQL today) as the backing engine, extended with canonical-store reads and the new RAG indexes.

**Why this is a separate persona, not a generic capability:** the workflow agents (Renewal, Endorsement, Cross-sell) take *actions* on canonical data via the command router. The Analytics Agent only *reads*. Different auth posture, different latency budget (analytical queries can take seconds; workflow reads cannot), different MCP toolset, different consumer (humans + agency-internal AI assistants vs vendor-built workflow agents).

### RAG plurality (pattern, not tool)
- **Shared row format, separate physical indexes per (purpose, embedding model, dimension).** One canonical embedding aggregate (`purpose`, `aggregate_type`, `aggregate_id`, `embedding_model`, `embedding_dim`, vector, source-text-ref, metadata) — multiple physical indexes underneath, one per (model, dim) tuple.
- Adding a new RAG purpose or model = new index, not a schema migration of the existing one. Dimension migrations (e.g., switching from 1536d to 768d) become "drop the old index, write to the new one."
- The existing vector-store technology stays for now; revisit only if cross-purpose retrieval at scale becomes a hot path.
- Cap of 1–2 new indexes per phase to avoid embedding-cost runaway.

### Decision-trace store (pattern)
- Three linked aggregates: **decision** (what the agent recommended, with the read-context refs it consumed), **action_proposal** (what was proposed to the human, accepted/edited/rejected), **action_outcome** (what eventually happened — bind, customer reply, retention save, etc.). Plus an **eval_run** aggregate for the Phase 7 accuracy job and ongoing eval harness output.
- **Retention tiering: hot / warm / cold** with periodic archival per ADR-003 risk #11. The hot tier sits in ARIA's relational store; cold is an external archive. Specific archive technology deferred.
- Renegade-owned, non-delegable to vendor (per ADR-007 P3).
- Phase 7 accuracy job (open `services/aria.md` line 110 item) joins these and writes eval_run rows on a recurring cadence.

### Multi-tenancy, authorization, and scope narrowing

**Salesforce agencies / agents must access only their own data through the canonical surface — every read, every RAG retrieval, every Analytics Agent query** (added 2026-05-07 per user clarification).

**Identity flow:**

```
SF User (agency / agent)         Auth0 (federated via SAML)        ARIA gateway
─────────────────────             ─────────────────────             ─────────────
SF.User.Id           ──crosswalk──► Auth0.sub        ──JWT claims──► aria_agency = canonical_agency.aggregate_id
SF.User.AgencyId     ──crosswalk──► canonical_producer.aggregate_id  aria_branch  = ...
                                                                     aria_producer = canonical_producer.aggregate_id
```

The crosswalk is owned by the AH-Platform identity service (per ADR-004 §6) and is bootstrapped from existing SF User → Auth0 sub mappings. Once the user's JWT lands at the gateway, scope claims are canonical IDs, never SF IDs.

**Enforcement points (every read path):**

1. **Canonical reads (REST / GraphQL)** — gateway middleware applies `WHERE agency_id IN (:aria_agency)` to every canonical query before SQL hits the relational store. No bypass; cross-agency reads return 0 rows.
2. **RAG retrieval** — embedding search filters by `agency_id` BEFORE vector similarity (pgvector `WHERE agency_id = ... AND embedding <=> :query_vec` — pgvector 0.7+ pushes the predicate into HNSW traversal). Cross-agency vectors are never returned.
3. **Analytics Agent MCP tools** — first action of every tool is `narrow_scope(jwt) → agency_set`; every downstream query and matview read filters on this set. No tool exposes cross-agency totals or distributions.
4. **Event subscriptions (SSE)** — gateway-fronted streams filter the MSK consumer output by `aggregate.subject.agency_id ∈ aria_agency` before emitting on the consumer's connection. Vendor agents cannot subscribe to a firehose without agency-scoping.
5. **Decision-trace reads** — same scope narrowing applies; an agent reviewing its own decisions sees only decisions made on subjects in its scope.

**Application-layer enforcement, not database-layer RLS** — compound vendor-agent scopes (one agent acting across multiple agencies they're authorized for) don't map cleanly to per-connection DB session variables, and debugging silent denies through the analytical store + vector indexes is operationally costly. Application-layer enforcement keeps the policy explicit and auditable.

**Audit:** every gateway request writes a row to `gateway_access_log` (caller, claims used, query shape, result row count, timestamp). Decision-trace reads write `decision_read_log`. Compliance can answer "did Agency X ever see Agency Y's data?" with a single query.

**Agent identity types:**

- **SF agency user** (human in browser) — Auth0 SAML federation; JWT carries `aria_agency = single value`. Sees only their agency.
- **SF agent / producer** (human, sub-agency scope) — same Auth0 path; JWT carries `aria_agency` + `aria_branch` + `aria_producer`. Sees only their producer-scoped subset.
- **Vendor workflow agent** (Prixa, machine) — Auth0 client_credentials; JWT carries `aria_agency = array` for the agencies the vendor is contracted to operate on. Multi-agency operation is normal for vendor agents.
- **Internal Renegade agent** (machine) — Auth0 client_credentials; can carry broader scope for cross-agency operations (e.g., the Comms Agent's deliverability tracking) but every read is still trace-logged.

**Tenant-blind data:** `canonical_party` (the human-as-individual) is shared across agencies — one person can be insured at multiple agencies. The `canonical_account` join is what tenant-scopes; an account belongs to one agency. Agents reading `canonical_party` directly get only attributes; to see policies they must traverse account → policy under scope.

### Migration story for current ARIA
- Strictly additive for ~6 months. New canonical aggregates land alongside existing tables; nothing existing is altered until the replacement is verified.
- Existing reports continue running against the current substrate until canonical equivalents match within tolerance for a verification window. Flipped over one at a time.
- MCP server keeps its existing tools; new intent-shaped tools added as a separate set.
- Existing JWT scopes work unchanged across old and new endpoints.

---

## Phased rollout (12 months)

### Phase A — Substrate v0 (M1–M3, ending Aug 2026)
**Goal:** prove projection works end-to-end for one regulated aggregate (policy) and one CRM aggregate (lead) with replay. Reuse ADR-004 Sprints 1–3 verbatim.

| Deliverable | FTE | Acceptance |
|---|---|---|
| `renegade-domain` v0 lib (JVM + TS, sanitized cosmos-schema fork) | 1 sr architect | lib publishes; SF + AH-Platform sign off |
| Event taxonomy v1 frozen | 0.5 | ADR-004 → `accepted` |
| **Identity service v1 (AH-Platform team — Phase A pre-requisite, NOT deliverable)** | AH-Platform team | bootstrap step 1 (producers + Auth0 federation) GA **2026-06-01**; bootstrap step 2 (insureds — SF Contact + AH Account) GA **2026-06-15**; per [[adrs/adr-004-canonical-domain-model\|ADR-004]] §6 and [[renegade_roadmap/zero-touch/identity-resolution\|identity-resolution]] |
| **Pre-Phase-A field audits** (by 2026-05-22) | 0.2 ARIA | `make sf-describe` on VRNA `User`/`Contact`/`Account.Tax_Id__c`; confirm AH `Agent.npn` + `Agency.fein` populated; surface results to AH-Platform team for bootstrap risk-sizing |
| Cosmos disposition ADR drafted | 0.2 architect | "modernize vs migrate" decision recorded |
| Canonical read store schema (`canonical_policy`, `canonical_account`, `canonical_party`) | 1 sr ARIA | additive; ARIA chat regression green; `canonical_policy` carries `primary_producer_id` + `sub_producer[]` |
| **SF CDC bridge — 6 Phase A hot-set events projecting** (per [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms\|ADR-013]] enumeration: policy.bound, policy.cancelled, policy.lapsed, policy.endorsement_applied, quote.received, account.merged) | 1 sr SF + 0.5 ARIA | first event projects **2026-07-01** (after identity bootstrap step 2 GA); replay test passes; p95 <10s on 1K event burst; **Gate G2 validates real CDC volume <5K/day at end M2** |
| Identity bootstrap — ~5K policy validation set crosswalks | (AH-Platform; counted in identity v1 above) | ≥95% coverage; <0.1% false-merge in spot audit |
| Command router v0 (`createQuote`, `qualifyLead`, `bindPolicy`) | 1 sr | three commands routed end-to-end with idempotency |
| AH-legacy→canonical adapter | 1 mid Kafka | lead/opp events landing |
| **GraphQL gateway service** (Phase A critical path per [[adrs/aria-as-brain/adr-014-aria-agent-surface\|ADR-014]]) | 1 sr | scope-narrowing middleware enforces `WHERE agency_id IN (jwt.aria_agency)` on every resolver |
| **Canonical-read GraphQL schema v0** | 0.5 sr | covers `canonical_party`, `canonical_account`, `canonical_policy`, `canonical_quote` for Phase A scope |
| **Vendor-facing SSE event subscription** (gateway-side filtering by `aggregate.subject.agency_id`) | 0.5 sr | Prixa can subscribe to scoped canonical event stream |
| Decision-trace skeleton (extends `aria_sessions`) | 0.5 sr ARIA | first dummy decision logged; write-time PII allowlist enforced per [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention\|ADR-015]] |
| Eval harness scaffolding | 0.5 eval | runs on test set, emits CI artifact |

**Hardest decision in A:** Does AgencyHeight-legacy CRM accept the 6-month feature freeze? If not, parallel-track exception adds 1 FTE.
**What ships to business:** nothing visible to AMs. Demo-able pre-prod flow for leadership at end M3. **This is the patience valley.**

**Critical-path risk:** Identity service v1 (AH-Platform team) is the SF CDC bridge's upstream dependency. Bootstrap step 1 GA 2026-06-01 + step 2 GA 2026-06-15 → SF CDC bridge first event 2026-07-01. If AH-Platform team cannot hit those dates, Phase A SF CDC milestones slip proportionally. parakram owns the capacity conversation with AH-Platform tech lead.

### Phase B — RAG plurality + Identity v1 + Renewal canary (M4–M6, ending Nov 2026)
**Goal:** unblock Prixa Renewal Agent (W-02) against canonical; ship 2 new RAG indexes; AH-Platform `crm` accepting writes.

| Deliverable | FTE | Acceptance |
|---|---|---|
| Identity service v1 (manual review queue + reversibility) | 1 sr MDM + 0.5 ops | <0.1% false-merge live; >95% coverage |
| `canonical_quote`, `canonical_endorsement` projections | 1 mid SF | W-08 BRD writable against canonical |
| RAG #3 — `customer_profile_embeddings` | 0.5 ARIA | semantic recall >80% on test set |
| AH-Platform `crm` schema fill (leads/opportunities/pipeline) | 2 (AH-Platform team) | first writes from command router |
| `canonical_renewal` synthetic + cron emitter | 0.5 ARIA | renewal events firing 60d before expiration |
| Decision-trace v1 with full read-context | 1 sr ARIA | Renewal canary's first 100 decisions traced |
| RAG #4 — `carrier_appetite_embeddings` | 0.5 ARIA + 0.5 Athena | populated for top-10 carriers |
| AH-legacy feature freeze enforced at PR-review | org decision | no merged PRs to legacy AH CRM since freeze date |
| Cosmos disposition executed (modernize OR migrate) | 1 sr + 1 mid for 1mo | path declared; canonical_asset projection started |
| Sync SLO: <60s p95 source→canonical | 1 mid Kafka | dashboard shows hold |

**Hardest decision in B:** Cosmos disposition. Decided by end M3, executed by end M6.
**What ships to business:** **Renewal Agent canary in pre-prod** — first visible "agent doing work" — plus a decision-trace dashboard. Patience-valley exit.

### Phase C — Command router v1 + GraphQL/SSE + Cosmos done (M7–M9, ending Feb 2027)
**Goal:** wrap substrate in normalized read API; finish Cosmos; ship 2–3 more workflow agents.

| Deliverable | FTE | Acceptance |
|---|---|---|
| Command router v1 — full surface (createQuote, qualifyLead, bindPolicy, requestEndorsement, requestCancellation, mergeParty) | 1 sr | chaos tests pass |
| GraphQL gateway v1 over canonical read store | 1 sr + 0.5 mid | 10ms p50 read |
| SSE channel for canonical events | 0.5 sr | replay window functional |
| `canonical_asset` (vehicle + dwelling) live | 1 sr + 1 mid | fidelity vs current Cosmos truth |
| RAG #5 — `claims_similarity_embeddings` | 0.5 ARIA | indexed against synthetic + historical near-claims |
| Time-travel snapshot v1 | 1 sr | ±60s reproducibility past arbitrary timestamp |
| Source-agnostic interface frozen — MCP "canonical mode" | 0.5 sr ARIA | vendor agents cannot bypass |
| Eval Phase 7 accuracy job (the open ARIA item) | 1 eval | weekly accuracy report on Renewal + Quoting + Cross-sell |

**Hardest decision in C:** GraphQL vs REST emphasis. Recommend GraphQL primary for vendor agents + thin REST shim for Customer Portal v1.
**What ships:** Bind Agent + Endorsement Agent in pre-prod; Customer Portal v2 reads canonical via GraphQL; first time-travel "what did this policy look like 90 days ago" view.

### Phase D — Scale, eval, optionality (M10–M12, ending May 2027)
**Goal:** stop building substrate; harden and instrument; make it boring.

| Deliverable | FTE | Acceptance |
|---|---|---|
| Decision-trace at agent volume — partitioned by month, S3 cold archive | 1 sr ARIA | volume holding under projected load |
| RAG #6 — `cross_sell_propensity_embeddings` | 0.5 ARIA | W-11 BRD cites recall metric |
| Trace-store scale decision: Postgres-only or Timestream/ClickHouse hybrid? | 1 sr | architecture matches projected curve |
| Multi-tenant readiness review (productization optionality) | 0.5 architect | "no >3-month rework needed to add multi-tenant" |
| Productization optionality artifact — public canonical schema docs + SDK examples | 0.5 sr + 0.2 PM | docs ready for exec yes/no |
| Phase 12 claims canonical model — design only | 1 architect + 1 mid | `canonical_claim` aggregate spec'd; events drafted |
| Operational handoff — runbook + on-call + SLO dashboard | 0.5 ARIA + 0.5 SRE | sustained 2–3 FTE mode |

**Hardest decision in D:** Revisit ADR-004 Option B (greenfield event-sourced lakehouse)? Default NO unless productization commits.

### Critical path
```
M1: renegade-domain ──┐
M1: event taxonomy ───┼──► M2: read store ─► M2: SF bridge ─► M2: canonical_policy
                      │                                                │
M1: identity schema ──┘                                                ▼
M2: identity bootstrap ─► M4: identity v1 ─► canonical_account ───► M3: command router
                                          \                            │
                                           └► canonical_producer ──────┤
M3: AH-legacy adapter ─────────────────────► canonical_lead/opp ───────┤
M5: AH-Platform crm fill ──────────────────► canonical_pipeline ───────┤
M1: Cosmos disposition ADR ─► M6: execute ─► M8: canonical_asset ──────┤
                                                                       ▼
                                              M5: decision-trace v1 ─► M5: Renewal canary ─► M9: eval Phase 7 ─► M10–M12: scale
```
**Longest critical path:** ~9 months. **Biggest non-engineering risk:** leadership patience M0–M4.

---

## Aggregate priority (which of 21 ships when)
| Phase | Aggregates |
|---|---|
| A (M2–3) | canonical_policy, canonical_party, canonical_account, canonical_lead |
| B (M4–6) | canonical_quote, canonical_endorsement, canonical_renewal (synthetic), canonical_opportunity, canonical_pipeline_stage_transition, canonical_producer, canonical_agency |
| C (M7–9) | canonical_quote_request, canonical_cancellation (synthetic), canonical_payment, canonical_subscription, canonical_asset (vehicle + dwelling), canonical_communication, canonical_document_ref |
| D (M10–12) | canonical_commission (minimal), canonical_claim (design only) |

**Not built in v1:** marketing campaigns, HR/org chart, internal GL, internal product analytics. Deferred without naming a phase.

## RAG index priority
| Phase | Index | Consumer |
|---|---|---|
| Today | policy_embeddings, opportunity_embeddings | ARIA chat, analytics |
| B (M4) | customer_profile_embeddings | Renewal context, Cross-sell |
| B (M5) | carrier_appetite_embeddings | Quoting Agent |
| C (M8) | claims_similarity_embeddings | preps Phase 12 |
| D (M10) | cross_sell_propensity_embeddings | W-11 |

**Cap of 1–2 new indexes per phase** to avoid embedding-cost runaway.

---

## Decisions locked (2026-05-06)

1. **SF ingestion — hybrid.** Salesforce streaming subscribed for ~10 hot event types where vendor agents or AI Receptionist need sub-minute reactions (Policy bind/cancel/lapse, Endorsement applied, Quote received, Account merge). Everything else flows via 5-min Bulk API 2.0 pull or batched custom Platform Event. No SF add-on license needed.
2. **Agent transport — events primary.** Agents subscribe to canonical events; events carry wire-schema payload; agents call the request/response API only for stateful enrichment (current state, history, joined context, time-travel). The request/response surface never polls for change.
3. **Wire-schema family — hybrid.** Publish wire schemas only for high-stakes flows: `policy-submission/v1` (existing) + `endorsement-event/v1` and `claim-event/v1` (planned). Everything else (cancellation, renewal, payment, commission, activity, communication) flows as canonical events per `canonical-events-v0.md`.
4. **Cosmos service — freeze + migrate.** Cosmos-the-service (dormant, 2 commits/6mo) sunsets. Party / asset / vehicle / dwelling data migrates into ARIA's canonical store. cosmos-schema-the-library is also sunset; the JSON Schema family supersedes it. Cosmos disposition ADR drafted in Phase A; migration executed in Phase B.

## Engineering Meeting Tech Proposal (architect, 2026-05-07)

The user invoked `renegade:architect` to discuss tech / tool / canonical-datastore choices and the "pull once, use multiple times" projector model. The architect's proposal is summarized here as the discussion anchor for the engineering meeting. Decisions land back into Open Questions below.

### Meta-call: pull-once-use-multiple-times, staged adoption

Pull-once-use-multiple-times is the right model. Event backbone is source of truth; projections are disposable and purpose-built. **Staging is by capability maturity and need, not by team-size constraints** (FTE was never the user's binding concern; per 2026-05-07 clarification, build what's right and let leadership figure out staffing).

Phase-by-phase store inventory:

| Phase | Stores | Trigger to add the next |
|---|---|---|
| A (M1–M3) | Postgres (canonical + bi-temporal head/history + matviews + pgvector + decision-trace skeleton); MSK reused from AH team | — |
| B (M4–M6) | + dedicated columnar OLAP store *if* the Analytics Agent's drilldown / trend / time-travel workloads stress matview refresh windows | observed matview refresh > 15 min OR p95 analytics query > 3s |
| C (M7–M9) | + dedicated vector store *if* recall or scale demands | any vector index > 2M vectors or ANN recall < 80% → Qdrant |
| D (M10–M12) | + specialized event-store / OLAP for decision-trace at agent volume *if* gate G7 shows Postgres ceiling | hot-tier scan latency on 90M+ rows degrading eval-harness queries |

The polyglot adds are **conditional, observed**, not scheduled. The unified-Postgres Phase A buys time to learn workload shape before paying ops cost on additional stores.

### Per-purpose datastore mapping (recommended picks)

| Read pattern | Phase A pick | Reason | Future trigger to specialize |
|---|---|---|---|
| Analytical (9 reports, NL→SQL, rollups) | Postgres + matviews (extended from today's 6) | Already in prod; 60K-policy corpus sits comfortably | ClickHouse / DuckDB-over-Parquet if matview refresh > 15 min OR analytics p95 > 3s |
| **Analytics Agent (trends, drilldowns, time-travel, RAG-narrated insight)** | Postgres matviews + bi-temporal history tables + RAG indexes from Phase B; agency-scope filter on every query | Same physical store as canonical; logical separation via tooling and scope claims | If Analytics Agent query volume drives matview lock contention with workflow-agent reads — split via logical replication to a read replica |
| Agentic joined reads (<50ms p50, bi-temporal) | Postgres bi-temporal head + history tables + composite index `(aggregate_id, known_until DESC, effective_at DESC)` | Established pattern; achievable budget at corpus size | Postgres handles long-term at this corpus |
| RAG / vector search | pgvector | Already in prod; <1M total vectors through Phase B; co-located with canonical reads; pgvector 0.7+ pushes scope predicates into HNSW traversal — critical for agency scoping | Qdrant if any index > 2M vectors or recall < 80% (Phase C trigger) |
| Decision-trace (append-heavy) | Postgres partitioned by month, hot 90d / warm 1y indexed-dropped, cold S3+Parquet | Native partition pruning; FK joins to decision/proposal/outcome stay relational | ClickHouse only at Phase D gate G7 if eval-harness joins start scanning hot tier |
| Event subscription / replay | AWS MSK (reuse AH cluster) | AH already operates it; canonical-events-v0 already recommends; zero new cluster | n/a |
| Time-travel | Bi-temporal Postgres (same as joined reads) | History tables make as-of an indexed seek, not an event replay | n/a |

### "Pull once, use multiple times" topology

```
SOURCE SYSTEMS                            ADAPTERS publish canonical envelope
──────────────────                        (event_id, event_type, subject, payload)
  SF CDC (hot)            ──┐
  SF Bulk API (5-min)     ──┤             ┌──────────────────────────────┐
  AH-Platform @TxnEL      ──┼──► Adapters ─►  AWS MSK  (canonical bus)   │
  AH-Legacy Kafka         ──┤             │  topic: <domain>.<aggregate> │
  Cosmos polling          ──┘             │  partition_key: aggregate_id │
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

**Idempotency:** every canonical event carries a UUID `event_id`. Projector maintains `processed_events` dedup table (TTL=7d). Replay-safe.
**Replay:** `aria-replay --from-offset` or `--from-timestamp`. History tables absorb reapplied versions via `UNIQUE(aggregate_id, version)`. Head rows upsert with `WHERE version > excluded.version` monotonic guard.
**Schema evolution:** new optional fields land in `metadata JSONB` overflow first; promoted to typed columns via additive migration; projector updates field mapping. No projector downtime.
**Projection-correctness audit:** scheduled job samples N aggregates every 15 min, recomputes from S3 archive, alerts on drift > 0.1%.

### Eight concrete picks for engineering meeting sign-off

Each closes one of the tech open questions below.

1. **Event backbone — AWS MSK (Kafka), reusing AH-team's existing cluster.** Closes Q1.
2. **Schema registry — AWS Glue Schema Registry (managed); JSON Schema preferred (matches `policy-submission/v1`).** Closes Q2.
3. **Canonical + analytical store — single Postgres, additive `canonical` schema alongside existing tables.** Closes part of Q3.
4. **Vector store — pgvector through Phase B; Qdrant evaluated at Phase C trigger.** Closes Q3 trigger threshold.
5. **Decision-trace — Postgres partitioned by month; cold tier S3 + Parquet (queryable via Athena / DuckDB ad-hoc).** Closes Q7.
6. **Request/response API — GraphQL primary (joined-context reads, DataLoader batching) + thin REST shim (existing analytics, MCP).** Closes Q4.
7. **Stream consumer — existing Go/Python stack with Confluent Kafka client; no Flink / Kafka Streams in Phase A.** Closes Q5.
8. **Observability — AWS X-Ray for distributed tracing (event-envelope `trace_id` maps directly), CloudWatch for metrics/logs.** Closes Q6.

### Cache (Q8): defer

Architect did not propose a cache layer. Hot reads on Postgres + the event-driven model means cache invalidation is a tractable problem if it becomes one. Decision: re-evaluate at Phase C if p99 read latency exceeds budget; do not pre-build in Phase A.

### Migration / cutover discipline

- Existing tables untouched in Phase A. Projector writes into a new `canonical` schema.
- Each canonical aggregate gets a feature flag (`CANONICAL_POLICY_ENABLED`, etc.). Default off; flip on per aggregate as projector parity confirmed.
- Existing reports flip over one at a time after 30-day parity window (within 0.5% of legacy values).
- ARIA chat continues reading `policy_embeddings`; new `canonical_policy_embeddings` populated in parallel; flip after recall metrics match against a 100-query golden set.
- MCP keeps existing 7 tools; intent-shaped tools register alongside.

## Open questions for engineering review

Park here for the engineering meeting. Each question blocks something; the team owns the call.

### Technical choices (architect has proposed picks above; meeting decides)
1. **Event backbone technology** — architect picks AWS MSK; sign off or push back.
2. **Schema registry technology** — architect picks AWS Glue (JSON Schema); sign off or push back.
3. **Vector store** — architect picks pgvector for Phase A–B with Qdrant trigger at Phase C (>2M vectors or recall <80%); sign off or push back.
4. **Request/response API framework** — architect picks GraphQL primary + REST shim; sign off or push back.
5. **Stream consumer language/framework** — architect picks existing Go/Python + Confluent client; sign off or push back.
6. **Observability stack** — architect picks AWS X-Ray + CloudWatch; sign off or push back.
7. **Decision-trace archive format and cold-tier technology** — architect picks Postgres partitioned + S3/Parquet; sign off or push back.
8. **Cache layer** — architect defers; revisit at Phase C if read p99 exceeds budget.

### Architectural decisions still open
9. **Aggregate decomposition strategy.** Which wire-schema entities become first-class aggregates with their own tables, which fold into discriminator columns, which fold into JSONB on the parent? Examples to resolve:
   - `business` as its own aggregate, or as `account_kind=commercial` + `business_attrs JSONB`?
   - `lifeInsured` as its own aggregate, or as a sub-projection on `canonical_party`?
   - `generalLiability`, `workersComp`, `truckingOperations` as their own aggregates, or as discriminated JSONB on `canonical_policy`?
   - `mortgagee` as a reference table, a homeowners-policy-only sub-block, or a JSONB?
10. **Freshness SLOs** — agreed p95 source→canonical latency for hot CDC vs long-tail bulk. Drives gate G2.
11. **Read-latency budget** — p50 / p95 / p99 targets for canonical reads from agents.
12. **Decision-trace volume projection** — assumed daily volume drives retention design. Phase D gate G7 punts the call; the team should land an estimate now.
13. **Vendor (Prixa) scope on the gateway** — direct canonical reads via gateway with trace, hybrid (read with trace + write via command-router only), or webhook push to Prixa runtime? Affects gateway auth design.
14. **Hiring posture** — full hires for the 3 senior roles (data architect / event-sourcing, agentic eval, MDM/identity), or contractors through Phase A then re-evaluate?
15. **Auth tenancy claim shape** — final form of `aria_agency` / `aria_branch` / `aria_producer` claims for agent identities. Single agency vs multi-agency arrays. Drives gateway scope-narrowing logic.

### Governance / process
16. **Wire-schema versioning policy** — dual-publish window when a wire schema changes (e.g., policy-submission/v1 → v2). Compatibility-mode default.
17. **ADR review cadence** — frequency of ADR review meetings; quorum; approver set.
18. **Cross-team alignment ritual** — ARIA team + AH-Platform team + Cosmos team + SF team. Weekly substrate sync or async?
19. **Eval ground-truth source per agent** — synthetic, replay of historical decisions, AM feedback, or a mix? Drives Phase 7 accuracy job design.
20. **Decision-trace privacy / PII handling** — fields to redact before write (insured names, addresses, phones, emails, SSN, DOB). Affects schema and retention compliance.

---

## Implementation steps

**Already done (committed on branch `aria-as-brain` 2026-05-06):**
- Master plan saved to vault at `services/plans/aria-as-brain/master-plan.md`.
- Five ADRs scaffolded under `adrs/aria-as-brain/`: ADR-011 (proposed), 012 (accepted), 013 (accepted), 014 (accepted), 015 (proposed).
- Cross-linked frontmatter; back-links from master plan to each ADR.

**Next (this session, after exit):**
1. **Update vault master plan** at `services/plans/aria-as-brain/master-plan.md` to mirror the four 2026-05-07 changes: Cosmos deprecated/removed from active sources, FTE-driven framing relaxed, Analytics Agent persona added, authorization story strengthened.
2. **Update ADR-012 (Cosmos disposition)** — flip from "freeze + migrate" to "already deprecated; no migration; canonical_asset / canonical_party data flows from SF + AH-Platform only." Add a 2026-05-07 entry in the decisions log.
3. **Update ADR-013 (Sync mechanisms)** — remove the Cosmos polling row from the per-source table; note three sources (SF, AH-Platform, AH-legacy) instead of four.
4. **Update ADR-014 (Agent surface)** — add the Analytics Agent persona and the strengthened authorization section (5 enforcement points). Add SF-agency identity flow.
5. **Add the architect's tech proposal** as a separate doc: `services/plans/aria-as-brain/engineering-meeting-tech-proposal.md`. Captures the topology diagram, per-purpose mapping (with Analytics Agent row), eight picks, migration discipline. Linked from the master plan.
6. **Optional new ADR-016 — Analytics Agent + Authorization** (proposed). Codifies the agency-scoped MCP, the Analytics Agent capability surface, and the 5-enforcement-point authorization model. Engineering meeting decides whether this warrants its own ADR or stays as a section in ADR-014.
7. **Commit + push** to the existing `aria-as-brain` branch.
8. **Engineering meeting** reviews against the 20 open questions. Decisions recorded back into master plan and individual ADR amendments. ADR-011 flips `proposed → accepted` once the meeting closes.
9. **Once tech picks resolve**, create the Jira epic + child stories per phase. Phase A is the first sprint plan; Phases B–D are roadmap items.

---

## Decisions assumed without explicit user confirmation (flag if wrong)

- **AH-Platform team owns identity-resolver and command-router**; ARIA team owns canonical store, projector, RAG, decision-trace, agent gateway. Per ADR-004 §6.
- **Vendor (Prixa) cannot contribute to substrate**; build is strictly Renegade core eng. Per ADR-007 P3.
- **Cost discipline: prefer reusing existing infrastructure over standing up new clusters** when the architecture allows. Specific tech choices (event backbone, schema registry, vector store, cache, observability stack) are deferred to the build phase and evaluated against current org tooling.
- **Existing ARIA chat / 9 reports / MCP server stay green throughout** — every migration tagged additive-only with kill-switches.

---

## Vault artifacts to create

This plan is the start of an ADR program. Concrete documents:

- `adrs/adr-011-aria-as-brain-charter.md` — the umbrella charter promoting the ARIA-as-Brain framing above ADR-003 / ADR-004 / ADR-007. Establishes the three-layer wire/store/API model and the four locked architectural decisions.
- `adrs/adr-012-cosmos-disposition.md` — modernize vs freeze-and-migrate. Hardstop for `canonical_asset`.
- `adrs/adr-013-canonical-sync-mechanisms.md` — per-source ingestion strategy (SF hybrid CDC + bulk, AH-Platform transactional-event adapter, AH-legacy bridge, Cosmos polling).
- `adrs/adr-014-aria-agent-surface.md` — events-primary contract, agent identity / scope semantics, MCP tool philosophy.
- `adrs/adr-015-decision-trace-schema-and-retention.md` — three-aggregate model (decision / proposal / outcome), retention tiering, eval-harness integration.
- `services/aria.md` — major rewrite at end of Phase A to reflect canonical responsibilities; smaller updates per phase.
- `services/agencyheight-platform.md` — update when identity service v1 and command-router v1 ship.
- `services/cosmos.md` — update on disposition execution.

Existing primitives to reuse (not redesign):
- 21 canonical aggregates from `renegade_roadmap/zero-touch/source-of-authority.md` (extended by `policy-submission/v1` to ~28–30 once decomposed).
- 75+ canonical events from `renegade_roadmap/zero-touch/canonical-events-v0.md`.
- `renegade_party_id` + crosswalk schema from `renegade_roadmap/zero-touch/identity-resolution.md`.
- `policy-submission/v1` JSON Schema (the wire-format source of truth for service-to-service communication).
- ARIA's existing read substrate, embedding pipeline cadence, and MCP server pattern (per `services/aria.md`).

---

## Verification (capability acceptance, per phase)

**Phase A acceptance (M3):**
1. Replay an event window from archive into the canonical store → spot-check field fidelity for 10 random policies vs the source of truth.
2. Issue a `createQuote` command with idempotency key → second retry returns the same canonical quote ID; the canonical quote projects within an agreed freshness window (target <60s on hot path).
3. Existing ARIA chat regression suite runs green; the 9 analytics reports still serve correct data.
4. Identity bootstrap covers ≥95% of the validation set; spot audit of 100 merges shows <0.1% false-merge.

**Phase B acceptance (M6):**
1. Renewal Agent canary makes 100 decisions in pre-prod against canonical; every decision lands in the trace store with full read-context references. Accept/edit/reject rates are measurable.
2. Cosmos disposition executed: if modernize, the legacy carrier blobs are removed and the service stack is current; if migrate, `canonical_asset` projects live with a parity checker against current Cosmos truth.
3. AH-Platform `crm.leads` accepts writes from command-router; `canonical_lead` projects within freshness window; legacy AH continues to mirror for read.
4. Two new RAG indexes populated and queryable via the MCP intent tools.

**Phase C acceptance (M9):**
1. Joined-context query (policy + party + account + coverages + recent endorsements + last quote) returns within p50 read budget.
2. Time-travel: canonical_policy queried as-of an arbitrary past timestamp reproduces source state within ±60s.
3. Vendor-agent stream subscription delivers next N canonical events for an agency without polling.
4. Eval Phase 7: weekly accuracy report shows Renewal Agent acceptance ≥80%, hallucination <5%.

**Phase D acceptance (M12):**
1. Decision-trace volume curve at projected agent count — current store holds OR migration to a specialized event-store is complete with bake test.
2. Operational runbook covers projection lag, replay, identity merge, command-router DLQ, decision-trace archive, RAG re-embed.
3. SLO dashboard shows agreed freshness, read latency, and trace-write latency targets.
4. Productization decision (yes / no / defer) recorded with multi-tenant readiness report attached.

**End-state verification (M12):** one operator can answer "what does ARIA do" by running an end-to-end demo that exercises every surface — canonical read, time-travel, event subscription, MCP intent tool, decision-trace query, eval report — without invoking SF, AH-Platform, AH-legacy, or Cosmos directly. **The brain stands alone in front of agents.**

