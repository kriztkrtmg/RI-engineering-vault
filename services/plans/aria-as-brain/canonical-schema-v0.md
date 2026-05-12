---
title: ARIA-as-Brain — Canonical Schema v0 (Postgres DDL)
status: draft for engineering review
date: 2026-05-12
owner: parakram
tags: [aria, canonical, schema, postgres, ddl, data-model]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
  - "[[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]]"
  - "[[adrs/adr-004-canonical-domain-model]]"
related_specs:
  - "[[renegade_roadmap/zero-touch/source-of-authority]]"
  - "[[renegade_roadmap/zero-touch/canonical-events-v0]]"
  - "[[renegade_roadmap/zero-touch/identity-resolution]]"
---

# ARIA-as-Brain — Canonical Schema v0

> **Status:** Draft for engineering review (2026-05-12). Complements [[renegade_roadmap/zero-touch/identity-resolution]] (which owns the `identity` schema DDL). This doc specifies the `canonical` and `trace` schemas in ARIA's Postgres.

## Conventions (apply to every canonical aggregate)

Every canonical aggregate table follows the **bi-temporal head + version + history** pattern.

### Required columns on every aggregate

| Column | Type | Purpose |
|---|---|---|
| `aggregate_id` | `UUID PRIMARY KEY DEFAULT gen_random_uuid()` | Stable canonical identity; immutable for life of aggregate |
| `version` | `BIGINT NOT NULL DEFAULT 1` | Monotonic per `aggregate_id`; upserts require `excluded.version > current.version` |
| `effective_at` | `TIMESTAMPTZ NOT NULL` | When the fact was true in the real world |
| `known_at` | `TIMESTAMPTZ NOT NULL DEFAULT now()` | When ARIA learned it (insertion time) |
| `known_until` | `TIMESTAMPTZ` (nullable) | NULL on current row; set when superseded by next version |
| `source_system` | `TEXT NOT NULL` | `'salesforce'` / `'agencyheight'` / `'agencyheight-platform'` / `'amplo'` / `'aria-synthetic'` |
| `source_id` | `TEXT NOT NULL` | Source-system identifier (SF 18-char id, AH UUID, etc.) |
| `event_id` | `UUID NOT NULL` | Source event UUID that produced this version (FK to `canonical.processed_events`) |
| `created_at` | `TIMESTAMPTZ NOT NULL DEFAULT now()` | Row insert time |
| `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT now()` | Row last-update time |
| `deleted_at` | `TIMESTAMPTZ` (nullable) | Soft-delete tombstone |
| `metadata` | `JSONB DEFAULT '{}'::jsonb` | Long-tail / source-specific overflow |

### History table per aggregate

Every aggregate gets a `_history` table with identical columns + `history_id UUID PRIMARY KEY DEFAULT gen_random_uuid()` and `UNIQUE (aggregate_id, version)` for replay safety. Head row upserts via:

```sql
INSERT INTO canonical.policy (...) VALUES (...)
ON CONFLICT (aggregate_id) DO UPDATE SET
  version = excluded.version,
  effective_at = excluded.effective_at,
  ...
  known_until = NULL,
  updated_at = now()
WHERE excluded.version > canonical.policy.version;

-- And in the same transaction:
INSERT INTO canonical.policy_history (...) VALUES (...);
```

### FK semantics

All FKs reference `aggregate_id` (canonical UUID), never source IDs. Source IDs live in `identity.crosswalk` and in the `source_id` lineage column.

### Indexes — standard pattern per aggregate

```sql
-- Tenancy filter (almost every read filters by agency)
CREATE INDEX ON canonical.canonical_<entity> (agency_id);

-- Bi-temporal access path
CREATE INDEX ON canonical.canonical_<entity> (aggregate_id, known_until DESC, effective_at DESC);

-- Soft-delete filter
CREATE INDEX ON canonical.canonical_<entity> (status) WHERE deleted_at IS NULL;
```

---

## Schemas

Three Postgres schemas:

- **`identity`** — lives in AH-Platform Postgres (per ADR-004 §6). Owned by AH-Platform team. Full DDL in [[renegade_roadmap/zero-touch/identity-resolution|identity-resolution.md]].
- **`canonical`** — lives in ARIA Postgres. Owned by ARIA team.
- **`trace`** — lives in ARIA Postgres. Owned by ARIA team. Renegade-only access per ADR-007 P3.

---

## Identity schema (recap; full DDL in [[renegade_roadmap/zero-touch/identity-resolution|identity-resolution.md]])

```sql
-- Master party records
CREATE TABLE identity.party (
  renegade_party_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  party_type        TEXT NOT NULL CHECK (party_type IN ('person','organization','agency','producer')),
  status            TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','merged','deleted')),
  primary_email     TEXT,
  primary_phone     TEXT,
  display_name      TEXT,
  npn               TEXT,    -- producer-type only
  ein               TEXT,    -- organization/agency only
  merged_into       UUID REFERENCES identity.party(renegade_party_id),
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  metadata          JSONB DEFAULT '{}'::jsonb
);

-- Crosswalk: canonical → external system identity
-- UNIQUE constraint on (source_system, source_id_kind, source_id) is the load-bearing
-- guarantee that one source record cannot produce two canonical IDs.
CREATE TABLE identity.crosswalk (
  renegade_party_id UUID NOT NULL REFERENCES identity.party,
  source_system     TEXT NOT NULL,
  source_id_kind    TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  confidence        NUMERIC NOT NULL DEFAULT 1.0 CHECK (confidence BETWEEN 0 AND 1),
  match_method      TEXT NOT NULL,
  first_seen        TIMESTAMPTZ NOT NULL DEFAULT now(),
  last_verified     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (source_system, source_id_kind, source_id)
);
CREATE INDEX ON identity.crosswalk (renegade_party_id);

CREATE TABLE identity.pending_match (...);   -- low-confidence matches for human review
CREATE TABLE identity.merge_log    (...);   -- merge audit, append-only
```

---

## Phase A canonical aggregates — `canonical` schema

### `canonical.carrier` (reference data; no version, no history)

