---
title: ADR-010 Renegade choice-code mapping service
status: proposed
date: 2026-05-05
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, choice-mapper, kaleidoscope, athena, phoenix, md_choices]
---

# ADR-010: Renegade choice-code mapping service

## Context

LLM-based extraction services (Kaleidoscope via Claude, Athena via OpenAI, future parsers) emit free-text values for categorical fields — `gender: "Male"`, `maritalStatus: "Married"`, `vehicleType: "4 DOOR WAGON"`, `construction_type: "Frame"`. Renegade's controlled vocabulary lives in the Mongo Atlas `md_choices` collection — currently ~3,790 entries across 113 `elementName`s, **owned by [[services/phoenix]]**, and growing on two axes:

- **New carriers** integrate and bring their own choice values.
- **New questions** (form fields) are added — by an existing carrier or as new MD/MGA forms — introducing new `elementName`s and/or expanding existing choice lists.

Without a mapped `code`:

- **prism-next** (carrier-code rating mapping) cannot translate to a carrier-specific code.
- The UI cannot render dropdowns reliably.
- Any rating, comparison, or downstream-automation work has to pre-clean the data manually.

Forces in play:

- **Cross-service.** This is not a Kaleidoscope problem. Athena hits the same gap; future parsers will. Building per-service in-process mapping creates two mapper implementations (Python and Go) that drift silently. Centralized observability of mapping misses is far easier in a single service.
- **Cardinality.** ~105 of 113 elements have ≤50 choices and can fit in an LLM prompt. The other ~8 (`priorPolicyCarrierNameId` 837, `priorPolicyCarrierNameDescription` 836, `industryOccupation` 764, `incidentType` 142, `militaryGrade` 131, `floodZone` 75, `state` 101, `driverLicenseState` 52) cannot be enumerated and need a different strategy.
- **Catalog growth.** Anything that hardcodes a list of `elementName`s, a list of "small enough to enumerate" elements, or per-service path bindings will go stale. The design must derive these from the live catalog.
- **Producer ownership of meaning.** The producer of an extraction knows what each field represents; the mapper does not. Fuzzy field-name matching ("auto-detect what's mappable") gets ~70–85% accuracy and silently misbinds non-categorical leaves like `priority: "HIGH"` or `building_quality: "C"`. Ownership belongs with the producer.
- **PII posture.** Sending whole extraction payloads to a mapping service exposes names, addresses, DOBs, mortgage amounts. Sending only categorical leaves keeps the mapper's data surface minimal and auditable.

## Decision

Build a standalone microservice — **`renegade-choice-mapper`** — that reads the existing Phoenix-owned `md_choices` collection and exposes REST endpoints. Kaleidoscope and Athena both integrate as P0 from day one.

The contract is intentionally minimal:

