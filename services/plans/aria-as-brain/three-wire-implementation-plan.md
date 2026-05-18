---
title: ARIA Three-Wire Implementation Plan — Phase A Greenlight
status: draft for engineering review
date: 2026-05-17
owner: parakram
tags: [plan, aria, implementation, wire-schema, phase-a, policy-submission, endorsement, claim]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-017-canonical-schema-namespace]]"
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
  - "[[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-020-claim-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model]]"
  - "[[adrs/aria-as-brain/adr-022-monorepo-multi-module-structure]]"
---

# ARIA Three-Wire Implementation Plan — Phase A Greenlight

> **For discussion at the next engineering meeting.** Drafted by `renegade:architect` 2026-05-17 against the locked ARIA-as-Brain decisions (ADR-011 through ADR-016 + recent 2026-05-11 locks on SF hot-set in ADR-013 and GraphQL-primary + Prixa-built MCP with 3-month handoff in ADR-014). Resolves the open question of how Phase A coding kicks off for the three wires the team agreed to publish (ADR-011 charter decision 4): `policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`.
>
> **Updated 2026-05-18 per [[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model|ADR-021]].** Phase A scope narrowed to **Salesforce-only pilot** (Renegade-wholesaled subset). Phase A wires (`policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`) project from SF only.
>
> **Dual-wholesaler clarification (same day, revised ADR-021).** Renegade is one of N wholesalers. AH agencies may use other wholesalers. Phase B AH integration runs on two tracks: (1) AH-unique aggregates (`canonical.agent_profile`, `canonical.onboarding_progress`, `canonical.lead`); (2) non-Renegade-wholesaled CAP + billing + commissions + market from AH-Platform `crm` / `billing` / `market` schemas. Canonical aggregates gain `wholesaler_id` discriminator. AH-Platform `crm` schema fill remains a Phase B dependency for non-Renegade-wholesaled projection.
>
> **Repo structure (accepted 2026-05-18 per [[adrs/aria-as-brain/adr-022-monorepo-multi-module-structure|ADR-022]]).** All new ARIA-as-Brain deployables (`aria-agent-gateway`, `aria-projector`, `sf-canonical-bridge`) land as modules under `aria/services/` in the existing ARIA monorepo — **not** as separate Renegade-org repos. Wire schemas + generated clients live at `aria/libs/renegade-domain/`. DB migrations live at `aria/migrations/{public,canonical}/` (central, not per-service). Each service module owns its Dockerfile, ECR image, and ECS task def; CI uses `dorny/paths-filter@v3` to run only affected modules.

## Scope

Three wire schemas the team committed to publishing as inter-service contracts:

| Wire | Status | Coverage |
|---|---|---|
| `policy-submission/v1` | Already published | Submission → quote → bind for 10 LOBs (personal_auto, homeowners, life, commercial_auto, bop, workers_compensation, umbrella, general_liability, commercial_property, trucking). Bundled transactional payload with per-LOB nested children. |
| `endorsement-event/v1` | **Greenfield — schema needs to be defined** | Post-bind policy change requests + their application; lifecycle `requested → approved → applied → declined`. SoR baseline: `VRNA__Change_Request_Endorsement__c` (1,040 records). |
| `claim-event/v1` | **Greenfield — FNOL-only shape** | Claim FNOL + minimal lifecycle. Officially Phase 12 (greenfield service per ADR-007); this wire publishes FNOL-only v1 with reserved `phase12_placeholder` namespace so the schema doesn't block on the Phase 12 service timeline. |

Everything else (cancellation, renewal, payment, commission, activity, communication) flows as canonical Kafka events per `canonical-events-v0.md`, not as wire schemas — this matches ADR-011 charter decision 4 (hybrid family).

## 1. Per-wire implementation

### 1.1 `policy-submission/v1`

Already live. ARIA is a downstream projector, **not** the write-time receiver of wire payloads. Inbound path:

```
AH-Platform or SF receives submission
    │
    ↓
publishes canonical event (e.g., `submission.created`) with wire payload embedded
    │
    ↓
canonical event backbone (MSK)
    │
    ↓
ARIA projector decomposes into canonical.* rows
```

**No service POSTs `policy-submission/v1` directly to ARIA** — this is the definitive answer to the inbound-path question. ARIA's API surface stays read/subscribe only. This is consistent with ADR-014's "events primary" principle.

