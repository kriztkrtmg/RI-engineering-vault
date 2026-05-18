---
title: ARIA-as-Brain — Wire Schemas
owner: parakram
updated: 2026-05-18
---

# Wire Schemas

The service-to-service contract. Three JSON Schemas, governed centrally, registered in AWS Glue.

## The three wires

| Wire | Status | Scope | Carries |
|---|---|---|---|
| `policy-submission/v1` | live (existing) | New business / quote / bind across 10 LOBs | `submission` + `account` + `contacts[]` + `business?` + `policies[]` (per-LOB nested entities) + `quotedCarriers[]` |
| `endorsement-event/v1` | greenfield (Phase A commit) | Post-bind policy changes (mid-term endorsements) | endorsement state + lifecycle transition + policy delta |
| `claim-event/v1` | greenfield (Phase A commit, FNOL-only) | First Notice of Loss + minimal lifecycle | claim metadata + loss details + `phase12_placeholder` for future expansion |

**No fourth wire schema without an explicit decision.** Adding one requires:
- Threshold: corresponding canonical event has external consumers (vendors, partners, integrators) who need a stable, well-typed contract beyond what raw canonical Kafka events provide.
- Internal-only consumers do not justify a wire schema.

Everything else (cancellation, renewal, payment, commission, activity, communication) flows as canonical Kafka events per `canonical-events-v0.md` — not as wire schemas.

## Governance

### Authoring and storage

- All wire schemas live in `aria/libs/renegade-domain/schemas/` (monorepo per ADR-022):
  - `aria/libs/renegade-domain/schemas/policy-submission/v1.json`
  - `aria/libs/renegade-domain/schemas/endorsement-event/v1.json`
  - `aria/libs/renegade-domain/schemas/claim-event/v1.json`
- **JSON Schema Draft 2020-12** is the authoring format.
- Generated client artifacts (JVM Maven, TypeScript npm, Go module, Python PyPI) live at `aria/libs/renegade-domain/clients/`. CI generates and publishes on every merge to `main` from a `paths-filter`-triggered job watching `libs/renegade-domain/**`.
- Publication targets per-language per-consumer (internal Maven for JVM; npm public/private; PyPI for Prixa; Go module via GOPRIVATE). Decided at first-publish time.
- Schemas owned by Renegade core engineering (architectural authority per ADR-007 P7). Vendors propose; cannot decide. CODEOWNERS entry for `libs/renegade-domain/` enforces core-eng review.

### Registration

- Every published wire schema is registered to **AWS Glue Schema Registry** in the AWS account that hosts MSK (`108362741642`, us-east-1).
- Registry naming convention: `renegade-{wire-family}-v{N}`:
  - `renegade-policy-submission-v1`
  - `renegade-endorsement-event-v1`
  - `renegade-claim-event-v1`
- Glue compatibility mode: **`BACKWARD`** (new schema can read old data). Forces additive-only changes within a version.

### Versioning policy

| Change class | Examples | Rule |
|---|---|---|
| **Additive** | new optional field; new optional enum value; new optional nested object | Same version. Schema in Glue updates in place under `BACKWARD` compatibility. No ADR required. |
| **Breaking** | removed field; renamed field; required-field added; type change on existing field; enum value removed | New version (`vN+1`). Both versions co-published for a **dual-publish window**. Requires decisions.md update + consumer impact doc. |

**Dual-publish window**: **minimum 6 months** for any breaking change. The owning team:
1. Publishes `vN+1` schema; Glue registers as new entry.
2. Updates producers to emit `vN+1` alongside `vN` (dual-publish).
3. Notifies all known consumers (catalogued in `CONSUMERS.md` per wire family).
4. Tracks consumer migration until all acknowledge.
5. At end of 6-month window — or when all consumers have migrated, whichever is later — producer drops `vN` emission. Glue retains `vN` schema for historical replay.

### Consumer registry

Each wire family's directory carries `CONSUMERS.md`:

```
aria/libs/renegade-domain/schemas/policy-submission/
├── v1.json
└── CONSUMERS.md
```

Format:
```markdown
# Consumers of policy-submission/v1

| Service / Agent | Owner team | Last confirmed migration version | Status |
|---|---|---|---|
| Kaleidoscope | core-eng | v1 | current |
| Phoenix | core-eng | v1 | current |
| AH-Platform | ah-platform | v1 | current |
| Prixa Renewal Agent (Phase B) | prixa via core-eng | n/a | not yet integrated |
```

`policy-submission/v1` retroactively gets a CONSUMERS.md as Phase 0 task P0-020.

## `policy-submission/v1` (existing)