- **Source of truth.** Mongo Atlas `md_choices` (existing, Phoenix-owned).
- **Cache.** In-memory per mapper-instance, plus an LRU keyed on `(elementName, value)`. Refreshed via `POST /admin/refresh` triggered by carrier-onboarding workflow. No aggressive TTL.
- **Mapping algorithm (v1).** Deterministic only: in-process LRU → exact (normalized name) → curated alias dict → RapidFuzz `token_sort_ratio` ≥ 90 → unmapped (with top-5 candidates). Embeddings/LLM fallback explicitly out of scope until v1 miss-rate data justifies it.
- **Wire format on the hot path.** `POST /v1/map-batch` takes `{ requesterService, correlationId, items: [{elementName, value}] }` and returns `{ catalogVersion, items: [{elementName, value, code, confidence, candidates, status}] }`. Status ∈ `exact | alias | fuzzy | unmapped | unknown_element`. **`fieldRef` is intentionally omitted** — paths stay consumer-side, batches dedup by `(elementName, value)`, and the same pair appearing at multiple paths is one wire item.
- **Binding model.** Each consumer's schema declares its bindings inline as annotations: Pydantic `Field(json_schema_extra={"renegadeChoiceElement": "..."})` in Kaleidoscope, struct tags `choice:"..."` in Athena. A generic walker in each language introspects the schema, collects `(fieldRef, elementName, value)` triples, dedups, calls the mapper once per extraction, and patches `<field>Code` siblings + appends `mappingWarnings[]` for non-exact results. **There is no separate field-to-element map file in any consumer.**
- **Prompt-side enumeration (a separate win).** For elements small enough to fit in an LLM system prompt (`/v1/elements/eligible-for-prompt?maxSize=N`), each consumer fetches the canonical `name` lists at boot and injects them into its system prompt. Claude / OpenAI then output values from the controlled vocabulary, deterministic name→code lookup follows, and per-call token cost is amortized via existing prompt-cache mechanics. For oversized lists, free-text in / fuzzy match out.
- **Smart layer = dev-time only.** The mapper exposes `POST /v1/suggest-bindings` (fuzzy-match candidate field names → elementNames) and `POST /v1/scan-payload` (walk arbitrary JSON, suggest bindings per leaf) for developers adding annotations or onboarding new services. **Never on the runtime path.**
- **Boot-time validation.** Each consumer walks its schema, collects every annotated `elementName`, calls `GET /v1/elements`, and **fails loudly** if any annotation references an unknown element. Catches typos and stale references at deploy time, not at first failed extraction.
- **API surface on miss.** Both raw value and `<field>Code` (null when unmapped) are returned to downstream consumers, plus a `mappingWarnings[]` array on the top-level response. prism-next gets the codes; reviewers get the raw + candidates for triage.
- **Code surface.** Independent microservice, REST/JSON. Stack: Python + FastAPI for parity with [[services/kaleidoscope]] and reuse of Pydantic / `pydantic-settings`.
- **Rollout.** Behind a `CHOICE_MAPPER_ENABLED` flag (default `false`) in each consumer so the new code path is inert until the mapper is reachable.

The full implementation plan (file-by-file changes for Kaleidoscope, wire-format examples, file paths, test layout) lives at `~/.claude/plans/i-have-users-parakram-downloads-md-choic-peaceful-origami.md`.

## Alternatives considered

- **Per-service in-process mapping with bundled JSON.** Each service ships its own copy of `md_choices` and its own mapper code. **Rejected.** Two mapper implementations (Python and Go) drift silently. Catalog updates require redeploying every consumer. Centralized observability of misses is impossible. The catalog is org-wide infrastructure, not service-local data.

- **Per-field MongoDB lookups (no service).** Each consumer queries `md_choices` directly, one query per categorical field. **Rejected.** ~40 round trips × ~5 ms ≈ 200 ms per extraction just for mapping — a meaningful tax on a multi-second extraction. Wasted vs. in-memory; reference data, not hot state.

- **Redis as shared cache between services.** Each consumer reads via Redis instead of Mongo. **Rejected.** Each service still pays a per-field network hop unless we bulk-cache per element — at which point we've reinvented the in-memory index, just remote. Adds a new infra dependency (Python + Go clients, eviction tuning, key-space versioning) without earning latency wins.

- **Mapper-side JSONPath registry of paths per service.** Mapper holds a registry of `{service: [{jsonPath, elementName}]}`. Consumers POST full payloads; mapper transforms. **Rejected.** Path-list lives in a different repo than the schema → drift. Schema field renames silently break paths. Mapper now has to understand each consumer's schema. Mapper sees the entire payload (~30 KB, with PII) per call instead of ~500 bytes of categorical leaves.

- **Auto-detect: send full payload, mapper guesses bindings by field name.** Mapper walks any JSON, fuzzy-matches leaf field names to catalog elementNames at runtime. **Rejected.** ~70–85% accuracy due to false positives on `priority: "HIGH"`, `next_best_time: "Immediately"`, `building_quality: "C"`, `loan_type: "Conventional"`. Sends full PII-bearing payloads on every call. Reverses ownership: producer no longer controls what gets standardized; wrong-binding is silent — no PR, no review, no signal.