Phase A work:
- Projector handler that decomposes Phase A hot-set events into `canonical.submission`, `canonical.account`, `canonical.contact[]`, `canonical.policy`, `canonical.coverage[]`, `canonical.quote` at the depth available in the event.
- GraphQL recomposition path that reconstructs `policy-submission/v1`-shaped responses from canonical rows on demand. (Wire-shape REST endpoint `GET /v1/wire/policy-submission/:id` lands in Phase C.)
- Bulk-pull projection path: the 5-minute Bulk API pull for long-tail SF objects flows through the same projector, just with a different adapter upstream. The projector cannot distinguish CDC-sourced from Bulk-sourced events by design — both arrive as canonical events.

### 1.2 `endorsement-event/v1` — proposed wire shape

SoR baseline: `VRNA__Change_Request_Endorsement__c`. Field mapping confirmed at `/Users/parakram/projects/github/aria/services/embedding-pipeline/field_mapping.py` lines 474–487.

```json
{
  "endorsement_id": "uuid",
  "endorsement_number": "string",
  "policy_id": "uuid",
  "policy_number": "string",
  "account_id": "uuid",
  "source_sf_id": "string",
  "lifecycle_state": "requested | approved | applied | declined",
  "change_type": "string",
  "requested_by": {
    "type": "insured | producer | agent | system",
    "canonical_party_id": "uuid"
  },
  "requested_at": "ISO-8601",
  "effective_date": "ISO-8601",
  "premium_delta": { "amount": "number", "currency": "USD" },
  "description": "string",
  "coverages_affected": [
    { "coverage_id": "uuid", "change_type": "string", "before": {}, "after": {} }
  ],
  "applied_at": "ISO-8601 | null",
  "declined_reason": "string | null",
  "metadata": {}
}
```

**Lifecycle**: `requested → approved → applied` (happy path), or `requested → declined`. The `policy.endorsement_applied` Phase A hot-set CDC event (ADR-013) fires on the `applied` terminal state. The `policy.endorsement.requested.v1` canonical event fires on the `requested` state. Same wire shape, two event triggers — `lifecycle_state` discriminates.

**Pre-flight**: run `make sf-describe VRNA__Change_Request_Endorsement__c` to confirm live `VRNA__Status__c` picklist values. These become the `EndorsementState` enum.

### 1.3 `claim-event/v1` — FNOL-only shape

Claims is officially Phase 12. Don't block Phase A schema work on the Phase 12 service. Publish FNOL-only v1 now with `phase12_placeholder` reserved.

```json
{
  "claim_id": "uuid",
  "claim_number": "string",
  "policy_id": "uuid",
  "account_id": "uuid",
  "source_sf_id": "string",
  "lifecycle_state": "fnol_filed | assigned | in_review | settled | closed | reopened",
  "date_of_loss": "ISO-8601",          // effective_at anchor
  "fnol_filed_at": "ISO-8601",         // known_at anchor
  "loss_type": "string",
  "description": "string",
  "amount_reserved": { "amount": "number", "currency": "USD" },
  "amount_paid": { "amount": "number", "currency": "USD" },
  "status": "string",                   // raw VRNA__Status__c passthrough
  "reported_by": {
    "type": "insured | producer | system",
    "canonical_party_id": "uuid | null"
  },
  "phase12_placeholder": {
    "adjuster_id": null,
    "coverage_line_payouts": [],
    "reserve_movements": []
  },
  "metadata": {}
}
```

**Bi-temporal semantics matter**: `date_of_loss` = `effective_at` (when the loss actually occurred in the world); `fnol_filed_at` = `known_at` (when ARIA learned about it). These are not the same and the distinction affects time-travel correctness.

**Pre-flight**: resolve the `VRNA__Claims__c` field mapping bug at `field_mapping.py:460` via `make sf-describe VRNA__Claims__c` before Phase A migration scripts reference those fields. The TODO is a real blocker.

## 2. Canonical store — aggregate decomposition

Pattern is consistent across all aggregates: `(aggregate_id UUID PK, version BIGINT, effective_at, known_at, known_until, source_system, source_id, event_id UUID, is_deleted, metadata JSONB)` on the head table + `*_history` companion with `UNIQUE(aggregate_id, version)`. Composite index `(aggregate_id, known_until DESC, effective_at DESC)` makes as-of queries indexed seeks.

