---
title: ARIA-as-Brain — Execution Backlog (Phase 0 → D)
status: active
owner: parakram (PM)
date: 2026-05-18
horizon: 12 months + 2-week pre-flight (Phase 0)
tags: [plan, aria, backlog, pm, tracking, sprints]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
phase_0: "[[services/plans/aria-as-brain/phase-0-pre-flight]]"
---

# ARIA-as-Brain — Execution Backlog

**Single source of truth** for "what's next, who owns it, what's done" across the full ARIA-as-Brain program.

Updated each sprint. Commits to the `aria-as-brain` branch reference task IDs in the subject so the git log doubles as an audit trail of completion.

**Status legend:** ⬜ open · 🔄 in-progress · ✅ done · ⛔ blocked · 🚫 cancelled · 📋 not-yet-started

---

## Phase index

| Phase | Window | Theme | Tracker doc | Status |
|---|---|---|---|---|
| **Phase 0** | 2026-05-18 → 2026-06-01 (2 wk pre-flight) | Ratify ADRs, SF describes, scaffolding | [[services/plans/aria-as-brain/phase-0-pre-flight]] | 🔄 in-progress |
| **Phase A** | M1–M3 (2026-06 → 2026-08) | Substrate v0: canonical store, SF projector, GraphQL gateway v0, decision-trace skeleton, 3 wire schemas published | TBD (will land as `phase-a-sprint-tracker.md`) | 📋 not started |
| **Phase B** | M4–M6 (2026-09 → 2026-11) | RAG plurality + identity v1 + Renewal canary + selective AH integration (3 aggregates) | TBD | 📋 not started |
| **Phase C** | M7–M9 (2026-12 → 2027-02) | Command router v1 + GraphQL/SSE full surface + wire-shape recomposition + time-travel | TBD | 📋 not started |
| **Phase D** | M10–M12 (2027-03 → 2027-05) | Scale + eval + productization optionality | TBD | 📋 not started |

---

## Phase 0 — Pre-flight (active; details in [[services/plans/aria-as-brain/phase-0-pre-flight]])

38 tasks. Summary:

| Section | Open | In-progress | Done | Blocking Phase A? |
|---|---|---|---|---|
| A — Engineering meeting ratifications (P0-001 … P0-009) | 9 | 0 | 0 | yes |
| B — SF describes (P0-010 … P0-013) | 4 | 0 | 0 | yes |
| C — Cross-team alignment (P0-014 … P0-018) | 5 | 0 | 0 | no (Phase B blockers) |
| D — Engineering setup (P0-019 … P0-027) | 9 | 0 | 0 | partial (P0-019, P0-025, P0-032 block) |
| E — PM governance (P0-028 … P0-033) | 6 | 0 | 0 | partial (P0-032, P0-033 block) |
| F — Wire-schema ADR finalization (P0-034 … P0-038) | 5 | 0 | 0 | no |

Phase 0 exit criteria (10 must-close items) listed in `phase-0-pre-flight.md`.

---

## Phase A — Substrate v0 (M1–M3, ~13 weeks of engineering)

**Theme:** SF-only pilot. Prove canonical store + projector + GraphQL gateway + decision-trace skeleton work end-to-end against one source system.

**Estimated capacity:** 3 engineers + 1 contractor, ~12 wks. Buffer for unknowns: 20%.