- **LLM tags `elementName` at extraction time.** Have Claude / OpenAI emit the elementName alongside each value during extraction. **Rejected.** Adds prompt complexity, non-deterministic per call, and is redundant with the schema's existing semantic structure (the model already chose to put `gender: "Male"` in the gender field — it has tagged the meaning).

- **Embedding/LLM fallback in v1.** Add semantic similarity (text-embedding-3-small) or LLM second-pass for misses. **Rejected for v1.** Over-engineering before measuring. The deterministic path likely covers ≥95% of small-list categorical fields. Revisit specifically for the ~8 oversized lists once v1 miss-rate data justifies the cost.

- **gRPC instead of REST.** **Rejected.** Both Python and Go handle REST/JSON natively; curl-debuggable from any pod; lowest bar for future services to adopt. gRPC's perf wins (binary, multiplexed) don't matter at one batch call per extraction.

The "send the whole standardized payload" idea is **architecturally compatible** with this decision — if a Renegade-standard request/response schema emerges across services, annotations migrate to that schema and every consumer inherits them. This decision does not preclude that direction; it simply does not depend on it.

## Consequences

**Easier:**

- Single source of truth for choice mappings. prism-next, the UI, and any future rating/automation see consistent codes regardless of which extraction service produced them.
- Schema annotations co-locate "this field is categorical" with the field itself. Renaming a field carries the binding with it. No parallel registry to maintain.
- Adding a new categorical field is one annotation; adding a new service is one walker + one client + one set of annotations. No path lists, no registries, no mapper-side schema knowledge.
- Centralized observability of misses (the `mapping_misses` Mongo collection) tells us which aliases to add and which prompts to tighten — across all consumers in one place.
- Carrier-onboarding flow stays simple: write to `md_choices`, hit `POST /admin/refresh` on the mapper. Consumers see the new choices on the very next extraction.
- The `boot-time validator` + `audit_bindings.py` script catch broken annotations at deploy time and surface catalog elements with no consumer binding (an extraction-coverage gap signal).

**Harder:**

- A new service to operate (deployment, oncall, monitoring, capacity). Mitigated by the service being stateless, read-only, ~few-hundred-line surface area.
- The mapping miss case (`unmapped`, low-confidence `fuzzy`) requires a curation loop — someone has to review the `mapping_misses` collection periodically and promote frequent misses into the alias dict. Ownership is open (see Open Questions).
- Prompt-cache staleness: each consumer caches the choice-name lists in its own process at boot. After a `md_choices` write, the LLM may be told an outdated set of valid names until ops triggers `/admin/refresh-choice-cache` on each consumer. The deterministic post-mapping in the mapper still produces correct codes — worst case is a slightly higher fuzzy rate, never a wrong code.
- Coordination with Phoenix on `md_choices` schema-shape changes (column names, optional fields). A breaking change in `md_choices` breaks the mapper.
- The slim `(elementName, value)` contract means every annotation is a deliberate decision. Initial annotation authoring across Kaleidoscope's ~40 categorical leaves and Athena's ~12 is a one-time effort (≈ 1–2 hours per service using `/v1/suggest-bindings`).

**Follow-up work:**

- Author this ADR's accepting reviewers and flip status to `accepted` once engineers sign off (see Open Questions).
- Stand up `renegade-choice-mapper` repo and CI/CD pattern (mirror [[services/insured-fe]] OIDC approach, see [[adrs/adr-009-insured-fe-bitbucket-to-github-actions-oidc]]).
- Author Kaleidoscope's annotation set using `POST /v1/suggest-bindings` for ambiguous fields; review with the catalog/Phoenix team.
- Implement Kaleidoscope integration behind `CHOICE_MAPPER_ENABLED=false`; ship inert; flip on after mapper is in staging.
- Athena's Go integration tracked separately in its own plan.
- Phase 2 / data-driven decisions: embeddings or LLM fallback for oversized lists (carriers, occupations, incident types) once v1 miss-rate data is in hand.
- Update [[services/kaleidoscope]] and [[services/athena]] vault notes with the new dependency and `<field>Code` schema additions once shipped.

**Blast radius if wrong:**