```sql
CREATE TABLE canonical.carrier (
  aggregate_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  naic_code        TEXT UNIQUE,
  name             TEXT NOT NULL,
  am_best_rating   VARCHAR(10),
  is_admitted      BOOLEAN,
  metadata         JSONB DEFAULT '{}'::jsonb,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### `canonical.agency`

The agency-as-business-partner (distinct from agency-as-insured).

```sql
CREATE TABLE canonical.agency (
  -- Bi-temporal + lineage (boilerplate)
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  -- Identity
  renegade_party_id UUID NOT NULL REFERENCES identity.party(renegade_party_id),
  fein              TEXT,                     -- natural key
  legal_name        TEXT NOT NULL,
  dba_name          TEXT,

  -- Contact
  primary_email     TEXT,
  primary_phone     TEXT,
  address_line1     TEXT,
  city              TEXT,
  state             VARCHAR(2),
  zip               TEXT,
  naic_code         TEXT,

  -- Lifecycle
  is_active         BOOLEAN NOT NULL DEFAULT true,

  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.agency (fein) WHERE fein IS NOT NULL;
CREATE INDEX ON canonical.agency (renegade_party_id);
CREATE INDEX ON canonical.agency (state);

CREATE TABLE canonical.agency_history (
  history_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_id UUID NOT NULL,
  version BIGINT NOT NULL,
  -- all columns from agency below
  effective_at TIMESTAMPTZ NOT NULL,
  known_at TIMESTAMPTZ NOT NULL,
  known_until TIMESTAMPTZ,
  source_system TEXT NOT NULL,
  source_id TEXT NOT NULL,
  event_id UUID NOT NULL,
  renegade_party_id UUID NOT NULL,
  fein TEXT,
  legal_name TEXT NOT NULL,
  dba_name TEXT,
  primary_email TEXT,
  primary_phone TEXT,
  address_line1 TEXT,
  city TEXT,
  state VARCHAR(2),
  zip TEXT,
  naic_code TEXT,
  is_active BOOLEAN NOT NULL,
  metadata JSONB,
  deleted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL,
  UNIQUE (aggregate_id, version)
);
CREATE INDEX ON canonical.agency_history (aggregate_id, version DESC);
```

### `canonical.producer`

The licensed agent (NPN-keyed natural identity).

```sql
CREATE TABLE canonical.producer (
  -- Bi-temporal + lineage (boilerplate)
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  -- Identity
  renegade_party_id UUID NOT NULL REFERENCES identity.party(renegade_party_id),
  npn               TEXT UNIQUE NOT NULL,     -- gold natural key
  first_name        TEXT,
  last_name         TEXT,
  display_name      TEXT,

  -- Contact (encrypted via pgcrypto at write)
  primary_email     TEXT,
  primary_phone     TEXT,
  license_states    VARCHAR(2)[],
  lines_of_authority TEXT[],

  -- Affiliation
  primary_agency_id UUID REFERENCES canonical.agency(aggregate_id),

  -- Lifecycle
  is_active         BOOLEAN NOT NULL DEFAULT true,
  effective_license_start DATE,
  effective_license_end   DATE,

  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.producer (renegade_party_id);
CREATE INDEX ON canonical.producer (primary_agency_id);
CREATE INDEX ON canonical.producer USING GIN (license_states);

CREATE TABLE canonical.producer_history (...);  -- same shape pattern
```

### `canonical.account`

The producer-customer-agency servicing relationship. **One row per relationship, not per person** (see [[renegade_roadmap/zero-touch/identity-resolution#Party vs account — load-bearing distinction|identity-resolution doc]] for the party-vs-account separation).

```sql
CREATE TABLE canonical.account (
  -- Bi-temporal + lineage
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  -- Identity — the SERVICING RELATIONSHIP, not the person
  renegade_party_id UUID NOT NULL REFERENCES identity.party(renegade_party_id),
  agency_id         UUID NOT NULL REFERENCES canonical.agency(aggregate_id),
  primary_producer_id UUID REFERENCES canonical.producer(aggregate_id),

  -- Account kind discriminator
  account_kind      TEXT NOT NULL CHECK (account_kind IN ('individual','commercial')),

  -- Naming + display
  account_name      TEXT NOT NULL,
  account_number    TEXT,

  -- Commercial-only fields (NULL for individual)
  fein              TEXT,
  duns_number       TEXT,
  naics_code        TEXT,
  industry          TEXT,
  num_employees     INT,

  -- Address (billing/primary)
  address_line1     TEXT,
  city              TEXT,
  state             VARCHAR(2),
  zip               TEXT,

  -- Lifecycle
  status            TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive','closed')),
  servicing_status  TEXT,                     -- 'in_service','transferred','prospect'
  date_first_policy DATE,
  date_last_policy  DATE,

  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Same party can have multiple accounts at different agencies
CREATE UNIQUE INDEX ON canonical.account (renegade_party_id, agency_id, source_system, source_id);
CREATE INDEX ON canonical.account (renegade_party_id);
CREATE INDEX ON canonical.account (agency_id);                   -- tenancy scope filter
CREATE INDEX ON canonical.account (primary_producer_id);
CREATE INDEX ON canonical.account (fein) WHERE fein IS NOT NULL;
CREATE INDEX ON canonical.account (state, status);

CREATE TABLE canonical.account_history (...);
```

### `canonical.policy`

The bound contract.

```sql
CREATE TABLE canonical.policy (
  -- Bi-temporal + lineage
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  -- Relationships
  account_id        UUID NOT NULL REFERENCES canonical.account(aggregate_id),
  agency_id         UUID NOT NULL REFERENCES canonical.agency(aggregate_id),   -- denorm for tenancy
  primary_producer_id UUID NOT NULL REFERENCES canonical.producer(aggregate_id),
  sub_producer_ids  UUID[] DEFAULT '{}',                                                  -- FK array
  carrier_id        UUID REFERENCES canonical.carrier(aggregate_id),
  prior_policy_id   UUID REFERENCES canonical.policy(aggregate_id),
  superseded_by_id  UUID REFERENCES canonical.policy(aggregate_id),

  -- Policy identity
  policy_number     TEXT NOT NULL,
  line_of_business  TEXT NOT NULL CHECK (line_of_business IN (
    'personal_auto','homeowners','life','commercial_auto','bop',
    'workers_compensation','umbrella','general_liability','commercial_property','trucking'
  )),
  policy_type       TEXT,                     -- VRNA picklist value (raw)
  record_type       TEXT,                     -- 'Written_PL','Written_CL' etc. (Radar critical)
  package_type      TEXT,                     -- 'Monoline','Package Parent','Package Child' (Radar dedup)

  -- Dates
  effective_date    DATE NOT NULL,
  expiration_date   DATE NOT NULL,
  bind_date         DATE,
  cancellation_date DATE,

  -- Status
  status            TEXT NOT NULL CHECK (status IN (
    'new','renewal','renewal_prep','bound_pending','written','expired',
    'cancelled','lapsed','flat_cancelled','non_renewed','pending_cancellation',
    'pending','quoting','submission','indication','quoted','declined',
    'not_taken','rewritten','in_force','endorsement'
  )),

  -- Financials
  premium_annual    NUMERIC(14,2),            -- annualized
  premium_initial   NUMERIC(14,2),            -- bound amount; Radar "Total Premium"
  commission_split  JSONB,                    -- {producer_id: pct, sub_producer_id: pct}

  -- Risk subject (denorm; asset has details)
  risk_state        VARCHAR(2),
  city              TEXT,
  zip               TEXT,
  zip_prefix        VARCHAR(5),               -- denorm for analytics
  naics_code        TEXT,
  vehicle_count     SMALLINT,
  driver_count      SMALLINT,
  coverage_types    TEXT[],

  -- Radar-filter critical flags (carried verbatim from VRNA)
  ccv_policy        BOOLEAN NOT NULL DEFAULT false,
  is_test_data      BOOLEAN NOT NULL DEFAULT false,
  agency_business_type TEXT,                  -- 'New Business','Renewal','Rewrite'
  branch            TEXT,                     -- VRNA__Branch__c (51 picklist values)

  -- Per-LOB nested payload that doesn't have its own table yet
  ext               JSONB DEFAULT '{}'::jsonb,
  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Indexes
CREATE UNIQUE INDEX ON canonical.policy (policy_number, source_system);
CREATE INDEX ON canonical.policy (account_id);
CREATE INDEX ON canonical.policy (agency_id, status);                       -- tenancy + filter
CREATE INDEX ON canonical.policy (primary_producer_id);
CREATE INDEX ON canonical.policy (carrier_id);
CREATE INDEX ON canonical.policy (line_of_business, status);
CREATE INDEX ON canonical.policy (effective_date, expiration_date);
CREATE INDEX ON canonical.policy (expiration_date) WHERE status IN ('written','bound_pending');  -- renewal scans
CREATE INDEX ON canonical.policy USING GIN (coverage_types);
CREATE INDEX ON canonical.policy USING GIN (sub_producer_ids);
CREATE INDEX ON canonical.policy (aggregate_id, known_until DESC, effective_at DESC);  -- as-of queries

-- Radar active filter (most-common analytics predicate; partial index)
CREATE INDEX ON canonical.policy (agency_id, expiration_date)
  WHERE ccv_policy = false
    AND package_type IN ('Monoline','Package Parent')
    AND record_type LIKE 'Written%'
    AND is_test_data = false;

CREATE TABLE canonical.policy_history (...);
```

### `canonical.lead`

Pre-bind intake.

```sql
CREATE TABLE canonical.lead (
  -- Bi-temporal + lineage
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  -- Relationships
  renegade_party_id UUID REFERENCES identity.party(renegade_party_id),  -- nullable until resolved
  agency_id         UUID NOT NULL REFERENCES canonical.agency(aggregate_id),
  assigned_producer_id UUID REFERENCES canonical.producer(aggregate_id),
  account_id        UUID REFERENCES canonical.account(aggregate_id),

  -- Lead details
  first_name        TEXT,
  last_name         TEXT,
  email             TEXT,                     -- pgcrypto
  phone             TEXT,
  state             VARCHAR(2),
  zip               TEXT,
  interested_lobs   TEXT[],

  -- Pipeline
  lead_source       TEXT,
  lead_source_type  TEXT,
  status            TEXT NOT NULL CHECK (status IN ('new','contacted','qualified','converted','disqualified','dead')),
  qualified_at      TIMESTAMPTZ,
  converted_at      TIMESTAMPTZ,
  converted_to_account_id UUID REFERENCES canonical.account(aggregate_id),

  ext               JSONB DEFAULT '{}'::jsonb,
  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.lead (agency_id, status);
CREATE INDEX ON canonical.lead (assigned_producer_id);
CREATE INDEX ON canonical.lead (renegade_party_id);

CREATE TABLE canonical.lead_history (...);
```

### `canonical.contact_role` (Phase A — new from 2026-05-12 field-mapping triage)

Junction between `identity.party` and `canonical.account` with role. Required to project SF `Contact` records, which carry role + role-on-account semantics that don't fit on `identity.party` alone.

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

CREATE TABLE canonical.contact_role_history (...);
```

---

## Tier 1 column additions from 2026-05-12 field-mapping triage

After triaging all 779 VRNA custom fields (255 Policy + 310 Account + 215 other across 8 objects) per the methodology in [[services/plans/aria-as-brain/canonical-vs-aria-vs-salesforce-evaluation#9. Field-mapping scale|evaluation §9]], the Phase A aggregates require these `ALTER TABLE` additions to capture the complete Tier 1 set. Source-of-truth per-field rationale lives in the field-mapping companion docs:

- [[services/plans/aria-as-brain/field-mapping-vrna-policy]] — 255 fields
- [[services/plans/aria-as-brain/field-mapping-vrna-account]] — 310 fields (dispatched across 5 aggregates per §1.3)
- [[services/plans/aria-as-brain/field-mapping-vrna-other-objects]] — 215 fields across Property, Contact, Endorsement, Submission, Quote, Carrier_Library, Coverage, Vehicle, Schedule

### `canonical.policy` — +44 typed columns

```sql
ALTER TABLE canonical.policy
  -- Financial detail
  ADD COLUMN commission_initial      NUMERIC(14,2),
  ADD COLUMN agent_fee               NUMERIC(14,2),
  ADD COLUMN min_earned_rate         NUMERIC(5,4),
  -- Discriminator + classification
  ADD COLUMN agency_picklist         TEXT,            -- VRNA 6-value Agency picklist
  ADD COLUMN carrier_business_type   TEXT,
  ADD COLUMN department              TEXT,            -- Personal/Commercial/Trucking/Benefits
  ADD COLUMN billing_frequency       TEXT,
  ADD COLUMN limit_category          TEXT,
  ADD COLUMN policy_term             TEXT,
  ADD COLUMN pay_mode                TEXT,
  ADD COLUMN payment_type            TEXT,
  ADD COLUMN approval_status         TEXT,
  ADD COLUMN commission_status       TEXT,
  ADD COLUMN risk_category           TEXT,
  ADD COLUMN creation_source         TEXT,
  -- Producer roles (multi-role on policy)
  ADD COLUMN quote_specialist_id           UUID REFERENCES canonical.producer,
  ADD COLUMN csr_producer_id               UUID REFERENCES canonical.producer,
  ADD COLUMN quote_requestor_id            UUID REFERENCES canonical.producer,
  ADD COLUMN remarketing_specialist_id     UUID REFERENCES canonical.producer,
  ADD COLUMN lead_assigned_to_id           UUID REFERENCES canonical.producer,
  -- Reference FKs
  ADD COLUMN billing_company_party_id      UUID REFERENCES identity.party,
  ADD COLUMN primary_contact_party_id      UUID REFERENCES identity.party,
  ADD COLUMN prior_carrier_id              UUID REFERENCES canonical.carrier,
  ADD COLUMN branch_aggregate_id           UUID REFERENCES canonical.agency,
  -- Denormalized insured + carrier
  ADD COLUMN insured_first_name      TEXT,
  ADD COLUMN active_policy           BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN bookroll_policy         BOOLEAN NOT NULL DEFAULT false,
  -- Risk address (decomposed from SF Address compound)
  ADD COLUMN risk_address_line1      TEXT,
  ADD COLUMN risk_city               TEXT,
  ADD COLUMN risk_country            VARCHAR(2),
  -- Lifecycle dates
  ADD COLUMN aor_date                DATE,
  ADD COLUMN submitted_date          DATE,
  ADD COLUMN approved_date           DATE,
  ADD COLUMN rejected_date           DATE,
  ADD COLUMN lost_date               DATE,
  ADD COLUMN cancellation_notice_received DATE,
  ADD COLUMN cancellation_requested  BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN ever_cancelled          BOOLEAN NOT NULL DEFAULT false,
  -- Lost-reason + cross-sell cohort
  ADD COLUMN lost_reason             TEXT,
  ADD COLUMN cross_sell_source       TEXT,
  ADD COLUMN is_cross_sell           BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN is_rewrite_policy       BOOLEAN NOT NULL DEFAULT false,
  -- Renewal workflow
  ADD COLUMN renewal_decision        TEXT,
  ADD COLUMN renewal_payment_confirmed BOOLEAN,
  -- Telemetry
  ADD COLUMN requote_count           SMALLINT;
```

### `canonical.account` (insured kind) — +32 typed columns

```sql
ALTER TABLE canonical.account
  ADD COLUMN ssn_encrypted              TEXT,                       -- pgcrypto
  ADD COLUMN dba_name                   TEXT,
  ADD COLUMN organization_type          TEXT,
  ADD COLUMN secondary_phone            VARCHAR(20),
  ADD COLUMN citizenship                TEXT,
  ADD COLUMN business_address_line1     TEXT,
  ADD COLUMN business_city              TEXT,
  ADD COLUMN business_state             VARCHAR(2),
  ADD COLUMN business_zip               TEXT,
  ADD COLUMN class_code                 TEXT,
  ADD COLUMN customer_status            TEXT,
  ADD COLUMN customer_tier              TEXT,
  ADD COLUMN is_vip                     BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN bookroll_account           BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN eligible_winback           BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN winback_result             TEXT,
  ADD COLUMN is_existing_customer       BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN referral_source            TEXT,
  ADD COLUMN referred_by_party_id       UUID REFERENCES identity.party,
  -- Segmentation
  ADD COLUMN segmentation_annual_premium      NUMERIC(14,2),
  ADD COLUMN segmentation_cross_sell_count    INT,
  ADD COLUMN segmentation_cross_sell_category TEXT,
  ADD COLUMN segmentation_ltv                 NUMERIC(14,2),
  ADD COLUMN segmentation_policy_density      NUMERIC(5,2),
  ADD COLUMN segmentation_policy_density_category TEXT,
  ADD COLUMN segmentation_premium_category    TEXT,
  -- Service relationships (producer roles on account)
  ADD COLUMN csr_producer_id            UUID REFERENCES canonical.producer,
  ADD COLUMN cl_account_manager_id      UUID REFERENCES canonical.producer,
  ADD COLUMN cl_csr_producer_id         UUID REFERENCES canonical.producer,
  ADD COLUMN trucking_account_manager_id UUID REFERENCES canonical.producer,
  ADD COLUMN trucking_csr_producer_id   UUID REFERENCES canonical.producer,
  ADD COLUMN eb_producer_id             UUID REFERENCES canonical.producer,
  ADD COLUMN sub_producer_id            UUID REFERENCES canonical.producer,
  ADD COLUMN split_commission_with_producer_id UUID REFERENCES canonical.producer,
  -- Trucking
  ADD COLUMN dot_number                 TEXT,
  ADD COLUMN mc_number                  TEXT,
  ADD COLUMN commodities_hauled         TEXT,
  ADD COLUMN trucking_radius            TEXT,
  ADD COLUMN trucking_cargo_limit       NUMERIC(14,2),
  ADD COLUMN trucking_trailer_limit     NUMERIC(14,2),
  ADD COLUMN trucking_interchange_limit NUMERIC(14,2),
  -- Self-FK for sub-accounts / parent companies
  ADD COLUMN parent_aggregate_id        UUID REFERENCES canonical.account;
```

### `canonical.producer` — +30 typed columns (Employee Account record type contributes these)

```sql
ALTER TABLE canonical.producer
  -- Identity + license
  ADD COLUMN nmls_id                    BIGINT,
  ADD COLUMN resident_state             VARCHAR(2),
  ADD COLUMN has_pc_license             BOOLEAN,
  ADD COLUMN life_health_experience_years TEXT,
  ADD COLUMN is_licensed                BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN license_effective_date     DATE,
  ADD COLUMN last_nipr_sync             TIMESTAMPTZ,
  -- E&O insurance
  ADD COLUMN eo_carrier                 TEXT,
  ADD COLUMN eo_policy_number           TEXT,
  ADD COLUMN eo_expiration_date         DATE,
  ADD COLUMN eo_coi_url                 TEXT,
  -- Tier / classification
  ADD COLUMN agent_type                 TEXT,
  ADD COLUMN agent_tier                 TEXT,
  ADD COLUMN agent_potential            TEXT,
  ADD COLUMN allowed_lobs               TEXT[],
  ADD COLUMN is_visible                 BOOLEAN NOT NULL DEFAULT true,
  ADD COLUMN full_part_time             TEXT,
  ADD COLUMN years_in_industry          INT,
  ADD COLUMN years_selling_pc           TEXT,
  ADD COLUMN total_sales_experience     TEXT,
  ADD COLUMN position                   TEXT,
  ADD COLUMN state_of_residence         VARCHAR(2),
  ADD COLUMN employer_name              TEXT,
  -- Onboarding / lifecycle
  ADD COLUMN onboarding_date            DATE,
  ADD COLUMN onboarding_automation_enabled BOOLEAN,
  ADD COLUMN renegade_appointment_status TEXT,
  ADD COLUMN ah_appointment_status      TEXT,
  ADD COLUMN appointment_status         TEXT,
  ADD COLUMN offboarded_by_party_id     UUID REFERENCES identity.party,
  ADD COLUMN plan_opted                 TEXT,
  ADD COLUMN franchise_cohort_year      TEXT,
  ADD COLUMN franchise_cohort_month     TEXT,
  ADD COLUMN franchise_training_cohort  TEXT,
  ADD COLUMN franchise_relationship_status TEXT,
  ADD COLUMN has_non_compete            BOOLEAN,
  ADD COLUMN is_self_service            BOOLEAN,
  ADD COLUMN is_test                    BOOLEAN NOT NULL DEFAULT false;
```

### `canonical.carrier` — +14 typed columns (Carrier Account + Carrier_Library__c)

```sql
ALTER TABLE canonical.carrier
  ADD COLUMN demotech_rating            VARCHAR(10),
  ADD COLUMN naic_group_code            TEXT,
  ADD COLUMN short_name                 TEXT,
  ADD COLUMN is_equivalent              BOOLEAN,
  ADD COLUMN is_test                    BOOLEAN NOT NULL DEFAULT false,
  ADD COLUMN portal_url                 TEXT,
  ADD COLUMN claims_phone               VARCHAR(20),
  ADD COLUMN underwriting_phone         VARCHAR(20),
  ADD COLUMN service_phone              VARCHAR(20),
  ADD COLUMN claims_url                 TEXT,
  ADD COLUMN bypass_pending_payment     BOOLEAN,
  ADD COLUMN download_enabled           BOOLEAN,
  ADD COLUMN form_name                  TEXT,
  ADD COLUMN ascend_id                  TEXT;
```

### `canonical.agency` — +11 typed columns (Agency Account record type)

```sql
ALTER TABLE canonical.agency
  ADD COLUMN agency_picklist            TEXT,
  ADD COLUMN principal_name             TEXT,
  ADD COLUMN parent_branch_id           UUID REFERENCES canonical.agency,
  ADD COLUMN annual_commission_revenue  NUMERIC(14,2),
  ADD COLUMN cl_premium_12mo            NUMERIC(14,2),
  ADD COLUMN pl_premium_12mo            NUMERIC(14,2),
  ADD COLUMN fmr_party_id               UUID REFERENCES identity.party,
  ADD COLUMN claimable_limit            INT,
  ADD COLUMN quote_tat                  TEXT,
  ADD COLUMN toll_free_phone            VARCHAR(20),
  ADD COLUMN certificial_id             TEXT;
```

### `canonical.lead` — +12 typed columns (Prospect Account record type contributes these)

```sql
ALTER TABLE canonical.lead
  ADD COLUMN lead_channel               TEXT,
  ADD COLUMN lead_type                  TEXT,
  ADD COLUMN lead_subsource             TEXT,
  ADD COLUMN lead_category              TEXT,
  ADD COLUMN learn_about_source         TEXT,
  ADD COLUMN referred_by                TEXT,
  ADD COLUMN funnel_entered_date        DATE,
  ADD COLUMN utm_source                 TEXT,
  ADD COLUMN utm_medium                 TEXT,
  ADD COLUMN utm_campaign               TEXT,
  ADD COLUMN utm_content                TEXT,
  ADD COLUMN utm_term                   TEXT;
```

---

## Operational tables — `canonical` schema

```sql
-- Event-level idempotency (TTL 7d cleanup job)
CREATE TABLE canonical.processed_events (
  event_id        UUID PRIMARY KEY,
  event_type      TEXT NOT NULL,
  source_system   TEXT NOT NULL,
  processed_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  projector_run_id UUID
);
CREATE INDEX ON canonical.processed_events (processed_at);

-- Sync checkpoint per source + entity
CREATE TABLE canonical.sync_checkpoint (
  source_system   TEXT NOT NULL,
  entity_type     TEXT NOT NULL,
  last_sync_at    TIMESTAMPTZ NOT NULL,
  last_source_modstamp TIMESTAMPTZ,
  cursor          TEXT,
  PRIMARY KEY (source_system, entity_type)
);

-- Gateway access log (auth audit)
CREATE TABLE canonical.gateway_access_log (
  log_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  caller_jwt_sub  TEXT NOT NULL,
  aria_agency     TEXT[] NOT NULL,            -- scope claims
  aria_branch     TEXT,
  aria_producer   UUID,
  query_shape     TEXT NOT NULL,              -- GraphQL operation name / REST path
  result_count    INT,
  status          INT NOT NULL,               -- HTTP code
  occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  trace_id        UUID
);
CREATE INDEX ON canonical.gateway_access_log (caller_jwt_sub, occurred_at);
CREATE INDEX ON canonical.gateway_access_log USING GIN (aria_agency);

-- SF user permissions scope cache (15-min TTL; invalidated by ARIA_Permission_Change__e)
CREATE TABLE canonical.sf_user_permissions (
  sf_user_id            TEXT PRIMARY KEY,
  accessible_agency_ids UUID[] NOT NULL,
  accessible_branches   TEXT[],
  accessible_record_types TEXT[],
  cached_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at            TIMESTAMPTZ NOT NULL
);
```

---

## Decision-trace tables — `trace` schema (ADR-015)

PII-redaction allowlist enforced at schema level: only typed columns + structured JSONB. **No free-text rationale column.**

```sql
CREATE TABLE trace.rationale_template (
  template_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  agent_type      TEXT NOT NULL,
  template_key    TEXT NOT NULL,
  template_text   TEXT NOT NULL,             -- referenced text, not free input
  UNIQUE (agent_type, template_key)
);

CREATE TABLE trace.decision (
  decision_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  agent_id               TEXT NOT NULL,
  agent_version          TEXT NOT NULL,
  model_version          TEXT NOT NULL,
  decision_type          TEXT NOT NULL,
  decision_intent        TEXT NOT NULL,
  confidence_score       NUMERIC(5,4) NOT NULL,
  trace_id               UUID NOT NULL,       -- OpenTelemetry
  -- Subject: canonical references only (no PII)
  renegade_party_id      UUID,
  aggregate_id           UUID,
  aggregate_type         TEXT,
  -- Structured payload (typed; NO free-text)
  recommendation_enum    TEXT NOT NULL,
  recommendation_payload JSONB NOT NULL,      -- JSON Schema validated
  rationale_template_id  UUID REFERENCES trace.rationale_template(template_id),
  read_context_refs      JSONB NOT NULL,      -- [{canonical_id, version, read_at}]
  occurred_at            TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE TABLE trace.decision_2026_06 PARTITION OF trace.decision
  FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
-- Monthly partitions, hot 90d / warm 1y / cold S3+Parquet per ADR-015 retention tiering

CREATE INDEX ON trace.decision (agent_id, occurred_at);
CREATE INDEX ON trace.decision (aggregate_id);
CREATE INDEX ON trace.decision (renegade_party_id);

CREATE TABLE trace.action_proposal (
  proposal_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  decision_id           UUID NOT NULL REFERENCES trace.decision(decision_id),
  action_type           TEXT NOT NULL,
  target_aggregate_id   UUID,
  target_aggregate_type TEXT,
  proposed_payload      JSONB NOT NULL,      -- typed; PII allowlist enforced
  status                TEXT NOT NULL CHECK (status IN (
    'proposed','accepted','edited','rejected','executed','failed'
  )),
  human_actor_party_id  UUID,
  decided_at            TIMESTAMPTZ
);

CREATE TABLE trace.action_outcome (
  outcome_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  proposal_id       UUID NOT NULL REFERENCES trace.action_proposal(proposal_id),
  outcome_type      TEXT NOT NULL,           -- 'policy_bound','customer_replied','no_response','reverted'
  outcome_value     JSONB,
  attributable_revenue NUMERIC(14,2),
  observed_at       TIMESTAMPTZ NOT NULL
);

CREATE TABLE trace.eval_run (
  eval_run_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  agent_id      TEXT NOT NULL,
  agent_version TEXT NOT NULL,
  metric        TEXT NOT NULL,
  decision_window_start TIMESTAMPTZ NOT NULL,
  decision_window_end   TIMESTAMPTZ NOT NULL,
  value         NUMERIC(10,6) NOT NULL,
  details       JSONB,
  computed_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE trace.decision_read_log (
  log_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  caller_jwt_sub  TEXT NOT NULL,
  decision_id     UUID NOT NULL REFERENCES trace.decision(decision_id),
  read_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
  trace_id        UUID
);
```

---

## Phase B / C aggregates introduced by 2026-05-12 field-mapping triage

### `canonical.carrier_library_entry` (Phase B — new aggregate)

Per-(carrier × LOB × state) appointment and rater catalog. Sourced from `Carrier_Library__c`.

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
CREATE INDEX ON canonical.carrier_library_entry (lob, state);
```

### `canonical.mortgagee_ref` (Phase C — new aggregate)

Homeowners-policy-specific mortgagee details. Sourced from `Property__c` mortgagee fields + Policy mortgagee fields. One row per (policy, asset, mortgagee).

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

## Tier 2 strategy: normalize-over-JSONB (revised 2026-05-12)

Per user feedback 2026-05-12: prefer Postgres-native normalized tables over `ext JSONB` for Tier 2 fields wherever they have coherent semantics. Reasons:

- **Postgres strengths:** typed columns + B-tree indexes + FK integrity + query planner > JSONB GIN indexes for typical workloads.
- **Migration cost lower:** define the tables once now, not via multiple later JSONB-to-typed-column promotions.
- **Query simplicity:** `WHERE follow_up_due_date < now()` beats `WHERE (ext->>'follow_up_due_date')::date < now()`.
- **Schema discoverability:** `\d canonical.policy_followup` is self-documenting; JSONB schemas are implicit.
- **Source-fidelity preserved at L0:** the raw source mirror keeps everything verbatim; canonical is free to normalize.

**Reserve `ext JSONB` only for:** truly opaque source overflow (vendor-specific blobs we don't query), short-lived integration metadata, or genuine long-tail fields that may never matter.

### New normalized Tier 2 aggregates

#### `canonical.policy_followup` (replaces follow-up JSONB on canonical.policy)

```sql
CREATE TABLE canonical.policy_followup (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  followup_type     TEXT NOT NULL CHECK (followup_type IN ('new_business','cancellation','renewal','general','customer_service_survey','voicemail')),
  due_date          DATE,
  reason            TEXT,
  notes             TEXT,
  count             SMALLINT,
  task_id           TEXT,            -- external task system reference
  status            TEXT,
  resolved_at       TIMESTAMPTZ,

  metadata          JSONB DEFAULT '{}'::jsonb,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.policy_followup (policy_id, followup_type);
CREATE INDEX ON canonical.policy_followup (due_date) WHERE resolved_at IS NULL;
```

#### `canonical.policy_risk_tag` (replaces risk-tag multiselect picklists JSONB)

```sql
CREATE TABLE canonical.policy_risk_tag (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  tag_category      TEXT NOT NULL CHECK (tag_category IN (
    'carrier','claims','coverage','documents','engagement','payment','people','risk_profile'
  )),
  tag_value         TEXT NOT NULL,                     -- specific multi-select picklist value

  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.policy_risk_tag (policy_id, tag_category);
CREATE INDEX ON canonical.policy_risk_tag (tag_value);
```

#### `canonical.policy_discount` (replaces discount-tracking picklists JSONB)

```sql
CREATE TABLE canonical.policy_discount (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  discount_type     TEXT NOT NULL,                     -- 'central_alarm','defensive_driving','good_student','homeownership','wind_mitigation', etc.
  status            TEXT NOT NULL,                     -- 'applied','offered_declined','not_applicable','pending'
  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.policy_discount (policy_id, discount_type);
```

#### `canonical.policy_form_submission` (replaces forms-submitted JSONB)

```sql
CREATE TABLE canonical.policy_form_submission (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  form_type         TEXT NOT NULL,                     -- 'beneficiary','diligent_effort','fein_mc_dot','flood_rejection_acceptance','ifta_report','loss_run','mvr','nfip_policy','policy_binder','proof_of_prior','quote_proposal_signed','quote_proposal_submitted','signed_application','supplemental','terrorism','updated_requote'
  status            TEXT NOT NULL,                     -- 'submitted','pending','rejected','not_required'
  submitted_at      TIMESTAMPTZ,
  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.policy_form_submission (policy_id, form_type);
```

#### `canonical.policy_external_integration` (replaces vendor-integration JSONB)

```sql
CREATE TABLE canonical.policy_external_integration (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  policy_id         UUID NOT NULL REFERENCES canonical.policy(aggregate_id),
  vendor            TEXT NOT NULL CHECK (vendor IN ('briza','quoterush','ascend','briza_pre','quoteRush_lead')),
  external_id       TEXT,
  status            TEXT,
  is_synced         BOOLEAN NOT NULL DEFAULT false,
  is_patched        BOOLEAN,
  payload           JSONB,                             -- vendor-specific blob; this stays JSONB intentionally (vendor-specific shape)
  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.policy_external_integration (policy_id, vendor);
CREATE INDEX ON canonical.policy_external_integration (external_id);
```

#### `canonical.producer_compliance` (replaces producer-compliance picklists JSONB)

```sql
CREATE TABLE canonical.producer_compliance (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  producer_id       UUID NOT NULL REFERENCES canonical.producer(aggregate_id),
  check_type        TEXT NOT NULL CHECK (check_type IN (
    'felony_conviction','misdemeanor','military_offense','contract_ended_for_misconduct',
    'administrative_proceeding','bankruptcy_overdue_monies','lawsuit_fraud','delinquent_tax_obligation'
  )),
  status            TEXT NOT NULL,                     -- 'never','yes_disclosed','yes_undisclosed','unknown'
  details           TEXT,
  attested_at       TIMESTAMPTZ,
  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.producer_compliance (producer_id, check_type);
```

#### `canonical.producer_marketing` (replaces marketing/bio LongText/HTML JSONB)

```sql
CREATE TABLE canonical.producer_marketing (
  producer_id       UUID PRIMARY KEY REFERENCES canonical.producer(aggregate_id),
  bio_text          TEXT,                              -- Agent_Bio__c (HTML stripped to text)
  background_text   TEXT,                              -- Agent_background__c
  marketing_plan    TEXT,                              -- Agent_s_Business_Marketing_Plan__c
  target_market     TEXT,
  marketing_niche   TEXT,
  go_to_market_strategy TEXT[],                        -- MultiselectPicklist
  experience_summary TEXT,
  expertise         TEXT,
  approach          TEXT,
  professional_summary TEXT,
  work_experience   TEXT,
  certifications    TEXT,
  community_involvement TEXT,
  linkedin_url      TEXT,
  facebook_url      TEXT,
  resume_url        TEXT,
  social_media_handle TEXT,
  what_makes_great_agent TEXT,
  training_feedback_bootcamp TEXT,
  previous_systems_used TEXT,

  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

One row per producer (1:1). Splits marketing/bio narrative away from canonical.producer head row to keep that row narrow + read-fast.

#### `canonical.producer_onboarding_sop` (replaces HTML SOPs JSONB)

```sql
CREATE TABLE canonical.producer_onboarding_sop (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  producer_id       UUID NOT NULL REFERENCES canonical.producer(aggregate_id),
  sop_type          TEXT NOT NULL CHECK (sop_type IN (
    'login_setup','login_deletion','aor_sop','appointment_requirements','appointment_timeline',
    'appt_term_workflow','new_appt_workflow','additional_state_appt_workflow',
    'carrier_transfer_notes','introduction_guidelines','faq_new','faq_additional','faq_termination',
    'how_to_download_book_of_business','internal_contact_detail'
  )),
  content_html      TEXT,                              -- HTML preserved for RAG indexing + display
  effective_at      TIMESTAMPTZ NOT NULL,
  event_id          UUID NOT NULL,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON canonical.producer_onboarding_sop (producer_id, sop_type);
```

#### `canonical.account_lead_attribution` (UTM + lead source for accounts of any record type)

```sql
CREATE TABLE canonical.account_lead_attribution (
  account_id        UUID PRIMARY KEY REFERENCES canonical.account(aggregate_id),
  utm_source        TEXT,
  utm_medium        TEXT,
  utm_campaign      TEXT,
  utm_content       TEXT,
  utm_term          TEXT,
  ghl_source        TEXT,
  ghl_lead_stage    TEXT,
  ghl_link          TEXT,
  ghl_notes         TEXT,
  ghl_remarks       TEXT,
  lookup_source     TEXT,
  learn_about_source TEXT,
  referred_by       TEXT,
  funnel_entered_date DATE,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### `ext JSONB` retained only for genuine opaque overflow

After normalization, `ext JSONB` on canonical aggregates is reserved for:

- **Vendor-specific opaque payloads** that we don't query (e.g., raw `Carrier_Response__c` from `Quote__c` — variable-shape carrier response text). Cleanly fits the JSONB-when-shape-varies pattern.
- **Source-system audit metadata** (LastModifiedById chain, lock status, internal SF fields).
- **True long-tail picklists with no analytics value** that we want to keep for L0-parity but don't need typed.

The Tier 2 fields removed from `ext JSONB` in this revision (per the field-mapping docs):

- 12 Policy follow-up fields → `canonical.policy_followup`
- 9 Policy risk-tag fields → `canonical.policy_risk_tag`
- 10 Policy discount fields → `canonical.policy_discount`
- 16 Policy form-submission fields → `canonical.policy_form_submission`
- 6 Policy vendor-integration fields → `canonical.policy_external_integration`
- 15 Producer compliance picklists → `canonical.producer_compliance`
- 20 Producer marketing/bio fields → `canonical.producer_marketing`
- 15 Producer onboarding SOPs → `canonical.producer_onboarding_sop`
- 14 Account UTM/GHL/attribution fields → `canonical.account_lead_attribution`

**Net effect:** ~117 fields moved from JSONB to typed normalized tables. Postgres-native query/index/FK semantics throughout. Migration cost is paid once now, not amortized over many later promotions.

---

## Redundant fields — proposed merges (2026-05-12)

Fields with overlapping semantics across VRNA. Each pair/group resolves to a single canonical column.

### Policy
| Redundant pair | Canonical resolution |
|---|---|
| `Date_Bound__c` + `VRNA__Date_First_Written__c` | Keep `canonical.policy.bind_date`; source from `VRNA__Date_First_Written__c` (regulator-aligned); `Date_Bound__c` dropped |
| `Cancellation_Tag__c` (formula) + `Latest_Cancellation_Reason__c` (text) + `Cancellation_Tag_Priority__c` (formula) | Keep `canonical.policy.cancellation_tag` (canonical text); drop both formulas |
| `Renewal_Tag__c` + `Renewal_Stage__c` + `Renewal_Status_Priority__c` (all formulas) | Drop all; expose `canonical.policy.status` (already typed) for renewal stage queries |
| 3 test-user flags (`am_is_test_user`, `csr_is_test_user`, `producer_is_test_user` via nested lookup) | Collapsed into `canonical.policy.is_test_data` BOOLEAN |

### Account
| Redundant pair | Canonical resolution |
|---|---|
| `General_Liability__c` + `GeneralLiability__c` | Single `canonical.account.general_liability_amount` |
| `Phone` (std) + `VRNA__Preferred_Phone__c` + `Normalized_Phone__c` + `Normalized_Phone_Number__c` (formula) | Single `canonical.account.primary_phone` (E.164-normalized at projection time) |
| `BillingAddress` (std) + `Mailing_Address__c` (custom) + `Mailing_Address_Overnight__c` | Three canonical columns: `billing_address`, `mailing_address`, `mailing_address_overnight` — KEEP all three (they are semantically distinct) |
| `Type` (std picklist) + `RecordType.DeveloperName` + `Account_Type__c` (formula) + `Record_Type_Initial__c` | **`RecordType.DeveloperName` is the dispatcher** (per §1.3); drop the formula and `Type` (deprecated). `Record_Type_Initial__c` (first record type at creation) → `canonical.account.metadata->>'record_type_initial'` (Tier 3 lineage) |
| `NIPR_First_Name__c` + `FirstName` (std) | Use `NIPR_First_Name__c` for producer (NIPR-validated); `FirstName` for insured. Map to `identity.party.first_name` from whichever applies per RecordType. |
| `NIPR_Last_Name__c` + `LastName` (std) | Same as above |
| `NIPR_Middle_Name__c` + `MiddleName` (std) | Same as above |
| `Resident_State__c` + `State_of_Residence__c` | Pick `Resident_State__c` (NIPR-aligned); the other was a duplicate added during a SF customization; map both to `canonical.producer.resident_state` |
| `Customer_Service_Rep__c` + `CL_Customer_Service_Rep__c` + `Trucking_Customer_Service_Rep__c` | These are NOT redundant — they're per-LOB CSR assignments. Keep as 3 typed FK columns (csr / cl_csr / trucking_csr) — see field-mapping-vrna-account §2 |
| `VRNA__Primary_Producer__c` + `VRNA__Primary_EB_Producer__c` | Distinct: Primary producer vs Employee Benefits primary producer. Keep both as typed FKs |

### Property
| Redundant pair | Canonical resolution |
|---|---|
| `Property_State__c` + `State__c` | Single `canonical.asset.state` |
| `Property_Zip_Code__c` + `Property_Postal_Code__c` | Single `canonical.asset.zip` |
| `Property_County__c` + `County__c` | Single `canonical.asset.county` |
| `Swimming_Pool_Type__c` + `swimmingPoolIndicator__c` | Single `canonical.asset.swimming_pool_type` |
| `Number_of_Garages__c` + `Number_of_Garage_Spaces__c` | Distinct — keep both (# of garage structures vs # of cars they hold) |
| `Number_of_Stories__c` (picklist) + `NumberOfSteps__c` (number) | Distinct — keep both |

### Contact
| Redundant pair | Canonical resolution |
|---|---|
| 4 phone fields (`Phone`, `MobilePhone`, `HomePhone`, `OtherPhone`) | Single `identity.party.primary_phone` (most-recent / E.164-normalized) + `canonical.contact_role.alternate_phones JSONB` for the rest — exception case where JSONB is OK because semantics are "alternate phones, no fixed shape" |
| `Is_Account_And_Contact_Owner_Equal__c` (formula) | Drop — recompute on read |

### Identity formulas (drop, recompute)

All `Is_*__c|Checkbox(formula)` fields on Account/Policy/Contact:
`Is_Claimable__c`, `Is_Owned_By_Admin__c`, `Is_Owner_And_Producer_Equal__c`, `Is_Policy_Claimed__c`, `Is_Employee_Account_Visible__c`, `Is_New__c`, `Is_Account_And_Contact_Owner_Equal__c`, `Employee_Account_Visibility__c`, `User_CSR__c`

These are recomputable from canonical fields. Drop at projection time.

### Producer score formulas

All `*_Score__c|Number(formula)` and `*_score__c` on Account:
`BDR_Score__c`, `Business_owner_experience_Score__c`, `Experience_selling_P_C_score__c`, `Initial_Lead_Score__c`, `Liquid_Capital_Investment_Score__c`, `P_C_License_Score__c`, `Premium_per_month_score__c`, `Referral_partners_score__c`, `Sales_experience_score__c`, `Tech_savy_Score__c`, `Total_Score__c`, `Graduating_Score__c`, `More_work_experience__c`

Drop. If specific scores become Tier 1 later, recompute from canonical inputs and add a typed column.

### Total reduction from redundancy merges

~50 fields eliminated through merges + formula drops, on top of the ~135 Tier 4 drops already identified. **Final field-count impact:**

| Stage | Field count |
|---|---|
| Total VRNA custom fields enumerated | 779 |
| Tier 4 drop (initial triage) | ~135 |
| Redundancy merges (this section) | ~50 additional |
| **Net fields actually projected** | **~595** |
| Of which Tier 1 typed columns | ~390 |
| Of which Tier 2 normalized tables | ~117 |
| Of which Tier 2 ext JSONB (genuine overflow) | ~85 |
| Of which Tier 3 metadata JSONB | ~3 |

---

## Phase B–D aggregates — field catalog

DDL pattern identical to Phase A (bi-temporal + lineage + history table). Field summaries below.

### Phase B (M4–M6)

**`canonical.quote`** — `policy_id` FK (NULL until bound), `account_id`, `carrier_id`, `submitted_at`, `quoted_premium NUMERIC(14,2)`, `effective_date`, `expiration_date`, `lob`, `status TEXT` (`bound`/`quoted`/`failed`/`declined`), `failure_reason`, `aria_estimate_low/mid/high/confidence` (Flash Quote write-back), `ext JSONB`. Source: `policy.quotedCarriers[]` in `policy-submission/v1`.

**`canonical.endorsement`** — `policy_id` FK, `endorsement_number`, `endorsement_type`, `effective_date`, `premium_change NUMERIC(14,2)`, `requested_at`, `applied_at`, `requested_by_party_id`, `status` (`requested`/`approved`/`applied`/`rejected`), `payload JSONB`. Source: `VRNA__Change_Request_Endorsement__c`.

**`canonical.renewal`** (synthetic — ARIA-emitted) — `policy_id` FK, `renewal_window_start DATE`, `renewal_window_end DATE`, `propensity_score NUMERIC(5,4)`, `status` (`window_opened`/`in_progress`/`renewed`/`lapsed`/`cancelled`), `proposed_policy_id` FK, `decision_log_refs UUID[]`. No `source_system` (synthetic).

**`canonical.opportunity`** — `account_id` FK, `lead_id` FK (nullable), `assigned_producer_id`, `stage`, `expected_premium NUMERIC(14,2)`, `expected_close_date DATE`, `lob`, `discriminator TEXT` (`marketplace`/`binder`). Unified shape across AH `Opportunity` (marketplace) and SF `Opportunity` (binder).

**`canonical.pipeline_stage_transition`** — `opportunity_id` FK, `from_stage`, `to_stage`, `transitioned_by_party_id`, `transitioned_at`. Append-only (no version; each row is an event).

### Phase C (M7–M9)

**`canonical.quote_request`** — marketplace submission view. `account_id`, `assigned_producer_id`, `requested_lob`, `quoted_carriers UUID[]`, `submitted_at`, `status`, `payload JSONB`.

**`canonical.cancellation`** (synthetic) — `policy_id` FK, `cancellation_type` (`flat`/`pro_rata`/`short_rate`), `effective_date`, `reason_code`, `reason_text`, `refund_amount NUMERIC(14,2)`, `initiated_by_party_id`, `initiated_at`.

**`canonical.payment`** — `account_id` FK, `policy_id` FK, `payment_type` (`agency_bill`/`direct_bill`/`refund`), `amount NUMERIC(14,2)`, `paid_at`, `payment_method`, `gateway_ref`, `status` (`collected`/`failed`/`refunded`).

**`canonical.subscription`** — agency's subscription to AgencyHeight (distinct from policy premium). `agency_id` FK, `plan_tier`, `seats`, `billing_period_start`, `billing_period_end`, `amount NUMERIC(14,2)`, `status`.

**`canonical.asset`** — discriminator-based. `aggregate_id`, `account_id` FK, `asset_type TEXT CHECK ('vehicle','dwelling')`, vehicle fields (`vin`, `year`, `make`, `model`, `vehicle_class`, `gvwr NUMERIC`), dwelling fields (`address_line1`, `city`, `state`, `zip`, `year_built`, `construction_type`, `square_feet`, `num_stories`), shared `attributes JSONB`.

**`canonical.driver`** (sub-projection of `party`) — `renegade_party_id` FK, `license_number TEXT` (pgcrypto), `license_state VARCHAR(2)`, `license_class TEXT` (CDL for trucking), `dob DATE`, `relationship_to_insured TEXT`.

**`canonical.coverage`** — `policy_id` FK, `coverage_type TEXT`, `limit_amount NUMERIC(14,2)`, `deductible NUMERIC(14,2)`, `premium_allocation NUMERIC(14,2)`, `is_optional BOOLEAN`, `ext JSONB`. Source: `VRNA__Coverage__c`.

**`canonical.communication`** — `from_party_id`, `to_party_id`, `channel` (`email`/`sms`/`voice`), `direction` (`inbound`/`outbound`), `subject`, `body_ref` (S3 URI; body not stored inline), `sent_at`, `delivered_at`, `opened_at`, `replied_at`, `agent_id`.

**`canonical.document_ref`** (references, not contents) — `account_id` / `policy_id` FK, `document_type` (`declarations`/`id_card`/`loss_run`/`esign_package`/`application`), `storage_uri TEXT`, `mime_type`, `byte_size`, `parsed_at`, `parse_status`.

### Phase D (M10–M12)

**`canonical.commission`** — `policy_id` FK, `producer_id` FK, `statement_id`, `period_start DATE`, `period_end DATE`, `gross_premium NUMERIC(14,2)`, `commission_rate NUMERIC(5,4)`, `commission_amount NUMERIC(14,2)`, `split_pct NUMERIC(5,4)`, `paid_at`, `status` (`accrued`/`paid`/`reversed`). Source: `VRNA__Producer_Sub_Producer_Commission_Rate__c`.

**`canonical.claim`** (greenfield) — `policy_id` FK, `claim_number`, `claim_type`, `date_of_loss DATE`, `reported_at`, `amount_reserved NUMERIC(14,2)`, `amount_paid NUMERIC(14,2)`, `status` (`open`/`in_review`/`paid`/`closed`/`denied`), `claimant_party_id`, `narrative_ref TEXT` (S3; full narrative not stored inline due to PII). Source: `VRNA__Claims__c`.

### Subordinate wire-schema entities (Q9 — first-class table vs JSONB)

Open question per master plan Q9. Working assumption: separate tables for queryable entities, JSONB on `policy.ext` for the rest.

- **`canonical.business`** (commercial-only) — `account_id` FK, `fein`, `naics`, `entity_type`, `years_in_business` — OR fold into `account.business_attrs JSONB` for `account_kind='commercial'`.
- **`canonical.location`** (multi-location: BOP, commercial_property, trucking) — `policy_id` FK, `address_*`, `building_limit NUMERIC(14,2)`, `occupancy_class`, `attributes JSONB`.
- **`canonical.beneficiary`** (life-only) — `policy_id` FK, `party_id` FK, `percentage NUMERIC(5,2)`, `relationship`, `is_primary BOOLEAN`. Constraint: percentages sum to 100 per policy.
- **`canonical.mortgagee_ref`** (homeowners-only) — `policy_id` FK, `mortgagee_party_id`, `loan_number`, `payment_method`.
- **`canonical.trucking_operations`** — `policy_id` FK, `dot_number`, `mc_number`, `fleet_size`, `commodities TEXT[]`, `radius_of_operation`.
- **`canonical.general_liability_profile`** — `policy_id` FK, `gross_revenue`, `square_feet`, `num_employees`, `operations_description`.
- **`canonical.workers_comp_classification`** — `policy_id` FK, `(ncci_code, payroll_amount, classification_description)` rows.
- **`canonical.umbrella_underlying`** (join table) — `umbrella_policy_id` FK, `underlying_policy_id` FK.

---

## Relationship diagram

All tables below are schema-qualified to make the diagram unambiguous.

```
                          identity.party
                                ▲
                                │
       ┌────────────────────────┼────────────────────────┐
       │                        │                        │
canonical.agency  ◄─── canonical.account ───►  canonical.producer
       ▲                        ▲                        ▲
       │                        │                        │
       │                 canonical.lead                  │
       │                        │                        │
       │                        ▼                        │
       │              canonical.opportunity              │
       │                        │                        │
       │                        ▼                        │
       └─────────────►  canonical.policy ◄───────────────┘
                                │
       ┌────────────────────────┼────────────────────────┐
       ▼                        ▼                        ▼
canonical.quote      canonical.endorsement       canonical.coverage
       ▼                        ▼                        ▼
canonical.quote_request   canonical.renewal       canonical.asset
       ▼                        ▼              (vehicle/dwelling)
canonical.cancellation   canonical.commission           ▼
                                                  canonical.claim
                                ▼
                         canonical.payment


  trace.decision ────► trace.action_proposal ────► trace.action_outcome
                              │
                              └────► trace.eval_run
```

---

## Phase summary

Revised 2026-05-12 after field-mapping triage + normalization-over-JSONB pivot.

| Phase | Aggregates added | Cumulative tables (incl. `_history`) |
|---|---|---|
| Phase A | identity (4) + canonical.{party, agency, producer, account, policy, lead, carrier, contact_role} + operational (5) + trace (5) + normalized Tier 2: canonical.{policy_followup, policy_risk_tag, policy_discount, policy_form_submission, policy_external_integration, account_lead_attribution} | ~38 |
| Phase B | + canonical.{quote, endorsement, renewal, opportunity, pipeline_stage_transition, carrier_library_entry, producer_compliance, producer_marketing, producer_onboarding_sop} | ~57 |
| Phase C | + canonical.{quote_request, cancellation, payment, subscription, asset, driver, coverage, communication, document_ref, mortgagee_ref} + wire-schema subordinates | ~85 |
| Phase D | + canonical.{commission, claim, audit_event} | ~91 |

Plus matviews under `read` schema (extended from today's 6 ARIA matviews).

**Aggregate count revised upward** due to normalization-over-JSONB choice — what was previously absorbed into `ext JSONB` on parent aggregates is now first-class tables (followup, risk_tag, discount, form_submission, integration, compliance, marketing, sop). Each gets its own FKs, indexes, and history table. Migration is paid once upfront; queries become Postgres-native joins rather than JSONB extraction.

---

## Field-mapping deliverables (per-source-object)

The DDL above defines **structure**. Per-field mapping decisions (which source field becomes a Tier 1 typed column vs Tier 2 `ext JSONB` vs Tier 3 `metadata JSONB` vs Tier 4 drop) live in companion docs, one per source object — see [[services/plans/aria-as-brain/canonical-vs-aria-vs-salesforce-evaluation#9. Field-mapping scale — what's been triaged vs what's pending|evaluation §9]] for the methodology.

Concrete counts (VRNA, from SFDX field-file inventory 2026-05-12):

| Source object | Custom field count | Currently mapped in ARIA | Gap |
|---|---|---|---|
| `VRNA__Policy__c` | 255 | 45 (POLICY_FIELDS) | ~210 untriaged |
| `Account` | 310 | ~0 (only nested lookups) | ~310 untriaged |
| `Contact` | 25 | partial | small gap |
| `VRNA__Change_Request_Endorsement__c` | 21 | 7 | small gap |
| Vehicle / Driver / Coverage / Claim / Commission | small per object | mostly mapped | minimal |

**Phase A constraint:** Tier 1 column set for `canonical.policy` and `canonical.account` must be ratified before the SF CDC bridge writes its first event. Tier 2/3 fields can be added via additive ALTER as field-mapping docs land per object.

## PCH (Policy Change History) ingestion

VRNA has three independent change-history surfaces. Mapping to canonical:

| Source | Maps to |
|---|---|
| **SF Field History Tracking** on `VRNA__Policy__c` (`VRNA__Policy__History`) | Version increments on `canonical.policy_history` for tracked Tier 1 fields. SF limit: max 20 fields tracked per object — audit which 20 in production. |
| **SF Field History Tracking** on `Account` (`AccountHistory`) | Version increments on `canonical.account_history` / `canonical.producer_history` / `canonical.party_history` depending on Account RecordType (see §1.3 dispatcher in evaluation doc) |
| **Custom audit objects** — `Compliance_Audit__c`, `Finance_Audit__c`, `Payment_Confirmation_History__c` | New `canonical.audit_event` aggregate with `audit_type` discriminator (recommended), OR per-domain aggregates. Eng meeting decides. |
| **`VRNA__Change_Request_Endorsement__c`** | Already maps to `canonical.endorsement` aggregate (Phase B) — not "history" per se but a change-request event series. |

**Ingestion path for SF Field History Tracking:**

```sql
-- Hypothetical canonical.audit_event for custom audit objects
CREATE TABLE canonical.audit_event (
  aggregate_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  version           BIGINT NOT NULL DEFAULT 1,
  effective_at      TIMESTAMPTZ NOT NULL,
  known_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
  known_until       TIMESTAMPTZ,
  source_system     TEXT NOT NULL,
  source_id         TEXT NOT NULL,
  event_id          UUID NOT NULL,

  audit_type        TEXT NOT NULL CHECK (audit_type IN ('compliance','finance','payment_confirmation','field_history')),
  target_aggregate_id   UUID,                -- canonical_id of audited record
  target_aggregate_type TEXT,                -- 'policy','account','producer',...
  actor_party_id    UUID,                    -- who initiated the change
  field_name        TEXT,                    -- for field_history type only
  old_value         TEXT,                    -- for field_history type only
  new_value         TEXT,                    -- for field_history type only
  payload           JSONB,                   -- domain-specific audit details
  occurred_at       TIMESTAMPTZ NOT NULL,

  metadata          JSONB DEFAULT '{}'::jsonb,
  deleted_at        TIMESTAMPTZ,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON canonical.audit_event (target_aggregate_id, occurred_at);
CREATE INDEX ON canonical.audit_event (audit_type, occurred_at);
CREATE INDEX ON canonical.audit_event (actor_party_id);
```

**ADR-013 hot-set interaction:** Field-change events are NOT in the Phase A or Phase B hot-set (which is status changes + child-entity changes + identity events). Field-history flows via the 5-minute Bulk API long-tail path. Acceptable for analytical history; revisit at Gate G2 if any agent needs sub-minute field-change reactions.

## Open design questions (mostly Q9 from master plan)

1. **Aggregate decomposition strategy** — which wire-schema entities become first-class aggregates vs JSONB columns on parent. Spelled out per-entity above; ratify in engineering meeting.
2. **`account.fein` vs separate `business`** — commercial customer business attrs as columns or JSONB or own table.
3. **`driver` as separate table vs party sub-type** — driver IS a person; per `source-of-authority.md` recommendation, model as person sub-type but keep license fields in a dedicated table.
4. **History table population** — synchronous insert in projector vs trigger-based. Recommend explicit insert in projector for transparency.
5. **`commission_split` on `policy` vs `commission`** — denormalize for fast read or normalize for write integrity. Recommend both (denorm head + full commission table for Phase D analytics).
6. **Bi-temporal column population semantics** — `effective_at` from source-event timestamp vs from the field's domain timestamp (e.g., policy bind date). Convention: `effective_at` = the moment the FACT became true; for policy bind, that's bind_date; for status changes, that's the SF SystemModstamp.
7. **`policy.status` enum vs free-text + `status_enum`** — Phase A leans typed enum; if SF adds new picklist values, additive ALTER. JSONB fallback for unknowns.

---

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/canonical-vs-aria-vs-salesforce-evaluation]] — gap analysis vs current systems
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — hot-set + ingestion
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — GraphQL + SSE + MCP
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]] — trace schema rationale
- [[renegade_roadmap/zero-touch/identity-resolution]] — `identity` schema DDL
- [[renegade_roadmap/zero-touch/source-of-authority]] — per-aggregate ownership
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — event envelope + taxonomy