### A.1 Canonical store + schema namespace setup (M1)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-001** | Create `canonical` / `agent` / `rag` schemas in ARIA Postgres (migration `000_create_schemas.sql`) | postgres-dev | 📋 | Schemas exist in pre-prod; role grants applied; CI migration test green |
| **A-002** | Land `canonical.policy` + `canonical.policy_history` table (DDL + indexes) | postgres-dev | 📋 | Bi-temporal columns; composite index `(aggregate_id, known_until DESC, effective_at DESC)`; Radar partial index preserved |
| **A-003** | Land `canonical.account` + history | postgres-dev | 📋 | Discriminator `account_kind`; `business_attrs JSONB` per ADR-021 decomposition default |
| **A-004** | Land `canonical.contact` + history | postgres-dev | 📋 | `role ENUM`, `is_primary BOOLEAN` |
| **A-005** | Land `canonical.party` + history (identity bootstrap target) | postgres-dev | 📋 | `renegade_party_id` UUID; crosswalk columns for SF Contact/Account |
| **A-006** | Land `canonical.quote` + history | postgres-dev | 📋 | One row per (carrier, submission, status) |
| **A-007** | Land `canonical.coverage` + history | postgres-dev | 📋 | `coverage_type` typed |
| **A-008** | Land `canonical.submission` + history | postgres-dev | 📋 | Provenance envelope; wire_schema_version |
| **A-009** | Land `canonical.endorsement` + history (empty in Phase A; populated Phase B) | postgres-dev | 📋 | `lifecycle_state ENUM` discriminator; single table |
| **A-010** | Land `canonical.claim` + history (8 records project in Phase A smoke test) | postgres-dev | 📋 | First-class table; bi-temporal `date_of_loss` / `fnol_filed_at` |
| **A-011** | Land `canonical.driver`, `canonical.asset` (vehicle + dwelling), `canonical.location` | postgres-dev | 📋 | Asset discriminator; multi-location support for BOP/commercial_property/trucking |
| **A-012** | Land `agent.decision`, `agent.action_proposal`, `agent.action_outcome`, `agent.eval_run` (Phase A skeleton; Phase B v1 wires up real writes) | postgres-dev | 📋 | Tables exist; first dummy decision logged |
| **A-013** | Land `rag.embedding` partitioned table (`embedding_model` partition column) | postgres-dev | 📋 | Initial partition for OpenAI 1536d matches existing policy_embeddings; additive only |

### A.2 SF ingestion (M1–M2)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-014** | `sf-canonical-bridge` MVP: subscribe to SF Pub/Sub API for first hot-set event (`policy.bound`) | go-dev | 📋 | One event flowing end-to-end into MSK |
| **A-015** | Extend bridge to all 6 Phase A hot-set events (policy.bound/cancelled/lapsed, endorsement_applied, quote.received, account.merged) | go-dev | 📋 | All 6 events publishing to MSK with canonical envelope |
| **A-016** | Bulk API 2.0 puller (5-min cadence) for long-tail SF objects | go-dev | 📋 | Long-tail flows through same MSK pipe |
| **A-017** | 15-min Bulk reconciler for drift repair | go-dev | 📋 | Catches anything CDC misses; counts against Bulk budget |
| **A-018** | One-time hydration script for existing 60K+ policies → canonical.policy | python-dev | 📋 | Initial canonical state matches SF Radar canonical filter |

### A.3 Projector (M2)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-019** | `aria-projector` service MVP: stateless MSK consumer | go-dev | 📋 | Consumes one topic; writes one row to canonical |
| **A-020** | Idempotency: `canonical.processed_events(event_id PK, processed_at)` table + dedup check | go-dev | 📋 | Replay-safe: re-processing same `event_id` is a no-op |
| **A-021** | Version-monotonic upsert: `ON CONFLICT (aggregate_id) DO UPDATE WHERE version < EXCLUDED.version` | go-dev | 📋 | Out-of-order events don't regress state |
| **A-022** | Fan-out: one canonical event writes to multiple aggregates (e.g. policy.bound → submission + account + contacts + policy + quote + coverages) | go-dev | 📋 | `policy.bound` event decomposes into all parent + child rows |
| **A-023** | Schema evolution: unknown fields land in `metadata JSONB` overflow | go-dev | 📋 | New optional field appears as JSON without code change |
| **A-024** | Projection-correctness audit: 15-min sampler compares canonical to S3 archive | go-dev | 📋 | Drift > 0.1% alerts |