- **Bad code mapping.** A wrong `<field>Code` (e.g., `garageType: "Garage"` resolving fuzzily to `ATTACHED` when the document meant `DETACHED`) flows into prism-next and produces a wrong rating mapping. Mitigated by: (1) the raw value is always preserved alongside the code; (2) `mappingWarnings[]` calls out non-exact resolutions; (3) consumers can choose to treat low-confidence fuzzy as null. Failure mode is recoverable from the raw value.
- **Mapper outage.** Each consumer's client circuit-breaks and degrades to raw values + warning (current proposal). Extractions still complete; downstream rating may reject submissions until the mapper recovers. Hard-fail vs. soft-fail posture is open (see Open Questions).
- **Stale annotation pointing at a removed elementName.** Boot-time validator fails the consumer's deploy loudly. Caught before any user-visible impact; just looks like a CI / deploy failure.
- **Catalog regression.** Phoenix removes or renames an `elementName` that consumers depend on. Boot-time validator catches it on next deploy. Mid-flight, the mapper would return `unknown_element` — surfaced in `mappingWarnings[]`, not silent.

## Impact analysis (Kaleidoscope + Athena)

Codebase-grounded analysis run against both repos at HEAD on 2026-05-05. Both services have clean working trees and no in-flight branches that conflict with the proposed changes. The plan fits each service's existing architecture — no architectural rework needed.

### Effort summary

| | Kaleidoscope (Python) | Athena (Go) |
|---|---|---|
| New files | 7 (client, walker, mapping service, audit script, 3 test modules) | 5 (client, walker, mapping service, types, test modules) |
| Files modified | 9 | 7 |
| Total new/changed LOC | ~1,020 | ~650 |
| Annotations to add | ~40–50 fields across 14 Pydantic models | ~15–18 fields across ~5 Go structs |
| Dev-days (with mapper mocked) | ~15 | ~6 |
| **Combined** | | **~21 dev-days** |

Athena is smaller because (a) fewer categorical leaves, and (b) no existing post-LLM normalization logic to interleave with. Both services can ship behind their own `CHOICE_MAPPER_ENABLED` flag (default `false`) so the new code is inert until the mapper is reachable.

### [[services/kaleidoscope]] — touch points

**New files:**
- `app/services/v2/choice_mapper_client.py` — async `httpx` wrapper (~150 LOC)
- `app/services/v2/choice_walker.py` — Pydantic introspection walker (~80 LOC)
- `app/services/v2/choice_mapping_service.py` — orchestrator that walks, dedups, batches, patches `<field>Code` (~120 LOC)
- `scripts/audit_bindings.py` — CI script: catalog gaps + stale annotations (~100 LOC)
- 3 new test modules: `test_choice_walker.py`, `test_choice_mapper_client.py`, `test_choice_mapping_service.py`

**Modified files (line ranges from current code):**
- `app/config/settings.py:48` — 4 new settings (`CHOICE_MAPPER_BASE_URL`, `CHOICE_MAPPER_TIMEOUT_MS`, `CHOICE_MAPPER_ENABLED`, `PROMPT_ENUM_MAX_SIZE`)
- `app/services/v2/v2_extraction_prompt.py:12–20` — accept dynamic `choice_lists` parameter
- `app/services/v2/claude_extraction_service.py:253–266` — append `_apply_choice_mapping()` after `_post_normalize` and *before* `model_dump`
- `app/services/v2/v2_submission_service.py:31–95` — inject mapping service
- `app/services/v2/v2_mongo_service.py:54–77` — extend audit insert with mapping metrics
- `app/services/v2/audit_log_service.py:25–39` — extend `AuditRecord` with `mappingMissCount`, `mappingFuzzyCount`, `mappingWarningCount` (default 0, backward-compatible)
- `app/api/v2_submission_controller.py:111–125` — populate audit metrics from result
- `app/models/v2/submission_schema.py` — annotate ~45 leaves with `json_schema_extra={"renegadeChoiceElement": "..."}`, add `<field>Code: Optional[str]` siblings, declare `MappingWarning` model, add `mappingWarnings: Optional[List[MappingWarning]]` to `Submission` (~120 LOC)
- `main.py:18–26` — extend lifespan with catalog bootstrap, prompt assembly, fail-fast annotation validator

