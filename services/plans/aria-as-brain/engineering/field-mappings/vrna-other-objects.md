---
title: VRNA field mapping — Property, Contact, Endorsement, Submission, Quote, Coverage, Vehicle, Driver-Schedule, Carrier Library
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, canonical, field-mapping, salesforce, vrna]
companion_to:
  - "[[services/plans/aria-as-brain/engineering/canonical-store]]"
  - "[[services/plans/aria-as-brain/engineering/field-mappings/vrna-policy]]"
  - "[[services/plans/aria-as-brain/engineering/field-mappings/vrna-account]]"
---

# VRNA field mapping — other objects

> Covers the remaining major VRNA objects after Policy (255 fields, separate doc) and Account (310 fields, separate doc). 215 custom fields across 8 objects, all enumerated from `force-app/main/default/objects/<OBJ>/fields/` on 2026-05-12.

| Object | Custom field count | Maps to |
|---|---|---|
| `Property__c` | 118 | `canonical.asset` (`asset_type='dwelling'`) — homeowners risk |
| `Contact` | 25 | `canonical.party` (person) + `canonical.account` (relationship via AccountId) |
| `VRNA__Change_Request_Endorsement__c` | 21 | `canonical.endorsement` (Phase B) |
| `Underwriting_Submission__c` | 21 | `canonical.quote_request` / submission view (Phase C) |
| `Quote__c` | 14 | `canonical.quote` (Phase B) |
| `Carrier_Library__c` | 7 | `canonical.carrier` (reference data extension) |
| `VRNA__Coverage__c` | 2 custom (+ managed package fields) | `canonical.coverage` (Phase C) |
| `VRNA__PL_Vehicle__c` | 2 custom (+ managed package) | `canonical.asset` (`asset_type='vehicle'`) (Phase C) |
| `VRNA__PL_Schedule__c` | 5 custom (+ managed package) | `canonical.driver` (sub-projection of `canonical.party`) (Phase C) |

---

## Property__c — 118 fields → `canonical.asset` (`asset_type='dwelling'`)

### Tier 1 — Property identity + risk (analytics + underwriting + RAG critical)

**Address (8 fields, decompose to typed columns):**

| Source field | Canonical destination |
|---|---|
| `Property_Street__c`, `Property_Street_Line_2__c` | `canonical.asset.address_line1`, `address_line2` |
| `Property_City__c` | `canonical.asset.city` |
| `Property_State__c` | `canonical.asset.state` |
| `Property_Postal_Code__c`, `Property_Zip_Code__c` | `canonical.asset.zip` (pick canonical one; both store zip) |
| `Property_County__c`, `County__c` | `canonical.asset.county` |
| `Property_Country__c` | `canonical.asset.country` |
| `Latitude_Longitude__c` (Location) | `canonical.asset.geo_lat`, `geo_lng` (decompose) |
| `Account__c` (MasterDetail→Account) | `canonical.asset.account_id` (FK to canonical.account) |
| `Policy__c` (Lookup→VRNA__Policy__c) | `canonical.asset.policy_id` (FK to canonical.policy) |

**Building characteristics (Tier 1 — analytics dimensions, premium drivers):**

`Year_Built__c`, `Square_Footage__c`, `Total_Area__c`, `Lot_Size__c`, `Number_of_Stories__c`, `Number_of_Rooms__c`, `Number_of_Bed_Rooms__c`, `Number_of_Full_Baths__c`, `Number_of_Half_Baths__c`, `Unit_Number__c`, `Construction_Type__c`, `Construction_Style__c`, `Exterior_Wall_Material_Type__c`, `Roof_Material_Type__c`, `Roof_Shape_Type__c`, `Foundation_Type__c`, `Dwelling_Type__c`, `Dwelling_Occupancy__c`, `Dwell_Use__c`, `Occupancy__c`, `Building_Condition__c`, `Building_Quality__c`, `Condo_Floor__c`

**Updates (Tier 1 — discount eligibility):**