### A.4 GraphQL gateway v0 (M2–M3)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-025** | `aria-agent-gateway` MVP: health check + Auth0 JWT validation | go-dev | 📋 | Returns 200 for valid JWT; 401 for missing/invalid |
| **A-026** | Scope-narrowing middleware: applies `WHERE agency_id IN jwt.aria_agency` on every read | go-dev | 📋 | Cross-agency leakage test: two different agency JWTs return disjoint results |
| **A-027** | GraphQL types: `Policy`, `Account`, `Quote`, `Coverage`, `Contact`, `PolicyContext` | go-dev | 📋 | SDL committed; types resolve against canonical.* |
| **A-028** | Query: `policy(id, asOf: DateTime)` | go-dev | 📋 | Returns current state; `asOf` returns history-table row at that timestamp |
| **A-029** | Query: `policyContext(policyId)` joined-context with DataLoader batching | go-dev | 📋 | p50 < 50ms; no N+1 |
| **A-030** | REST shim: `/v1/canonical/policy/:id`, `/v1/canonical/policy/:id/context` | go-dev | 📋 | Mirrors GraphQL surface |

### A.5 SSE subscriptions (M3)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-031** | SSE subscription endpoint (`/v1/stream/agency/:id/events`) | go-dev | 📋 | Filters MSK stream by `aggregate.subject.agency_id ∈ jwt.aria_agency` |
| **A-032** | Stream delivers 5 Phase A canonical events to test endpoint | go-dev | 📋 | Pre-prod SF event fires → reaches test client within p95 latency |
| **A-033** | Decision-trace `gateway_access_log` writes on every read | go-dev | 📋 | Every gateway request writes an access-log row |

### A.6 Wire schemas (M3)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-034** | Commit `endorsement-event/v1.json` to `renegade-domain` | architectural lead | 📋 | After P0-034 accepted; Glue registered as `renegade-endorsement-event-v1` |
| **A-035** | Commit `claim-event/v1.json` to `renegade-domain` | architectural lead | 📋 | After P0-035 accepted; Glue registered |
| **A-036** | CONSUMERS.md for all 3 wire schemas | architectural lead | 📋 | Lists Renegade-internal + Prixa as known consumers |
| **A-037** | Generated clients published (JVM, TS, Go, Python) | architectural lead | 📋 | CI publishes; consumed by aria-projector + aria-agent-gateway |

### A.7 Decision-trace skeleton (M3)

| ID | Task | Owner | Status | Acceptance |
|---|---|---|---|---|
| **A-038** | First dummy decision logged into `agent.decision` | python-dev | 📋 | Smoke test; chains decision → proposal → outcome → eval_run |

### A.8 Verification (end M3 acceptance criteria)

| ID | Acceptance criterion | Owner | Status |
|---|---|---|---|
| **A-AC-1** | Replay 5-event window from MSK archive → spot-check 10 random policies match SF VRNA within freshness window | engineering team | 📋 |
| **A-AC-2** | `endorsement-event/v1` schema committed, Glue-registered, ARIA + AH-Platform sign off | architectural lead | 📋 |
| **A-AC-3** | `claim-event/v1` schema committed; 8 existing VRNA claims project into `canonical.claim` | engineering team | 📋 |
| **A-AC-4** | GraphQL gateway in pre-prod: `policy(id)` + `policyContext(policyId)` correctly scope-narrowed | engineering team | 📋 |
| **A-AC-5** | SSE delivers 5 Phase A canonical events within p95 freshness | engineering team | 📋 |
| **A-AC-6** | `is_test_data` filter active across all reads | engineering team | 📋 |

**Phase A demo deliverable:** end-to-end flow from `policy.bound` SF event → MSK → projector → canonical.policy → GraphQL `policyContext(policyId)` query returning the new policy → SSE delivering the event to a subscribed test client. Demo-able for leadership at M3 review.

---

## Phase B — RAG plurality + Identity v1 + Renewal canary + selective AH (M4–M6)

**Theme:** First visible "agent doing work" lands. Renewal Agent canary runs in pre-prod against canonical. Two new RAG indexes. AH integration begins for the 3 AH-unique aggregates per ADR-021.

### B.1 Identity service v1 (M4)

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-001** | Identity service: confidence-thresholded matching + manual review queue | 📋 | <0.1% false-merge live; >95% coverage on validation set |
| **B-002** | SF Contact/Account → `canonical.party` bootstrap | 📋 | Phase A identity bootstrap promoted to v1 |
| **B-003** | (Conditional on P0-014) Producer-identity migration AH-Platform → SF if ADR-004 §6 amendment lands | 📋 | If not, skip; producer attributes still derive from SF User |