| Aggregate | Recommendation | Rationale |
|---|---|---|
| `canonical.submission` | First-class table | Provenance/audit envelope (source, agent_code, channel, submitted_at, wire_schema_version) — needed for submission-level analytics |
| `canonical.account` | First-class with `account_kind ENUM('individual','commercial')` | Policy-holder bundle; agency-scoping key lives here |
| `canonical.business` | **Fold into `canonical.account.business_attrs JSONB`** | Business attrs queried only via account joins; separate table buys nothing |
| `canonical.contact` | First-class with `role ENUM` and `is_primary BOOLEAN` | Multiple roles per account; role-filtered queries |
| `canonical.policy` | First-class with `line_of_business ENUM` discriminator | Core agency-scoped aggregate |
| `canonical.driver` | **Sub-projection on `canonical_party` via `canonical.policy_driver` join** | Driver is a person; license number crosswalks to party; join table carries policy-specific attrs |
| `canonical.vehicle` | `canonical.asset` with `asset_type='vehicle'` | VIN natural key; typed columns for gvwr, vehicle_class, etc. |
| `canonical.property` | `canonical.asset` with `asset_type='dwelling'` | Address+yearBuilt natural key |
| `canonical.location` | First-class | Commercial multi-location (BOP, commercial_property, trucking); not reducible to JSONB |
| `canonical.coverage` | First-class with `coverage_type` column | Needed for coverage-gap detection queries |
| `canonical.life_insured` | **JSONB block on `canonical.policy`** | Underwriting inputs queried only in life-policy context |
| `canonical.beneficiary` | First-class | Life-only; percentages must total 100; integrity check at upsert |
| `canonical.mortgagee` | **JSONB block on `canonical.policy`** | Homeowners-only; queried only in policy context |
| `canonical.quote` | First-class, one row per (carrier, submission, status) | Multi-carrier comparison is a core analytical query |
| `canonical.endorsement` | First-class with `lifecycle_state ENUM` discriminator | **Single table with state machine, NOT separate request/applied tables.** Endorsements have continuous identity across states |
| `canonical.claim` | First-class | 8 records today; Phase 12 will make this high-volume — design it right now |
| `canonical.policy_underlying` | Relationship table (umbrella → underlying policies) | N:M with metadata |
| GL / WC / trucking profiles | **JSONB columns on `canonical.policy`** (`gl_profile`, `wc_classifications`, `trucking_operations`) | Deeply LOB-specific; rarely cross-LOB queried. Promote to typed if Analytics Agent needs cross-policy filtering |

**Decisions to ratify in engineering meeting** — the JSONB choices for `business`, `mortgagee`, `life_insured`, and the LOB-specific profiles. Override any of these if the Analytics Agent or coverage-gap tools need cross-policy filtering on those fields.

## 3. Projector + ingestion adapters

All four upstream paths land on the canonical event backbone (MSK) in canonical envelope format before the projector sees them. The projector cannot distinguish CDC-sourced from Bulk-sourced from in-process-event-sourced — they're all canonical events.

```
SF CDC (6 Phase A hot-set events)  ──┐
SF Bulk API 5-min pull              ──┤
AH-Platform @TransactionalEventListener──┼──► MSK ──► aria-projector ──► canonical.*
AH-legacy Kafka bridge              ──┘
```

**Projector contract**:
- **Idempotency**: `event_id` UUID in canonical envelope. `canonical.processed_events(event_id, processed_at)` table with TTL = 7d. Replay-safe.
- **Version-monotonic upsert**: `ON CONFLICT (aggregate_id) DO UPDATE … WHERE version < EXCLUDED.version`. History: `ON CONFLICT (aggregate_id, version) DO NOTHING`.
- **Schema evolution**: new optional wire fields land in `metadata JSONB`. Promote to typed columns via additive migration when usage warrants.
- **Fan-out**: one canonical event can write to multiple aggregates. `policy.bound` writes to `canonical.submission`, `canonical.account`, `canonical.contact[]`, `canonical.policy`, `canonical.quote[]`, `canonical.coverage[]`.

## 4. Agent API surface