`Electrical_System_Updated__c`, `Electrical_Update__c`, `Electrical_Update_Year__c`, `Heating_System_Updated__c`, `Heating_Update__c`, `Heating_Update_Year__c`, `Plumbing_System_Updated__c`, `Plumbing_Type__c`, `Plumbing_Update__c`, `Plumbing_Update_Year__c`, `Roofing_Updated__c`, `Roofing_Update__c`, `Roofing_Update_Year__c`, `Under_Construction__c`

**Protection + hazard exposure (Tier 1 — premium drivers):**

`Distance_To_Fire_Hydrant__c`, `Distance_To_Fire_Station__c`, `Fire_Protection_Class_Code__c`, `Protection_Class_Code__c`, `Fire_Extinguishers__c`, `Number_of_Fire_Extinguishers__c`, `Number_of_Fire_Divisions__c`, `Fire_Protection_Device__c`, `Burglar_Protection_Device__c`, `Sprinkler_Protection_Device__c`, `Door_Locks__c`, `Smoke_Detectors__c`, `Flood_Zone__c`, `Flood_Claim__c`, `Within_City_Limits__c`, `Animal_Exposure__c`, `EntireMultifamilyBldg__c`

**Heating (Tier 1 — risk driver):**

`Primary_Heat_Source__c`, `Secondary_Heat_Source_Code__c`, `Heating_Fuel_Type__c`, `Air_Conditioning_Type__c`, `Other_Heat_Source_Description__c`, `Wood_Burning_Stove__c`, `Solid_Fuel_Heater__c`

**Garage (Tier 1):**

`Garage_Type__c`, `Number_of_Garages__c`, `Number_of_Garage_Spaces__c`

**Recreational features (Tier 1 — risk + premium):**

`Swimming_Pool__c`, `Swimming_Pool_Type__c`, `swimmingPoolIndicator__c`, `Swimming_Pool_Approved_Fence__c`, `Swimming_Pool_Diving_Board__c`, `Hot_Tub_Type__c`, `Trampoline_on_Premises__c`, `Business_On_Premises__c`, `Additional_Residence__c`

**Valuation (Tier 1 — coverage limit drivers):**

`Dwelling_Replacement_Cost__c`, `Assessed_Value__c`, `Assessed_Market_Value__c`, `Estimated_Maximum_Market_Value__c`, `Estimated_Minimum_Market_Value__c`, `Land_Value__c`, `Improvement_Value__c`, `Land_Area__c`, `Purchase_Amount__c`, `Purchase_Date__c`, `Purchase_Year__c`

**Mortgagee (Tier 1 — links to canonical.mortgagee_ref):**

`Mortgagee_Full_Name__c`, `Mortgagee_Balance__c`, `Mortgagee_Loan_Amount__c`, `Mortgagee_Loan_To_Value__c`, `Mortgagee_Loan_Type__c`, `Mortgagee_Title_Company__c`, `Mortgagee_Total_Lien_Balance__c`

These can either populate `canonical.asset.mortgagee_*` columns directly OR project into a separate `canonical.mortgagee_ref` aggregate (per schema-v0 Phase C) with `asset_id` FK. **Recommend separate aggregate** for cleaner FK semantics.

**Identifiers + lifecycle (Tier 1):**

`Assessment_Year__c`, `Assessor_Parcel_Number__c`, `Number_of_Other_Structures__c`, `NumberOfSteps__c`, `Elevation__c`, `Expiration_Date__c`, `Prior_Insurance_Lapsed_Cancelled__c`, `Gated_Community_Code__c`

### Tier 2 — `ext JSONB` (~10 fields)

`Lookup_Source__c`, `Migration_Source__c`

### Tier 4 — Drop

`Legacy_AccountId__c`, `Legacy_PropertyId__c` (legacy migration markers), `Unique_Key__c` (formula — recompute), `swimmingPoolIndicator__c` (likely duplicate of `Swimming_Pool_Type__c`)

### Schema addition — `canonical.asset` (Phase C, with dwelling discriminator)