### B.2 Renewal canary prerequisites (M4–M5)

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-004** | `canonical_renewal` synthetic aggregate + cron emitter | 📋 | Renewal events fire 60 days before expiration |
| **B-005** | `canonical.endorsement` projector live (consumes `policy.endorsement_applied` from Phase A hot-set) | 📋 | 100+ endorsements project; lifecycle state transitions traceable |
| **B-006** | RAG index #3: `customer_profile_embeddings` | 📋 | Semantic recall > 80% on test set |
| **B-007** | RAG index #4: `carrier_appetite_embeddings` (Athena-fed) | 📋 | Populated for top-10 carriers |
| **B-008** | Decision-trace v1 with full read-context references | 📋 | Renewal canary's first 100 decisions traced |

### B.3 Renewal canary (M5)

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-009** | Prixa Renewal Agent canary integration with ARIA's GraphQL surface | 📋 | First vendor agent against canonical |
| **B-010** | 3-month MCP handoff period begins | 📋 | Per ADR-014; bi-weekly Prixa MCP review |
| **B-011** | Decision-trace dashboard | 📋 | Accept/edit/reject rate measurable |

### B.4 AH integration (M5–M6) — two tracks per ADR-021 (dual-wholesaler revised)

**Track 1 — AH-unique aggregates (wholesaler-independent):**

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-012** | AH-Platform `@TransactionalEventListener` adapter — Track 1 scope | 📋 | Publishes `agent_profile.changed`, `onboarding.status_changed`, plus shared lead-gen events |
| **B-013** | `canonical.agent_profile` projector + table | 📋 | Marketplace-facing agent profile data |
| **B-014** | `canonical.onboarding_progress` projector + table | 📋 | Agent signup lifecycle state |
| **B-015** | `canonical.lead` projector + table (depends on P0-016 lead-gen platform design) | 📋 | With `source_of_reference` attribution |

**Track 2 — non-Renegade-wholesaled flows (depends on AH-Platform `crm` / `billing` / `market` schema fill):**

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-021** | `wholesaler_id` discriminator added to canonical.policy / .account-policy-link / .billing_invoice / .commission / .carrier_appointment | 📋 | Schema migration; Renegade-wholesaled = sentinel UUID, others populated from AH-Platform observations |
| **B-022** | `canonical.wholesaler` reference table | 📋 | Populated with Renegade + known external wholesalers; source TBD per ADR-021 open Q |
| **B-023** | AH-Platform `@TransactionalEventListener` adapter — Track 2 scope on `crm.policy` / `crm.account` / `crm.endorsement` for non-Renegade-wholesaled rows | 📋 | Depends on AH-Platform CRM schema fill |
| **B-024** | `canonical.billing_invoice` projector (Track 2): non-Renegade rows from AH-Platform `billing` | 📋 | Renegade-wholesaled rows project from SF (Phase A onward); this adds AH-sourced non-Renegade rows |
| **B-025** | `canonical.commission` projector (Track 2) | 📋 | same split |
| **B-026** | `canonical.carrier_appointment` projector (Track 2) | 📋 | Renegade carriers in SF; other-wholesale / AH-direct carriers in AH-Platform `market` |

### B.5 SF hot-set expansion (M5)

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-016** | Phase B hot-set events activate: `account.created`, `lead.created`, `submission.created`, `claim.fnol_filed` | 📋 | 4 events added; total 10 |
| **B-017** | `claim.fnol_filed` CDC active (depends on P0-011 field mapping fix) | 📋 | At least one FNOL flows in pre-prod |

### B.6 GraphQL Endorsement + Claim types (M6)

| ID | Task | Status | Notes |
|---|---|---|---|
| **B-018** | GraphQL `Endorsement` type + queries (`endorsement`, `endorsements`) | 📋 | Scope-narrowed |
| **B-019** | GraphQL `Claim` type + queries | 📋 | Scope-narrowed |
| **B-020** | SSE subscriptions for `policy.endorsement.requested.v1`, `claim.fnol_filed.v1` | 📋 | Real-time stream to subscribed agents |

