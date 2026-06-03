---
title: ADR-014 Coverage gap rules schema v2 and LLM-assisted maintenance
status: proposed
date: 2026-06-03
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, kaleidoscope, coverage-gap, rules, llm-maintenance]
---

# ADR-014: Coverage gap rules schema v2 and LLM-assisted maintenance

## Context

Kaleidoscope's coverage gap analysis pipeline — v1 at `POST /api/v1/policy/coverage_analysis` (`GapAnalysisService`) and v2 at `POST /api/v2/docuparser/coverage_analysis` (`GapAnalysisServiceV2`, in flight per PR #9) — drives every detection decision from rules stored in the `coverageRules` MongoDB collection. Four rule documents, four `type` values:

- `compliance_check` — state legal minimums (50-state BI/PD table for `personal_auto`; per-state disclosure rules for `personal_home` with statute citations such as `CA Insurance Code §10081`, `FL Statutes §627.715`).
- `sufficiency_check` — Renegade's recommended thresholds above state minimums (BI ≥ $100k/$300k, Coverage A ≥ 80% RCE, etc.).
- `carrier_check` — per-carrier underwriting bulletins (currently Allstate, Safeco, Nationwide, Stillwater, Encompass).
- `missing_coverages` — cross-sell triggers (umbrella, water backup, term life, rideshare, …).

The detectors that consume these rules live in `app/utils/coverage_analysis_utils.py`, `app/utils/home_compliance_utils.py`, and `app/utils/missing_coverage_utils.py`. Both v1 and v2 gap-analysis services share these utilities; the v2 service repackages the same findings into a unified `findings[]` shape with deterministic severity from `SEVERITY_MAP`.

### Maintenance and correctness problems already visible in the data

1. **Inconsistent state keys.** `compliance_check.personal_auto` uses full state names (`"Alabama"`, `"California"`). `compliance_check.personal_home` uses 2-letter codes (`"CA"`, `"FL"`). Some `sufficiency_check.personal_home` entries use `state: "ALL"` (string); the FAIR Plans row uses `state: ["CA", "FL"]` (array). Lookups silently miss when shapes diverge.

2. **`trigger_rule` text is decorative, not load-bearing.** `sufficiency_check.personal_auto[0].trigger_rule: "< $100k/$300k (except in minimum states)"` is a human-readable string. The actual threshold (`val[0] < 100_000 or val[1] < 300_000`) is hardcoded in `app/utils/coverage_analysis_utils.py:108-112`. The rule document looks authoritative but the detector ignores the field. Editing the trigger in DB has no effect on detection behavior.

3. **Inconsistent source provenance.** Some rows cite specific statutes (`FL Statutes §627.715`); others cite `"Carrier Best Practices"` or `"Carrier Guidelines (Allstate, Safeco, etc.)"` — meaningless for audit or regulatory review.

4. **Coverage gaps in the data itself.**
   - Carrier table covers 5 carriers; missing the top of the US P&C market (Progressive, State Farm, Geico, USAA, Liberty Mutual, Travelers, Farmers, Auto-Owners, Erie, American Family).
   - Home compliance only covers ~13 states out of 50.
   - Sufficiency rules omit UM/UIM specifics, Medical Payments (auto), Personal Property limits (home), Loss of Use, and other common gaps.

5. **Currency.** Rules carry notes like `"2025 Standard"` and `"Effective Jan 1, 2025"`. There is no `last_verified` timestamp per row and no review cadence. Several states (FL, TX, VA) have had legislative motion in the past 12 months that has not been checked against this table.

6. **Maintenance process is unstructured.** Updates happen via hand-editing JSON in Mongo Compass — no diff review, no validation step, no per-row provenance, no audit trail. Drift accelerates as the catalog grows.

### Forces in play

- **Determinism and auditability are non-negotiable for compliance findings.** A regulator or carrier audit must trace a `"Non-Compliant"` flag to a specific rule with a citable source. Replacing the rule engine with an LLM is rejected outright: LLMs hallucinate statute numbers and dollar limits, drift across model versions, and "the LLM said so" is not a defensible answer.
- **Request-path latency budget is tight.** Today rule lookup is a sub-ms Mongo read. Adding an LLM call to the request path would add 1–3s per gap analysis.
- **Manual maintenance does not scale.** Every state law update, every carrier underwriting bulletin, every new product question creates a pull on engineering or product to hand-edit JSON. The rules already show signs of having outpaced manual upkeep — the 5-carrier ceiling and the 13-state home-compliance gap are evidence.
- **Rule schema sits upstream of the v2 API input redesign** (separately tracked, will be ADR-015). Whatever we standardize for state shape, trigger format, and source provenance must hold for the v2 detection rewrite too. Coupled in shape, separable in rollout.

