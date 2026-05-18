---
title: CAP — Line of Business glossary
status: current
last_reviewed: 2026-05-14
owner: aman
tags: [cap, salesforce, aria, glossary, reference]
related_services:
  - "[[services/salesforce]]"
companion_to:
  - "[[services/plans/aria-as-brain/cap/cap-api-reference]]"
  - "[[services/plans/aria-as-brain/cap/department-lob-matrix]]"
in_repo_companion: "docs/openapi/line-of-business-glossary.md (renegade-org/salesforce, branch feature/cap-policy-read-symmetry)"
---

# CAP — Line of Business glossary

Working reference for what each `policy.lineOfBusiness` wire code means in plain English, plus the industry shortcuts you'll see in tickets, carrier docs, and Slack threads. The in-repo copy at `docs/openapi/line-of-business-glossary.md` is what Redoc renders alongside `submission-api.yaml`; this vault note is the editable companion.

For which LOBs are allowed under which `department`, see [[department-lob-matrix]].

---

## Personal lines

### `personal_auto` — Personal Auto

- **Shortcuts:** PA, PAP (Personal Auto Policy), PPA (Private Passenger Auto)
- **SF picklist:** `Personal Auto`
- **Department:** `personal`
- **What it is:** Privately-owned vehicles for personal use. Liability + collision + comprehensive + UM/UIM + medical payments + PIP.

### `homeowners` — Homeowners

- **Shortcuts:** HO, HO-3 / HO-5 (single-family), HO-6 (condo)
- **SF picklist:** `Homeowners`
- **Department:** `personal`
- **What it is:** Owner-occupied dwellings — structure + contents + liability + ALE. Forms distinguish dwelling type.

---

## Benefits

### `life` — Life Insurance

- **Shortcuts:** LI, term, perm
- **SF picklist:** `Life`
- **Department:** `benefits`
- **What it is:** Death-benefit payout to beneficiaries. Term variants `10_years`–`30_years`; permanent variants `whole`, `universal`, `variable`. Requires `lifeInsured` and `beneficiaries[]` (percentages must total 100).

---

## Commercial lines

### `commercial_auto` — Commercial Auto

- **Shortcuts:** CA, BAP (Business Auto Policy)
- **SF picklist:** `Business Automobile` ← note the SF label diverges
- **Department:** `commercial`
- **What it is:** Vehicles used in a business — fleets, vans, delivery, service. Higher limits than personal auto, business-use rating.

### `bop` — Business Owners Policy

- **Shortcuts:** BOP
- **SF picklist:** `BOP Liability`
- **Department:** `commercial`
- **What it is:** Bundled property + GL + business-interruption for small/mid commercial. Built for low-hazard ops (offices, retail). Higher-hazard accounts need standalone GL + commercial property.

### `general_liability` — General Liability

- **Shortcuts:** GL, CGL (Commercial General Liability)
- **SF picklist:** `General Liability`
- **Department:** `commercial`
- **What it is:** Third-party bodily-injury and property-damage claims from ops, products, or premises. Standalone alternative to BOP for higher-hazard or larger accounts.

### `commercial_property` — Commercial Property

- **Shortcuts:** CP, Property
- **SF picklist:** `Commercial Property`
- **Department:** `commercial`
- **What it is:** Business-owned buildings + contents — fire, theft, wind, vandalism. Pairs with GL when not packaged as BOP. Requires `locations[]` (≥1 primary).

### `workers_compensation` — Workers' Compensation

- **Shortcuts:** WC, WorkComp, Comp
- **SF picklist:** `Worker's Compensation` ← apostrophe matters in the picklist
- **Department:** `commercial`
- **What it is:** Statutory coverage for employee work-related injury/illness. Rated by NCCI class code + payroll.

### `umbrella` — Commercial Umbrella

- **Shortcuts:** UMB, Excess
- **SF picklist:** `Commercial Umbrella`
- **Department:** `commercial`
- **What it is:** Excess liability layered over GL, commercial auto, employer's liability. Drops down when underlying limits exhaust. Requires `umbrella.underlyingPolicies[]` (≥1).

> ⚠️ Personal umbrella is **not yet wired**. If we sell one, mint a new code (`personal_umbrella`) rather than overload `umbrella`.

### `trucking` — Truckers

- **Shortcuts:** Truckers, Motor Carrier, MC
- **SF picklist:** `Truckers`
- **Department:** `commercial`
- **What it is:** Long-haul / for-hire motor carrier — auto liability + physical damage + motor truck cargo + non-trucking liability. Requires `truckingOperations` (DOT #, operationType, radius, commodities, mileage, power units), drivers with CDL `licenseClass`, vehicles with `gvwr` + `vehicleClass`.

---

## Quick-lookup table

| Wire code | Shortcut | Department | LOB block |
|---|---|---|---|
| `personal_auto` | PA | `personal` | `drivers[]`, `vehicles[]` |
| `homeowners` | HO | `personal` | `property` |
| `life` | LI | `benefits` | `lifeInsured`, `beneficiaries[]` |
| `commercial_auto` | CA / BAP | `commercial` | `drivers[]`, `vehicles[]` |
| `bop` | BOP | `commercial` | `locations[]` (when applicable) |
| `general_liability` | GL / CGL | `commercial` | `generalLiability` |
| `commercial_property` | CP | `commercial` | `locations[]` |
| `workers_compensation` | WC | `commercial` | `workersComp.classificationCodes[]` |
| `umbrella` | UMB | `commercial` | `umbrella.underlyingPolicies[]` |
| `trucking` | MC | `commercial` | `truckingOperations`, `drivers[]`, `vehicles[]` |

## Naming gotchas

- **`commercial_auto` vs. `Business Automobile`** — wire code says auto, SF picklist says automobile. Don't try to align them; the inverse map handles it.
- **`workers_compensation` apostrophe** — SF picklist is `Worker's Compensation` (singular possessive). The forward map (`LOB_TO_VRNA_TYPE`) hardcodes the apostrophe.
- **`umbrella` is commercial-only** — picklist label `Commercial Umbrella`. See note above.
- **`bop` covers GL** — a BOP carrier already provides GL; only file `general_liability` standalone when the account doesn't fit a BOP.

## See also

- [[cap-api-reference]] §6.3 — full enum tables
- [[department-lob-matrix]] — department ↔ LOB allowed combinations
- [[field-mapping-vrna-policy]] — column-level mapping for `VRNA__Policy_Type__c`
- Code: `RI_PolicyApiService.LOB_TO_VRNA_TYPE`
