---
title: CAP REST API — implementation reference
status: current
last_reviewed: 2026-05-13
owner: aman
tags: [cap, salesforce, aria, ingestion, contract, reference]
related_services:
  - "[[services/salesforce]]"
  - "[[services/aria]]"
related_adrs:
  - "[[services/plans/aria-as-brain/product/README]]"
  - "[[services/plans/aria-as-brain/engineering/ingestion]]"
  - "[[services/plans/aria-as-brain/engineering/agent-api]]"
companion_to:
  - "[[services/plans/aria-as-brain/engineering/canonical-store]]"
  - "[[services/plans/aria-as-brain/engineering/field-mappings/vrna-policy]]"
  - "[[services/plans/aria-as-brain/engineering/field-mappings/vrna-account]]"
---

# CAP REST API — implementation reference

The current, up-to-date contract for the Salesforce-hosted **Carrier Application Platform (CAP) REST API** — the surface ARIA's canonical projector consumes for the long-tail / drift-repair path per [[services/plans/aria-as-brain/engineering/ingestion|ADR-013]].

> **Source of truth**: `~/projects/github/salesforce/docs/openapi/submission-api.yaml` (OpenAPI 3.0.3, spec version `2.0.0`). When this note disagrees with the spec, the spec wins — open a PR against this file.
> **Module**: `force-app/main/submissionApi/` (the module is named `submissionApi/` on disk but the surface is branded **CAP**; tag in OpenAPI is `CAP`).

---

## 1. At a glance

|                   |                                                                                                                                                            |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Base URL          | `https://{instance}.my.salesforce.com/services/apexrest/api/v2/cap`                                                                                        |
| QA instance       | `renegadeinsurancellc--qa.sandbox` (per spec default)                                                                                                      |
| Auth              | OAuth 2.0 Bearer token (Salesforce Connected App → client-credentials → run-as user holds `RI_CAP_API_User` permission set)                                |
| Spec              | `docs/openapi/submission-api.yaml` + same content shipped as static resource `Submission_API_OpenAPI_Spec` + zipped Redoc bundle `Submission_API_Docs.zip` |
| Postman           | `force-app/main/submissionApi/postman/RenegadeSubmissionApi.postman_collection.json`                                                                       |
| Page size         | `limit` default **50**, max **200** per spec convention (LOB-heavy list calls — `/cap/list`, `/cap/search` — cap at **25** in code for heap safety)        |
| Identity on read  | every `*Id` field carries the **Salesforce Id** (15/18-char), since commit `445005f24` (2026-05-13)                                                        |
| Identity on write | accepts SF Id **or** legacy `Legacy_*Id__c` external key (auto-detected); producer / sub-producer / user-permissions key on `username`                     |

---

## 2. Endpoint surface

### 2.1 CAP envelope (ingest + read)

| Method | Path | Description | Tag |
|---|---|---|---|
| `POST` | `/api/v2/cap` | Ingest a full envelope. Sync upserts on account + contacts + submission, async per-policy `Queueable`. Idempotent on `submission.submissionId`. | CAP |
| `GET` | `/api/v2/cap/list` | Paginated **full envelopes** (LOB sub-trees included). | CAP |
| `POST` | `/api/v2/cap/search` | Multi-criteria search, returns the same full-envelope shape as `/cap/list`. | CAP |
| `GET` | `/api/v2/cap/{accountId}` | Single merged envelope; `accountId` accepts SF Id or legacy key. | CAP |

### 2.2 Accounts

| Method | Path | Notes |
|---|---|---|
| `POST` | `/api/v2/cap/accounts` | Create account (+ optional business block). Returns `{accountId, accountType}`. |
| `GET` | `/api/v2/cap/accounts` | List. Filter: `accountType=individual\|commercial`. |
| `GET` | `/api/v2/cap/accounts/{accountId}` | Read. Accepts SF Id or legacy key. |
| `PATCH` | `/api/v2/cap/accounts/{accountId}` | Partial update. Body = `RI_AccountPatchDTO`. |
| `DELETE` | `/api/v2/cap/accounts/{accountId}` | Soft delete (sets `Customer_Status__c = Inactive`). |

### 2.3 Contacts