### B.7 Phase B verification (end M6)

| ID | Acceptance criterion | Status |
|---|---|---|
| **B-AC-1** | Renewal Agent canary makes 100 decisions; each traced with read-context refs | 📋 |
| **B-AC-2** | `canonical.endorsement` populated with 100+ endorsements; state transitions traceable | 📋 |
| **B-AC-3** | `claim.fnol_filed` CDC active; first FNOL in pre-prod | 📋 |
| **B-AC-4** | 3 AH aggregates populated via selective adapter | 📋 |
| **B-AC-5** | GraphQL `Endorsement` and `Claim` types queryable with scope narrowing | 📋 |
| **B-AC-6** | End-to-end demo: AM submits endorsement in SF → projects in canonical within p95 → Prixa receives SSE → GraphQL returns updated state | 📋 |

**Phase B demo:** Renewal Agent canary visible to AMs. Patience-valley exit.

---

## Phase C — Command router v1 + full GraphQL/SSE + wire-shape + time-travel (M7–M9)

**Theme:** Wrap the substrate in a normalized read API for vendor agents. Wire-shape recomposition. Time-travel queries.

### C.1 Command router v1 (M7)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-001** | Command router service: `createQuote`, `qualifyLead`, `bindPolicy`, `requestEndorsement`, `requestCancellation`, `mergeParty` | 📋 | All 6 with idempotency + retry + DLQ; chaos tests pass |
| **C-002** | Idempotency tokens (`Idempotency-Key` header); per-aggregate write paths | 📋 | Retry returns same canonical ID |

### C.2 Full GraphQL surface (M7)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-003** | All Phase A + B + C aggregates queryable via GraphQL | 📋 | p50 < 50ms for `policyContext` |
| **C-004** | Wire-shape recomposition endpoint: `GET /v1/wire/policy-submission/:id` | 📋 | Returns `policy-submission/v1`-conformant JSON validated against schema |

### C.3 Time-travel (M8)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-005** | `policy(id, asOf: DateTime)` returns historically-correct state | 📋 | Verified against SF audit history ±60s |
| **C-006** | All aggregates support as-of queries via history tables | 📋 | Composite index makes seeks |

### C.4 Cosmos sunset confirmation / canonical_asset complete (M8)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-007** | `canonical.asset` (vehicle + dwelling) fully populated from SF (Cosmos already deprecated per ADR-012) | 📋 | Fidelity vs prior Cosmos data: matched for migrated records |

### C.5 RAG #5: claims similarity (M8)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-008** | `claims_similarity_embeddings` index | 📋 | Preps Phase 12 claims service |

### C.6 Eval Phase 7 accuracy job (M9)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-009** | Phase 7 accuracy job runs weekly on Renewal + Quoting + Cross-sell agents | 📋 | The open `services/aria.md` line 110 item closes |
| **C-010** | Accuracy report shows Renewal Agent acceptance ≥80%, hallucination <5% | 📋 | |

### C.7 Source-agnostic frozen + Prixa MCP handoff (M8–M9)

| ID | Task | Status | Notes |
|---|---|---|---|
| **C-011** | MCP "canonical mode" toggle — vendor agents cannot bypass | 📋 | Per ADR-014 |
| **C-012** | Prixa MCP handoff: code transferred to Renegade | 📋 | 3-month window ends M8 (per ADR-014); Renegade owns MCP thereafter |

### C.8 Phase C verification (end M9)

| ID | Acceptance criterion | Status |
|---|---|---|
| **C-AC-1** | Wire-shape recomposition validates against schema | 📋 |
| **C-AC-2** | Time-travel reproduces source state ±60s | 📋 |
| **C-AC-3** | Vendor-agent stream subscription delivers events without polling | 📋 |
| **C-AC-4** | Eval Phase 7 weekly report green | 📋 |

---

## Phase D — Scale, eval, optionality (M10–M12)

**Theme:** Stop building substrate. Harden and instrument. Make it boring.

### D.1 Decision-trace at agent volume (M10)

