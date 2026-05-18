---
title: ADR-019 endorsement-event/v1 wire schema
status: proposed
date: 2026-05-17
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, wire-schema, endorsement, canonical, policy]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
governance: "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
---

# ADR-019: `endorsement-event/v1` wire schema

## Context

The hybrid wire-schema family (ADR-011 charter decision 4; governance in [[adrs/aria-as-brain/adr-018-wire-schema-family|ADR-018]]) commits to publishing a wire schema for post-bind policy changes. This ADR defines `endorsement-event/v1`.

The Salesforce source of record is `VRNA__Change_Request_Endorsement__c` (1,040 records in production). Existing ARIA field mapping is at `/Users/parakram/projects/github/aria/services/embedding-pipeline/field_mapping.py` lines 474–487:

| ARIA field name | SF API field |
|---|---|
| `id` | `Id` |
| `policy_id` | `VRNA__Policy__c` |
| `endorsement_number` | `Name` (no dedicated number field exists) |
| `effective_date` | `VRNA__Endorsement_Effective_Date__c` |
| `premium_change` | `VRNA__Premium_Amount__c` |
| `description` | `VRNA__Description__c` |
| `status` | `VRNA__Status__c` (picklist; live values pending describe) |

`policy.endorsement_applied` is in the Phase A hot-set per [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]] (locked 2026-05-11). The wire schema wraps the full lifecycle, not just the applied terminal state, so the same shape can be embedded in events fired at other states.

## Decision

**Publish `endorsement-event/v1` as a JSON Schema in the `renegade-domain` repo's `schemas/endorsement-event/v1.json`** with the following shape:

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

### Lifecycle state machine

```
requested → approved → applied
        \
         → declined
```

- `requested`: change request created (typically AM, producer, or insured-portal action).
- `approved`: underwriter or agent decision; intermediate state, may be skipped for low-stakes auto-approve cases.
- `applied`: carrier confirms the change is in force. Premium and coverage are updated on the policy.
- `declined`: terminal alternative state.

### Relationship to canonical events

The same wire shape is the **`payload` field** in two distinct canonical events:

| Canonical event | Triggered when | Wire `lifecycle_state` |
|---|---|---|
| `policy.endorsement.requested.v1` | Change request created | `requested` |
| `policy.endorsement_applied.v1` | Carrier confirms change applied | `applied` |

The `lifecycle_state` discriminator tells consumers which state they are observing. Consumers handle the lifecycle by aggregating events for the same `endorsement_id`.

The Phase A hot-set CDC event `policy.endorsement_applied` (ADR-013) fires from `VRNA__Change_Request_Endorsement__c` status transitions to `applied`. The `requested` event is Phase B; until then, the projector backfills from Bulk pulls.

### Canonical aggregate

The corresponding canonical aggregate is `canonical.endorsement` per the three-wire implementation plan:

- **Single table with `lifecycle_state ENUM` discriminator** — not separate `endorsement_request` / `endorsement_applied` tables.
- Rationale: endorsements have continuous identity across states; querying the full history of a single endorsement requires the row sequence in one table.
- History via `canonical.endorsement_history` with `UNIQUE(aggregate_id, version)`.

### Bi-temporal semantics

- `effective_at` = `effective_date` (when the change takes effect on the policy)
- `known_at` per state:
  - For `requested` row: `requested_at` (when ARIA learned the request was filed)
  - For `applied` row: `applied_at` (when ARIA learned the carrier confirmed)
- This pairing means time-travel queries can answer both "what did the policy look like before the endorsement?" and "what did we know about this endorsement on date X?"

## Rationale

- **Single state-machine table**: endorsements are one logical entity moving through states. Splitting into separate tables would require UNIONs for every history query and would not match the actual SF schema where one record's `VRNA__Status__c` transitions in place.
- **JSON Schema in `renegade-domain`**: matches the governance ADR-018; published and Glue-registered as `renegade-endorsement-event-v1`.
- **Embedded same wire shape in two canonical events**: vendor agents code against one type, not two. The discriminator carries the state info.
- **`coverages_affected[]` array with `before`/`after`**: enables coverage-gap detection and what-changed analytics without re-querying source records. Future Endorsement Agent uses this directly.
- **`source_sf_id` retained**: enables traceability from canonical store back to SF; useful for audit, RCA, and any future migration to a non-SF SoR.

## Consequences

- **Phase A**: schema authored, committed to `renegade-domain`, registered in Glue. Projector implementation for `canonical.endorsement` is Phase B (M4) but the schema landing in Phase A unblocks consumer prep.
- **Phase B**: `canonical.endorsement` populated by Phase A hot-set CDC. GraphQL `Endorsement` type queryable. SSE delivers `policy.endorsement.requested.v1` and `policy.endorsement_applied.v1` to subscribed agents.
- **Risk: SF status picklist values not yet confirmed**. The four-state `lifecycle_state` enum is a normalized mapping from VRNA values. Until `make sf-describe VRNA__Change_Request_Endorsement__c` runs in production org, the mapping table cannot be locked. Pre-flight blocker for Phase A schema publish.
- **Risk: `change_type` is free-text** in the wire today. A future ADR may enumerate accepted change types (vehicle_add, vehicle_remove, coverage_change, address_change, etc.) for analytics; for v1 it's a string with consumer-side parsing.
- **Risk: `coverages_affected` may not be populable from SF today**. If `VRNA__Change_Request_Endorsement__c` does not carry per-coverage deltas, this field is empty in v1; populated in v2 when an Endorsement Agent produces structured diffs.

## Implementation

| Phase | Action |
|---|---|
| Pre-flight | Run `make sf-describe VRNA__Change_Request_Endorsement__c`. Capture live `VRNA__Status__c` picklist values. Map them to the four `lifecycle_state` enum values. |
| Phase A (M3) | Commit `schemas/endorsement-event/v1.json` to `renegade-domain`. Register in Glue. Publish generated clients. Populate `CONSUMERS.md`. |
| Phase A (M3) | Land `canonical.endorsement` table schema (DDL). Lands empty; projector lands Phase B. |
| Phase B (M4) | Projector handler for `policy.endorsement_applied` CDC events. 100+ endorsements project into `canonical.endorsement`. |
| Phase B (M5) | GraphQL `Endorsement` type queryable; SSE delivers events to subscribed agents. |
| Phase B (M6) | Full lifecycle states represented in `canonical.endorsement` across the live book. |

## Open questions

- Final picklist value → `lifecycle_state` enum mapping (blocks schema publish; resolves via sf-describe).
- Should `change_type` be enumerated in v1, or stay free-text and enumerate in v2 once usage patterns surface?
- Does `coverages_affected[]` carry actual per-coverage data from SF, or stay an empty placeholder until structured diffs are produced?
- Idempotency: confirm `endorsement_id` (canonical UUID, minted on first observation) is stable across `requested` → `applied` lifecycle. Yes — same `aggregate_id`, two version rows.

## References

- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — endorsement events in Phase A hot-set
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — GraphQL Endorsement type
- [[adrs/aria-as-brain/adr-017-canonical-schema-namespace]] — `canonical.endorsement` schema location
- [[adrs/aria-as-brain/adr-018-wire-schema-family]] — governance + versioning
- ARIA repo: `services/embedding-pipeline/field_mapping.py` lines 474–487

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-17 | ADR drafted with proposed v1 shape and lifecycle | parakram |
| TBD | Picklist values confirmed via sf-describe; schema enumerated; status → `accepted` | — |
