---
title: ARIA-as-Brain — Backlog
owner: parakram
updated: 2026-05-18
---

# Backlog

Single source of truth for "what's next, who owns it, what's done" across the full ARIA-as-Brain program. Commits to the `aria-as-brain` branch reference task IDs in the subject so the git log doubles as an audit trail of completion.

**Status legend:** ⬜ open · 🔄 in-progress · ✅ done · ⛔ blocked · 🚫 cancelled · 📋 not-yet-started

**Commit pattern:** `<type>(aria-as-brain): [P0-NNN | A-NNN] description`. Single task ID per commit when possible.

**Branching model (locked 2026-05-19, decisions.md §P4):** All ARIA-as-Brain work commits directly to the long-lived `develop` branch in `renegade-org/aria`. No per-task PRs. CI runs on every push to `develop`. One consolidated PR `develop → main` lands after Phase A validation completes. Parallel agent batches may use short-lived worktrees but their commits merge into `develop` without ceremony (cherry-pick or fast-forward, no review on develop).

---

## Phase index

| Phase | Window | Theme | Status |
|---|---|---|---|
| **Phase 0** | 2026-05-18 → 2026-06-01 (2 wk pre-flight) | Ratify decisions, SF describes, scaffolding | 🔄 in-progress (P0-001 → P0-009 ✅) |
| **Phase A** | M1–M3 (2026-06 → 2026-08) | Substrate v0: canonical store, SF projector, GraphQL gateway v0, decision-trace skeleton, 3 wire schemas | 📋 not started |
| **Phase B** | M4–M6 (2026-09 → 2026-11) | RAG plurality + identity v1 + Renewal canary + selective AH (dual-wholesaler two-track) | 📋 not started |
| **Phase C** | M7–M9 (2026-12 → 2027-02) | Command router v1 + GraphQL/SSE full surface + wire-shape recomposition + time-travel | 📋 not started |
| **Phase D** | M10–M12 (2027-03 → 2027-05) | Scale + eval + productization optionality | 📋 not started |

---

## Phase 0 — Pre-flight (active)

**Window:** 2026-05-18 → 2026-06-01
**Exit criterion:** all blocking items closed → Phase A coding starts 2026-06-02

### A. Engineering meeting (✅ done 2026-05-18)

All ratified at engineering meeting:

| ID | Item | Status |
|---|---|---|
| **P0-001** | Schedule engineering meeting | ✅ done |
| **P0-002** | Ratify schema namespace (`canonical.*` / `agent.*` / `rag.*`) | ✅ done |
| **P0-003** | Ratify wire-schema family governance | ✅ done |
| **P0-004** | Ratify SF-only pilot + Renegade-wholesaler model (dual-wholesaler revised same day) | ✅ done |
| **P0-005** | Confirm wire-inbound path = events-only (no direct POST to ARIA, including SF) | ✅ done |
| **P0-006** | Ratify aggregate decomposition defaults (business folded into account; mortgagee/life_insured/GL/WC/trucking as JSONB; single canonical.endorsement with lifecycle_state ENUM) | ✅ done |
| **P0-007** | Agree freshness SLOs (hot CDC p95 <10s; Bulk long-tail p95 <8m) | ✅ done |
| **P0-008** | Agree read-latency budget (per-aggregate p50 <10ms; policyContext p50 <50ms, p95 <200ms) | ✅ done |
| **P0-009** | Lock endorsement lifecycle decomposition (single table + ENUM) | ✅ done |

### B. SF describes (data pre-flight)

