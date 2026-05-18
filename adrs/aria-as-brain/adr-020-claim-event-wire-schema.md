---
title: ADR-020 claim-event/v1 wire schema — FNOL-only, Phase 12 placeholder reserved
status: proposed
date: 2026-05-17
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, wire-schema, claim, fnol, canonical, phase-12]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
governance: "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
---

# ADR-020: `claim-event/v1` wire schema — FNOL-only, Phase 12 placeholder reserved

## Context

The hybrid wire-schema family (ADR-011 charter decision 4; governance in [[adrs/aria-as-brain/adr-018-wire-schema-family|ADR-018]]) commits to publishing a wire schema for claims FNOL and lifecycle. This ADR defines `claim-event/v1`.

Claims is officially Phase 12 in the master plan and ADR-007 — a greenfield Renegade-built service. The corresponding canonical event `claim.fnol_filed` is in the Phase B hot-set per [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]]. The schema must publish in Phase A so consumer prep (Prixa, Analytics Agent, eval harness) can begin without waiting for the Phase 12 service.

The Salesforce source today is `VRNA__Claims__c` (plural). Field mapping at `/Users/parakram/projects/github/aria/services/embedding-pipeline/field_mapping.py` lines 460–471 has a TODO marker (PR #4): the suspect field names (`VRNA__Status__c`, `VRNA__Date_of_Loss__c`, `VRNA__Amount_Paid__c`, `VRNA__Amount_Reserved__c`) need verification via `make sf-describe`. Production logs confirm `VRNA__Amount_Paid__c` does not exist on the live object (errorCode: `INVALID_FIELD`). This is a real blocker for Phase B CDC activation.

8 claim records exist in SF today.

## Decision

**Publish `claim-event/v1` as a JSON Schema in `renegade-domain` `schemas/claim-event/v1.json` with FNOL-only scope plus reserved `phase12_placeholder` namespace** for fields the Phase 12 service will add later:

```json
{
  "claim_id": "uuid",
  "claim_number": "string",
  "policy_id": "uuid",
  "account_id": "uuid",
  "source_sf_id": "string",
  "lifecycle_state": "fnol_filed | assigned | in_review | settled | closed | reopened",
  "date_of_loss": "ISO-8601",
  "fnol_filed_at": "ISO-8601",
  "loss_type": "string",
  "description": "string",
  "amount_reserved": { "amount": "number", "currency": "USD" },
  "amount_paid": { "amount": "number", "currency": "USD" },
  "status": "string",
  "reported_by": {
    "type": "insured | producer | system",
    "canonical_party_id": "uuid | null"
  },
  "phase12_placeholder": {
    "adjuster_id": null,
    "coverage_line_payouts": [],
    "reserve_movements": []
  },
  "metadata": {}
}
```

### Scoping decision: FNOL-only v1

- **Phase A (now)**: publish v1 as a minimum-viable FNOL shape. Fields are derivable from `VRNA__Claims__c` once the field-mapping bug is resolved.
- **Phase B**: `claim.fnol_filed` CDC activates. 8 existing claims + any new FNOLs land in `canonical.claim`.
- **Phase 12 (separate program)**: when the Renegade-built claims service ships, the lifecycle expands. New fields (adjuster assignment, reserve movements, coverage-line-level payouts, sub-claim tracking) land as additive optional fields on v1, OR as a `v2` if the changes are breaking.
- The `phase12_placeholder` object reserves the namespace for those future fields. Consumers know not to write into it; producers (Phase 12 service) populate it when ready.

### Lifecycle state machine

```
fnol_filed → assigned → in_review → settled → closed
                                     ↘ reopened ↗
```

- `fnol_filed`: first notice of loss received (typically from insured via portal, call center, or producer).
- `assigned`: adjuster assigned (Phase 12).
- `in_review`: actively being investigated (Phase 12).
- `settled`: settlement reached with insured (Phase 12).
- `closed`: claim closed, no further activity expected (Phase 12).
- `reopened`: previously-closed claim reopened due to new information (Phase 12).

In Phase A, only `fnol_filed` is reachable. The remaining states are valid enum values but no events fire for them yet.

### Bi-temporal semantics

- `effective_at` = `date_of_loss` — when the loss actually occurred in the real world. Critical: this can be days, weeks, or months before `fnol_filed_at`.
- `known_at` = `fnol_filed_at` — when ARIA / Renegade first learned about the claim.

This pairing matters for time-travel queries: "what was the policy state on the date of loss?" uses `effective_at`; "what claims did we know about as of date X?" uses `known_at`.

### Canonical aggregate

`canonical.claim` per [[adrs/aria-as-brain/adr-017-canonical-schema-namespace|ADR-017]]:

- First-class table (not folded). Even at 8 records today, Phase 12 will scale this aggregate. Design it right now.
- Standard pattern: bi-temporal columns + version + soft-delete + history table.
- Discriminator: `lifecycle_state ENUM`.

## Rationale

- **FNOL-only v1 unblocks downstream prep**: Prixa, Analytics Agent, eval harness can code against a stable type now without waiting for the Phase 12 service. Schema landing in Phase A removes one Phase 12 dependency.
- **`phase12_placeholder` reserved namespace**: makes the future-ness explicit. Consumers know the field exists but is empty in v1. When Phase 12 populates it, no consumer code break.
- **Bi-temporal split `date_of_loss` vs `fnol_filed_at`**: claims are the canonical example of where these diverge. Getting this right in v1 prevents data-correctness bugs that would be expensive to fix retroactively.
- **`source_sf_id` retained**: traceability to SF; useful when Phase 12 service migrates the SF claims data into the new service's primary store.
- **`status` field retained as raw passthrough**: VRNA's free-text status string is preserved for analytics and audit even though `lifecycle_state` is the normalized enum.

## Consequences

- **Phase A pre-flight blocker**: `make sf-describe VRNA__Claims__c` must run to confirm live field names before the wire schema can publish. Without the correct field names, the projector cannot pull data from SF.
- **Phase 12 inherits the wire contract**: when the Renegade-built claims service ships, it produces events that conform to v1 (extended via additive fields or v2 dual-publish). The wire is the long-term contract; the underlying SoR changes from SF to the new service.
- **Phase B activation of `claim.fnol_filed` CDC depends on resolved field mapping**. Confirmed pre-flight item.
- **Risk: 8 records is too small a sample** to validate the projector under realistic load. Mitigation: synthetic test events during Phase A smoke test.
- **Risk: `phase12_placeholder` becomes a dumping ground** for fields that should have been first-class. Mitigation: any field added to `phase12_placeholder` requires an ADR amendment to either promote it to a first-class wire field or remove it.

## Implementation

| Phase | Action |
|---|---|
| Pre-flight | Run `make sf-describe VRNA__Claims__c`. Resolve `field_mapping.py:460` TODO. Update `CLAIM_FIELDS` with verified API names. |
| Phase A (M3) | Commit `schemas/claim-event/v1.json` to `renegade-domain`. Register in Glue. Publish generated clients. Populate `CONSUMERS.md`. |
| Phase A (M3) | Land `canonical.claim` table schema (DDL). 8 existing SF records project into `canonical.claim` via Bulk pull (smoke test). |
| Phase B (M5–M6) | `claim.fnol_filed` Phase B hot-set CDC activates. New FNOLs from `VRNA__Claims__c` flow into `canonical.claim`. GraphQL `Claim` type queryable; SSE delivers events. |
| Phase C (M7+, conditional) | If Phase 12 claims service ships, full lifecycle states activate. Otherwise FNOL-only continues. |
| Phase 12 (separate program) | Renegade-built claims service produces events conforming to v1 (additive extensions) or v2 (breaking, dual-publish per ADR-018). |

## Open questions

- Confirmed `VRNA__Claims__c` field names (blocks publish; resolves via sf-describe).
- Should `loss_type` enumerate the SF picklist `VRNA__Claim_Type__c` values, or stay free-text? Default: free-text v1, enumerate v2 when usage patterns surface.
- Currency handling for `amount_reserved` / `amount_paid`: USD only in v1 — confirm Renegade's commercial book is US-only. If multi-currency emerges, additive `currency` per amount is already in the shape.
- How does the Phase 12 service authenticate to publish events that flow through the same backbone? Out of scope for this ADR; addressed when Phase 12 design lands.

## References

- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[services/plans/aria-as-brain/master-plan]] — Phase 12 claims program
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — `claim.fnol_filed` in Phase B hot-set
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — GraphQL `Claim` type
- [[adrs/aria-as-brain/adr-017-canonical-schema-namespace]] — `canonical.claim` schema location
- [[adrs/aria-as-brain/adr-018-wire-schema-family]] — governance + versioning
- ARIA repo: `services/embedding-pipeline/field_mapping.py` lines 460–471 (TODO from PR #4)

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-17 | ADR drafted; FNOL-only v1 shape + `phase12_placeholder` reserved | parakram |
| TBD | Field names confirmed via sf-describe; schema enumerated; status → `accepted` | — |