## Decision

Adopt a tightened, machine-parseable rule schema (v2) and stand up an **out-of-band LLM-assisted maintenance loop** that proposes rule updates for human review. The runtime path stays purely deterministic; LLMs are kept off the request path for compliance and sufficiency findings.

### 1. Rule schema v2 — schema tightening

A coordinated migration of the existing `coverageRules` collection:

- **`state` is always an array of 2-letter ISO codes.** `state: "ALL"` becomes `state: ["*"]` (sentinel meaning "every state"). Single-state rules become `state: ["CA"]`. Mixed shapes go away.
- **`trigger_rule` becomes machine-parseable.** Replace human-readable strings with structured triggers:
  ```json
  {
    "metric": "bi_per_person",
    "operator": "<",
    "value": 100000,
    "unit": "usd"
  }
  ```
  Compound triggers become an array with an explicit combinator (`"all_of"` / `"any_of"`). The display string moves to a separate `trigger_display` field that is cosmetic only.
- **`source` standardizes** to `{ type: "statute" | "carrier_bulletin" | "internal" | "industry_guidance", citation: "FL Statutes §627.715", url: "...", effective_date: "2025-01-01" }`.
- **Every rule row gains provenance fields:** `id` (stable slug used in finding correlation), `last_verified` (`YYYY-MM-DD`), `next_review` (`YYYY-MM-DD`), `confidence` (`"verified" | "unverified"`), `verified_by`.
- **A `schemaVersion: 2` discriminator** on each rule document. Detectors branch on it during the migration window; the legacy path is removed once Phase 1 is on production for one full review cycle.

### 2. Detectors wired to read the tightened triggers

The hardcoded thresholds in `app/utils/coverage_analysis_utils.py:108-112` (and the home-compliance equivalents in `app/utils/home_compliance_utils.py`) move into the rule documents. Detectors read `trigger_rule.metric`, `.operator`, and `.value` and apply them generically. This makes the rule document the actual source of truth for the first time.

### 3. Maintenance tool — out of band, never on the request path

A small Python CLI (initially in `tools/coverage-rules/` inside the kaleidoscope repo; promoted to a separate `renegade-org/coverage-rules-maintenance` repo if it grows) with these commands:

- `lint` — validate the live `coverageRules` collection against schema v2: missing fields, inconsistent state shapes, expired `next_review` dates, unrecognized `source.type`, etc. Runs in CI on every kaleidoscope PR that touches rule-adjacent code.
- `propose-updates --source <state-doi-url | naic-bulletin | carrier-circular>` — calls Gemini or Claude with web grounding, parses fetched documents into proposed rule patches, writes a Markdown diff to `proposals/YYYY-MM-DD-<source>.md` for human review. **Never writes to the live collection.**
- `apply-approved <proposal>` — writes approved rule changes to MongoDB and records the change author, source, and timestamp in a separate `coverageRules_audit` collection.
- `seed-carrier <carrier-name>` — same as `propose-updates`, scoped to a single carrier's underwriting page.

### 4. Request-time gap-fill — quarantined and feature-flagged

When `MongoService.find_rule_by_type` returns no match for a known state or carrier, the detector consults a separate `unverified_rules_service` that **may** call an LLM with grounding to suggest a rule. The resulting finding is:

- tagged `confidence: "unverified"`,
- surfaced in an admin queue for human review,
- **not** written to the live `coverageRules` collection until a human applies it via `apply-approved`,
- returned to the API caller with the unverified flag so the UI can downgrade `"Non-Compliant"` to `"Likely non-compliant — verify"`.

Behind a `UNVERIFIED_RULES_ENABLED` feature flag, default `false`.

### 5. Rollout

