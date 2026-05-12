---
title: Canonical Model vs ARIA Today vs Salesforce VRNA — Critical Evaluation
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, canonical, evaluation, gap-analysis, salesforce, vrna, data-model]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
related_specs:
  - "[[services/plans/aria-as-brain/canonical-schema-v0]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
---

# Canonical Model vs ARIA Today vs Salesforce VRNA — Critical Evaluation

> **Purpose.** Honest comparison of the proposed canonical model ([[services/plans/aria-as-brain/canonical-schema-v0|canonical-schema-v0]]) against (a) ARIA's existing Postgres tables and (b) Salesforce VRNA's data model. Identifies what to build, what already exists and carries forward, what's redundant and should be removed, and where the canonical model has unstated assumptions that current systems don't support.

## TL;DR

| Verdict | Count | Examples |
|---|---|---|
| **Build new** | ~15 tables + bi-temporal pattern + crosswalk + decision-trace | identity.crosswalk, party, agency, producer, renewal (synthetic), trace.* |
| **Carries forward (rename/reshape)** | 7 ARIA tables | policy_embeddings → policy + read.policy_embeddings; policy_endorsements → endorsement; policy_claims → claim; etc. |
| **Becomes L2 read projection** | 5 ARIA matviews + 3 snapshot tables | mv_book_of_business, mv_renewal_pipeline, agency_metrics_snapshot, distribution_snapshot, trend_data |
| **Redundant / sunset under canonical** | 3 patterns | trigger-based `audit_log`, deduplication-guard pattern in matviews, separate `policy_reporting` table |
| **Critical risk (assumption broken)** | 3 | No separate sub-producer object in VRNA; SF `Account` is overloaded (insureds + carriers + agencies + vendors + Employees=producers) needing a record-type dispatcher; `VRNA__Claim__c` singular does NOT exist |
| **Resolved on review** | 1 | NPN identity path: NPN lives on `Account` (Employee record type) with `User.AccountId` linkage. Deterministic-NPN bootstrap match works; SF source for producers is Employee Account (not User directly). |

---

## 1. Critical risks — canonical-model assumptions that the current data does NOT support

### 1.1 NPN is on `Account` (Employee record type) and linked to `User` — deterministic match path works (clarification 2026-05-12)

**Initial finding (corrected):** Earlier inventory said "NPN is on Account, not User/Contact" and treated this as a critical risk requiring downgrade to email-deterministic match. **That was wrong.**

**Reality clarified by parakram 2026-05-12:** NPN is the National Producer Number for the **agents (real human producers)** working on policies. In Renegade's VRNA, NPN-bearing identity sits on the **`Account` object with `Employee` record type** — i.e., Renegade's licensed producers exist in SF as Employee Account records (their staff identity) and are linked to their SF `User` record via `User.AccountId`. The producer-as-licensee identity chain is:

```
Real producer (e.g., John Doe, NPN 12345678)
   ↓
Employee Account (SF Account where RecordType.DeveloperName = 'Employee', carries NPN field)
   ↓
SF User (User.AccountId → Employee Account; their SF login)
   ↓
VRNA__Policy__c.VRNA__Primary_Producer__c references User
```

**Why this works for the canonical model:**
- `producer` is NPN-keyed; the gold deterministic match path is intact.
- The crosswalk records multiple `source_id_kind` values per producer:
  - `(salesforce, account_id, '001...')` — the Employee Account
  - `(salesforce, user_id, '005...')` — the SF login
  - `(npn-registry, npn, '12345678')` — the regulatory identity
  - `(auth0, sub, 'auth0|...')` — the unified auth identity
- Bootstrap step 1 (GA 2026-06-01) deterministically matches NPN between NPN registry and Employee Account in SF → confidence 1.0. No downgrade needed.

**Implications for the projector:**
- When the SF CDC bridge sees `policy.bound`, it follows: `VRNA__Primary_Producer__c (User Id)` → `User.AccountId (Account Id, Employee type)` → `Account.NPN__c (or equivalent)` → resolve to `producer` via `identity.crosswalk` lookup on the Account Id (or NPN directly if cached).
- The Account-overload dispatcher (§1.3) needs to route Employee Account record types to `producer`, not to `account` (the insured-relationship table).

**Action items:**
- Pre-Phase-A audit (due 2026-05-22) confirms: (a) exact field name on Account for NPN (`National_Producer_Number__c` per inventory), (b) `User.AccountId` is reliably populated for producers, (c) Employee record type DeveloperName value in production.
- `identity-resolution.md` bootstrap step 1 wording updated to specify Employee Account as the primary SF source for producer identity (not `User` directly).

**Net effect on Phase A plan:** **Item 4 (identity bootstrap timing) stands as written.** Deterministic NPN match works. Dates Jun 1 / Jun 15 / Jul 1 remain feasible if AH-Platform team has capacity. This is a **clarification, not a critical risk** — moved out of risks table.

### 1.2 Sub-producer is not a first-class object in VRNA

**Canonical model assumes:** `policy.sub_producer_ids UUID[]` references `producer` rows — implying sub-producers have first-class producer identities.

**Reality:** VRNA has no separate sub-producer object. Sub-producer relationships are tracked **only via the commission table** `VRNA__Producer_Sub_Producer_Commission_Rate__c`, with:
- `VRNA__Producer_Sub_Producer__c` (reference) — the sub-producer's ID
- `VRNA__Producer_Sub_Producer_Record_Type__c` (text) — the role type string