The schema-v0 doc sketches `canonical.asset` as discriminator-based with vehicle and dwelling sub-shapes. Property fields populate the dwelling discriminator:

```sql
-- canonical.asset already exists in Phase C plan; adding dwelling columns
ALTER TABLE canonical.asset
  ADD COLUMN address_line1           TEXT,
  ADD COLUMN address_line2           TEXT,
  ADD COLUMN city                    TEXT,
  ADD COLUMN state                   VARCHAR(2),
  ADD COLUMN zip                     TEXT,
  ADD COLUMN county                  TEXT,
  ADD COLUMN country                 VARCHAR(2),
  ADD COLUMN geo_lat                 NUMERIC(10,7),
  ADD COLUMN geo_lng                 NUMERIC(10,7),
  ADD COLUMN year_built              SMALLINT,
  ADD COLUMN square_footage          INT,
  ADD COLUMN total_area              INT,
  ADD COLUMN lot_size                NUMERIC(12,2),
  ADD COLUMN num_stories             SMALLINT,
  ADD COLUMN num_rooms               SMALLINT,
  ADD COLUMN num_bedrooms            SMALLINT,
  ADD COLUMN num_full_baths          SMALLINT,
  ADD COLUMN num_half_baths          SMALLINT,
  ADD COLUMN construction_type       TEXT,
  ADD COLUMN construction_style      TEXT,
  ADD COLUMN exterior_wall_type      TEXT,
  ADD COLUMN roof_material           TEXT,
  ADD COLUMN roof_shape              TEXT,
  ADD COLUMN foundation_type         TEXT,
  ADD COLUMN dwelling_type           TEXT,
  ADD COLUMN dwelling_occupancy      TEXT,
  ADD COLUMN dwell_use               TEXT,
  ADD COLUMN building_condition      TEXT,
  ADD COLUMN building_quality        TEXT,
  ADD COLUMN occupancy               TEXT,
  ADD COLUMN basement                BOOLEAN,
  ADD COLUMN basement_type           TEXT,
  ADD COLUMN electrical_updated      BOOLEAN,
  ADD COLUMN electrical_update_year  SMALLINT,
  ADD COLUMN heating_updated         BOOLEAN,
  ADD COLUMN heating_update_year     SMALLINT,
  ADD COLUMN plumbing_updated        BOOLEAN,
  ADD COLUMN plumbing_update_year    SMALLINT,
  ADD COLUMN roofing_updated         BOOLEAN,
  ADD COLUMN roofing_update_year     SMALLINT,
  ADD COLUMN distance_fire_hydrant   INT,
  ADD COLUMN distance_fire_station   INT,
  ADD COLUMN fire_protection_class   TEXT,
  ADD COLUMN protection_class_code   TEXT,
  ADD COLUMN flood_zone              TEXT,
  ADD COLUMN flood_claim_history     TEXT,
  ADD COLUMN primary_heat_source     TEXT,
  ADD COLUMN heating_fuel_type       TEXT,
  ADD COLUMN garage_type             TEXT,
  ADD COLUMN num_garages             TEXT,
  ADD COLUMN num_garage_spaces       SMALLINT,
  ADD COLUMN swimming_pool           BOOLEAN,
  ADD COLUMN swimming_pool_type      TEXT,
  ADD COLUMN trampoline              BOOLEAN,
  ADD COLUMN business_on_premises    BOOLEAN,
  ADD COLUMN additional_residence    BOOLEAN,
  ADD COLUMN dwelling_replacement_cost NUMERIC(14,2),
  ADD COLUMN assessed_value          NUMERIC(14,2),
  ADD COLUMN purchase_amount         NUMERIC(14,2),
  ADD COLUMN purchase_date           DATE,
  ADD COLUMN parcel_number           TEXT,
  ADD COLUMN expiration_date         DATE,
  ADD COLUMN prior_lapsed_cancelled  BOOLEAN,
  ADD COLUMN gated_community_code    TEXT,
  ADD COLUMN num_other_structures    SMALLINT,
  ADD COLUMN num_steps               SMALLINT,
  ADD COLUMN elevation               NUMERIC(8,2);
```