Already live. Carries new-business submission across 10 LOBs:

- personal_auto
- homeowners
- life
- commercial_auto
- bop
- workers_compensation
- umbrella
- general_liability
- commercial_property
- trucking

Top-level shape:
```json
{
  "submission": { ... },          // envelope: source, agent_code, channel, submittedAt
  "account": { ... },             // discriminator: individual / commercial
  "contacts": [ ... ],
  "business": { ... },            // commercial only; folded into canonical.account per ADR-021
  "policies": [
    {
      "lineOfBusiness": "personal_auto",
      "drivers": [...],
      "vehicles": [...],
      "coverages": [...],
      "quotedCarriers": [...]
    }
  ]
}
```

Per-LOB nested entities (drivers, vehicles, property, locations, coverages, beneficiaries, etc.) — see the published schema for the full definition.

Migration to `aria/libs/renegade-domain/`: Phase 0 task P0-020.

## `endorsement-event/v1` (greenfield, Phase A commit)

Carries post-bind policy changes — mid-term endorsements. Single `canonical.endorsement` with `lifecycle_state` discriminator.

**Enum values locked 2026-05-18** after P0-010/012/013 SF describes — see [[services/plans/aria-as-brain/engineering/field-mappings/p0-describes-2026-05-18|field-mappings/p0-describes-2026-05-18.md]].

Important: `VRNA__Change_Request_Endorsement__c` in SF is a multi-purpose change-request table. The projector filters rows to `Type IN ('Endorsement', 'Change Request', 'Audit', 'Reinstatement')` for this wire. Cancellation / Non-Renewal flow as separate canonical Kafka events.

Top-level shape:
```json
{
  "endorsement_id": "uuid",
  "endorsement_number_display": "string",       // SF "Policy Change #" Name field
  "policy_id": "uuid",
  "submitted_at": "2026-08-15T14:32:01Z",       // = SF CreatedDate
  "lifecycle_state": "applied",                  // requested | applied
  "requested_change_type": "policy_change",     // policy_change | audit | reinstatement
  "requested_change_payload": {
    "description": "string"                      // SF VRNA__Description__c
  },
  "affected_lobs": ["personal_auto"],            // from SF VRNA__Policy_Types_Affected__c multipicklist
  "premium_delta": 124.50,                       // SF VRNA__Premium_Amount__c
  "post_endorsement_annualized_premium": 1450.00,// SF VRNA__Endorsement_Annualized_Premium__c
  "effective_date": "2026-08-20",                // SF VRNA__Endorsement_Effective_Date__c
  "applied_at": "2026-08-16T09:12:00Z",          // = SF LastModifiedDate when state=applied; else null
  "applied_by": "user_id_string",                // = SF LastModifiedById; null when state=requested
  "fees": {
    "agency_commission_amount": 12.45,
    "agency_commission_percent": 0.10,
    "agency_fee": 0,
    "carrier_fee": 0,
    "surplus_lines_tax": 0,
    "stamping_fee": 0,
    "state_municipal_tax": 0
  },
  "wholesaler_id": "renegade",                   // dual-wholesaler per pilot-scope
  "agency_id": "uuid",
  "trace_id": "X-Ray-segment-id"
}
```

**Lifecycle state mapping from SF:**

| SF `VRNA__Status__c` | wire `lifecycle_state` |
|---|---|
| `Started` | `requested` |
| `Finished` | `applied` |
| `Completed by System` | `applied` |

No `approved`/`declined` states exist in VRNA today. If carrier-API gating surfaces them later, expand the enum in a follow-up wire-schema version (dual-publish per ADR-018).

**Requested change type mapping from SF:**

| SF `VRNA__Type__c` | wire `requested_change_type` | Projected? |
|---|---|---|
| `Endorsement` | `policy_change` | yes |
| `Change Request` | `policy_change` | yes |
| `Audit` | `audit` | yes |
| `Reinstatement` | `reinstatement` | yes |
| `Cancellation` | — | no — canonical event `policy.cancellation_requested.v1` |
| `Non-Renewal` | — | no — canonical event `policy.non_renewal_requested.v1` |
| `Other` | — | no — discarded |

## `claim-event/v1` (greenfield, Phase A commit, FNOL-only)

Carries First Notice of Loss + minimal lifecycle. **FNOL-only scope** for Phase A; full claim lifecycle is Phase 12 (M12 design).

**Enum values locked 2026-05-18** after P0-010 SF describe — see [[services/plans/aria-as-brain/engineering/field-mappings/p0-describes-2026-05-18|field-mappings/p0-describes-2026-05-18.md]].

