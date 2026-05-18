---
title: CAP — Department ↔ Line of Business matrix
status: current
last_reviewed: 2026-05-14
owner: aman
tags: [cap, salesforce, aria, validation, reference]
related_services:
  - "[[services/salesforce]]"
companion_to:
  - "[[services/plans/aria-as-brain/engineering/cap/cap-api-reference]]"
  - "[[services/plans/aria-as-brain/engineering/field-mappings/vrna-policy]]"
in_repo_companion: "docs/openapi/department-lob-matrix.md (renegade-org/salesforce, branch feature/cap-policy-read-symmetry)"
---

# CAP — Department ↔ Line of Business matrix

Companion to [[services/plans/aria-as-brain/engineering/cap/cap-api-reference|cap-api-reference]]. The in-repo copy at `docs/openapi/department-lob-matrix.md` is what Redoc renders alongside `submission-api.yaml`; this vault note is the editable working reference.

## TL;DR

`department` is the segment; `lineOfBusiness` is the product. The two are **not independent** — the validator (`RI_CapApiValidator`) rejects mismatched combinations with `400 INCONSISTENT_FIELDS`.

| `department` | Allowed `lineOfBusiness` |
|---|---|
| `personal`   | `personal_auto`, `homeowners` |
| `commercial` | `commercial_auto`, `bop`, `general_liability`, `commercial_property`, `workers_compensation`, `umbrella`, `trucking` |
| `benefits`   | `life` |

## Symmetric on read (new in `feature/cap-policy-read-symmetry`)

Before: GET `/api/v2/cap/policies/{id}` returned `policyType: "Personal Auto"` and `department: "Personal"` (raw picklist labels).
After: GET returns `lineOfBusiness: "personal_auto"` and `department: "personal"` — the same wire codes the POST body accepts.

The renamed field on the wire is `policyType` → `lineOfBusiness`. No deprecation alias; clean swap (per product call 2026-05-14).

## Code surface

| Concern | Location |
|---|---|
| Forward LOB map | `RI_PolicyApiService.LOB_TO_VRNA_TYPE` |
| Inverse LOB map | `RI_PolicyApiService.VRNA_TYPE_TO_LOB` (auto-built) |
| Department matrix | `RI_PolicyApiService.DEPARTMENT_TO_LOBS` |
| Helper | `RI_PolicyApiService.isLobAllowedForDepartment(dept, lob)` |
| Validator hook | `RI_CapApiValidator.validatePolicy(...)` (calls helper) |
| Wire projection on read | `RI_PolicyReadDTO.fromRecord(...)` (uses inverse map + `.toLowerCase()` for department) |

## Edge cases worth tracking

- **`umbrella` is commercial-only today.** The picklist label is `Commercial Umbrella`. If we add personal umbrella, mint a new LOB code (`personal_umbrella`) rather than overloading.
- **Unknown picklist labels** fall through unchanged on read (e.g. `VRNA__Policy_Type__c = "Watercraft"` would emit `lineOfBusiness: "Watercraft"`). Treat as a signal to extend the forward map.
- **`benefits` department maps to only `life`** for now — keep an eye on this if the benefits product surface grows.

## See also

- ADR-013 — canonical sync mechanisms
- `cap-api-reference.md` §6.3 (Policy enums)
- `field-mapping-vrna-policy.md` (column-level mapping for `VRNA__Policy_Type__c` / `VRNA__Department__c`)