**Implications:**
- Sub-producers ARE still `User` records in SF (or `Account` for sub-agencies); they're not a separate object. So `canonical.producer` is the right home — the data shape is fine.
- BUT: sub-producer role semantics live in the commission table, not on the policy. Three options:
  - Move sub-producer relationship to `commission` (Phase D) — clean but means Phase A `policy.sub_producer_ids` is empty until Phase D
  - Add `policy_producer_role` junction table — `(policy_id, producer_id, role TEXT, split_pct NUMERIC)` — first-class relationship
  - Keep `policy.sub_producer_ids UUID[]` + denormalize `commission_split JSONB` for Phase A; defer junction-table refactor

**Recommendation:** Option C for Phase A (current schema). Add junction table in Phase D when `commission` lands. Document this trade-off in canonical_schema-v0.md.

### 1.3 SF `Account` is heavily overloaded — multiple semantic kinds, requires robust discriminator

**Canonical model assumes:** `SF Account → account` (insured) OR `SF Account → agency` (B2B partner). Two cases.

**Reality:** VRNA `Account` is used for AT LEAST the following semantic kinds — possibly more:

| Account kind (likely RecordType) | What it represents | Canonical destination |
|---|---|---|
| **Insured (personal)** | An individual customer with policies | `party` (person) + `account` (servicing) |
| **Insured (commercial)** | A business customer with policies | `party` (organization) + `account` (servicing) + `business` |
| **Employee** | **Renegade's licensed producers** (staff who are agents on policies). NPN-bearing — see §1.1. Linked to a SF `User` via `User.AccountId`. | **`producer`** (NPN-keyed) + `party` (person). Source IDs in crosswalk: `(salesforce, account_id, '001...')` + `(salesforce, user_id, '005...')` |
| **Carrier** | An insurance carrier as a B2B partner (Travelers, Liberty Mutual, etc.) | `carrier` (NOT account or agency) |
| **Agency / Producer agency** | Another insurance agency (sub-producer agency, referral partner) | `agency` (carries agency-level NPN if applicable) |
| **Sub-producer agency** | A sub-agency in a multi-agency producer relationship | `agency` (with sub-relationship metadata) |
| **Vendor** | External partners — Briza, QuoteRush, Amplo, DocuSeal, etc. | Not yet modeled in canonical; likely `party` (organization) with vendor flag, no `account` |
| **Prospect / Lead account** | Pre-bind Account record (rare; usually Lead object) | `lead` or pre-converted `account` |
| **Reference / Lookup** | Reference data (e.g., agencies-of-record table maintained as Accounts) | Depends on record type — may be reference data only |

**Why this matters:** the projector cannot say "SF Account → account" without a discriminator. **Inserting a carrier as a `account` would break everything downstream** — agents would think Travelers is a customer.

**Discriminator candidates** (need to verify which is reliably populated in VRNA):

1. **`Account.RecordType.DeveloperName`** — the canonical SF way. Likely values: `Customer_Personal`, `Customer_Commercial`, `Carrier`, `Agency`, `Vendor`, `Internal`, etc. Run `make sf-describe OBJ=Account` to enumerate. **This is the primary candidate.**
2. **`Account.Type`** — standard SF picklist. Less reliable; often left as `null`.
3. **Custom flag** — `VRNA__Account_Category__c` or similar. Check field list.
4. **Inference from related fields** — e.g., `National_Producer_Number__c IS NOT NULL` implies producer-agency; `VRNA__Federal_TaxID__c` patterns; `Industry` field; relationship presence (`VRNA__Policy__c.VRNA__Account__c` references it as insured vs `VRNA__Carrier__c.VRNA__Account__c` references it as carrier).

**Projector logic** (Phase A must implement):

```
for each Account event:
  record_type = account.RecordType.DeveloperName
  match record_type:
    'Customer_Personal' or 'Customer_Commercial' → account (insured)
    'Employee' → producer (NPN-keyed) + party (person)
    'Carrier' or 'Insurance_Carrier' → carrier
    'Agency' or 'Producer_Agency' or 'Sub_Producer' → agency
    'Vendor' or 'Partner' → party (organization) with vendor metadata
    'Prospect' or 'Lead' → lead
    null or unrecognized → route to dead-letter / pending_review queue; alert
```

**Critical action items:**

1. **Audit Account record types in VRNA prod by 2026-05-22** (added to pre-Phase-A audits in §7). Run `sfdx force:org:describe-data` or equivalent to enumerate every distinct `Account.RecordType.DeveloperName` value + count of records per record type.
2. **Confirm which discriminator is reliable.** RecordType is the right answer architecturally; verify it's populated consistently in production.
3. **Document the mapping table** above as the projector's source-of-truth dispatch logic. Goes in canonical-schema-v0.md as an appendix.
4. **Add a `canonical.account_routing_log` operational table** that records every Account event + which canonical aggregate it dispatched to, for audit/debugging.
5. **Implications for account / agency uniqueness:** the `crosswalk` UNIQUE constraint on `(source_system, source_id_kind, source_id)` still works — one SF Account ID can only point to one canonical row, regardless of kind. The dispatch happens BEFORE the upsert, not as a constraint violation.

**Recommendation:** Treat the Account discriminator as **Phase A P0 blocker.** Without it, the projector either:
- Defaults all Accounts to `account` (insured) → carriers and agencies are wrong
- Filters Accounts to only `customer_*` record types → misses the agencies/carriers/employees that DO need projection
- Routes everything to a queue for manual review → unscalable

Field audit done by 2026-05-22, mapping table ratified in engineering meeting, projector dispatcher implemented in M2.

### 1.4 `VRNA__Claim__c` (singular) does NOT exist — only `VRNA__Claims__c` (plural) with 8 records

**Canonical model assumes:** `claim` projects from a SF `VRNA__Claim__c` object.