Per ADR-014: GraphQL primary, SSE for streams, REST shim for legacy. Scope-narrowing middleware applies `WHERE agency_id IN jwt.aria_agency` on every read.

### Core GraphQL types (Phase A — `aria-agent-gateway`)

```graphql
type Policy {
  id: ID!
  policyNumber: String!
  lineOfBusiness: LineOfBusiness!
  status: PolicyStatus!
  effectiveDate: Date!
  expirationDate: Date!
  account: Account!
  coverages: [Coverage!]!
  drivers: [Driver!]
  vehicles: [Vehicle!]
  property: Property
  locations: [Location!]
  beneficiaries: [Beneficiary!]
  quotes: [Quote!]!
  endorsements: [Endorsement!]!
  asOf(timestamp: DateTime): Policy   # time-travel
}

type Endorsement {
  id: ID!
  endorsementNumber: String!
  policy: Policy!
  lifecycleState: EndorsementState!
  changeType: String
  requestedAt: DateTime!
  effectiveDate: Date!
  premiumDelta: Money
  appliedAt: DateTime
  declinedReason: String
}

type Claim {
  id: ID!
  claimNumber: String!
  policy: Policy!
  lifecycleState: ClaimState!
  dateOfLoss: Date!
  fnolFiledAt: DateTime!
  lossType: String
  amountReserved: Money
  amountPaid: Money
}

type Query {
  policy(id: ID!, asOf: DateTime): Policy
  policies(accountId: ID!, status: PolicyStatus, lob: LineOfBusiness): [Policy!]!
  endorsement(id: ID!): Endorsement
  endorsements(policyId: ID!, state: EndorsementState): [Endorsement!]!
  claim(id: ID!): Claim
  claims(policyId: ID!, state: ClaimState): [Claim!]!
  # Joined-context: one round-trip for all agentic context
  policyContext(policyId: ID!): PolicyContext!
}

type PolicyContext {
  policy: Policy!
  account: Account!
  contacts: [Contact!]!
  coverages: [Coverage!]!
  recentEndorsements: [Endorsement!]!
  lastQuote: Quote
  openClaims: [Claim!]!
}
```

### SSE subscriptions (gateway-fronted, agency-scoped)

Phase A: `policy.bound.v1`, `policy.cancelled.v1`, `policy.lapsed.v1`, `policy.endorsement_applied.v1`, `quote.received.v1`.
Phase B: `policy.endorsement.requested.v1` (with endorsement wire), `claim.fnol_filed.v1` (with claim wire).

### REST shim

- `GET /v1/canonical/policy/{id}` → `Policy`
- `GET /v1/canonical/policy/{id}/endorsements` → `Endorsement[]`
- `GET /v1/canonical/policy/{id}/claims` → `Claim[]`
- `GET /v1/canonical/policy/{id}/context` → `PolicyContext`
- `GET /v1/wire/policy-submission/{submissionId}` → `policy-submission/v1`-conformant JSON (Phase C)

## 5. Phase A → D timeline

| Deliverable | Phase | Milestone |
|---|---|---|
| `policy-submission/v1` projector for Phase A hot-set events | A | M3 (Aug 2026) — projecting by 2026-07-01 |
| `canonical.driver`, `canonical.asset`, `canonical.location` via Bulk | A | M3 |
| GraphQL gateway v0 (`Policy`, `Account`, `Quote`, `policyContext`) | A | End M3 |
| SSE subscription for 5 Phase A canonical events | A | End M3 |
| **`endorsement-event/v1` JSON Schema published + Glue-registered** | A | M3 (schema only; projector deferred) |
| `canonical.endorsement` projector live (Phase A hot-set CDC events) | B | M4 |
| **`claim-event/v1` JSON Schema published + Glue-registered** | A | M3 (schema only) |
| 8 SF `VRNA__Claims__c` records project into `canonical.claim` (smoke test) | A | M3 |
| GraphQL `Endorsement` type + queries | B | M4–M5 |
| `claim.fnol_filed` Phase B CDC active | B | M5–M6 |
| GraphQL `Claim` type + queries | B | M6 |
| Beneficiaries, underlying-policies, LOB JSONB profiles | B | M5–M6 |
| Endorsement full lifecycle states | B | M6 |
| Wire-shape recomposition (`GET /v1/wire/policy-submission/:id`) | C | M7 |
| Time-travel on GraphQL (`policy(asOf:)`) | C | M8 |
| Claim full lifecycle states (depends on Phase 12 service) | C or 12 | M7+ or deferred |