Plus a `canonical.mortgagee_ref` aggregate for the mortgagee fields:

```sql
CREATE TABLE canonical.mortgagee_ref (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  asset_id          UUID NOT NULL REFERENCES canonical.asset(aggregate_id),
  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  full_name         TEXT NOT NULL,
  loan_amount       NUMERIC(14,2),
  loan_to_value     NUMERIC(5,2),
  loan_type         TEXT,
  title_company     TEXT,
  total_lien_balance NUMERIC(14,2),
  balance           NUMERIC(14,2),

  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.mortgagee_ref (asset_id);
CREATE INDEX ON canonical.mortgagee_ref (policy_id);
```

---

## Contact — 25 fields → `canonical.party` + `canonical.account` relationship

### Tier 1 — Person attributes + relationships

| Source field | Canonical destination |
|---|---|
| `AccountId` (standard Lookup) | `canonical.account.party_id` resolution via crosswalk |
| `Name` | `identity.party.display_name` |
| `Email` | `identity.party.primary_email` (pgcrypto) |
| `Phone`, `MobilePhone`, `HomePhone`, `OtherPhone` | `identity.party.primary_phone` (pick one; others to ext JSONB) |
| `MailingAddress` (standard) | `identity.party.mailing_address_*` (decompose) |
| `IsPrimaryContact__c` | `canonical.contact_role.is_primary` (junction table) — see schema note below |
| `VRNA__Primary_Role__c` | `canonical.contact_role.role` — `primary_insured`/`spouse`/`business_owner`/etc. |
| `RI_Gender__c` | `identity.party.gender` |
| `RI_Marital_Status__c` | `identity.party.marital_status` |
| `Last_Contacted__c` | `canonical.contact_role.last_contacted_at` |
| `AllowTexting__c` | `identity.party.allow_texting` |
| `rcsfl__SMS_Number__c` | `identity.party.sms_phone` |
| `OwnerId` (standard Lookup→User) | `canonical.contact_role.owner_producer_id` |
| `IndividualId` (standard) | `identity.party.individual_id` — SF Consent record link |
| `Partner_ID__c` (Lookup→Partner__c) | `canonical.contact_role.partner_id` |

### Tier 2 — Ext JSONB (3 fields)

`Contact_Time__c`, `MobilePhone` / `HomePhone` / `OtherPhone` (the ones not selected as primary), `Migration_Source__c`

### Tier 4 — Drop

`Is_Account_And_Contact_Owner_Equal__c` (formula — recompute on read), `Legacy_AccountId__c`, `Legacy_ContactId__c`, `Legacy_LeadId__c`, `Legacy_OwnerId__c`

### Schema note — `canonical.contact_role` junction

The current schema-v0 has `canonical.party` (person identity) but no explicit "contact-on-account" junction. SF `Contact` is exactly that — a person attached to an Account with a role. Add:

```sql
CREATE TABLE canonical.contact_role (
  aggregate_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version             BIGINT NOT NULL DEFAULT 1,
  effective_at        TIMESTAMPTZ NOT NULL,
  known_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until         TIMESTAMPTZ,
  source_system       TEXT NOT NULL,
  source_id           TEXT NOT NULL,
  event_id            UUID NOT NULL,

  party_id            UUID NOT NULL REFERENCES identity.party(renegade_party_id),
  account_id          UUID NOT NULL REFERENCES canonical.account(aggregate_id),
  role                TEXT NOT NULL,                              -- 'primary_insured','spouse','business_owner','employee','officer','authorized_rep'
  is_primary          BOOLEAN NOT NULL DEFAULT false,
  last_contacted_at   TIMESTAMPTZ,
  owner_producer_id   UUID REFERENCES canonical.producer,
  partner_id          UUID,

  metadata            JSONB DEFAULT '{}'::jsonb,
  deleted_at          TIMESTAMPTZ,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.contact_role (party_id, account_id, role);
CREATE INDEX ON canonical.contact_role (account_id);
CREATE INDEX ON canonical.contact_role (party_id);
```