**Reality:** Object name is `VRNA__Claims__c` (plural). Only 8 records in QA org. The volume is so low it suggests claims aren't being actively tracked in SF — likely they live in a carrier portal or Amplo today.

**Implications:**
- Canonical `claim` is greenfield in practice (Phase D / Phase 12) — VRNA has trivial existing data, so we're not really projecting from VRNA, we're building a new claims model.
- The ARIA `policy_claims` table already exists with the right shape; it's mapping `VRNA__Claims__c` (plural) child fetches.
- Phase 12 (Claims, owned by Renegade per ADR-003) should design `claim` from scratch, NOT inherit VRNA's shape.

**Recommendation:** Treat claim as **greenfield** in canonical-schema-v0.md (already noted there as "no migration"). VRNA's 8 claim records aren't worth migrating with high fidelity; they can be backfilled best-effort.

---

## 2. ARIA today — table-by-table evaluation

ARIA has **14 tables + 5 active matviews + 1 deprecated matview** (per inventory). Here's what happens to each.

### 2.1 Carries forward (rename + reshape under canonical)

| ARIA table today | Canonical destination | Notes |
|---|---|---|
| `policy_embeddings` | **`canonical.policy`** (head) + **`read.policy_embeddings`** (RAG projection with vector column) | Split: structured fields go to canonical; embedding text + vector stay in read layer. `sf_policy_id` becomes a `crosswalk` lookup, not a column. `coverage_types TEXT[]`, `assets JSONB`, vehicle/driver counts are denormalized features kept on policy for query convenience. |
| `policy_reporting` | **`canonical.policy`** (same table, different statuses) | The split between "embeddable" and "reporting-only" was a denormalization for chatbot scope. Under canonical, all bound policies live in one table; the chatbot's filter is `status IN ('written','bound_pending','expired','new','renewal','renewal_prep')` applied at query time. The deduplication-guard pattern in matviews goes away. |
| `opportunity_embeddings` | **`canonical.opportunity`** (Phase B head) + **`read.opportunity_embeddings`** (RAG) | Same split pattern as policy_embeddings. |
| `policy_claims` | **`canonical.claim`** (Phase D) | Schema is close. Add bi-temporal columns, swap `sf_claim_id` for `crosswalk` lookup. Volume is 8 today; not a heavy migration. |
| `policy_endorsements` | **`canonical.endorsement`** (Phase B) | Same pattern. |
| `policy_commissions` | **`canonical.commission`** (Phase D) | The `commission_rate NUMERIC(10,4)` widened in Migration 008 — keep that precision. Add sub-producer role enum. |
| `aria_sessions` + `accuracy_measurements` | **`trace.decision`** (Phase A skeleton) + extend with `proposal` + `outcome` (Phase B) | aria_sessions is the closest existing precursor to decision-trace. ADR-015 explicitly says it extends this. PII allowlist applies on the new tables; existing rows stay in old table during migration. |

### 2.2 Becomes L2 read projection (matview / view, not canonical aggregate)

| ARIA table today | New role under canonical | Notes |
|---|---|---|
| `mv_book_of_business` | **`read.mv_book_of_business`** — same SQL, queries account + policy via view | Rebase from `policy_embeddings`/`policy_reporting` to canonical. |
| `mv_premium_trends` | **`read.mv_premium_trends`** | Same. |
| `mv_renewal_pipeline` | **`read.mv_renewal_pipeline`** | Same. Plus: Phase B `renewal` synthetic aggregate emits renewal events; this matview becomes a denorm of renewal joined to policy. |
| `mv_branch_performance` | **`read.mv_branch_performance`** | Same. |
| `mv_filter_options` | **`read.mv_filter_options`** | Same. |
| `mv_carrier_mix` (deprecated) | **Drop.** Replaced by `distribution_snapshot` already; canonical model doesn't resurrect it. | |
| `agency_metrics_snapshot` | **`read.agency_metrics_snapshot`** — same shape, populated from canonical aggregates | This is a daily/monthly rollup. Under canonical, the projector pipeline computes it from account + policy + endorsement nightly. Keep the schema; rewire the source. |
| `distribution_snapshot` | **`read.distribution_snapshot`** | Same. |
| `trend_data` | **`read.trend_data`** | Same — 12-month rolling. |

### 2.3 Sunset / change pattern under canonical

| ARIA today | What happens | Why |
|---|---|---|
| `audit_log` (trigger-based DML capture) | **Sunset** in favor of event-sourced canonical history tables + audit_events | Trigger-based row-level audit is operationally costly (triggers fire on every write, slowing the projector) and redundant with the version/`_history` table pattern. Under canonical, the source of truth for "what changed" is the event log on MSK + the `_history` table per aggregate. `audit_log` was useful for ARIA's hourly-sync model; the event-driven model makes it obsolete. |
| `audit_events` (application events) | **Reshape** — split into `canonical.gateway_access_log`, `canonical.processed_events`, `trace.decision_read_log` based on event purpose | The existing `audit_events` table mixes operational (sync.start, estimate.complete) with security (gateway access) with business (decision events). Splitting by purpose gives each its own retention policy. |
| `sync_checkpoint` (polling delta tracker) | **Reshape** — extended to `(source_system, entity_type) PRIMARY KEY` so it tracks multiple sources, not just VRNA | Today's schema is `object_type PRIMARY KEY` — assumes one source. Under canonical with 3 sources, need a composite key. Migration is additive (add `source_system` column with default `'salesforce'`). |
| Matview deduplication guard (`WHERE NOT EXISTS (SELECT 1 FROM policy_embeddings pe WHERE pe.sf_policy_id = rp.sf_policy_id)` in every matview UNION) | **Sunset.** Canonical model has one policy table; no deduplication needed. | The guard was a workaround for the policy_embeddings / policy_reporting split. With unified policy + status filter, this complexity disappears. |
| `policy_embeddings.metadata JSONB` (entire VRNA field dump as JSON) | **Sunset for typed fields; retain JSONB for true long-tail only** | Today's `metadata` stores the raw VRNA describe payload. Under canonical (ADR-002 pattern), stable fields get typed columns; metadata JSONB shrinks to genuine overflow + provenance. |