Top-level shape:
```json
{
  "claim_id": "uuid",
  "claim_number": "string",                       // SF VRNA__Claim_Number__c
  "policy_id": "uuid",
  "loss_date": "2026-08-10",                      // SF VRNA__Date_of_Loss__c
  "reported_at": "2026-08-15T14:32:01Z",          // SF CreatedDate (system-recorded; richer than VRNA__Date_Reported__c which is date-only)
  "loss_type": "auto",                            // auto | property | liability | work_comp | other
  "loss_cause_code": "string?",                   // SF VRNA__Loss_Cause_Code__c — finer-grained than loss_type
  "loss_description": "string",                   // SF VRNA__Description__c
  "damage_description": "string?",                // SF VRNA__Damage_Description__c
  "preliminary_amount_reserved": 5000,            // SF VRNA__Reserve__c
  "preliminary_amount_paid": 0,                   // SF VRNA__Total_Amount_Paid__c
  "lifecycle_state": "fnol_filed",                // Phase A: only fnol_filed
  "wholesaler_id": "renegade",
  "agency_id": "uuid",
  "trace_id": "X-Ray-segment-id",
  "phase12_placeholder": {
    "comment": "Full claim lifecycle (assigned, investigated, settled, closed, reopened) reserved for Phase 12. Phase A is FNOL-only.",
    "reserved_for_phase12": true,
    "sf_lifecycle_status": "First_Report",        // raw SF VRNA__Status__c (First_Report | Open | Closed | Closed No Pay | Withdrawn)
    "preliminary_amount_paid_to_date": 0,         // SF VRNA__Paid__c
    "probable_incurred": 0,                       // SF VRNA__Probable_Incurred_Amount__c
    "loss_adjustment_expense": 0,                 // SF VRNA__LAE__c
    "is_catastrophe": false,                      // SF VRNA__Catastrophe_Loss_Indicator__c
    "is_litigation": false,                       // SF VRNA__Litigation_Indicator__c
    "is_total_loss": false,                       // SF VRNA__Total_Loss_Indicator__c
    "adjuster_name": "string?",                   // SF VRNA__Adjuster__c — PII-redact before write
    "adjuster_email": "string?",                  // SF VRNA__Adjuster_s_Email__c — PII-redact
    "adjuster_phone": "string?"                   // SF VRNA__Adjuster_s_Phone__c — PII-redact
  }
}
```

**Loss type mapping from SF `VRNA__Claim_Type__c`:**

| SF value | wire `loss_type` |
|---|---|
| `Auto` | `auto` |
| `Property` | `property` |
| `Liability` | `liability` |
| `Work Comp` | `work_comp` |
| (null) | `other` |

**Lifecycle state for Phase A:** Phase A wire emits `lifecycle_state = "fnol_filed"` for every claim regardless of SF status. The raw SF status is preserved in `phase12_placeholder.sf_lifecycle_status` so Phase 12 can promote full lifecycle (`open` / `closed` / `closed_no_pay` / `withdrawn`) without a wire-schema breaking change.

## Wire schema vs canonical event

| Use canonical event (Kafka topic) when… | Use wire schema (this family) when… |
|---|---|---|
| Consumer is internal Renegade infra (projector, eval harness, archive) | Consumer is external (vendor agents like Prixa, partner integrations, ARIA's GraphQL recomposition for service-to-service compatibility) |
| Shape is simple, atomic, single-aggregate | Shape is a bundled multi-aggregate transactional payload, OR a high-stakes lifecycle event with regulatory exposure |
| Stable enough that schema drift can be tolerated with envelope-level metadata | Stable contract is required; consumers code against the JSON Schema directly |

Wire schemas are a **superset** of canonical events for high-stakes flows: every wire schema's payload structure corresponds to one or more canonical events, but with a published, versioned, code-generated client surface.

## Phase A acceptance for wire-schema work

1. `aria/libs/renegade-domain/` module scaffolded with directory structure (P0-019).
2. `policy-submission/v1` moved into the module (P0-020).
3. `endorsement-event/v1` schema finalized (post P0-012/013), committed.
4. `claim-event/v1` schema finalized (post P0-010), committed.
5. All 3 schemas registered in AWS Glue Schema Registry.
6. Generated clients for at least JVM + TS + Python published.
7. `CONSUMERS.md` files created for all 3 wires.

## References

- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md §Aggregate decomposition]]
- [[services/plans/aria-as-brain/engineering/ingestion|ingestion.md]] — how events flow
- [[services/plans/aria-as-brain/engineering/backlog|backlog.md §Wire schema work]]
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md §Schema decisions]]