## 6. Architectural decisions still pending

These 12 items need resolution. Calls 1–8 must close **before** Phase A coding begins; 9–12 can resolve during Phase A.

| # | Decision | Recommended default |
|---|---|---|
| 1 | Wire-payload inbound path | **Events-only.** No service POSTs to ARIA. Wire payloads ride in canonical event `payload` field. Communicate to AH-Platform. |
| 2 | Aggregate decomposition ratified | Fold `business` into account; mortgagee + life_insured + LOB profiles as JSONB. Override if Analytics Agent needs cross-policy filtering. |
| 3 | `VRNA__Claims__c` field mapping resolved | Run `make sf-describe VRNA__Claims__c`; fix `field_mapping.py:460` TODO before Phase A migration scripts reference those fields. |
| 4 | `VRNA__Change_Request_Endorsement__c` status picklist values | Run `make sf-describe`; values become `EndorsementState` enum. |
| 5 | Freshness SLOs | Hot CDC p95 <10s; Bulk long-tail p95 <8m. Becomes alert thresholds on day one. |
| 6 | Read-latency budget | Per-aggregate p50 <10ms; `policyContext` joined-context p50 <50ms; p95 <200ms. |
| 7 | ADR-017 written (schema namespace) | One-pager records `canonical.*` / `agent.*` / `rag.*`. Pre-flight for migration scripts. |
| 8 | ADR-018 written (wire-schema family governance) | Versioning policy, dual-publish window, JSON Schema + Glue registry. Pre-flight before `endorsement-event/v1` is committed. |
| 9 | Endorsement lifecycle decomposition | Single `canonical.endorsement` table with `lifecycle_state ENUM`. NOT separate request/applied tables. |
| 10 | `claim-event/v1` scope | FNOL-only v1 with `phase12_placeholder` reserved. Do not block on Phase 12 service timeline. |
| 11 | Bi-temporal semantics for claims | `date_of_loss` = `effective_at`; `fnol_filed_at` = `known_at`. |
| 12 | Bi-temporal semantics for endorsements | `effective_date` = `effective_at`; `applied_at` (or `requested_at`) = `known_at`. |

Additional cross-cutting concerns from the broader master plan that this PR doesn't aim to close:

- Wire-schema versioning policy when fields evolve (master plan Q16) — addressed by ADR-018 pre-flight
- `is_test_data` propagation — carry `is_test_data BOOLEAN` on submission + policy; every canonical read applies `WHERE is_test_data = false` unless caller has `aria_role = 'test_reader'` claim
- Idempotency keys: dual-key — `event_id` for projector dedup, `aggregate_id + version` for business-level upsert

## 7. Critical files + paths

### New ADRs (this engineering meeting commits to writing them)

- `adrs/aria-as-brain/adr-017-canonical-schema-namespace.md` — pre-flight; one-pager
- `adrs/aria-as-brain/adr-018-wire-schema-family.md` — pre-flight; versioning + governance
- `adrs/aria-as-brain/adr-019-endorsement-event-wire-schema.md` — wire shape spec
- `adrs/aria-as-brain/adr-020-claim-event-wire-schema.md` — FNOL-only wire shape spec

### ARIA monorepo — new modules (per ADR-022 monorepo decision)

All new ARIA-as-Brain deployables live as modules under `aria/services/` in the existing ARIA monorepo. Each has its own Dockerfile, ECR image, ECS task definition, and ECS service. paths-filter@v3 in CI runs only the module(s) whose paths changed.

- `aria/services/aria-agent-gateway/` — GraphQL gateway service (Phase A critical-path)
- `aria/services/aria-projector/` — canonical event consumer writing `canonical.*` (stateless, idempotent)
- `aria/services/sf-canonical-bridge/` — SF CDC + Bulk adapter, publishes to MSK; may extend the existing ARIA Go SF webhook listener
- `aria/libs/renegade-domain/` — wire-schema source of truth (`schemas/{policy-submission,endorsement-event,claim-event}/v1.json`) + generated clients (`clients/{jvm,ts,go,python}/`) per ADR-018

### ARIA monorepo — existing paths with new code

