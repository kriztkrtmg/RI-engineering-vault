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

Carries post-bind policy changes — mid-term endorsements. Per ADR-019 (decomposition: single `canonical.endorsement` with `lifecycle_state ENUM`).

Top-level shape (draft, to be finalized after P0-012/013 SF describes):
```json
{
  "endorsement_id": "uuid",
  "policy_id": "uuid",
  "submitted_at": "2026-08-15T14:32:01Z",
  "lifecycle_state": "applied",      // requested | approved | applied | declined
  "requested_change_type": "vehicle_add",   // enum
  "requested_change_payload": { ... },       // shape varies by change_type
  "premium_delta": 124.50,
  "effective_date": "2026-08-20",
  "approved_by": "user_id",
  "approved_at": "2026-08-16T09:11:00Z",
  "applied_at": "2026-08-16T09:12:00Z",
  "declined_reason": null,
  "wholesaler_id": "renegade",       // dual-wholesaler per ADR-021
  "agency_id": "uuid",
  "trace_id": "X-Ray-segment-id"
}
```

Open: `requested_change_type` enum needs SF picklist values from `VRNA__Change_Request_Endorsement__c` — P0-012/013.

## `claim-event/v1` (greenfield, Phase A commit, FNOL-only)

Carries First Notice of Loss + minimal lifecycle. **FNOL-only scope** for Phase A; full claim lifecycle is Phase 12 (M12 design).

Top-level shape:
```json
{
  "claim_id": "uuid",
  "policy_id": "uuid",
  "loss_date": "2026-08-10",
  "reported_at": "2026-08-15T14:32:01Z",
  "reported_by": {
    "kind": "insured | producer | adjuster | other",
    "contact_id": "uuid?",
    "name": "string?",
    "phone": "string?",
    "email": "string?"
  },
  "loss_type": "collision",          // SF picklist; full enum TBD via P0-010
  "loss_description": "string",
  "preliminary_amount_reserved": 5000,
  "preliminary_amount_paid": 0,
  "lifecycle_state": "fnol_filed",   // fnol_filed (Phase A only; later: assigned, investigated, closed)
  "wholesaler_id": "renegade",
  "agency_id": "uuid",
  "trace_id": "X-Ray-segment-id",
  "phase12_placeholder": {
    "comment": "Full claim lifecycle (assigned, investigated, settled, closed, reopened) reserved for Phase 12. Phase A is FNOL-only.",
    "reserved_for_phase12": true
  }
}
```

Open: `loss_type` enum needs SF describe on `VRNA__Claims__c` — P0-010.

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