| Method | Path | Notes |
|---|---|---|
| `POST` | `/api/v2/cap/contacts` | Create under `accountId`. Body: `{accountId, contact:{...}}`. |
| `GET` | `/api/v2/cap/contacts` | List. Filters: `accountId`, `role`. |
| `GET` | `/api/v2/cap/contacts/{contactId}` | Read. |
| `PATCH` | `/api/v2/cap/contacts/{contactId}` | Partial update. |
| `DELETE` | `/api/v2/cap/contacts/{contactId}` | Soft delete (recycle bin — 15-day window). |

### 2.4 Policies

| Method | Path | Notes |
|---|---|---|
| `POST` | `/api/v2/cap/policies` | Create under `accountId`. Reserved-word normalisation applied (`currency`/`limit`/`use`). |
| `GET` | `/api/v2/cap/policies` | List. Filters: `accountId`, `status`, `lineOfBusiness`. |
| `GET` | `/api/v2/cap/policies/{policyId}` | Read — full LOB sub-trees. |
| `PATCH` | `/api/v2/cap/policies/{policyId}` | Partial update. |
| `PATCH` | `/api/v2/cap/policies/{policyId}/coverages` | Upsert coverage list. |
| `PATCH` | `/api/v2/cap/policies/{policyId}/drivers` | Upsert driver list. |
| `PATCH` | `/api/v2/cap/policies/{policyId}/vehicles` | Upsert vehicle list. |
| `GET` | `/api/v2/cap/policies/{policyId}/quotes` | Read-only quoted-carrier list. |
| `GET` | `/api/v2/cap/policies/{policyId}/documents` | Read-only `Document_Item__c` list. |
| `GET` | `/api/v2/cap/policies/{policyId}/changes` | Read-only endorsement / change-request list. |
| `DELETE` | `/api/v2/cap/policies/{policyId}` | Soft delete (sets `VRNA__Status__c = Cancelled`). |

### 2.5 Agencies, producers, sub-producers, user permissions

| Method | Path | Notes |
|---|---|---|
| `POST` | `/api/v2/cap/agencies` | Create. Requires `externalAgencyId` in body. |
| `GET` | `/api/v2/cap/agencies` | List. Filters: `agencyStatus`, `agencyType`. |
| `GET\|PATCH\|DELETE` | `/api/v2/cap/agencies/{externalAgencyId}` | Read / update / soft delete (`agencyStatus = Closed`). |
| `GET` | `/api/v2/cap/producers` | List. Filter: `activeOnly`. Read-only. Key = `username`. |
| `GET` | `/api/v2/cap/producers/{username}` | Single read. |
| `GET` | `/api/v2/cap/sub-producers` | List. Filters: `externalAgencyId`, `activeOnly`. Read-only. |
| `GET` | `/api/v2/cap/sub-producers/{username}` | All agency memberships for a user. |
| `GET` | `/api/v2/cap/users/{username}/permissions` | Effective permission snapshot. Requires custom permission `RNG_Read_User_Permissions` on caller. Optional `?objects=…&includeFls=true`. |
| `GET` | `/api/v2/cap/users/{username}/permissions/check` | Permission check. Required: `?object=…&action=read\|create\|edit\|delete\|viewAll\|modifyAll`. |

---

## 3. Prerequisites & onboarding

A new CAP client needs **all six** of the following provisioned by SF Admin before the first call:

1. **Salesforce Connected App** (per consumer)
   - OAuth scopes: `api`, `refresh_token offline_access` (refresh only for interactive clients; client-credentials flow is the norm for ARIA-style backends).
   - Use **OAuth 2.0 Client Credentials Flow** (`grant_type=client_credentials`) so the service account never needs an interactive login.
2. **Dedicated integration user** (Run-As user for the connected app) — a single named user per consumer makes audit + `RNG_Read_User_Permissions` scoping clean.
3. **Permission set `RI_CAP_API_User`** assigned to that user
   - File: `force-app/main/submissionApi/permissionsets/RI_CAP_API_User.permissionset-meta.xml` (1500 lines).
   - Grants Apex class access **only** to the CAP module classes (40+ entries) — no other Apex REST class is reachable.
   - Object permissions: CRUD on `Account`, `Contact`, `Agency__c`, `VRNA__Policy__c`, `Driver__c`, `Vehicle__c`, `RI_Coverage__c`, `RI_Location__c`, `RI_Beneficiary__c`, `Property__c`, `Proposed_Carrier__c`, `Submission__c`. **No hard delete** on any of these (soft-delete only). Read-only on `Agency_Member__c`, `Agency_Meta__c`, `Document_Item__c`, `VRNA__Change_Request_Endorsement__c`.
   - FLS: ~250 explicit field-level entries enumerating which custom fields are readable/editable. Adding a new field to a CAP DTO requires extending the permission set.