---

## VRNA__Change_Request_Endorsement__c — 21 fields → `canonical.endorsement`

### Tier 1 (all 18 business fields go here)

| Source field | Canonical destination |
|---|---|
| `VRNA__Policy__c` (MasterDetail) | `canonical.endorsement.policy_id` |
| `VRNA__Endorsement_Effective_Date__c` | `canonical.endorsement.effective_date` |
| `VRNA__Status__c` | `canonical.endorsement.status` |
| `VRNA__Type__c` | `canonical.endorsement.endorsement_type` |
| `VRNA__Premium_Amount__c` | `canonical.endorsement.premium_change` |
| `VRNA__Agency_Fee__c` | `canonical.endorsement.agency_fee` |
| `VRNA__Carrier_Fee__c` | `canonical.endorsement.carrier_fee` |
| `VRNA__Surplus_Lines_Tax__c` | `canonical.endorsement.surplus_lines_tax` |
| `VRNA__Stamping_Fee_Co__c` (Lookup→Account) | `canonical.endorsement.stamping_fee_party_id` |
| `VRNA__Amount_Financed__c` | `canonical.endorsement.amount_financed` |
| `VRNA__Cancellation_Method__c` | `canonical.endorsement.cancellation_method` |
| `VRNA__Cancellation_Reason__c` | `canonical.endorsement.cancellation_reason` |
| `VRNA__Insured_Paid_by__c` | `canonical.endorsement.insured_paid_by` |
| `VRNA__Paid_To_Party__c` | `canonical.endorsement.paid_to_party` |
| `VRNA__Is_Pushed__c` | `canonical.endorsement.is_pushed_to_carrier` |
| `Cancellation_Type__c` | `canonical.endorsement.cancellation_type` |
| `Lapse_in_Coverage__c` | `canonical.endorsement.lapse_in_coverage` |
| `Save_Cancellation_Task_Created__c` | `canonical.endorsement.save_task_created` |
| `Should_Update_App__c` | `canonical.endorsement.should_update_app` |
| `VRAS__Custom_Fee_2__c` | `canonical.endorsement.custom_fee_2` |
| `Types_of_Email_Sent__c` | `canonical.endorsement.ext->>'email_types_sent'` (Tier 2) |

---

## Underwriting_Submission__c — 21 fields → `canonical.quote_request` (Phase C)

### Tier 1 (workflow timestamps + status)

| Source field | Canonical destination |
|---|---|
| `Account__c` (Lookup) | `canonical.quote_request.account_id` |
| `Policy__c` (Lookup) | `canonical.quote_request.policy_id` |
| `Submitted_By__c` (Lookup→User) | `canonical.quote_request.submitted_by_producer_id` |
| `UW_Owner__c` (Lookup→User) | `canonical.quote_request.uw_owner_producer_id` |
| `Status__c` | `canonical.quote_request.status` |
| `Submission_Reason__c` | `canonical.quote_request.submission_reason` |
| `Reason_for_Submitting_to_Underwriter__c` | `canonical.quote_request.uw_reason` |
| `Email__c` | `canonical.quote_request.contact_email` (pgcrypto) |
| `Phone__c` | `canonical.quote_request.contact_phone` |
| `Claimed__c` | `canonical.quote_request.is_claimed` |
| `Quote_added_to_Policy__c` | `canonical.quote_request.quote_added_to_policy` |
| `Reviewing_At__c` | `canonical.quote_request.reviewing_at` |
| `Quoting_At__c` | `canonical.quote_request.quoting_at` |
| `Quote_Received_At__c` | `canonical.quote_request.quote_received_at` |
| `Presented_At__c` | `canonical.quote_request.presented_at` |
| `Won_At__c` | `canonical.quote_request.won_at` |
| `Lost_At__c` | `canonical.quote_request.lost_at` |
| `Rejected_No_Quote_At__c` | `canonical.quote_request.rejected_no_quote_at` |
| `Rejected_Missing_Information_At__c` | `canonical.quote_request.rejected_missing_info_at` |