| ID | Task | Status | Notes |
|---|---|---|---|
| **D-001** | Partition decision-trace tables by month | 📋 | Hot 90d / warm 1y / cold 7y |
| **D-002** | S3 + Parquet cold archive | 📋 | Athena/DuckDB queryable for compliance |
| **D-003** | Gate G7: Postgres-only or hybrid OLAP store? | 📋 | Decided based on observed volume |

### D.2 RAG #6: cross-sell propensity (M10)

| ID | Task | Status | Notes |
|---|---|---|---|
| **D-004** | `cross_sell_propensity_embeddings` index | 📋 | W-11 cross-sell agent uses this |

### D.3 Multi-tenant readiness review (M11)

| ID | Task | Status | Notes |
|---|---|---|---|
| **D-005** | Productization optionality artifact: public canonical schema docs + SDK examples | 📋 | Internal NDA; exec can decide yes/no on Option B revisit |
| **D-006** | Multi-tenant readiness report | 📋 | "No >3-month rework needed" |

### D.4 Phase 12 claims service design (M12)

| ID | Task | Status | Notes |
|---|---|---|---|
| **D-007** | `canonical.claim` aggregate spec'd for full Phase 12 lifecycle | 📋 | Build is a separate program |

### D.5 Operational handoff (M12)

| ID | Task | Status | Notes |
|---|---|---|---|
| **D-008** | Runbook: projection-lag, replay, identity-merge, command-router DLQ, decision-trace archive, RAG re-embed | 📋 | |
| **D-009** | SLO dashboard published | 📋 | source→canonical p95, canonical read p95, decision-trace write p95 |
| **D-010** | Sustained 2–3 FTE mode | 📋 | Substrate is boring; team can focus on next thing |

---

## Risk register

| Risk | Likelihood | Impact | Mitigation owner | Status |
|---|---|---|---|---|
| Engineering meeting drags; ADRs 017/018/021 not ratified in 2 weeks | Med | High (gates Phase A) | parakram (PM) | ⬜ |
| SF describe surfaces multiple field-mapping bugs beyond claims | Low | Med | salesforce-dev | ⬜ |
| ADR-004 §6 amendment (producer identity SoR) doesn't land | Med | Low for Phase A; Med for Phase B identity service | architectural lead | ⬜ |
| Wholesale-books-in-SF product+finance ratification slow | Med | High for Phase B billing/commissions/licensing/market aggregates | parakram → product+finance | ⬜ |
| Lead-gen platform design unresolved by Phase B M4 | Med | High for `canonical.lead` | architectural lead + AH-Platform team | ⬜ |
| Phase A staffing not at 3 engineers by 2026-06-01 | Med | High | engineering management | ⬜ |
| Prixa Renewal Agent canary integration slips past M5 | Low | Med (delays patience-valley exit) | parakram (PM) | ⬜ |
| SF event delivery cap (25K/day) bites earlier than expected | Low | Med (mitigated by hybrid CDC + Bulk; gate G2 catches it) | go-dev | ⬜ |
| Memory ceiling on `aria-projector` for full-stream operations (déjà vu of OOM bug) | Low | Med | go-dev | ⬜ — sized at 2 vCPU / 4 GB per aria-staging-fullsync; refactor to stream-process is a follow-up |
| Decision-trace volume scales past Postgres comfortably | Low (Phase D problem) | Med | go-dev | ⬜ |
| Wire-schema v2 needed before 6-month dual-publish discipline tested | Low | Low | architectural lead | ⬜ |
| Dual-wholesaler model adds canonical-store complexity (wholesaler_id discriminator on multiple aggregates) | Low | Med | architectural lead + postgres-dev | ⬜ — captured in ADR-021 revised; discriminator-pattern standard |
| AH-Platform `crm` schema fill timeline slips → Phase B Track 2 (non-Renegade-wholesaled CAP) projection delayed | Med | Med | AH-Platform team + parakram (PM) | ⬜ — Phase B M5 dependency; Track 1 (AH-unique) ships independently |

---

## Decision log