**Annotation set, by confidence:**
- **High** (~20 fields): `Contact.gender → gender`, `Contact.maritalStatus → insuredMaritalStatus`, `Driver.{gender, maritalStatus, relationship, education, occupation}`, `Vehicle.usage → vehicleUsageType`, `Vehicle.vehicleType → vehicleDetailType`, `Property.{dwellingType, occupancy, constructionType}`, `LifeInsured.{gender, maritalStatus, healthClass}`, `Location.constructionType`.
- **Medium** (~15 fields): most `Billing.*`, `Premium.termLength`, `Coverage.{status, deductibleType}`, `Policy.{formBasis, status, term}`, `Beneficiary.{relationship, type}`, `TruckingOperations.operationType`, `AdditionalInterest.type`. Authored against the catalog using `POST /v1/suggest-bindings` during initial annotation work.
- **Low / skip in v1**: `Contact.role`, `Contact.relationshipToPrimary`, `Vehicle.ownershipType`, `Policy.{lineOfBusiness, department}`. These are locally-enumerated values without obvious catalog matches; flag for separate review with the catalog/Phoenix team.

### [[services/athena]] — touch points

**New files:**
- `internal/adapter/outbound/choicemapper/client.go` — `net/http` client with timeout + circuit-breaker (mirrors `internal/adapter/outbound/fenrisclient/client.go:50–60`)
- `internal/domain/choice/walker.go` — reflection walker on `choice:""` struct tags (~100 LOC)
- `internal/application/mapping/service.go` — orchestrator (~150 LOC)
- `internal/domain/model/choice_mapping.go` — `MappingWarning`, `MappingResult` types
- 3 new `_test.go` files

**Modified files:**
- `internal/infrastructure/config/config.go:21–24, 142–160` — `ChoiceMapperConfig` struct + env loading
- `internal/application/crosssell/evaluator_v2.go:~380–420` — invoke mapping after AI evaluation, before ARIA premium enrichment, so unconfident codes don't poison premium lookups
- `internal/domain/model/crosssell.go:29–49` — `MappingWarnings` field on `ProductRecommendation`
- `internal/domain/model/prefill.go` — annotate `PropertyInfo` (lines 125–164), `DriverInfo` (74–84), `HouseholdInfo` (244–257), `HouseholdMemberInfo` (232–241) with `choice:""` tags
- `cmd/api/main.go:~120–200` — boot-time validator: reflect on response struct tags, call `/v1/elements`, fail-fast on unknown
- `internal/application/crosssell/service.go:~300` — extend audit insert with mapping metrics

**Annotation set (all high-confidence, ~13 fields):**
- `PropertyInfo.{ConstructionType → constructionType, RoofType → constructionRoofType, RoofCovering → roofCoverType, HeatingType → heatingPrimaryHeatingType, GarageType → garageType, UseType → dwellingType, OwnerOccupied → occupancy}`
- `HouseholdInfo.MaritalStatus → maritalStatus`
- `HouseholdMemberInfo.{Gender → gender, MaritalStatus → maritalStatus}`
- `DriverInfo.{Gender → gender, MaritalStatus → maritalStatus}`
- `VehicleInfo.VehicleType → vehicleDetailType`
- `CustomerProfileSummary.State → state`
- **Verify via `/v1/suggest-bindings`**: `HouseholdInfo.LengthOfResidence`, `PropertyInfo.{ArchitecturalStyle, ExteriorWall, Foundation, BuildingCondition, BuildingQuality}`.

### Risks surfaced by codebase grounding

1. **`model_dump(exclude_none=True)` at `claude_extraction_service.py:134` strips `<field>Code: None` siblings.** Intentional — null codes do not pollute the response, raw value still flows, and `mappingWarnings[]` carries the miss. **Verify prism-next handles "field present, code absent."**