### Tier 2 (HTML narrative + free text)

`Coverage_and_Limits_Details__c`, `Required_Information__c` (HTML — RAG indexing candidate)

---

## Quote__c — 14 fields → `canonical.quote` (Phase B)

### Tier 1

| Source field | Canonical destination |
|---|---|
| `Policy__c` (Lookup) | `canonical.quote.policy_id` |
| `Quote_Request__c` (Lookup→Quote_Request__c) | `canonical.quote.quote_request_id` |
| `Quote_Number__c` (AutoNumber) | `canonical.quote.quote_number` |
| `Carrier_Code__c` | `canonical.quote.carrier_code` |
| `Quoting_with__c` | `canonical.quote.quoting_with_carrier` |
| `Expected_Premium__c` | `canonical.quote.expected_premium` |
| `Subtotal__c` (Summary) | `canonical.quote.subtotal` |
| `TotalPrice__c` (Summary) | `canonical.quote.total_price` |
| `Status__c` | `canonical.quote.status` |
| `Policy_Term__c` | `canonical.quote.policy_term` |
| `Transaction_Id__c` | `canonical.quote.transaction_id` (external integration) |

### Tier 2 (URLs + narrative)

`Bridge_URL__c`, `Full_Bridge_URL__c`, `Carrier_Response__c` (LongTextArea — RAG candidate, has carrier underwriting narrative)

---

## Carrier_Library__c — 7 fields → `canonical.carrier` extension

### Tier 1 (extension to existing canonical.carrier)

| Source field | Canonical destination |
|---|---|
| `Carrier__c` | `canonical.carrier_library_entry.carrier_id` (FK to canonical.carrier) |
| `Link__c` | `canonical.carrier_library_entry.link_url` |
| `LOB__c` | `canonical.carrier_library_entry.lob` |
| `State__c` | `canonical.carrier_library_entry.state` |
| `Rater_Availability__c` | `canonical.carrier_library_entry.rater_availability` |
| `Renegade_Appointment__c` | `canonical.carrier_library_entry.renegade_appointment` |
| `Remarks__c` | `canonical.carrier_library_entry.remarks` |

This is essentially per-LOB-per-state carrier appointment + rater data. Best modeled as a separate `canonical.carrier_library_entry` aggregate (one row per carrier × LOB × state). Otherwise these flatten poorly onto `canonical.carrier`.

```sql
CREATE TABLE canonical.carrier_library_entry (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  carrier_id        UUID NOT NULL REFERENCES canonical.carrier(aggregate_id),
  lob               TEXT,
  state             VARCHAR(2),
  rater_availability TEXT,
  renegade_appointment TEXT,
  link_url          TEXT,
  remarks           TEXT,

  metadata          JSONB DEFAULT '{}'::jsonb,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.carrier_library_entry (carrier_id, lob, state);
```

---

## VRNA__Coverage__c — 2 custom fields (+ managed-package fields from VRNA)

The VRNA managed package provides most fields on `VRNA__Coverage__c` (e.g., `VRNA__Coverage_Type__c`, `VRNA__Limit_1__c`, `VRNA__Limit_2__c`, `VRNA__Deductible_1__c`, `VRNA__Premium__c`, etc.) — these are at runtime via SOQL but not in the SFDX project. Custom fields added:

| Source field | Canonical destination |
|---|---|
| `VRNA__Deductible_Type_1__c` (Picklist) | `canonical.coverage.deductible_type_1` |
| `VRNA__Deductible_Type_2__c` (Picklist) | `canonical.coverage.deductible_type_2` |

Plus the managed-package fields per the original `field_mapping.py` mapping (already in ARIA today):