---

## 3. Salesforce VRNA — object-by-object evaluation

VRNA has 62+ custom objects + standard SF objects (`Account`, `Contact`, `User`, `Opportunity`). Evaluating the ones that touch the canonical model.

### 3.1 Maps cleanly to canonical

| VRNA object | Canonical aggregate | Notes |
|---|---|---|
| `VRNA__Policy__c` (472 fields) | `policy` | Direct map. Radar-critical fields (ccv_policy, package_type, agency_business_type, record_type) carry forward as typed columns. 51-value `VRNA__Branch__c` picklist stays as TEXT. |
| `VRNA__Coverage__c` | `coverage` | Phase C. ~10,825 records. |
| `VRNA__Change_Request_Endorsement__c` | `endorsement` | Phase B. |
| `VRNA__PL_Vehicle__c` (auto) | `asset` (asset_type=vehicle) | Phase C. VIN as natural key. |
| `VRNA__PL_Schedule__c` (filter: birthdate not null) | `driver` | Phase C. Driver IS a person → also `party`. |
| `Property__c` | `asset` (asset_type=dwelling) | Phase C. Custom Renegade object, not VRNA-namespaced. |
| `VRNA__Producer_Sub_Producer_Commission_Rate__c` | `commission` | Phase D. 941 records. |
| `VRNA__Claims__c` (plural — note name) | `claim` | Phase D (effectively greenfield given 8 records). |
| `Quote__c` | `quote` | Phase B. |
| `Underwriting_Submission__c` | `quote_request` (marketplace shape) | Phase C. |
| `Account` (insured side) | `account` | Phase A. With `account_kind='commercial'` if `VRNA__Federal_TaxID__c` populated. |
| `Account` (agency/producer-business side) | `agency` | Phase A. Need a discriminator — Account is used for both insureds AND agencies in VRNA. |
| `Contact` | `party` (person type) | Phase A. |
| `User` | `producer` | Phase A. NPN problem (1.1 above). |
| `Carrier_Library__c` | `carrier` | Phase A reference data. |

### 3.2 VRNA capabilities the canonical model needs but VRNA doesn't have cleanly

| Need | VRNA reality | Mitigation |
|---|---|---|
| Producer NPN field | On `Account` only (1.1) | NPN registry seed; email-deterministic crosswalk to SF User |
| Sub-producer separate object | None; only via commission table (1.2) | Junction table in Phase D; for Phase A, sub_producer_ids as denorm UUID[] |
| Claims object with real data | Only `VRNA__Claims__c` plural, 8 records | Treat claim as greenfield in Phase D |
| Renewal as first-class entity | Picklist status only — not a separate entity | `renewal` is synthetic (ARIA-emitted) — already planned |
| Lead pipeline | Standard `Lead` object exists in SF but isn't actively used; primary lead source is AgencyHeight-legacy | Source lead from AH-legacy (Phase A bridge) + AH-Platform `crm.leads` (Phase B) |
| Cross-policy customer view | Account+Contact joined; no concept of "all policies across all agencies for this person" | `party` solves this for the first time. **This is the largest unlock.** |
| Identity disambiguation | None; SF Contact dedup uses email or manual merge | `identity.party` + `crosswalk` + `pending_match` queue |
| Stable producer ID across re-issued licenses | NPN is stable from NIPR but SF `User.Id` can churn (sandbox refreshes) | Crosswalk preserves history via `merge_log` |

### 3.3 VRNA fields the canonical model doesn't yet account for

These are fields in `field_mapping.py` that map to ARIA today but might fall through the gaps in the proposed canonical schema. Reviewed against canonical_schema-v0.md:

