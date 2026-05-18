---
title: P0-010 / P0-012 / P0-013 — VRNA__Claims__c + VRNA__Change_Request_Endorsement__c describes
date: 2026-05-18
owner: parakram
tags: [field-mapping, salesforce, vrna, claims, endorsement, wire-schema, phase-0]
related_plans:
  - "[[services/plans/aria-as-brain/engineering/wire-schemas]]"
  - "[[services/plans/aria-as-brain/engineering/backlog]]"
---

# P0 Salesforce describes — Claims + Endorsements

**Generated 2026-05-18** by running `python sf_helper.py describe …` against the production org via Connected App credentials in the aria repo.

Closes Phase 0 tasks **P0-010** (claims describe), **P0-012** (endorsement describe), **P0-013** (picklist → enum mapping).

## Key findings that change Phase A design

### 1. `VRNA__Change_Request_Endorsement__c` is a multi-purpose change-request table, not just endorsements

`VRNA__Type__c` picklist values:
- `Audit`
- `Cancellation`
- `Change Request`
- `Endorsement`
- `Non-Renewal`
- `Reinstatement`
- `Other`

**Implication for `endorsement-event/v1`:** the projector must filter rows to `Type IN ('Endorsement', 'Change Request', 'Audit', 'Reinstatement')`. Cancellations and Non-Renewals flow as **separate canonical Kafka events** (per ADR-018 charter decision — only 3 wire schemas; cancellation/non-renewal are not wires).

### 2. `VRNA__Change_Request_Endorsement__c.VRNA__Status__c` picklist is process-state, not lifecycle-state

Picklist values:
- `Started`
- `Finished` (default)
- `Completed by System`

**Implication for `lifecycle_state` enum:** the proposed enum `requested | approved | applied | declined` doesn't match SF reality. There are no `approved`/`declined` states in VRNA — endorsements either reach `Finished`/`Completed by System` or they don't.

**Resolution (locks P0-013):** collapse `EndorsementState` enum to:
- `requested` ← maps from SF `Started`
- `applied` ← maps from SF `Finished` OR `Completed by System`

If a future workflow surfaces explicit approval/decline gating (e.g., carrier API integration), expand the enum in a follow-up wire-schema version.

### 3. `VRNA__Claims__c.VRNA__Status__c` maps cleanly to a Phase 12 lifecycle

Picklist values (default `First_Report`):
- `First_Report`
- `Open`
- `Closed`
- `Closed No Pay`
- `Withdrawn`

**Resolution for Phase A FNOL-only scope:**
- All claim rows project (full lifecycle tracked).
- Phase A `claim-event/v1.lifecycle_state` enum is just `fnol_filed`. SF `First_Report` projects with that value.
- Other SF statuses (`Open`/`Closed`/`Closed No Pay`/`Withdrawn`) are preserved in the wire payload's `phase12_placeholder` namespace but **don't expand the lifecycle_state enum** in Phase A — Phase 12 owns full lifecycle.

### 4. `VRNA__Claims__c.VRNA__Claim_Type__c` has 4 high-level types

Picklist values:
- `Auto`
- `Property`
- `Liability`
- `Work Comp`

Maps cleanly to wire-schema `loss_type` enum. Use these as the canonical 4 values for `claim-event/v1.loss_type`.

(Note: `VRNA__LOB_Code__c` has 60+ carrier-side LOB codes — keep those in the canonical store as a finer-grained tag, but the wire-schema `loss_type` uses the human-friendly 4-value version.)

### 5. PR #4 fix is confirmed correct

There is no `VRNA__Amount_Paid__c` field on `VRNA__Claims__c`. The fields that DO exist:
- `VRNA__Paid__c` (currency)
- `VRNA__Total_Amount_Paid__c` (currency)
- `VRNA__Reserve__c` (currency)
- `VRNA__Probable_Incurred_Amount__c` (currency)
- `VRNA__LAE__c` (currency — Loss Adjustment Expense)