2. **Kaleidoscope's `_post_normalize` (lines 220–231) already coerces strings → floats/ints.** Mapping must run *after* normalization but *before* `model_dump`. Plan's hook point is correct; flag it explicitly in PR review.

3. **Kaleidoscope fixture regeneration is real work.** 5 expected.json fixtures need `*Code` siblings: `dp3_adp0008944`, `auto_greenlea_progressive_ny`, `acord25_sds_trucking`, `eoi_hoffman_ho5`, `sd_and_s_trucking_ground_truth`. ~2 hours each. Can be scripted by walking the fixture and stubbing mock codes against a frozen catalog snapshot.

4. **Athena has no existing post-LLM normalization** — values land in struct fields exactly as OpenAI returns them. **Lower interleaving risk than Kaleidoscope precisely because there's no pre-coercion to misalign.** Walker simply skips zero-value fields.

5. **Athena's `ProductRecommendation.SupportingDetails` is `any`.** The walker should target the typed prefill structs (`PropertyInfo`, `HouseholdInfo`, etc.) directly *before* they are stuffed into `SupportingDetails`, not recurse into the runtime-typed `any`. Confirm with whoever owns the cross-sell pipeline.

6. **Neither service has an existing admin endpoint pattern.** Refresh route auth (mTLS, shared secret, or admin JWT scope) needs a decision before code lands.

### Implementation-blocking decisions

These came out of grounding the plan in actual code. They block code from being written until resolved:

| Decision | Why it blocks |
|---|---|
| Admin refresh endpoint auth strategy (per service) | Determines controller location, request handler shape, header contract |
| Boot-time validator: hard-fail or soft-warn? | Affects `main.py` lifespan and Athena's `cmd/api/main.go` boot path |
| Mapper outage posture: degrade gracefully (raw + warning) or hard-fail extraction? | Determines whether `_apply_choice_mapping` swallows exceptions or propagates |
| `<field>Code` JSON casing in Athena | snake_case (`construction_type_code`) is consistent with existing tags; confirm before annotation PR |
| Walker target in Athena: typed prefill structs or post-`any` `SupportingDetails`? | Different code paths; affects walker design |
| Kaleidoscope fixture regeneration approach | Manual re-extract via Claude vs. scripted patch with a frozen catalog snapshot |
| Cached extraction backfill policy | Affects whether rollout is one-shot deploy or includes a backfill pass |

These overlap with — and concretize — Open Questions Q11, Q12, Q15, Q17 below.

### Suggested rollout cut

Two PRs behind separate feature flags, mapper service deployed first:

1. **Mapper service repo first** (separate plan/owner), deploy to staging, verify with synthetic checks against a catalog snapshot.
2. **Kaleidoscope PR** (~15 days) — annotations + walker + mapping service + fixture regen, behind `CHOICE_MAPPER_ENABLED=false`. Land inert; flip on after staging soak.
3. **Athena PR** (~6 days) — same pattern, can land in parallel with Kaleidoscope or after.

Pre-implementation: spike the walker in both languages (smallest, riskiest piece due to reflection edge cases). 1–2 days each; validates the approach before the rest of the work commits to it.

## Open questions

For engineering discussion before flipping status to `accepted`. Mirrored from the implementation plan's "Open questions" section.

### Ownership & operations
1. **Service ownership.** Which team owns `renegade-choice-mapper` long-term — the Kaleidoscope team, Phoenix (since they own `md_choices`), or a platform team? Ownership decides oncall, alias-dict curation, and breaking-change reviews.
2. **Deployment target.** Which Kubernetes cluster/namespace? Existing pattern for stateless internal services to follow?
3. **SLOs.** Target latency (p50/p99), availability, error budget? Default proposal: p99 < 50 ms in-cluster, 99.9% availability.

### Security & auth
4. **Service-to-service auth.** mTLS via service mesh, JWT, shared secret, or trust the network? Tie to existing Renegade conventions if any.
5. **Mongo credentials.** Mapper gets its own Mongo Atlas user with read-only access to `md_choices`, or shares an existing service principal? Read-only strongly preferred.
6. **PII posture confirmation.** The slim contract sends only `(elementName, value)` pairs — but values still include things like driver names if a name field were ever annotated. Acceptable to send categorical leaves over the wire to an internal service? Should the mapper enforce length/charset limits to reject obvious PII slip-throughs?