- `VRNA__Coverage_Type__c` → `canonical.coverage.coverage_type` (Tier 1)
- `VRNA__Limit_1__c` → `canonical.coverage.limit_amount` (Tier 1)
- `VRNA__Deductible_1__c` → `canonical.coverage.deductible` (Tier 1)
- `VRNA__Premium__c` → `canonical.coverage.premium_allocation` (Tier 1)
- `VRNA__LOB_Identifier__c` → `canonical.coverage.lob_identifier` (Tier 1)

---

## VRNA__PL_Vehicle__c — 2 custom fields (+ managed-package fields)

Custom fields:

| Source field | Canonical destination |
|---|---|
| `PL_Vehicle_Assets__c` (Lookup→Vehicle__c) | `canonical.asset.vehicle_lookup_id` (resolution to canonical asset) |
| `Unique_Key__c` | Tier 4 (formula — recompute) |

Plus VRNA managed fields (year, make, model, body_style, VIN, annual_mileage, garaging_code, deductibles, use, performance) → all Tier 1 on `canonical.asset` with `asset_type='vehicle'`.

---

## VRNA__PL_Schedule__c — 5 custom fields (+ managed-package fields)

| Source field | Canonical destination |
|---|---|
| `Driver_FullName__c` | `canonical.driver.full_name` (or `identity.party.display_name`) |
| `Occupation__c` (Picklist) | `canonical.driver.occupation` |
| `PL_Driver_Assets__c` (Lookup→Driver__c) | `canonical.driver.driver_asset_id` |
| `PL_Property_Assets__c` (Lookup→Property__c) | `canonical.driver.property_asset_id` (for scheduled items) |
| `Unique_Key__c` (formula) | Tier 4 |

Plus VRNA managed fields on `VRNA__PL_Schedule__c` (first/last name, DOB, gender, relation, license_state) → `canonical.driver` + `identity.party`.

**Filter applied at projection time:** WHERE `VRNA__Driver_BirthDate__c IS NOT NULL` (per existing `field_mapping.py`) — schedule rows without birthdate are scheduled items (jewelry, art, etc.), not drivers.

---

## Summary

| Object | Total custom fields | Tier 1 | Tier 2 | Tier 4 |
|---|---|---|---|---|
| `Property__c` | 118 | ~80 (typed on `canonical.asset`) + 7 (on `canonical.mortgagee_ref`) | ~5 (ext) | ~4 (legacy + formula) |
| `Contact` | 25 | ~15 (typed on `canonical.contact_role` + `identity.party`) | ~3 (ext) | ~5 (legacy + formula) |
| `VRNA__Change_Request_Endorsement__c` | 21 | ~20 (typed on `canonical.endorsement`) | ~1 (ext) | 0 |
| `Underwriting_Submission__c` | 21 | ~18 (typed on `canonical.quote_request`) | ~2 (ext + HTML) | 0 |
| `Quote__c` | 14 | ~10 (typed on `canonical.quote`) | ~3 (URLs + carrier response RAG) | 0 |
| `Carrier_Library__c` | 7 | 7 (typed on new `canonical.carrier_library_entry`) | 0 | 0 |
| `VRNA__Coverage__c` | 2 (custom) | 2 + managed-package fields | 0 | 0 |
| `VRNA__PL_Vehicle__c` | 2 (custom) | 1 + managed-package fields | 0 | 1 |
| `VRNA__PL_Schedule__c` | 5 (custom) | 4 + managed-package fields | 0 | 1 |
| **Total** | **215 custom** | **~165 Tier 1** | **~14 Tier 2** | **~11 Tier 4** |

### New aggregates introduced by this triage

1. **`canonical.mortgagee_ref`** — DDL above. Homeowners-policy-specific. Phase C.
2. **`canonical.contact_role`** — DDL above. Junction between `identity.party` and `canonical.account` with role. Phase A (needed for Contact projection).
3. **`canonical.carrier_library_entry`** — DDL above. Per-(carrier × LOB × state) appointment/rater catalog. Phase B alongside `canonical.carrier`.

These are additive to the schema-v0 phase plan; revised canonical-schema-v0 incorporates them.