- **Phase 1 (this ADR's PR scope):** tighten schema, migrate existing rules, update detectors to read tightened triggers, remove the hardcoded BI/PD floors in `coverage_analysis_utils.py`. Regression-tested against `tests/fixtures/` (existing) and a new state-minimum fixture suite.
- **Phase 2:** maintenance tool MVP — `lint` + `propose-updates` for state DOI laws. Wired into kaleidoscope CI.
- **Phase 3:** fill the carrier and home-compliance data gaps using the tool.
- **Phase 4:** request-time gap-fill with the `unverified` quarantine, behind the feature flag.

## Alternatives considered

- **Replace the rule engine with an LLM call per request.** Rejected. Loses determinism (same submission → different findings across model versions and over time as catalogs update), loses auditability (no citable source per flag), adds 1–3s per request, and asks the model to invent precise dollar limits and statute citations — exactly where LLMs hallucinate.

- **Leave the schema alone; just fill data gaps.** Rejected. Adding more rows to an inconsistent schema multiplies the inconsistency. The decorative-not-load-bearing `trigger_rule` field is already causing confusion (the rules look authoritative but aren't); adding 50 more rows in the same shape entrenches the bug.

- **Move rules from MongoDB into version-controlled JSON in the kaleidoscope repo.** Considered. Pros: PR review, git history, free CI validation. Cons: every rule update now requires a deploy, taking engineering off the critical path of every state law change or carrier bulletin update. Net: DB stays the source of truth for content, but the maintenance tool's `lint` step gives us CI-style validation, and `apply-approved` provides an auditable provenance trail equivalent to git history.

- **One ADR covering both rule schema v2 and v2 API input shape (Submission as input to `/coverage_analysis`).** Rejected for scoping reasons. The input-shape rewrite is its own architectural decision with its own rollout (parallel stacks vs. shared utilities, v1 controller adapter, gradual deprecation). Coupling them slows both. ADR-015 will cover the v2 API input shape separately.

- **LLM in the request path with aggressive caching to mitigate latency.** Rejected. Caching protects steady-state latency but not first-call latency, and it does not address determinism (cache eviction → next call hits a new model version that disagrees with the prior cached answer for the same input). Worse, a hallucinated rule gets cached and persisted, looking authoritative.

- **No structured trigger field — keep human-readable strings and just keep thresholds hardcoded in Python.** Rejected. That is the current state, and it has produced the load-bearing-vs-decorative bug. Two sources of truth that disagree is worse than one.

## Consequences

**Easier:**

- Rule changes get a paper trail (`coverageRules_audit`), a citable source, and a `last_verified` timestamp.
- Detectors are wired to the data — editing a threshold in the rule doc actually changes detection behavior, instead of being a decorative claim.
- Filling the carrier and home-state gaps is no longer "ask a human to research and hand-edit JSON"; it is a tool invocation with a human approval step. The rate-limiting factor becomes review bandwidth, not engineering time.
- Future detection logic shares one schema instead of negotiating with hardcoded floors scattered across utility files.
- A future ADR-015 (v2 API input shape) can build on a clean rule schema instead of inheriting today's inconsistencies.

**Harder:**

- One coordinated migration: schema change + detector rewrite + data backfill must land together (probably one PR or a short feature-flagged sequence). Higher review surface than incremental patches.
- The maintenance tool is real infrastructure — has to be built, hosted (CLI is fine for v1), secured (Mongo write credentials), and kept in working order.
- Rule schema v2 has implications for the v1 endpoint too: the detectors are shared, so v1 callers see no API contract change but the underlying rule shape changes, which changes edge-case behavior. Worth a regression sweep using existing `tests/test_*` and `tests/fixtures/`.

**Trade-offs accepted:**

- Higher upfront effort vs. status-quo incremental edits.
- The LLM-maintenance loop has its own failure modes (proposed updates with wrong citations, drift between proposals and source documents) — mitigated by the human-approval gate, not eliminated.
- Request-time gap-fill, even quarantined, introduces a code path where an LLM influences a customer-visible response. The `confidence: "unverified"` tag and UI downgrade are the safeguards; if those leak, the protection fails. The feature flag exists so we can keep it off in production until Phase 1–3 land and the quarantine UX is reviewed.

## Follow-ups

- **ADR-015 (separate):** v2 API input shape — accept `Submission` (extraction output) as the canonical request shape for `/coverage_analysis`. Shared detectors between v1 and v2 with a thin v1 → v2 input adapter at the v1 controller boundary. Discussed in conversation history; out of scope here.
- **Test fixtures:** ground-truth fixtures for state minimums (all 50 states) and carrier minimums (the top-10 carriers we are about to add) to lock in detection behavior across the Phase 1 migration.
- **Vault note refresh:** [[services/kaleidoscope]] gets an update to record the schema v2 migration and the new audit collection once Phase 1 lands.

## Related

- [[services/kaleidoscope]]
- [[adrs/adr-010-renegade-choice-mapper]] — same pattern of structured catalog data + deterministic runtime + LLM-augmented developer/maintenance tooling.