4. **Custom permission `RNG_Read_User_Permissions`** assigned **only if** the consumer needs `/cap/users/*` endpoints (defaulted off — the permission set's `<customPermissions>` ships it disabled).
5. **Connected-app policies**: IP relaxation set to "Enforce IP restrictions" if the consumer publishes from a known egress; otherwise "Relax IP restrictions" is acceptable in non-prod.
6. **Required headers** on every call:
   - `Authorization: Bearer <access_token>` — mandatory on every endpoint.
   - `Content-Type: application/json` — mandatory on `POST` / `PATCH` bodies.

Responses always include `Content-Type: application/json` and an `X-Total-Count` header on list endpoints.

---

## 4. Wire-format conventions

| Convention | Detail |
|---|---|
| **Identity on read** | Every `*Id` carries the Salesforce Id. `agencies` and the Producer/Sub-Producer families are the exceptions — they use `externalAgencyId` / `username` respectively, by design. |
| **Identity on write** | Path / body `*Id` accepts SF Id **or** `Legacy_*Id__c`. Detection: `RI_RestPathUtil.looksLikeInternalId(id)` returns true for 15/18-char alphanumeric tokens. |
| **Optional IDs on ingest** | `accountId`, `contactId`, `policyId` are **optional** in the envelope body — server generates if omitted and returns the new value. |
| **Soft delete** | `DELETE` flips a status field (`Customer_Status__c = Inactive` on Account; `VRNA__Status__c = Cancelled` on Policy; `agencyStatus = Closed` on Agency). Contact has no status field → recycle bin (15-day restore). |
| **Pagination** | `limit` (default 50, max 200 per spec; 25 in code for LOB-heavy paths), `offset` (default 0), `totalCount` in body **and** `X-Total-Count` header. |
| **Response envelope** | All responses wrapped in `ApiResponse { code: string, message: string, data: object }`. `data` present on success, absent on error. |
| **Path encoding** | RFC-3986 decoded server-side. Both `+` literal and `%2B` accepted for usernames containing reserved chars. |
| **Apex reserved-word renames** (JSON → Apex field, `x-apex-mapping`) | `currency` → `currencyIso`, `use` → `use_x` (Property), `limit` → `limit_x` (Coverage). JSON callers always use the natural form; the rename is transparent on the wire. |

---

## 5. Required fields & validation rules (from OpenAPI `required:` lists)

Validation runs first via `RI_CapApiValidator.validate()` and aggregates all errors before returning **400**; it does not short-circuit on the first failure.

| Schema | Required fields | Conditional rules |
|---|---|---|
| `SubmissionEnvelope` | `submission`, `account`, `contacts`, `policies` | — |
| `SubmissionMetadata` | `source`, `agentCode` | — |
| `SubmissionAccountDTO` | `type`, `firstName`, `lastName`, `email`, `phone`, `mailingAddress` | — |
| `SubmissionBusinessDTO` | `legalName`, `entityType`, `primaryAddress` | **Required when `account.type = commercial`**; missing block → 400. |
| `SubmissionContactDTO` | `firstName`, `lastName`, `email`, `isPrimary`, `role` | At least one contact with `isPrimary=true`; **only one**. `dateOfBirth` conditionally required when contact appears as driver or life-insured. |
| `Driver` | `firstName`, `lastName`, `dateOfBirth`, `licenseNumber`, `licenseState`, `isPrimary`, `relationship` | Exactly one driver `isPrimary=true`. `licenseClass` (CDL) required when LOB = `trucking`. |
| `Vehicle` | (`vin` or `year+make+model` per validator) | `gvwr`, `vehicleClass` required for `trucking`. |
| `Coverage` | `type` | Per-type required limit fields (e.g., `perPersonLimit` for liability). |
| `Property` | `address`, `dwellingType`, `occupancy`, `use`, `yearBuilt`, `squareFeet`, `valuation` | Required when LOB = `homeowners`. |
| `Location` | `address`, `isPrimary` | For `commercial_property`: also `buildingOwnership`, `yearBuilt`, `squareFeet`, `constructionType`, `occupancyType`; `buildingLimit` required when `buildingOwnership = owned`. Exactly one location `isPrimary=true`. |
| `Mortgagee` | `name`, `address` | When present on `homeowners`, `billing.paymentMethod` should be `mortgagee_pay` — server returns 400 on inconsistency. |
| `LifeInsured` | `firstName`, `lastName`, `dateOfBirth`, `gender`, `occupation`, `tobaccoUse` | Required for `life` LOB. |
| `Beneficiary` | `firstName`, `lastName`, `relationship`, `percentage`, `type` | At least one beneficiary on `life`; sum of `percentage` across beneficiaries must equal **100** or 400. |
| `TruckingOperations` | `dotNumber`, `operationType`, `radiusOfOperation`, `commoditiesHauled` (≥1), `annualMileage`, `numPowerUnits` | Required block for `trucking`. |
| `Billing` | `frequency`, `type` | `paymentMethod = mortgagee_pay` required when mortgagee present. |
| `AgencyWriteRequest` | `externalAgencyId`, `name`, `agencyStatus`, `agencyType` | `externalAgencyId` ignored on PATCH (path wins). |

**Cross-cutting**: SSN is **not accepted** on Account/Contact bodies — server returns 400 with `SSN_NOT_ACCEPTED`. Use `dateOfBirth`.

---

## 6. Fixed enum values (verified against the OpenAPI spec)

> All values below are the **exact** wire values. They are intentionally `snake_case` / lowercase except for the Agency family (Salesforce picklist values surface verbatim there) and the read-only `RiskFlags` block (semicolon-multiselect picklist labels surface verbatim, `Title_Case_With_Underscores`).

### 6.1 Account & Business

| Field | Values |
|---|---|
| `account.type` | `individual`, `commercial` |
| `business.entityType` | `llc`, `corporation`, `sole_proprietor`, `partnership`, `non_profit` |

### 6.2 Contact

| Field | Values |
|---|---|
| `contact.role` | `primary_insured`, `spouse`, `dependent`, `other`, `business_owner`, `officer`, `employee`, `authorized_representative` |

### 6.3 Policy

| Field | Values |
|---|---|
| `policy.lineOfBusiness` | `personal_auto`, `homeowners`, `life`, `commercial_auto`, `bop`, `general_liability`, `commercial_property`, `workers_compensation`, `umbrella`, `trucking` — **constrained by `department`**, see [[department-lob-matrix]] |
| `policy.department` | `personal`, `commercial`, `benefits` — drives which `lineOfBusiness` values are valid; mismatches return `400 INCONSISTENT_FIELDS` |
| `policy.term` | `12_months`, `6_months`, `10_years`, `15_years`, `20_years`, `30_years`, `whole`, `universal`, `variable` |
| `billing.frequency` | `monthly`, `quarterly`, `semi_annual`, `annual` |
| `billing.type` | `direct_bill`, `agency_bill` |
| `billing.paymentMethod` | `ach_eft`, `credit_card`, `check`, `mortgagee_pay` |

`commercial_lobs` (used by the validator for commercial-only rules): `commercial_auto, bop, general_liability, commercial_property, workers_compensation, umbrella, trucking`.

### 6.4 Driver, Vehicle, Property, Location, Life, Beneficiary

| Field | Values |
|---|---|
| `driver.relationship` | `insured`, `spouse`, `dependent`, `other`, `owner`, `employee`, `subcontractor` |
| `driver.licenseClass` | `A`, `B`, `C` (CDL; required for `trucking`) |
| `driver.mvrStatus` | `clean`, `minor_violations`, `major_violations` |
| `vehicle.use` | `pleasure`, `commute`, `business`, `commercial`, `service`, `delivery` |
| `vehicle.ownershipType` | `owned`, `financed`, `leased` |
| `vehicle.bodyType` | `private_passenger`, `semi_truck`, `box_truck`, `van`, `pickup`, `trailer`, `flatbed`, `tanker`, `refrigerated`, `dump`, `tow` |
| `vehicle.vehicleClass` | `class_1` … `class_8` (required for `trucking`) |
| `vehicle.radiusOfOperation` | `local`, `intermediate`, `long_haul` |
| `property.dwellingType` | `single_family`, `condo`, `townhouse`, `mobile_home` |
| `property.occupancy` | `owner_occupied`, `tenant`, `seasonal` |
| `property.use` (`use_x` in Apex) | `primary`, `secondary`, `seasonal` |
| `property.constructionType` | `frame`, `masonry`, `mixed` |
| `propertyBasement.type` | `finished`, `unfinished` |
| `location.buildingOwnership` | `owned`, `leased` |
| `location.constructionType` | `frame`, `masonry`, `mixed`, `fire_resistive` |
| `location.occupancyType` | `office`, `retail`, `warehouse`, `manufacturing`, `restaurant` |
| `lifeInsured.healthClass` | `preferred_plus`, `preferred`, `standard_plus`, `standard`, `substandard` |
| `beneficiary.relationship` | `spouse`, `child`, `parent`, `sibling`, `trust`, `estate`, `other` |
| `beneficiary.type` | `primary`, `contingent` |
| `truckingOperations.operationType` | `for_hire`, `private_carrier`, `both` |
| `truckingOperations.radiusOfOperation` | `local`, `intermediate`, `long_haul` |

### 6.5 RiskFlags (read-only — projected from semicolon-delimited multiselect picklists)

`riskFlags.riskCategory` (single-select, from `Risk_Category__c`): `Critical`, `High`, `Moderate`, `Low`.

Each of the eight `*RelatedRisks[]` arrays is a parsed multiselect picklist; each `items.enum` is fixed.

| Array | Source picklist (`*__c`) | Allowed values |
|---|---|---|
| `carrierRelatedRisks[]` | `Carrier_Related_Risk__c` | `Carrier_De_Population`, `Carrier_Non_Renewal`, `Excess_and_Surplus`, `Lapsed_Policy_History`, `Pending_Policy_Inspection`, `Pending_Underwriting_Decision`, `Policy_Delays`, `Previously_Remarketed_Policy` |
| `claimsRelatedRisks[]` | `Claims_Related_Risk__c` | `High_Severity_Claims`, `Multiple_Claims`, `Open_or_Unresolved_Claims`, `Recent_Claims_Filed` |
| `coverageRelatedRisks[]` | `Coverage_Related_Risk__c` | `Coverage_Gaps_Identified`, `Inadequate_Coverage_Limits`, `Monoline_Policy`, `New_Assets_Uninsured`, `No_Bundled_Policies`, `No_Cross_Sell_Products`, `No_Umbrella_Coverage`, `Non_Standard_Endorsements` |
| `documentsRelatedRisks[]` | `Documents_Related_Risk__c` | `Compliance_Document_Gaps`, `Delayed_Document_Submission`, `Expired_or_Invalid_Documents`, `Incomplete_Policy_Application`, `Inconsistent_Supporting_Documents`, `Incorrect_Documentation`, `Late_Document_Notification`, `Missing_Inspection_Reports`, `Missing_Key_Policy_Documents`, `Missing_Proof_of_Insurance`, `Missing_Proof_of_Ownership`, `Outdated_Policy_Information`, `Pending_Endorsements`, `Pending_Underwriting_Document_Approval`, `Unverified_Customer_Documents` |
| `engagementRelatedRisks[]` | `Engagement_Related_Risk__c` | `Client_Dissatisfaction_Flagged`, `Low_CSAT`, `Low_Engagement_Score`, `Missing_Contact_Information`, `No_Recent_Contact`, `No_Risk_Review_Conducted`, `Persistent_Issue`, `Unresolved_Issue` |
| `paymentRelatedRisks[]` | `Payment_Related_Risk__c` | `Expiring_Discounts`, `Manual_Payment`, `Missed_Payments`, `Premium_Increase_0_to_14`, `Premium_Increase_15_to_24`, `Premium_Increase_Greater_Than_25`, `Premium_Increase_Without_Endorsement` |
| `peopleRelatedRisks[]` | `People_Related_Risk__c` | `Broker_of_Record_Change`, `Client_Relationship_Duration_Concern`, `House_Account`, `Inactive_Producer`, `Recent_Change_in_Account_Manager`, `Recent_Change_in_Service_Staff` |
| `riskProfileRelatedRisks[]` | `Risk_Profile_Related_Risk__c` | `Aging_Asset`, `Change_in_Risk_Profile`, `High_Premium_Value`, `High_Risk_Location`, `Increased_Usage_or_Exposure` |

### 6.6 Agency, Sub-Producer, Ingest, User-Permissions

| Field | Values |
|---|---|
| `agency.agencyStatus` | `Onboarding`, `Active`, `Suspended`, `Closed` |
| `agency.agencyType` | `Platform`, `Retail`, `Hive`, `Franchise` |
| `agency.tier` | `'1'`, `'2'`, `'3'`, `'4'` (string, not int) |
| `agency.currentStatus` | `Contract Signed`, `Onboarded`, `Offboarded`, `Retail Setup` |
| `subProducer.activeStatus` | `Active`, `Inactive` |
| `SubmissionAcceptedResult.ingestStatus` | `processing`, `partial`, `completed`, `failed` |
| `SubmissionAcceptedResult.*.outcome` (per-object dup result) | `created`, `reused` |
| `SubmissionAcceptedResult.policy.*.status` (per-policy job) | `ok`, `failed` |
| User-permissions `action` query param | `read`, `create`, `edit`, `delete`, `viewAll`, `modifyAll` |

---

## 7. Duplicate detection — independent of envelope idempotency

`POST /api/v2/cap` is idempotent on `submission.submissionId` (replay returns the cached result with `cached: true`). **Independent** per-object dedup runs even inside a fresh envelope:

| Object | Primary key | Fallback natural key |
|---|---|---|
| `account` | `accountId` | `email` + `phone`, then `firstName` + `lastName` + `dob` |
| `business` | `account.accountId` | `fein`, then `legalName` + `primaryAddress.postalCode` |
| `contacts[]` | `contactId` | `email`, then `firstName` + `lastName` + `dateOfBirth` |
| `policies[]` | `policyId` | `carrier.code` + `policyNumber` (when both present) |
| `drivers[]` | `driverId` | `licenseNumber` + `licenseState` |
| `vehicles[]` | `vehicleId` | `vin` |
| `coverages[]` | `coverageId` | `type` + `coverageCode` (within parent policy) |
| `locations[]` | `locationId` | `address.street` + `postalCode` (within parent policy) |
| `mortgagee` | n/a | `name` + `address.postalCode` |
| `beneficiaries[]` | n/a | `firstName` + `lastName` + `relationship` |

- Matched rows are **updated in place** with any non-null fields; null values do not overwrite existing data.
- **Same-envelope duplicates** (two `vehicles` with the same VIN, two `contacts` with the same email, two drivers with the same `licenseNumber+licenseState`) → 400 with `DUPLICATE_IN_REQUEST` identifying the conflicting field path.
- The `duplicates` summary in the response itemises every reused vs created row so callers can audit the merge.
- External-key generation (`RI_CapExternalIdGenerator`): 32-char hex (`Crypto.generateAesKey(128)`) on `External_Account_Id__c` / `External_Contact_Id__c` / `External_Policy_Id__c` / `External_Agency_Id__c` when none provided.
- Feature flag: `RI_Submission_Settings__c.DedupeEnabled__c` (default `true`).

---

## 8. Ingest pipeline (`POST /api/v2/cap`)

`RI_CapIngestService.ingest()` runs six phases per call:

1. **Validate** — `RI_CapApiValidator.validate(dto)`. Aggregates all errors → throws `RI_CapValidationException` (HTTP 400) before any DML.
2. **Replay detection** — `SELECT … FROM Submission__c WHERE Submission_Id__c = :submissionId LIMIT 1`. If found with `Ingest_Status__c = completed`, returns cached result with `cached=true` (HTTP **200**).
3. **In-request dedup** — `RI_CapDuplicateDetector.assertNoSameEnvelopeDuplicates(dto)`. Fails fast on intra-envelope collisions.
4. **External-id backfill + natural-key matching** — `RI_CapExternalIdGenerator.resolve(...)` per row. Account-level natural-key match (email + phone) runs **before** generating a new external id, so existing accounts are linked rather than duplicated.
5. **Sync DML inside a `Database.setSavepoint()`** — upsert `Account[]`, `Contact[]`, `Submission__c` envelope (with `Ingest_Status__c = processing`). Rollback on any failure.
6. **Async policy queueing** — for each policy, enqueue an `RI_CapPolicyQueueable` job. Each policy is upserted independently with its LOB sub-trees (`drivers`, `vehicles`, `coverages`, `property`, `locations`, `beneficiaries`, `quotedCarriers`). Policy rows carry `Creation_Source__c = Wholesale` and `Source_API_Version__c = v2.0.0`.

**Response codes**
- **200 OK** — replay of an already-completed envelope (cached).
- **206 Partial Content** — new envelope accepted; account/contacts synced, policies queued (jobs still running).
- **400 Bad Request** — validation failure, same-envelope duplicate, SSN supplied.
- **500 Internal Server Error** — unhandled exception (logged via Logger; transaction rolled back).

**Result envelope** (`SubmissionAcceptedResult`):
```jsonc
{
  "submissionId": "...",
  "accountId":    "001…",                // SF Id after merge/create
  "envelopeId":   "a0X…",                // Submission__c.Id (internal — don't downstream)
  "ingestStatus": "completed|processing|partial|failed",
  "cached":       false,
  "duplicates": {
    "account":   { "outcome": "created|reused" },
    "business":  { "outcome": "created|reused" },
    "contacts":  [ { "outcome": "created|reused" }, ... ],
    "policies":  [ {
      "outcome": "created|reused",
      "drivers":     [ { "outcome": "..." } ],
      "vehicles":    [ { "outcome": "..." } ],
      "coverages":   [ { "outcome": "..." } ],
      "locations":   [ { "outcome": "..." } ]
    }, ... ]
  }
}
```

---

## 9. Error model

`RI_CapErrorCode` constants (returned in `ApiResponse.errors[].code` when validation aggregates multiple issues):

| Code | Meaning |
|---|---|
| `MISSING_REQUIRED_FIELD` | A schema-required field is absent. |
| `MISSING_CONDITIONAL_FIELD` | A conditionally-required field is absent (e.g., `business` block for commercial). |
| `MISSING_LOB_BLOCK` | LOB-specific block missing (e.g., `property` on a homeowners policy). |
| `INVALID_ENUM_VALUE` | Value not in the picklist. |
| `INCONSISTENT_FIELDS` | Cross-field consistency violation (e.g., `sameAsMailing=true` but the two address blocks differ). |
| `DUPLICATE_IN_REQUEST` | Two rows in the same envelope share a natural key. |
| `DUPLICATE_EXTERNAL_ID` | Inbound external id matches an existing record with conflicting natural key. |
| `EXTERNAL_ID_NATURAL_KEY_CONFLICT` | Natural key matches an existing record but its external id differs. |
| `SSN_NOT_ACCEPTED` | `ssn` field provided on Account / Contact — strip and resubmit. |
| `INVALID_FORMAT` | Malformed email / date / phone. |
| `UNKNOWN_FIELD` | JSON contains a field not in the schema. |
| `NOT_FOUND` | Record lookup miss on `GET` / `PATCH` / `DELETE`. |
| `INTERNAL_ERROR` | Unhandled exception (generic catch-all). |

**HTTP status conventions**

| Code | When |
|---|---|
| `200 OK` | Successful GET / PATCH / DELETE; cached `POST /cap` replay. |
| `201 Created` | Successful POST creating a new resource. |
| `206 Partial Content` | New `POST /cap` envelope accepted; policies queued. |
| `400 Bad Request` | Validation failure, missing required field, invalid enum, same-envelope duplicate, SSN supplied. |
| `404 Not Found` | Path id matched no record. |
| `409 Conflict` | External-id / natural-key collision (`RI_ConflictException`). |
| `500 Internal Server Error` | Unhandled exception. |

Error body shape:
```jsonc
{
  "code": "VALIDATION_FAILED",
  "message": "...",
  "errors": [
    { "code": "MISSING_REQUIRED_FIELD",
      "message": "submissionId is required",
      "fields": ["submission.submissionId"] }
  ]
}
```

---

## 10. Pagination, search, governor-limit posture

- **`/cap/list`** — paginated full envelopes; `limit` defaults to 25, capped at 25. Default sort: `Submission__c.CreatedDate DESC`. Search-service is bulkified to 12 SOQLs per page regardless of page size (Accounts, Contacts, Policies, Submissions, Agency_Meta + 7 LOB child tables).
- **`/cap/search`** — body-based criteria search; supports `phone`, `accountId`, `firstName`, `lastName`, `name`, `email`, `dateOfBirth`, `businessName`, `fein`, `branch`, `agency`, `dotNumber`, `mcNumber`. Default scope `Legacy_Account_Id__c != NULL` applies **only** when no narrowing criteria are present — SF-Id lookups can hit legacy accounts.
- **Resource list endpoints** (`/cap/accounts`, `/cap/contacts`, `/cap/policies`, `/cap/agencies`) — `limit` default 50, max 200 per spec convention (the LOB-sub-tree response weight is the constraint, not the row count).
- **Per-page SOQL ceiling**: 12 (list/search); per-call DML ≤ ~10 (ingest sync phase). Each async policy job runs in its own 12 MB queueable heap.
- **Heap pressure**: a full `/cap/list?limit=25` page is several hundred KB; well under the 12 MB cap but close enough that 25 is the operating ceiling.

---

## 11. ARIA integration notes (ADR-013 long-tail path)

- **Replaces the multi-SObject Bulk pull** for canonical-store backfill: `GET /cap/list?limit=25&offset=N` returns the canonical CAP envelope shape (`account / business / contacts[] / policies[] / submission`) already merged and projected. ~92 pages cover the 2,281-account qastageb tenant (~5-min cycle budget).
- **`source_id` is the SF Id directly** — no legacy-key xref needed on canonical rows. Aligns with ADR-013's `LastModifiedDate > :checkpoint` reconciler key.
- **`riskFlags` is decision-trace gold** — 8 multiselect arrays + 1 single-select category, all SF-flow-driven. Surface in the Analytics Agent ([[services/plans/aria-as-brain/engineering/agent-api]]) and the multi-RAG indexes. Each list is a fixed enum, so it's ready to use as faceted indexes without further normalisation.
- **Submission-synth caveat** — for the ~99 % of accounts that never went through CAP ingest, `submission.submittedAt = Account.CreatedDate`, `agentCode = Account.CreatedBy.Username`, `channel = 'default'`, `source = 'salesforce'`. Treat as best-effort; not an ingest timestamp.
- **Hot path stays on CDC / Pub-Sub** for the 10 hot events enumerated in [[services/plans/aria-as-brain/engineering/ingestion#salesforce-hybrid-pattern|ingestion §SF hybrid]]. CAP is the long-tail / drift-repair complement, not a replacement.
- **No event emission** — CAP is pull-only. Event-primary delivery per [[services/plans/aria-as-brain/engineering/agent-api|ADR-014]] is a separate workstream.
- **Out of scope today**: JSON-stashed blocks (`mortgagee`, `lifeInsured`, `workersComp`, `umbrella`, `generalLiability`, `truckingOperations`, `flags`) populate **only on CAP-ingested policies** — for legacy policies these blocks are empty. Reconstructing them from native SF child objects is a follow-up.

---

## 12. Artifacts

| Artifact | Path |
|---|---|
| OpenAPI spec (source of truth) | `~/projects/github/salesforce/docs/openapi/submission-api.yaml` |
| Static resource — OpenAPI spec (org-served) | `force-app/main/default/staticresources/Submission_API_OpenAPI_Spec.yaml` |
| Static resource — Redoc bundle | `force-app/main/default/staticresources/Submission_API_Docs.zip` |
| Postman collection | `force-app/main/submissionApi/postman/RenegadeSubmissionApi.postman_collection.json` |
| Permission set | `force-app/main/submissionApi/permissionsets/RI_CAP_API_User.permissionset-meta.xml` |
| Module entry point | `force-app/main/submissionApi/classes/RI_CapRestApi.cls` |