### Catalog governance
7. **Phoenix coordination.** Phoenix owns `md_choices` writes. Do we need a contract test between Phoenix and the mapper — e.g., a schema-shape check that catches incompatible writes before they go live? How does the mapper learn that a refresh is needed (push from Phoenix vs. polled vs. manual)?
8. **Alias dictionary curation.** Where does the curated alias dict live (mapper repo YAML, vault page, Mongo collection)? Who reviews additions? Cadence — weekly review of `mapping_misses` or on-demand?
9. **`elementName` retirement.** When an `elementName` is removed from `md_choices`, the boot-time validator fail-locks every consumer that still annotates it. Acceptable, or do we need a soft-deprecation window?
10. **Cross-org / multi-tenant.** Today the catalog is single-tenant. If carrier-specific overrides become necessary (e.g., carrier X uses different `dwellingType` codes than the canonical), what's the upgrade path? Affects URL/query design now (`?org=…`?) even if not implemented.

### Reliability & rollout
11. **Mapper outage posture.** Plan currently degrades to raw values + warning if the mapper is unreachable. Is that the agreed behavior in Kaleidoscope and Athena, or should one or both hard-fail extractions when codes are required by downstream consumers?
12. **Rollout sequencing.** Mapper first → verify with synthetic checks → enable Kaleidoscope → enable Athena? Or simultaneously behind their respective flags? Rollback path if codes flow into prism-next and break a rating?
13. **Prompt-cache staleness.** Consumers cache `name` lists at boot. After a `md_choices` write, the LLM may be told an outdated set until ops triggers refresh. Acceptable risk window? Should consumers poll `/v1/elements` periodically to detect drift on their own?

### Scope & collaboration
14. **Renegade-standard schema initiative.** This decision is forward-compatible with a future cross-service standard schema, but does not block on it. Is anyone actively designing that schema? Coordinate so annotations are authored *once* on the standard schema rather than per-service?
15. **Annotation review.** Some bindings are unambiguous (`gender` ↔ `gender`). Others are judgment calls (`Property.constructionType` could bind to `constructionType` *or* `externalWallConstruction`; `account.type` may not have a catalog match at all). Who reviews and signs off on the initial annotation set per service?
16. **Telemetry stack.** Where do mapper metrics, traces, and logs go? Same as Kaleidoscope (Datadog / OTel / something else)?

### Migration / backfill
17. **Existing extractions.** The `v2Submissions` Mongo cache holds previously-extracted submissions without `<field>Code` siblings or `mappingWarnings`. Do we backfill them by re-running the mapper over cached results, leave them as-is, or invalidate the cache so the next request re-extracts? prism-next's needs likely drive this.

## References

- Implementation plan: `~/.claude/plans/i-have-users-parakram-downloads-md-choic-peaceful-origami.md`
- Linked services:
  - [[services/kaleidoscope]] — Python extraction service, P0 consumer of the mapper
  - [[services/athena]] — Go cross-sell evaluation service, P0 consumer of the mapper
  - [[services/phoenix]] — owns the `md_choices` Mongo collection (catalog source of truth)
  - [[services/prism-next]] — downstream consumer that maps renegade codes → carrier-specific codes
- Related ADRs:
  - [[adrs/adr-004-canonical-domain-model]] — context for shared vocabulary across services
  - [[adrs/adr-009-insured-fe-bitbucket-to-github-actions-oidc]] — CI/CD pattern to mirror for the new repo
- Catalog: Mongo Atlas `md_choices` collection (3,790 entries × 113 `elementName`s as of 2026-05-05)
- External:
  - [RapidFuzz — `token_sort_ratio`](https://rapidfuzz.github.io/RapidFuzz/Usage/fuzz.html#token-sort-ratio)
  - [Anthropic prompt caching (`cache_control: ephemeral`)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