| Date | Decision | ADR | Status |
|---|---|---|---|
| 2026-05-06 | ARIA-as-Brain charter; 4 architectural decisions locked | ADR-011 | ✅ |
| 2026-05-06 | Cosmos disposition: freeze + migrate (already deprecated 2026-05-07) | ADR-012 | ✅ |
| 2026-05-06 | Hybrid CDC + Bulk SF ingestion | ADR-013 | ✅ |
| 2026-05-06 | Agent surface events-primary, queries-secondary | ADR-014 | ✅ |
| 2026-05-06 | Decision-trace 3-aggregate model | ADR-015 | ✅ |
| 2026-05-07 | Analytics Agent + 5-enforcement-point auth | ADR-016 | ✅ |
| 2026-05-11 | SF hot-set 6 Phase A + 4 Phase B events enumerated | ADR-013 revised | ✅ |
| 2026-05-11 | GraphQL primary + Prixa-built MCP with 3-month handoff | ADR-014 revised | ✅ |
| 2026-05-17 | Schema namespace `canonical.*` / `agent.*` / `rag.*` | ADR-017 | ✅ (accepted 2026-05-18 eng meeting; P0-002) |
| 2026-05-17 | Wire-schema family governance (JSON Schema + Glue + 6-month dual-publish) | ADR-018 | ✅ (accepted 2026-05-18 eng meeting; P0-003) |
| 2026-05-17 | `endorsement-event/v1` shape | ADR-019 | 🔄 (proposed; awaits P0-012/013 SF describe) |
| 2026-05-17 | `claim-event/v1` FNOL-only shape | ADR-020 | 🔄 (proposed; awaits P0-010 SF describe) |
| 2026-05-18 | Phase A SF-only pilot; Renegade-wholesaler model (initial draft) | ADR-021 | ✅ (accepted 2026-05-18 eng meeting; P0-004) |
| 2026-05-18 (revised same day) | Dual-wholesaler correction: Renegade is one of N wholesalers; AH-Platform retains SoR for non-Renegade-wholesaled flows; canonical aggregates gain `wholesaler_id`; Phase B AH integration runs on 2 tracks | ADR-021 (revised) + ADR-013 (revised) | ✅ (accepted 2026-05-18) |
| 2026-05-18 | Engineering meeting ratified P0-001 through P0-009: ADRs 017, 018, 021 flipped `proposed → accepted` | ADR-017, ADR-018, ADR-021 | ✅ |
| 2026-05-18 | ARIA monorepo, multi-module structure: all new deployables (aria-agent-gateway, aria-projector, sf-canonical-bridge) land as modules under `aria/services/`; wire schemas under `aria/libs/renegade-domain/`; central `aria/migrations/{public,canonical}/`. Each service: own Dockerfile + ECR + ECS service. paths-filter@v3 selective CI. | ADR-022 | ✅ (accepted) |

---

## Commit-message discipline

Every commit on the `aria-as-brain` branch references the task ID(s) it advances:

```
docs(aria-as-brain): [P0-002] ratify ADR-017 — schema namespace accepted
feat(aria-as-brain): [A-001 A-002] land canonical schema + canonical.policy DDL
fix(aria-as-brain): [P0-011] fix CLAIM_FIELDS in field_mapping.py per sf-describe
```

When a commit closes multiple tasks, list them space-separated. PR descriptions reference the parent epic / phase.

Git log becomes the audit trail. `git log --grep '\[P0-' --oneline` returns the full Phase 0 history. Same for Phase A (`A-`), etc.

---

## How this doc evolves

- **Phase 0**: tasks tracked here + in `phase-0-pre-flight.md`. As tasks close, the status emoji updates in both docs.
- **Phase A onward**: per-phase sprint trackers land as separate docs (`phase-a-sprint-tracker.md`, etc.) when each phase begins. This master backlog stays the high-level index.
- **Per sprint**: at sprint review, update task statuses; identify new tasks; move items between phases if scope shifts.
- **At phase exit**: archive the phase's tasks (status changes to ✅ across the board), capture lessons-learned in the phase tracker, move to next phase.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/phase-0-pre-flight]]
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[services/plans/aria-as-brain/engineering-meeting-tech-proposal]]
- ADR-011 through ADR-021 in `[[adrs/aria-as-brain/]]`