For `claim-event/v1.preliminary_amount_paid` use `VRNA__Total_Amount_Paid__c`. For `preliminary_amount_reserved` use `VRNA__Reserve__c`.

## P0-013 enum mappings (locked)

### `EndorsementState`

```
SF VRNA__Change_Request_Endorsement__c.VRNA__Status__c → endorsement-event/v1.lifecycle_state
─────────────────────────────────────────────────────  ──────────────────────────────────────
Started                                                  → requested
Finished                                                 → applied
Completed by System                                      → applied
```

Projector filter: `Type IN ('Endorsement', 'Change Request', 'Audit', 'Reinstatement')`.

Out-of-scope rows (`Cancellation`, `Non-Renewal`, `Other`) generate canonical Kafka events (`policy.cancellation_requested.v1`, `policy.non_renewal_requested.v1`) but do NOT emit `endorsement-event/v1`.

### `RequestedChangeType` (proposed)

Map from SF `VRNA__Type__c`:
```
Endorsement            → policy_change
Change Request         → policy_change
Audit                  → audit
Reinstatement          → reinstatement
```

(`Cancellation`, `Non-Renewal`, `Other` filtered out — not endorsement-event.)

Subtype detail (vehicle add, driver change, address change, coverage limit) is **not** carried in `VRNA__Type__c`. The detailed change description lives in `VRNA__Description__c` (textarea) — stored in wire payload as `requested_change_payload.description`. Structured sub-types would require a fan-out lookup to related VRNA objects (vehicle, driver, coverage), out of scope for Phase A. Phase B can promote selected fields out of `description` once usage warrants.

### `ClaimState` (Phase A FNOL-only)

Just one value:
```
First_Report           → fnol_filed
```

All other SF statuses preserved in `phase12_placeholder.sf_lifecycle_status` but lifecycle_state stays `fnol_filed` for Phase A.

### `ClaimLossType`

Direct map from SF `VRNA__Claim_Type__c`:
```
Auto                   → auto
Property               → property
Liability              → liability
Work Comp              → work_comp
```

Null in SF → wire schema enforces required; projector treats null as `other`.

## Field mapping detail

### `VRNA__Claims__c` (100 fields total)

Phase A wire-relevant fields:

| SF field | Type | wire-schema target | Notes |
|---|---|---|---|
| `Id` | id | `claim_id` | UUID-shaped in SF |
| `Name` | string | `claim_number_display` | "Claim" label |
| `VRNA__Claim_Number__c` | string | `claim_number` | business claim # |
| `VRNA__Policy__c` | reference | `policy_id` | FK to `VRNA__Policy__c` |
| `VRNA__Date_of_Loss__c` | date | `loss_date` | |
| `VRNA__Date_Reported__c` | date | `reported_at` (downcast to date) | |
| `CreatedDate` | datetime | `created_at` | system; not "reported_at" |
| `VRNA__Status__c` | picklist | `lifecycle_state` + `phase12_placeholder.sf_lifecycle_status` | see enum above |
| `VRNA__Claim_Type__c` | picklist | `loss_type` | 4 values |
| `VRNA__Loss_Cause_Code__c` | string | `loss_cause_code` | finer than claim_type |
| `VRNA__Description__c` | textarea | `loss_description` | |
| `VRNA__Damage_Description__c` | string | `damage_description` | |
| `VRNA__Reserve__c` | currency | `preliminary_amount_reserved` | |
| `VRNA__Paid__c` | currency | `preliminary_amount_paid_to_date` | running paid |
| `VRNA__Total_Amount_Paid__c` | currency | `preliminary_amount_paid` | total settlement |
| `VRNA__Probable_Incurred_Amount__c` | currency | `phase12_placeholder.probable_incurred` | |
| `VRNA__LAE__c` | currency | `phase12_placeholder.loss_adjustment_expense` | |
| `VRNA__Adjuster__c` | string | `phase12_placeholder.adjuster_name` | |
| `VRNA__Adjuster_s_Email__c` | email | `phase12_placeholder.adjuster_email` | PII — see redaction notes |
| `VRNA__Adjuster_s_Phone__c` | phone | `phase12_placeholder.adjuster_phone` | PII |
| `VRNA__Adjuster_Assigned_Date__c` | date | `phase12_placeholder.adjuster_assigned_date` | |
| `VRNA__Catastrophe_Loss_Indicator__c` | boolean | `phase12_placeholder.is_catastrophe` | |
| `VRNA__Litigation_Indicator__c` | boolean | `phase12_placeholder.is_litigation` | |
| `VRNA__Total_Loss_Indicator__c` | boolean | `phase12_placeholder.is_total_loss` | |
| `IsDeleted` | boolean | (filter at source) | exclude IsDeleted=true |