| VRNA field | Canonical home | Status |
|---|---|---|
| `VRNA__Department__c` (Personal/Commercial/Trucking/Benefits) | `policy.line_of_business` derives this — but the raw value is useful for agency rollups | Add `policy.department TEXT` column (denorm) |
| `VRNA__Initial_Premium_Amount__c` (Radar "Total Premium") | `policy.premium_initial` | ✅ Already in schema |
| `VRNA__Days_Effective__c` (formula) | Derivable from `effective_date` + `expiration_date` | Don't store; compute on read |
| `VRNA__Coverage_Type__c` (parent policy's umbrella coverage type) | Not the same as `coverage` rows; this is a policy-level summary field | Map to `policy.ext.coverage_type` JSONB; not first-class |
| `VRNA__Branch__c` 51-value picklist | `policy.branch TEXT` | ✅ Already in schema |
| Test-user flags (`am_is_test_user`, `csr_is_test_user`, `producer_is_test_user`) | `policy.is_test_data` boolean (collapsed) | ✅ Collapsed; lossy but acceptable for Radar filter |
| `RecordType.DeveloperName` (`Written%`) | `policy.record_type TEXT` | ✅ |
| `VRNA__SIC_Code__c`, `VRNA__NAICS_Code__c` | `account.naics_code`, `account.industry`; commercial Account only | ✅ |
| Auto-LOB child counts (vehicle_count, driver_count) | `policy.vehicle_count`, `driver_count` | ✅ Already in schema |
| Home-specific `VRNA__Homeowner_Policy_Type__c` | Folded into `policy.policy_type` | ✅ |
| Life-specific `VRNA__Smoker_Status__c` | Belongs on `party` (as health attribute on the insured) | Add `party.health_attrs JSONB` in Phase B with `tobacco_use BOOLEAN` |
| `VRNA__Billing_Company__r.Name` (denorm path) | `policy.billing_company_name TEXT` (denorm carried from VRNA) | Add column to schema |

**Action items from this review:**

1. Add `policy.department TEXT` column (denorm for analytics)
2. Add `policy.billing_company_name TEXT` column
3. Add `party.health_attrs JSONB` in Phase B for life-LOB extensions

---

## 4. Things to BUILD (new in canonical, no equivalent today)

### Schema-level

1. **`identity` schema entirely** — `party`, `crosswalk`, `pending_match`, `merge_log`. ARIA today uses raw SF IDs everywhere; the master party concept doesn't exist. AH-Platform team owns build (per ADR-004 §6).
2. **`agency` separate from insured Account.** ARIA today conflates because SF Account is used for both. The canonical model must split.
3. **`producer` separate from SF User.** Today, every `primary_producer` column in ARIA is a raw SF 18-char ID. Need first-class producer entities.
4. **`account` separate from `party`.** This is the load-bearing party-vs-account distinction that lets one person have multiple agency relationships (the Kiran scenario).
5. **`trace` schema entirely.** Decision/proposal/outcome/eval_run are net-new. `aria_sessions` is precursor but doesn't have linked proposal/outcome.
6. **Bi-temporal columns** (`effective_at`, `known_at`, `known_until`) on every aggregate. ARIA today has only `synced_at` (single timestamp).
7. **`version BIGINT` + history tables** per aggregate. ARIA has no version concept.
8. **`renewal` synthetic aggregate** (Phase B). ARIA's mv_renewal_pipeline computes this on-the-fly today; canonical model makes it first-class so the Renewal Agent can subscribe to `policy.renewal.window.opened.v1` events.
9. **`lead`** — leads aren't projected into ARIA today.
10. **`opportunity`** unified across AH + SF — neither system has this unified view today.
11. **`payment`** (Phase C) — payment events today live in AgencyHeight (Ascend) + carrier portals; not in ARIA.
12. **`subscription`** (Phase C) — AgencyHeight subscription data not in ARIA today.
13. **`communication`** (Phase C) — communication events scattered across SF + Twilio + ad-hoc; no unified store.
14. **`document_ref`** (Phase C) — document references (S3 / SharePoint pointers) — not consolidated today.

### Pattern-level

15. **Event-sourced projection pattern.** ARIA today is incremental SOQL polling (`LastModifiedDate > checkpoint`). Canonical model is event-driven projection from MSK. This is a fundamentally different architecture.
16. **`processed_events` dedup table** for event-id idempotency. Not present today.
17. **Crosswalk UNIQUE constraint** for dedup guarantee. Not present today (today, `sf_*_id UNIQUE` per ARIA table is the equivalent but per-source-only).
18. **Replay from S3 archive.** Today's pipeline can re-run incremental sync but cannot replay from history.
19. **Bi-temporal as-of queries.** Today, ARIA can answer "current state" only. "What did policy X look like 90 days ago?" requires `audit_log` reconstruction (slow) or isn't possible.
20. **Gateway scope-narrowing middleware.** Today, scope enforcement is in `analytics/reports.go` query builders — not centralized. Canonical model centralizes in the GraphQL/REST gateway.
21. **Decision-trace PII allowlist enforcement.** Today, no trace store exists.

---

## 5. Things that ALREADY EXIST and carry forward (the wins)

### Code / patterns reusable

1. **`field_mapping.py`** — the 55+ VRNA field mappings + LOB normalization + status whitelists are directly reusable in the SF CDC bridge / projector. This is significant prior art.
2. **Radar active filter SQL** — `ccv_policy=false AND package_type IN ('Monoline','Package Parent') AND record_type_name LIKE 'Written%' AND is_test_data=false` carries forward as a partial index on `policy`.
3. **Status normalization** (POLICY_USABLE_STATUSES, POLICY_REPORTING_STATUSES) — directly reusable as the CHECK constraint on `policy.status`.
4. **Hourly matview refresh pattern** — 5 matviews refresh hourly today, well-understood operationally. The pattern carries forward; the source views switch from `policy_embeddings`+`policy_reporting` to `policy`.
5. **`policy_embeddings` chatbot/RAG retrieval path** — pgvector + HNSW + scope filter on `WHERE agency_id` works today; carries forward to `read.policy_embeddings`. The `pgvector 0.7+ predicate pushdown` capability (per tech proposal) is critical and already in production.
6. **AWS infra (MSK exists for AH team, ECS for ARIA, RDS Postgres tuned for ARIA).** Canonical model layers onto existing infrastructure, doesn't require new clusters.
7. **`aria_readonly` role + Auth0 JWT scope claims** — auth pattern carries forward; just becomes more rigorous (5-enforcement-point per ADR-014/016).
8. **9 analytics reports + NL→SQL** — these stay green during the transition. Reports re-point at canonical views one at a time after parity validation (per master plan Migration discipline).
9. **MCP server pattern** — 7 existing tools + 6 prompts continue to work; intent-shaped tools register alongside. No deprecation.

### Schema reusable (just need bi-temporal annotations)

10. **`policy_claims`** schema is close to `claim`. Add bi-temporal cols + crosswalk lookup; done.
11. **`policy_endorsements`** → `endorsement`. Same.
12. **`policy_commissions`** → `commission`. The NUMERIC(10,4) precision (set in Migration 008) is correct.
13. **`opportunity_embeddings`** → `opportunity` + RAG split. Same pattern.
14. **`agency_metrics_snapshot`, `distribution_snapshot`, `trend_data`** — these are analytical snapshots that map naturally to L2 read tables. Schema unchanged; source data switches to canonical.

---

## 6. Things that ARE NOT NEEDED (cuts)

### Patterns to retire

1. **The `policy_embeddings` vs `policy_reporting` split.** Was a denorm for chatbot scope. Under canonical, one `policy` table + status filter at query time.
2. **The matview deduplication guard.** Goes away with #1.
3. **`mv_carrier_mix`** (deprecated matview). Replaced by `distribution_snapshot` already; canonical doesn't bring it back.
4. **Trigger-based `audit_log`.** Event-sourced canonical history tables + audit_events split give better fidelity at lower operational cost.
5. **Direct `metadata JSONB` dumps of full VRNA describe payload.** Under canonical, stable fields are typed columns; metadata shrinks to genuine long-tail.
6. **Raw SF IDs on every analytical row.** Under canonical, FKs reference `aggregate_id` UUIDs; source IDs only live in `crosswalk`. Less coupling to SF schema.
7. **`policy_embeddings.sf_policy_id` as UNIQUE constraint.** Replaced by `crosswalk` UNIQUE on `(source_system, source_id_kind, source_id)`.
8. **Hourly SOQL polling as the only ingestion path.** Replaced by hybrid CDC + Bulk per ADR-013.
9. **`sync_checkpoint` with `object_type PK only`.** Replaced by `(source_system, entity_type) PK`.

### Possibly-not-needed pending engineering meeting review

10. **Synchronous matview refresh on every event.** May not be needed if eventual consistency at minute granularity is acceptable. Today's hourly refresh works; canonical may keep hourly or move to event-driven refresh — open question.
11. **Some of the `agency_metrics_snapshot` LOB-specific columns** (e.g., `trucking_*`, `benefits_*`) may be too granular for Phase A. Could be reduced to per-LOB rollup and re-expanded later if Analytics Agent needs more granularity.
12. **`policy_change_history` table** (referenced in earlier session but not confirmed in this inventory) — under canonical, the `_history` table per aggregate replaces this. Verify if `policy_change_history` exists in ARIA today; if so, sunset on canonical.

---

## 7. Migration order — what to do first

Given the critical risks (Section 1) and the existing assets (Section 5), recommended Phase A sequence:

1. **Week 1 (M1 start, 2026-05-13):** Pre-Phase-A field audits — all due 2026-05-22.
   - **NPN on Employee Account** (per §1.1): confirm exact field name (`National_Producer_Number__c` per inventory), confirm population rate on Employee record type, confirm `User.AccountId` is reliably populated for producers (the `User → Employee Account → NPN` link path).
   - Confirm `VRNA__Federal_TaxID__c` on Customer Accounts (commercial).
   - Confirm AH `Agent.npn` + `Agency.fein` populated.
   - **`Account.RecordType.DeveloperName` enumeration** — list every distinct record-type value in prod VRNA + counts per type. Ratify the canonical-aggregate mapping (per §1.3 table) in engineering meeting. **This is a Phase A P0 blocker.**
2. **Weeks 1–4 (parallel):** AH-Platform team builds identity service v1 (steps 1 + 2 per identity-resolution.md timing). ARIA team scaffolds `canonical` schema migrations + `processed_events` + `sync_checkpoint` extension.
3. **Weeks 3–6:** ARIA team builds SF CDC bridge for the 6 Phase A hot-set events. Initial 5K policy validation set crosswalks populated.
4. **Weeks 5–8:** First projector run; `policy` populated; `read.policy_embeddings` regenerated in parallel; existing `policy_embeddings` still serves the chatbot.
5. **Weeks 8–10:** 30-day parity window. Compare canonical-driven analytics to legacy. Within 0.5% on policy_count, premium totals, Radar dashboard counts.
6. **Weeks 10–12:** Cut over reports one at a time. Keep legacy tables for 90 days. Then drop.

---

## 8. Things to confirm in engineering meeting

Adds to the master-plan's 16 open questions:

| # | Question | Driven by |
|---|---|---|
| 21 | **NPN identity path — resolved 2026-05-12:** NPN lives on `Account` (Employee record type), `User.AccountId` links the producer's SF login to their Employee Account. Deterministic-NPN match works. Audit confirms exact field name + populated linkage. | §1.1 |
| 22 | **Sub-producer modeling:** Phase A goes with `sub_producer_ids UUID[]` denorm on policy; Phase D adds junction. Confirm acceptable. | §1.2 |
| 23 | **VRNA Account discriminator — Phase A P0 blocker.** SF `Account` represents AT LEAST insureds (personal + commercial), carriers, agencies/sub-producers, vendors, employees, prospects — possibly more. Projector must dispatch to `account` / `carrier` / `agency` / `party` / `lead` based on `Account.RecordType.DeveloperName`. Enumerate record types in audit (due 2026-05-22); ratify mapping table. | §1.3, §3.1 |
| 24 | **Hourly matview refresh vs event-driven projection:** keep hourly cadence in Phase A or move to event-driven? | §6 |
| 25 | **`agency_metrics_snapshot` LOB columns:** retain all LOB-specific columns or reduce to per-LOB rollup? | §6 |

---

## 9. Field-mapping scale — what's been triaged vs what's pending (added 2026-05-12)

**Honest state.** This evaluation and the schema-v0 doc define structure (tables, FKs, types, indexes). They do NOT define a full field-level mapping. The actual count is:

| Source object | Custom field count | Mapped in ARIA today (`field_mapping.py`) | Coverage |
|---|---|---|---|
| `VRNA__Policy__c` | **255** | 45 (POLICY_FIELDS) | **18%** |
| `Account` (VRNA org) | **310** | 0 (pulled via nested lookups on Policy only) | **~0%** |
| `Contact` | 25 | (via nested lookups) | partial |
| `VRNA__Change_Request_Endorsement__c` | 21 | 7 (ENDORSEMENT_FIELDS) | 33% |
| `VRNA__Coverage__c` | (small) | 7 (COVERAGE_FIELDS) | most |
| `VRNA__PL_Vehicle__c` / `VRNA__PL_Schedule__c` | (small) | 12 / 9 | most |
| `VRNA__Claims__c` | (small) | 9 (CLAIM_FIELDS) | most |
| `VRNA__Producer_Sub_Producer_Commission_Rate__c` | (small) | 6 (COMMISSION_FIELDS) | most |
| PCH sources (SF Field History + custom audit objects) | — | 0 | **0%** |

So ~210 Policy fields and ~310 Account fields are unmapped. Most exist in production VRNA, hold real customer/policy data, and have no defined canonical destination. The schema doc's pattern of "ext JSONB for long-tail" is correct architecturally but is **not a substitute for a real triage decision per field.**

### Proposed triage methodology

Each field sorts into one of four tiers. Engineering meeting ratifies the methodology, not every individual field decision.

**Tier 1 — Typed column on canonical aggregate.** Field is one or more of:
- Queried by an analytics SQL template (today's 9 reports + planned Analytics Agent tools)
- Used in identity/crosswalk lookup (NPN, FEIN, email, license_number, VIN, etc.)
- Filters RAG retrieval (`lob`, `state`, `zip`, `status`, etc.)
- Enforces tenancy scope (`agency_id`, `branch`)
- Used by an MCP intent tool (`find_renewal_candidates`, etc.)
- Used in Radar dashboard active filter
- Load-bearing for an existing ARIA matview
- Used by Flash Quote / estimation engine

Expected count: **~50–70 typed columns per major aggregate** (Policy, Account).

**Tier 2 — `ext JSONB` column.** Field is:
- Source-specific overflow useful at projection time but not query-time
- LOB-specific extension (life-only, trucking-only) not used by general analytics
- Potentially promotable to Tier 1 if usage emerges later
- Carrier-specific or external-integration payload (Briza, QuoteRush)

Expected count: **~100–150 fields per major aggregate**.

**Tier 3 — `metadata JSONB` column.** Field is:
- Audit/lineage only (CreatedById, LastModifiedById, OwnerId — provenance, not business value)
- SF system fields not directly business-meaningful
- Source-event metadata kept for replay debugging

Expected count: **~30–50 fields per major aggregate**.

**Tier 4 — Drop.** Field is:
- Computable from other canonical fields (SF formula fields recomputable from typed columns)
- Deprecated / 0% populated in production
- Pure UI hint (display label, helptext mirror, picklist override)
- Legacy carrier-specific blob (e.g., Cosmos `safeco_jb` / `mercury_jb` per ADR-004)

Expected count: **~50–100 fields per major aggregate**. **Tier 4 requires explicit eng-meeting justification** — once dropped, the field can be re-promoted later from L0 mirror, but the projector won't actively map it.

### Per-object field-mapping deliverables

A separate companion doc per major source object, each enumerating every field with tier + canonical destination + mapping rule. Each doc is a 4-column table: `Source field | Tier | Canonical destination | Mapping rule`. Existing `field_mapping.py` mappings seed Tier 1 for the 45 Policy fields already known.

- `services/plans/aria-as-brain/field-mapping-vrna-policy.md` (255 fields — the big one)
- `services/plans/aria-as-brain/field-mapping-vrna-account.md` (310 fields, with discriminator-aware mapping per RecordType per §1.3)
- `services/plans/aria-as-brain/field-mapping-vrna-contact.md`
- `services/plans/aria-as-brain/field-mapping-vrna-endorsement.md`
- `services/plans/aria-as-brain/field-mapping-vrna-coverage.md`
- `services/plans/aria-as-brain/field-mapping-vrna-driver-vehicle-property.md`
- `services/plans/aria-as-brain/field-mapping-vrna-claim.md`
- `services/plans/aria-as-brain/field-mapping-vrna-commission.md`
- `services/plans/aria-as-brain/field-mapping-ah-platform-account.md`
- `services/plans/aria-as-brain/field-mapping-ah-platform-policy.md`
- `services/plans/aria-as-brain/field-mapping-ah-platform-lead.md`
- `services/plans/aria-as-brain/field-mapping-ah-legacy.md`

**Estimated effort:**

- Policy (255 fields): ~3 engineer-days triage + ~1 day eng review = **~1 engineer-week**
- Account (310 fields, discriminator-aware per record type): ~5 engineer-days + ~2 days eng review = **~1.5 engineer-weeks**
- Endorsement / Coverage / Driver / Vehicle / Property / Claim (smaller): ~1 day each = **~1 week total**
- AH-Platform and AH-legacy entities (smaller per-entity, more entities): **~1 week total**

**Total: ~4–5 engineer-weeks** to land field-mapping docs across all source objects. Parallelizable across engineers.

**Phase A consideration:** the SF CDC bridge can ship with Tier 1 fields only and add Tier 2 fields as additive ALTERs later. So field-triage doesn't gate the bridge launch — but Tier 1 column list for `canonical.policy` must be ratified before the bridge writes its first event.

### PCH (Policy Change History) — currently underspecified in schema doc

VRNA has three independent change-history surfaces, each with different shape:

| Source | Shape | What it captures |
|---|---|---|
| **SF Field History Tracking** on `VRNA__Policy__c` | system-managed `VRNA__Policy__History` rows: `(parent, field, old_value, new_value, changed_at, changed_by)` | Field-level deltas, **max 20 fields tracked per object (SF limit)** |
| **SF Field History Tracking** on `Account` | `AccountHistory` rows | Same shape, on Account |
| **Custom audit objects** in VRNA | `Compliance_Audit__c`, `Finance_Audit__c`, `Payment_Confirmation_History__c` | Domain-specific audit trails — not the same as field-level history |
| **Change request object** | `VRNA__Change_Request_Endorsement__c` | Already maps to `canonical.endorsement` aggregate |

**The schema-v0 doc treats `_history` tables (e.g., `canonical.policy_history`) as bi-temporal version history of the canonical aggregate.** That's the right architectural pattern. But the doc doesn't specify HOW the three VRNA history sources project. Three concrete mappings:

1. **SF Field History Tracking → `canonical.policy_history` version increments.** When a tracked Tier 1 field changes, projector writes a new version of `canonical.policy` and inserts a row into `canonical.policy_history`. Same for `canonical.account_history`. **Critical open question:** which 20 fields are tracked in production VRNA Policy? Affects what Tier 1 columns get history coverage. (Confirm via `make sf-describe` audit.)
2. **Custom audit objects** (`Compliance_Audit__c`, `Finance_Audit__c`, `Payment_Confirmation_History__c`) — map to either:
   - **A unified `canonical.audit_event` aggregate** (cleaner; discriminator-based per audit_type), OR
   - **Per-domain aggregates** (`canonical.compliance_audit`, `canonical.finance_audit`, `canonical.payment_history`) — keeps domain separation
   - Engineering meeting decides; recommend unified with `audit_type` discriminator.
3. **ARIA's existing `policy_change_history` table** (referenced in ADR-003) — under canonical, this becomes `canonical.policy_history`. The PCH ingestion pipeline rewires from "polling SF for changes" to "consuming SF Field History Tracking events on the canonical event bus."

**ADR-013 doesn't explicitly include field-change events in the hot-set.** The 6 Phase A events are status changes (bind/cancel/lapse) + child-entity changes (endorsement applied, quote received) + identity (account merged). **Field-level changes are NOT in the hot set.** Two options:

- **Option A:** Field History changes flow through 5-min Bulk API pull (long-tail). Up to 5-min lag for analytical history. Acceptable for most use cases.
- **Option B:** Add `policy.field_changed` as a Phase B hot-set event. Counts against the 25K cap × subscriber. Validate volume at Gate G2.

**Recommendation:** Option A for Phase A; revisit at Gate G2.

### Open questions added to engineering meeting list

| # | Question | Driven by |
|---|---|---|
| 26 | **Field-triage process owner and cadence** — who runs the triage (ARIA team? AH-Platform team? Joint task?), what's the review process, does Tier 1 ratification gate Phase A SF CDC bridge launch? | §9 field-mapping |
| 27 | **PCH source authority** — for `canonical.policy_history`, is SF Field History Tracking the canonical source, or do we also project from custom audit objects? How does the 20-tracked-fields SF limit interact with our Tier 1 ~50-column list? | §9 PCH |
| 28 | **Custom audit objects routing** — `Compliance_Audit__c`, `Finance_Audit__c`, `Payment_Confirmation_History__c`: unified `canonical.audit_event` aggregate (discriminator-based) or per-domain aggregates? | §9 PCH |
| 29 | **AccountHistory under Account discriminator** — `AccountHistory` rows on `Account` records of record type 'Employee' (=producer) project where? `canonical.producer_history`? `canonical.party_history`? Both? Affects identity-vs-business audit semantics. | §1.3 + §9 PCH |
| 30 | **20-tracked-fields SF limit per object** — Salesforce allows max 20 fields with Field History Tracking. Which 20 on `VRNA__Policy__c` are tracked in production? Which on `Account`? Production audit needed. | §9 PCH |

---

## 10. Bottom-line summary

- **The canonical model is ~70% buildable from existing ARIA + VRNA patterns** (status whitelists, Radar filter, matview pattern, pgvector RAG, MCP server). The architectural shifts are bi-temporal + event-driven projection + identity-resolved canonical UUIDs.
- **The biggest unlock is `party` + `account` separation** — enables the customer-portal cross-agency view that doesn't exist today.
- **The biggest risk is NPN-on-Account-not-User**, which downgrades producer identity from deterministic to email-deterministic and increases pending_match volume in Phase A.
- **The biggest cut is the `policy_embeddings` / `policy_reporting` split and the matview dedup-guard pattern** — both were workarounds for the chatbot-scope denorm, gone under canonical.
- **ARIA's existing analytics surface (9 reports + 5 matviews + 3 snapshot tables) carries forward almost verbatim** — just rebases the source views to canonical. This is what makes the migration tractable.

The plan to build the canonical model is sound. The 16 open questions remain; this evaluation adds 5 more (#21–#25) that specifically affect Phase A execution.

---

## References

- [[services/plans/aria-as-brain/canonical-schema-v0]] — the DDL spec this evaluates
- [[services/plans/aria-as-brain/master-plan]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]
- [[adrs/adr-004-canonical-domain-model]]
- [[renegade_roadmap/zero-touch/identity-resolution]]
- [[renegade_roadmap/zero-touch/source-of-authority]]
- [[services/aria]] — current service note (canonical precursor)
- ARIA repo: `/Users/parakram/projects/github/aria/services/embedding-pipeline/field_mapping.py`
- ARIA repo: `/Users/parakram/projects/github/aria/services/orchestration/migrations/` (11 migrations)
- VRNA repo: `/Users/parakram/projects/renegade/salesforce-veruna/force-app/main/default/objects/`