| ID | Item | Owner | Status | Blocking? |
|---|---|---|---|---|
| **P0-010** | Run `make sf-describe OBJ=VRNA__Claims__c` in production org | salesforce-dev | ✅ done — output captured in [[services/plans/aria-as-brain/engineering/field-mappings/p0-describes-2026-05-18\|p0-describes-2026-05-18]] | yes (blocks `claim-event/v1` finalization) |
| **P0-011** | Fix `field_mapping.py:460–471` CLAIM_FIELDS based on P0-010 | python-dev | ✅ done (PR #7 — commit `34e1148`; 130 tests green) | yes |
| **P0-012** | Run `make sf-describe OBJ=VRNA__Change_Request_Endorsement__c` | salesforce-dev | ✅ done — see p0-describes-2026-05-18 | yes |
| **P0-013** | Map VRNA status picklist → `EndorsementState` enum | architectural lead + salesforce-dev | ✅ done — enum **collapsed to `requested \| applied`** (no approved/declined exists in VRNA). Type discriminator filters to `Endorsement \| Change Request \| Audit \| Reinstatement`. See p0-describes-2026-05-18. | yes |

### C. Cross-team alignment (Phase B blockers, not Phase A)

| ID | Item | Owner | Status | Blocks |
|---|---|---|---|---|
| **P0-014** | Producer identity in dual-wholesaler — ADR-004 §6 clarification | core engineering | ⬜ | Phase B M4 |
| **P0-015** | Renegade-wholesale-books-in-SF ratified by product + finance | parakram → product + finance | ⬜ | Phase B billing/commissions |
| **P0-016** | Lead-gen platform design — new service vs SF Lead extension vs fan-out | parakram + architectural lead + AH-Platform | ⬜ | Phase B `canonical.lead` |
| **P0-017** | Prixa team awareness — Phase A timeline, GraphQL surface design, 3-month MCP handoff | parakram (PM) | ⬜ | Phase B M5 communication |
| **P0-018** | AH-Platform team awareness — Phase A defers AH; Phase B selective 3-aggregate scope | parakram (PM) | ⬜ | Phase B alignment |

### D. Engineering scaffolding (per monorepo per ADR-022)

| ID | Item | Owner | Status | Blocking Phase A? |
|---|---|---|---|---|
| **P0-019** | Scaffold `aria/libs/renegade-domain/` module inside monorepo | architectural lead | ✅ done (merged to `develop`) | yes |
| **P0-020** | Pull `policy-submission/v1` schema from SF QA sandbox StaticResource `Submission_API_Docs` into `aria/libs/renegade-domain/schemas/policy-submission/v1.json` + daily drift-detection CI cron | architectural lead + python-dev | ✅ done 2026-05-19 (merged to `develop` — 2009 lines, Draft 2020-12, 25 `$defs` inlined; full OpenAPI source preserved at `v1.openapi.yaml`; drift-detection cron at 13:00 UTC daily; ajv-formats validated) | no |
| **P0-021** | Register `policy-submission/v1` in AWS Glue Schema Registry | devops + architectural lead | 🔄 Terraform written (merged to `develop`); pending engineering review + apply (`aws_glue_registry` + `aws_glue_schema` resources in `infra/terraform/glue_schema_registry.tf`) | no |
| **P0-022** | Scaffold `aria/services/aria-agent-gateway/` module (Go, gqlgen) | go-dev | ✅ done (PR #7 — commit `5eb9b3a`; /health on :8080) | no (Phase A M2 deliverable) |
| **P0-023** | Scaffold `aria/services/aria-projector/` module (Go, confluent-kafka-go) | go-dev | ✅ done (PR #7 — commit `08b06fb`; /health on :8082) | no (Phase A M2) |
| **P0-024** | Scaffold `aria/services/sf-canonical-bridge/` module (Go, SF Pub/Sub gRPC + Bulk API; read-only) | go-dev | ✅ done (PR #7 — commit `773961c`; /health on :8083; SF read-only contract in README) | no (Phase A M2) |
| **P0-025** | Write first canonical migration: `aria/migrations/canonical/000_create_schemas.sql` | postgres-dev | ✅ done (PR #6) | yes |
| **P0-025b** | Wire canonical migrations into the deploy chain (deploy.yml paths-filter + Dockerfile.migrate + migrate.py multi-`--dir`) + impact-analysis runbook | postgres-dev + devops | ✅ done 2026-05-20 (merged to `develop`; runbook at [[runbooks/aria-as-brain-canonical-migrations]]) |
| **P0-026** | Set up MSK topic family per `canonical-events-v0.md` (12 partitions each) | devops | 🔄 Terraform written (merged to `develop`); pending engineering review + apply (`infra/terraform/msk_topics.tf` — 12 topics × 12 partitions × 7d retention via `Mongey/kafka` provider; IAM produce/consume policies in `aria_as_brain_iam.tf`) | no |
| **P0-027** | Postgres roles `aria_canonical_reader` / `aria_agent_writer` / `aria_compliance_reader` / `aria_projector` created | postgres-dev | ✅ done (folded into P0-025; created in `000_create_schemas.sql`) | no |

### E. PM / project governance

| ID | Item | Owner | Status |
|---|---|---|---|
| **P0-028** | Create GitHub project / Jira epic for ARIA-as-Brain | parakram (PM) | ⬜ |
| **P0-029** | Establish sprint cadence (2-week sprints) | parakram (PM) | ⬜ |
| **P0-030** | Establish weekly engineering sync | parakram (PM) | ⬜ |
| **P0-031** | Establish bi-weekly architecture review | architectural lead | ⬜ |
| **P0-032** | Confirm Phase A staffing (3 eng + 1 contractor by 2026-06-01) | parakram + engineering management | ⬜ (blocking Phase A start) |
| **P0-033** | Commit-message discipline documented | parakram (PM) | ✅ done (merged to `develop` — `CONTRIBUTING.md` at repo root, 122 lines, codifies branching model + commit pattern + critical rules + how-to-start) |

### F. Wire-schema ADR finalization (post-engineering-meeting)

After P0-010/012 SF describes complete, finalize the two greenfield schemas:

| ID | Item | Owner | Status |
|---|---|---|---|
| **P0-034** | Finalize `endorsement-event/v1` — fill picklist→enum mapping from P0-013 | architectural lead | ✅ done (folded into P0-036 — enums locked in `decisions.md §SD1, §SD2`; schema reflects them) |
| **P0-035** | Finalize `claim-event/v1` — confirm FNOL-only scope; verify `phase12_placeholder` namespace | architectural lead | ✅ done (folded into P0-037 — FNOL-only scope confirmed; `phase12_placeholder` carries raw SF status for future lifecycle promotion) |
| **P0-036** | Commit `schemas/endorsement-event/v1.json` to `renegade-domain` | architectural lead | ✅ done (merged to `develop` — 138 lines, ajv-validated, `lifecycle_state` enum `requested\|applied`; positive + negative samples verified) |
| **P0-037** | Commit `schemas/claim-event/v1.json` to `renegade-domain` | architectural lead | ✅ done (merged to `develop` — 147 lines, ajv-validated, FNOL-only `lifecycle_state`, `phase12_placeholder` namespace; positive + negative samples verified) |
| **P0-038** | Register `endorsement-event/v1` + `claim-event/v1` in AWS Glue Schema Registry | devops | 🔄 Terraform written (merged to `develop`); pending engineering review + apply (`aws_glue_schema.endorsement_event_v1` + `claim_event_v1` in `infra/terraform/glue_schema_registry.tf`) |

### Phase 0 exit criteria

Phase A coding (sprint A-1) can begin when:

- ✅ Engineering meeting held, P0-001 → P0-009 ratified (done 2026-05-18)
- ✅ SF describes done (P0-010, P0-012 — done 2026-05-18)
- ✅ Claims field mapping fixed (P0-011 — merged to `develop` via PR #7)
- ✅ Endorsement state picklist mapped (P0-013 — done 2026-05-18)
- ✅ `aria/libs/renegade-domain/` scaffolded with **all 3 wire schemas committed** (P0-019 + P0-020 + P0-036 + P0-037 — merged to `develop`); SF→repo drift-detection cron live
- ✅ **Phase A canonical substrate fully landed early** (A-001..A-013 — 21 migration files; `canonical.*` + `agent.*` + `rag.*` tables; all bi-temporal + history + partitioned where needed; merged to `develop`). Phase A M1 schema work done **before staffing arrives** thanks to parallel agent batches.
- ✅ Devops infra written as Terraform for engineering review (P0-021/026/038): `infra/terraform/{glue_schema_registry,msk_topics,aria_as_brain_iam}.tf` plus IAM policies for projector/bridge/gateway services. Pending review + apply.
- ✅ First canonical migration ready (P0-025 — merged to `develop` via PR #6)
- ✅ Three new Go service scaffolds (P0-022/023/024 — merged to `develop` via PR #7)
- ⬜ Phase A staffing confirmed (P0-032)
- ⬜ Sprint cadence + tracking established (P0-029, P0-033)

Items in section C (cross-team alignment) are tracked but don't block Phase A coding.

---

## Phase A — Substrate v0 (M1–M3)

**Theme:** SF-only pilot. Prove canonical store + projector + GraphQL gateway + decision-trace skeleton work end-to-end against one source system.

**Estimated capacity:** 3 engineers + 1 contractor, ~12 wks. Buffer: 20%.

### A.1 Canonical store + schema namespace setup (M1)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-001** | Create `canonical` / `agent` / `rag` schemas in Postgres (`000_create_schemas.sql`) + role grants | postgres-dev | ✅ done (folded into P0-025; merged to `develop`) |
| **A-002** | Land `canonical.policy` + `canonical.policy_history` (DDL + indexes) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; bi-temporal head + history; Radar partial index preserved) |
| **A-003** | Land `canonical.account` + history (`account_kind` discriminator; `business_attrs JSONB`) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`) |
| **A-004** | Land `canonical.contact` + history (`role ENUM`, `is_primary BOOLEAN`) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`) |
| **A-005** | Land `canonical.party` + history (identity bootstrap target) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; `wholesaler_id` default `'shared'` per pilot-scope) |
| **A-006** | Land `canonical.quote` + history | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; status enum bound\|quoted\|failed) |
| **A-007** | Land `canonical.coverage` + history | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; coverage_type free-text per 60+ LOB-specific values) |
| **A-008** | Land `canonical.submission` + history | postgres-dev | ✅ done 2026-05-19 (merged to `develop`) |
| **A-009** | Land `canonical.endorsement` + history (empty Phase A; populated Phase B) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; lifecycle_state enum requested\|applied per SD1) |
| **A-010** | Land `canonical.claim` + history (8 records smoke test) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; FNOL-only lifecycle_state; raw SF status preserved) |
| **A-011** | Land `canonical.driver`, `canonical.asset` (vehicle + dwelling), `canonical.location` | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; license_number hashed not plaintext) |
| **A-012** | Land `agent.decision`, `.action_proposal`, `.action_outcome`, `.eval_run` + `.gateway_access_log` + `.decision_read_log` (Phase A skeleton) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`; 5 partitioned tables with 3 monthly partitions each for Phase A window; `eval_run` non-partitioned) |
| **A-013** | Land `rag.embedding` + first per-(purpose, model, dim) physical index `rag.embedding_policy_v1` (1536d HNSW) | postgres-dev | ✅ done 2026-05-19 (merged to `develop`) |

### A.2 SF ingestion (M1–M2)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-014** | `sf-canonical-bridge` MVP: SF READ-ONLY client + envelope + Publisher + VRNA__Policy__c → policy.bound.v1 mapping + Pub/Sub gRPC stub | go-dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-015** | Extend bridge to all 6 Phase A hot-set events | go-dev | 🔄 partial — Policy done; Endorsement / Quote mappers scaffolded with `t.Skip` (Phase A M2 follow-up). Account.merged + policy.cancelled/lapsed still TBD. |
| **A-016** | Bulk API 2.0 puller (5-min cadence) for long-tail SF objects | go-dev | ✅ done 2026-05-20 (merged to `develop` — REST SOQL path for now; Bulk API job submit path implemented + URL-allowlist tested but switchover deferred per Phase A M2) |
| **A-017** | 15-min Bulk reconciler for drift repair | go-dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-018** | One-time hydration script for existing 60K+ policies → `canonical.policy` | python-dev | ⬜ (Phase A M2 — runs the Bulk poller against the entire policy set with no `since` checkpoint) |

### A.3 Projector (M2)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-019** | `aria-projector` service MVP: stateless EventSource consumer (in-memory; MSK adapter deferred to M2) | go-dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-020** | Idempotency: `canonical.processed_events(event_id PK)` table + dedup check | dev | ✅ done 2026-05-20 (merged to `develop`; testcontainers test verifies replay-same-envelope is no-op) |
| **A-021** | Version-monotonic upsert (`ON CONFLICT … WHERE version < EXCLUDED.version`) | dev | ✅ done 2026-05-20 (merged to `develop`; test verifies newer-version-updates-head-and-appends-history) |
| **A-022** | Fan-out: one canonical event → multiple aggregates (policy.bound decomposes into 6 aggregates) | dev | ✅ done 2026-05-20 (merged to `develop`; 6 aggregates × head + history all populated) |
| **A-023** | Schema evolution: unknown fields land in `metadata JSONB` | dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-024** | Projection-correctness audit: 15-min sampler vs S3 archive | dev | ⬜ (Phase A M2 — needs S3 archive layer first) |

### A.4 GraphQL gateway v0 (M2–M3)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-025** | `aria-agent-gateway` MVP: health check + Auth0 JWT validation | go-dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-026** | Scope-narrowing middleware (cross-agency leakage test passes) | go-dev | ✅ done 2026-05-20 (merged to `develop`; integration test confirms JWT-B sees nil for Agency-A's policy) |
| **A-027** | GraphQL types: `Policy`, `Account`, `Quote`, `Coverage`, `Contact`, `PolicyContext` | go-dev | ✅ done 2026-05-20 (merged to `develop`; uses `graph-gophers/graphql-go` not gqlgen — see notes) |
| **A-028** | Query: `policy(id, asOf: DateTime)` (asOf wired for time-travel; full impl Phase C) | go-dev | ✅ done 2026-05-20 (asOf signature wired; returns current state per Phase A scope) |
| **A-029** | Query: `policyContext(policyId)` joined-context | go-dev | ✅ done 2026-05-20 (sequential fetches; DataLoader batching deferred to Phase A M2 per agent's call — p50 budget unmeasured) |
| **A-030** | REST shim: `/v1/canonical/policy/:id`, `/v1/canonical/policy/:id/context` | go-dev | ✅ done 2026-05-20 (merged to `develop`) |

### A.5 SSE subscriptions (M3)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-031** | SSE endpoint `/v1/sse/events?agency_id=...` with scope filtering | go-dev | ✅ done 2026-05-20 (merged to `develop`) |
| **A-032** | SSE delivers Phase A canonical events to test endpoint | go-dev | ✅ done 2026-05-20 (merged to `develop` — in-memory event source; MSK consumer adapter deferred to M2) |
| **A-033** | `agent.gateway_access_log` write on every gateway request | go-dev | ✅ done 2026-05-20 (merged to `develop`; partitioned table writes verified in integration test) |

### A.6 Wire schemas (M3)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-034** | Commit `endorsement-event/v1.json` to `renegade-domain` (after P0-034) | architectural lead | ✅ done 2026-05-19 (folded into P0-036; merged to `develop`) |
| **A-035** | Commit `claim-event/v1.json` to `renegade-domain` (after P0-035) | architectural lead | ✅ done 2026-05-19 (folded into P0-037; merged to `develop`) |
| **A-036** | CONSUMERS.md for all 3 wire schemas | architectural lead | ✅ done 2026-05-20 (merged to `develop`) |
| **A-037** | Generated clients published — Go target | architectural lead + CI | ✅ done 2026-05-20 (merged to `develop`; `libs/renegade-domain/clients/go/{policysubmission,endorsementevent,claimevent}/v1/types.go` via quicktype; round-trip + strict-unknown-field tests green). JVM/TS/Python targets still TBD — Phase B+ as consumers materialize. |

### A.7 Decision-trace skeleton (M3)

| ID | Task | Owner | Status |
|---|---|---|---|
| **A-038** | First dummy decision logged into `agent.decision`; chain to proposal → outcome → eval_run | python-dev | ✅ done 2026-05-20 (merged to `develop`; gateway exposes `trace.LogDummyDecision()`; integration test verifies the 4-row chain) |

### A.8 Verification (end M3)

| ID | Acceptance criterion | Status |
|---|---|---|
| **A-AC-1** | Replay 5-event window from MSK archive → 10 random policies match SF within freshness | 📋 |
| **A-AC-2** | `endorsement-event/v1` schema committed, Glue-registered, ARIA + AH-Platform sign off | 📋 |
| **A-AC-3** | `claim-event/v1` schema committed; 8 existing VRNA claims project into `canonical.claim` | 📋 |
| **A-AC-4** | GraphQL `policy(id)` + `policyContext(policyId)` correctly scope-narrowed | 📋 |
| **A-AC-5** | SSE delivers 5 Phase A canonical events within p95 freshness | 📋 |
| **A-AC-6** | `is_test_data` filter active across all reads | 📋 |

**Phase A demo deliverable:** SF `policy.bound` event → MSK → projector → `canonical.policy` → GraphQL `policyContext(policyId)` returns the new policy → SSE delivers the event to a subscribed test client. Demo-able at end M3.

---

## Phase B — RAG plurality + Renewal canary + selective AH (M4–M6)

**Theme:** First visible "agent doing work" lands. Renewal Agent canary in pre-prod. 2 new RAG indexes. AH integration on two tracks (dual-wholesaler).

### B.1 Identity service v1 (M4)

| ID | Task | Status |
|---|---|---|
| **B-001** | Identity service: confidence-thresholded matching + manual review queue | ✅ done 2026-05-20 (merged to `develop`; `agent.party_match_review` migration + `services/aria-projector/identity/` package with 7 scoring rules; 15 scoring subtests + 6 integration tests passing) |
| **B-002** | SF Contact/Account → `canonical.party` bootstrap (Phase A bootstrap → v1) | ✅ done 2026-05-20 (merged to `develop`; `handler_policy_bound` now calls `identity.Resolver.Resolve`; low-confidence path writes review row + leaves `canonical.contact.party_aggregate_id` NULL) |
| **B-003** | (Conditional on P0-014) Producer-identity migration AH-Platform → SF if ADR-004 §6 amendment lands | ⬜ (deferred per P0-014 cross-team) |

### B.2 Renewal canary prerequisites (M4–M5)

| ID | Task | Status |
|---|---|---|
| **B-004** | `canonical.renewal` synthetic aggregate + cron emitter (60d before expiration) | ✅ done 2026-05-20 (merged to `develop`; `migrations/canonical/014_canonical_renewal.sql` + `services/aria-renewal-emitter/` service + projector handler; testcontainers test verifies in-window emit + idempotency) |
| **B-005** | `canonical.endorsement` projector live (consumes Phase A `endorsement_applied`) | ✅ done 2026-05-20 (merged to `develop`; handles both `endorsement.requested.v1` and `endorsement.applied.v1`; 3 integration tests passing) |
| **B-006** | RAG index #3: `customer_profile_embeddings` (semantic recall >80%) | ✅ done 2026-05-20 (merged to `develop`; `rag.embedding_customer_profile_v1` + `services/aria-rag-populator/` with OpenAI embedder; deterministic UUIDs = idempotent upsert) |
| **B-007** | RAG index #4: `carrier_appetite_embeddings` (Athena-fed; top-10 carriers) | ✅ done 2026-05-20 (merged to `develop`; YAML-fed for Phase B MVP — Athena swap is a 1-method replace per agent's documented call) |
| **B-008** | Decision-trace v1 with full read-context references | ✅ done 2026-05-20 (merged to `develop`; gateway resolvers populate `ReadContext`; agent JWTs (sub@clients OR `agent_kind` claim) trigger auto-write of decision row; human JWTs don't; integration test confirms both paths) |

### B.3 Renewal canary (M5)

| ID | Task | Status |
|---|---|---|
| **B-009** | Prixa Renewal Agent canary integration with ARIA's GraphQL surface | ✅ done 2026-05-20 (merged to `develop`; `docs/prixa-integration.md` describes Auth0 + GraphQL + SSE + action endpoints; `services/prixa-demo-client/` is a runnable reference implementation with 6 e2e tests) |
| **B-010** | 3-month MCP handoff period begins | ⬜ (process item — Prixa engineering kicks off; not code) |
| **B-011** | Decision-trace dashboard (accept/edit/reject rate measurable) | ✅ done 2026-05-20 (merged to `develop`; `decisionTraceAcceptanceRate` GraphQL query scope-narrowed by agency) |

### B.4 AH integration — two tracks (dual-wholesaler per ADR-021)

**Track 1 — AH-unique aggregates (wholesaler-blind):**

| ID | Task | Status |
|---|---|---|
| **B-012** | AH-Platform `@TransactionalEventListener` adapter — Track 1 scope | 📋 |
| **B-013** | `canonical.agent_profile` projector + table | 📋 |
| **B-014** | `canonical.onboarding_progress` projector + table | 📋 |
| **B-015** | `canonical.lead` projector + table (depends on P0-016) | 📋 |

**Track 2 — non-Renegade-wholesaled CAP + billing + commissions + market:**

| ID | Task | Status |
|---|---|---|
| **B-021** | `wholesaler_id` discriminator on `canonical.policy` / `.billing_*` / `.commission` / `.carrier_*` | 📋 |
| **B-022** | `canonical.wholesaler` reference table | 📋 |
| **B-023** | AH-Platform `@TransactionalEventListener` adapter — Track 2 on `crm.policy`/`crm.account`/`crm.endorsement` for non-Renegade rows | 📋 |
| **B-024** | `canonical.billing_invoice` projector (Track 2; non-Renegade from AH `billing`) | 📋 |
| **B-025** | `canonical.commission` projector (Track 2) | 📋 |
| **B-026** | `canonical.carrier_appointment` projector (Track 2) | 📋 |

### B.5 SF hot-set expansion (M5)

| ID | Task | Status |
|---|---|---|
| **B-015 (bridge)** | Bridge mapper expansion: `account.merged` + `policy.cancelled` + `policy.lapsed` + `endorsement.applied` + `endorsement.requested` + `quote.received` mappers | ✅ done 2026-05-20 (merged to `develop`; all 5 + endorsement.requested mappers; 40+ test cases; wire-schema validated where applicable; note: ID also previously used for AH-lead Track 1 — both work tracked under same prefix) |
| **B-016** | Phase B hot-set events activate (`account.created`, `lead.created`, `submission.created`, `claim.fnol_filed`) | ✅ done 2026-05-20 (merged to `develop`; Phase A/B hot-set CDC topic list in `sfclient/pubsub.go`; Bulk poll loop extended to 5 SObjects) |
| **B-017** | `claim.fnol_filed` CDC active (depends on P0-011 field mapping fix) | ✅ done 2026-05-20 (merged to `develop`; `mapping/claim_fnol.go` with Phase 12 placeholder; wire-schema validated against `claim-event/v1.json`) |

### B.6 GraphQL Endorsement + Claim types (M6)

| ID | Task | Status |
|---|---|---|
| **B-018** | GraphQL `Endorsement` type + queries | ✅ done 2026-05-20 (merged to `develop`; `endorsement(id)`, `endorsementsForPolicy`, `recentEndorsements`, `Policy.endorsements`; scope-narrowing verified) |
| **B-019** | GraphQL `Claim` type + queries | ✅ done 2026-05-20 (merged to `develop`; `claim(id)`, `claimsForPolicy`, `recentClaims`, `Policy.claims`, `PolicyContext.recentClaims`; scope-narrowing verified) |
| **B-020** | SSE subscriptions for `endorsement.applied.v1`, `claim.fnol_filed.v1` | ✅ done 2026-05-20 (merged to `develop`; `topics` query param filter; tests verify endorsement-only + claim-only subscription scenarios) |

### B.7 Verification (end M6)

| ID | Criterion | Status |
|---|---|---|
| **B-AC-1** | Renewal Agent canary makes 100 decisions; each traced | 📋 |
| **B-AC-2** | `canonical.endorsement` populated with 100+ endorsements | 📋 |
| **B-AC-3** | `claim.fnol_filed` CDC active; first FNOL in pre-prod | 📋 |
| **B-AC-4** | AH Track 1 + Track 2 adapters live; non-Renegade-wholesaled rows landing | 📋 |
| **B-AC-5** | GraphQL `Endorsement` + `Claim` types queryable | 📋 |
| **B-AC-6** | End-to-end demo: AM submits endorsement in SF → projects → Prixa receives SSE → GraphQL returns updated state | 📋 |

---

## Phase C — Command router v1 + GraphQL/SSE full + wire-shape + time-travel (M7–M9)

### C.1 Command router v1 (M7)

| ID | Task | Status |
|---|---|---|
| **C-001** | Command router: `createQuote`, `qualifyLead`, `bindPolicy`, `requestEndorsement`, `requestCancellation`, `mergeParty` (idempotency + retry + DLQ; chaos tests) | ✅ done 2026-05-20 (merged to `develop`; new `services/aria-command-router/`; 7 chaos scenarios green; stored-failure-replay pattern over re-dispatch per Stripe/Braintree practice) |
| **C-002** | Idempotency tokens (`Idempotency-Key` header) | ✅ done 2026-05-20 (folded into C-001; SHA-256 body-hash dedup; 409 on key reuse with different body) |

### C.2 Full GraphQL surface + wire-shape (M7)

| ID | Task | Status |
|---|---|---|
| **C-003** | All Phase A+B+C aggregates queryable via GraphQL | ✅ done (achieved cumulatively through Phase A M3, Phase B M6, Phase C M8 — Policy, Account, Contact, Coverage, Quote, Endorsement, Claim, PolicyContext all queryable; as-of supported per C-005/C-006) |
| **C-004** | Wire-shape endpoint: `GET /v1/wire/policy-submission/:id` validated against schema | ✅ done 2026-05-20 (merged to `develop`; embedded `wireschema.Validator`; migration 028 adds `canonical.policy.submission_aggregate_id` for O(1) recomposition lookup; 5 integration tests green) |

### C.3 Time-travel (M8)

| ID | Task | Status |
|---|---|---|
| **C-005** | `policy(id, asOf: DateTime)` historically correct (±60s vs SF audit) | ✅ done 2026-05-20 (merged to `develop`; `GetPolicyAsOf` + `GetPolicyContextAsOf` use `canonical.policy_history` with `effective_at DESC, version DESC` seek; integration test verifies ±60s reproducibility + Index Scan plan on 1000-row dataset) |
| **C-006** | All aggregates support as-of queries via history tables | ✅ done 2026-05-20 (merged to `develop`; as-of methods for all 8 bi-temporal aggregates; list queries gain `asOf` param; REST shim `/v1/canonical/<aggregate>/:id?asOf=` across 8 endpoints) |

### C.4 canonical.asset complete (M8)

| ID | Task | Status |
|---|---|---|
| **C-007** | `canonical.asset` (vehicle + dwelling) fully populated from SF | ✅ done 2026-05-20 (merged to `develop`; new bridge mappers for VRNA__PL_Vehicle__c / VRNA__CL_Vehicle__c / Property__c emitting `vehicle.observed.v1` + `dwelling.observed.v1` canonical events; projector handlers + one-time backfill CLI at `services/aria-projector/cmd/backfill_assets/`) |

### C.5 RAG #5: claims similarity (M8)

| ID | Task | Status |
|---|---|---|
| **C-008** | `claims_similarity_embeddings` index | ✅ done 2026-05-20 (merged to `develop`; migration 034 + `aria-rag-populator/populator/claims_similarity.go` + gateway `FindSimilarClaims` store method with scope-narrowing; tests verify cross-agency isolation) |

### C.6 Eval Phase 7 accuracy job (M9)

| ID | Task | Status |
|---|---|---|
| **C-009** | Phase 7 accuracy job runs weekly (Renewal + Quoting + Cross-sell) | ✅ done 2026-05-20 (merged to `develop`; new `services/aria-eval-runner/` cron-style entrypoint; 22 unit + 4 integration scoring tests green; per-agent-kind heuristics with TODOs for SME refinement; `evalRuns` + `latestEvalRun` GraphQL queries gated to analytics-agent JWTs) |
| **C-010** | Accuracy report: Renewal acceptance ≥80%, hallucination <5% | 🔄 (mechanism landed via C-009; actual ≥80% / <5% thresholds will become measurable once production decision-trace data accumulates from real Prixa Renewal canary) |

### C.7 Prixa MCP handoff (M8–M9)

| ID | Task | Status |
|---|---|---|
| **C-011** | MCP "canonical mode" toggle — vendor agents cannot bypass | ✅ done 2026-05-20 (merged to `develop`; `MCP_CANONICAL_MODE` env var; `services/mcp-server/canonical_client.go` HTTP shim routes tools through gateway GraphQL; `run_sql` escape hatch rejected with clear error when enabled; 8 mode-toggle tests green) |
| **C-012** | Prixa MCP handoff: code transferred to Renegade | ✅ done 2026-05-20 (docs only — `docs/prixa-integration.md` expanded with 3-month handoff plan + cutover checklist; actual Prixa MCP code is external) |

---

## Phase D — Scale, eval, optionality (M10–M12)

### D.1 Decision-trace at agent volume (M10)

| ID | Task | Status |
|---|---|---|
| **D-001** | Partition `agent.decision` etc. by month (hot 90d / warm 1y / cold 7y) | 📋 |
| **D-002** | S3 + Parquet cold archive | 📋 |
| **D-003** | Gate G7: Postgres-only or hybrid OLAP store? | 📋 |

### D.2 RAG #6: cross-sell propensity (M10)

| ID | Task | Status |
|---|---|---|
| **D-004** | `cross_sell_propensity_embeddings` index | 📋 |

### D.3 Multi-tenant readiness review (M11)

| ID | Task | Status |
|---|---|---|
| **D-005** | Productization optionality artifact (public canonical schema docs + SDK examples) | 📋 |
| **D-006** | Multi-tenant readiness report | 📋 |

### D.4 Phase 12 claims service design (M12)

| ID | Task | Status |
|---|---|---|
| **D-007** | `canonical.claim` spec'd for full Phase 12 lifecycle | 📋 |

### D.5 Operational handoff (M12)

| ID | Task | Status |
|---|---|---|
| **D-008** | Runbook: projection-lag, replay, identity-merge, command-router DLQ, decision-trace archive, RAG re-embed | 📋 |
| **D-009** | SLO dashboard published | 📋 |
| **D-010** | Sustained 2–3 FTE mode | 📋 |

---

## Risk register

| Risk | Likelihood | Impact | Mitigation owner | Status |
|---|---|---|---|---|
| SF describes (P0-010/012) surface multi-bug field mappings | Low | Med | salesforce-dev | ⬜ |
| ADR-004 §6 amendment (producer identity) doesn't land | Med | Low for A; Med for B | architectural lead | ⬜ |
| Wholesale-books-in-SF product+finance ratification slow | Med | High for Phase B billing | parakram → product+finance | ⬜ |
| Lead-gen platform design unresolved by Phase B M4 | Med | High for `canonical.lead` | architectural lead + AH | ⬜ |
| Phase A staffing not at 3 eng by 2026-06-01 | Med | High | engineering management | ⬜ |
| Prixa not ready for Phase B M5 canary | Low | Med | parakram (PM) → Prixa | ⬜ |
| Phase B AH-Platform `crm` schema fill blocks Track 2 | Med | Med | parakram → AH-Platform | ⬜ |
| Decision-trace volume curve exceeds Postgres ceiling pre-Phase D | Low | Low | engineering | ⬜ (Phase D gate G7) |

---

## How this doc evolves

- Engineers update task status (📋 → ⬜ → 🔄 → ✅) and commit. Commit message references task ID(s) closed.
- New tasks discovered during a phase get added with appropriate prefix (`A-`, `B-`, etc.).
- Tasks that turn out to belong to a different phase get migrated (with note in commit message).
- At phase exit, the phase summary above gets updated; details stay in this doc.
- **Decisions** live in [[services/plans/aria-as-brain/product/decisions|product/decisions.md]] — not here. Append to that doc when implementation surfaces a decision.

## References

- [[services/plans/aria-as-brain/product/roadmap|product/roadmap.md]] — phase acceptance criteria
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md]] — locked decisions
- [[services/plans/aria-as-brain/engineering/README|engineering/README.md]] — where to start