The other ~75 fields are mostly LossKind_* and LossLocation_* flag/coordinate columns that go into `phase12_placeholder` JSONB without typed promotion until Phase 12 design needs them.

### `VRNA__Change_Request_Endorsement__c` (58 fields total)

Phase A wire-relevant fields:

| SF field | Type | wire-schema target | Notes |
|---|---|---|---|
| `Id` | id | `endorsement_id` | |
| `Name` | string | `endorsement_number_display` | "Policy Change #" label |
| `VRNA__Policy__c` | reference | `policy_id` | FK to `VRNA__Policy__c` |
| `CreatedDate` | datetime | `submitted_at` | when SF row created (=requested_at) |
| `VRNA__Status__c` | picklist | `lifecycle_state` | enum mapping above |
| `VRNA__Type__c` | picklist | `requested_change_type` | filter to endorsement subset |
| `VRNA__Description__c` | textarea | `requested_change_payload.description` | |
| `VRNA__Policy_Types_Affected__c` | multipicklist | `affected_lobs` | array of strings |
| `VRNA__Endorsement_Effective_Date__c` | date | `effective_date` | |
| `VRNA__Endorsement_Annualized_Premium__c` | currency | `post_endorsement_annualized_premium` | |
| `VRNA__Premium_Amount__c` | currency | `premium_delta` | endorsement-driven delta |
| `LastModifiedDate` | datetime | `applied_at` (if state=applied) | else null |
| `LastModifiedById` | reference | `applied_by` (downcast to string) | |
| Fee + tax fields (~10) | currency | `fees JSONB` | agency_commission, carrier_fee, surplus_lines_tax, etc. |
| `VRNA__Is_Pushed__c` | boolean | `phase12_placeholder.pushed_to_carrier` | |

## What this unblocks

- **P0-034** — finalize ADR-019 (`endorsement-event/v1`) with the locked enum mapping
- **P0-035** — finalize ADR-020 (`claim-event/v1`) with FNOL-only scope confirmed
- **P0-036 / P0-037** — commit `v1.json` schema files to `libs/renegade-domain/schemas/`
- **P0-011** — fix `field_mapping.py:460–471` CLAIM_FIELDS (drop nonexistent `VRNA__Amount_Paid__c`, use the actual currency fields)

## Source artifacts

- Raw describe output: `/tmp/sf-describe-claims.txt`, `/tmp/sf-describe-endorsement.txt` (not committed — regenerable via `python sf_helper.py describe <obj>`)
- Picklist extraction script: inline in this PR's commit history

## References

- [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] — endorsement-event/v1 + claim-event/v1 shapes (update to reflect locked enums)
- [[services/plans/aria-as-brain/engineering/field-mappings/vrna-other-objects|vrna-other-objects.md §VRNA__Change_Request_Endorsement__c]] — existing field-tier breakdown
- [[services/plans/aria-as-brain/engineering/backlog|backlog.md]] — P0-010 / P0-012 / P0-013