- `aria/services/embedding-pipeline/field_mapping.py:460` — TODO resolution (claims fields)
- `aria/services/embedding-pipeline/field_mapping.py:474–487` — endorsement field mapping reused by projector
- New: `aria/services/aria-projector/mappings/endorsement.{py|go}`, `aria/services/aria-projector/mappings/claim.{py|go}`
- New: `aria/services/aria-agent-gateway/schema/` (GraphQL SDL files)
- New: `aria/migrations/canonical/` — central DB migration directory under `canonical.*` schema namespace (per ADR-022)

### Vault updates after engineering meeting

- `services/plans/aria-as-brain/master-plan.md` — three-wire section in aggregate priority; Phase A deliverables updated to reflect endorsement + claim schema commits
- `adrs/aria-as-brain/adr-013-canonical-sync-mechanisms.md` — note that VRNA__Claims__c field mapping bug must resolve before Phase B claim CDC activation

## 8. Verification (per-phase acceptance criteria)

**Phase A end (M3, Aug 2026):**

1. Projector replays a 5-event window from MSK archive; spot-check 10 random policies — `canonical.policy`, `canonical.account`, `canonical.contact[]`, `canonical.coverage[]` match SF VRNA within agreed freshness; history tables carry correct version sequence.
2. `endorsement-event/v1` JSON Schema committed to `renegade-domain`, registered in Glue. ARIA + AH-Platform sign off on shape.
3. `claim-event/v1` JSON Schema committed + registered. 8 existing VRNA claim records project into `canonical.claim` (smoke test).
4. GraphQL gateway v0 in pre-prod: `policy(id)` and `policyContext(policyId)` return scope-narrowed data; cross-agency leakage test fails (two different agency JWTs return disjoint results).
5. SSE delivers the 5 Phase A canonical events to a test Prixa endpoint within p95 latency.
6. `is_test_data` filter active: known test policy does not appear in any GraphQL result from a non-test-reader JWT.

**Phase B end (M6, Nov 2026):**

1. `canonical.endorsement` populated with 100+ endorsements from production SF; lifecycle transitions traceable in `canonical.endorsement_history`.
2. `claim.fnol_filed` CDC active; at least one FNOL has flowed through to `canonical.claim` in pre-prod; field mapping bug resolved.
3. GraphQL `Endorsement` and `Claim` types queryable with scope narrowing.
4. End-to-end demo for endorsement wire: AM submits in SF → CDC fires → projector updates `canonical.endorsement` within p95 → Prixa test agent receives SSE → GraphQL returns updated state. Demo-able for leadership.

**Phase C end (M9, Feb 2027):**

1. `GET /v1/wire/policy-submission/{submissionId}` returns `policy-submission/v1`-conformant JSON validated against the published schema.
2. `policy(id, asOf: <timestamp 90 days ago>)` returns historically-correct state, verified against SF audit history for 3 test policies.
3. Endorsement full lifecycle (all 4 states) represented across the live book.
4. Claim full lifecycle wired up if Phase 12 service ready; else FNOL-only continues and Phase 12 is tracked as dependency.

## Ready-to-start checklist

Eight items must close before Phase A coding begins.

1. Ratify wire-inbound path = events-only. Communicate to AH-Platform.
2. Ratify aggregate decomposition defaults (Section 2 table).
3. Resolve `VRNA__Claims__c` field mapping via `make sf-describe`.
4. Capture `VRNA__Change_Request_Endorsement__c` status picklist values.
5. Agree freshness SLOs.
6. Agree read-latency budget.
7. Write ADR-017 (schema namespace).
8. Write ADR-018 (wire-schema family governance).

After (7) and (8), `endorsement-event/v1` and `claim-event/v1` schemas can be authored as ADR-019 and ADR-020 in parallel with Phase A migration scripts.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/engineering-meeting-tech-proposal]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]]
- [[adrs/aria-as-brain/adr-017-canonical-schema-namespace]] *(stub)*
- [[adrs/aria-as-brain/adr-018-wire-schema-family]] *(stub)*
- [[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]] *(stub)*
- [[adrs/aria-as-brain/adr-020-claim-event-wire-schema]] *(stub)*
- [[renegade_roadmap/zero-touch/canonical-events-v0]]
- ARIA repo: `services/embedding-pipeline/field_mapping.py` (lines 460–487)
