---
title: ARIA-as-Brain — Pilot Scope (Phase A SF-only + Dual-wholesaler model)
owner: parakram
updated: 2026-05-18
---

# Pilot Scope

Phase A is **Salesforce-only**. AH-Platform integration is deferred to Phase B. Renegade is **one of N wholesalers** — not the only one — and canonical aggregates carry a `wholesaler_id` discriminator.

## What Phase A includes

| Source | Aggregates | Wires |
|---|---|---|
| Salesforce VRNA (Renegade-wholesaled subset) | `canonical.policy`, `canonical.party`, `canonical.account`, `canonical.contact`, `canonical.coverage`, `canonical.quote`, `canonical.submission` | `policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1` (FNOL-only) |

All Phase A canonical rows have `wholesaler_id = 'renegade'`.

## What Phase A defers

- All AgencyHeight-Platform integration
- All AgencyHeight-legacy integration
- Anything with `wholesaler_id ≠ 'renegade'`
- `canonical.lead`, `canonical.opportunity`, `canonical.pipeline_stage_transition`, `canonical.producer`, `canonical.agency`
- `canonical.agent_profile`, `canonical.onboarding_progress`
- `canonical.billing_*`, `canonical.commission`, `canonical.carrier_appointment`, `canonical.carrier_appetite`
- Renewal Agent canary (Phase B M5)

## Dual-wholesaler model

### The reality

- **Renegade** is one wholesaler.
- **Other wholesalers** exist; AH agencies can use them.
- An AH agency may have **some** business wholesaled via Renegade and **some** via other wholesalers.
- For Renegade-wholesaled flows: Renegade owns billing, commissions, market relationships, appointments.
- For non-Renegade-wholesaled flows: those concerns belong to the other wholesaler's system or AH-Platform retains the SoR.

### Implication for canonical aggregates

Every canonical aggregate that touches wholesale-driven concerns carries a `wholesaler_id` discriminator:

| Aggregate | wholesaler_id semantic |
|---|---|
| `canonical.policy` | which wholesaler bound this policy |
| `canonical.billing_*` | which wholesaler bills it |
| `canonical.commission` | which wholesaler pays commission |
| `canonical.carrier_appointment` | which wholesaler holds the appointment |
| `canonical.carrier_appetite` | which wholesaler's appetite this represents |
| `canonical.quote` | which wholesaler issued the quote |

`canonical.account`, `canonical.contact`, `canonical.party`, `canonical.agent_profile`, `canonical.onboarding_progress` are **wholesaler-blind** — the same human/account/agent profile is referenced by multiple wholesalers' policies.

### SoR matrix (split by Renegade-wholesaled vs not)

| Aggregate | Renegade-wholesaled SoR | Non-Renegade-wholesaled SoR | Phase |
|---|---|---|---|
| `canonical.policy` | Salesforce VRNA | AH-Platform `crm` | A (SF) / B (AH track 2) |
| `canonical.account` | Salesforce + AH-Platform identity | AH-Platform identity | A (SF) / B (AH track 2 reconciles) |
| `canonical.contact` | Salesforce + AH-Platform identity | AH-Platform identity | A (SF) / B (AH track 2 reconciles) |
| `canonical.coverage` | Salesforce VRNA | AH-Platform `crm` | A (SF) / B (AH track 2) |
| `canonical.quote` | Salesforce VRNA quotedCarriers | AH-Platform `crm` quotes | A (SF) / B (AH track 2) |
| `canonical.endorsement` | Salesforce VRNA__Change_Request_Endorsement__c | AH-Platform `crm` endorsements | A (SF wire) / B (AH track 2) |
| `canonical.claim` | Salesforce VRNA__Claims__c (FNOL only) | AH-Platform `crm` claims | A (SF wire FNOL) / B (AH track 2) |
| `canonical.billing_account` | Salesforce | other wholesaler / AH-Platform billing | B (Renegade track) / B (other wholesaler tracks) |
| `canonical.commission` | Renegade commission system | other wholesaler / AH-Platform | B (Renegade track) |
| `canonical.carrier_appointment` | Salesforce + Renegade carrier directory | AH-Platform market | B |
| `canonical.lead` | new common lead-gen platform (P0-016) | new common lead-gen platform | B (after P0-016 design) |
| `canonical.agent_profile` | AH-Platform (wholesaler-blind) | AH-Platform | B |
| `canonical.onboarding_progress` | AH-Platform | AH-Platform | B |

## Phase B AH integration — two tracks

Per the dual-wholesaler model, Phase B AH integration runs on two independent tracks:

### Track 1: AH-unique aggregates (wholesaler-blind)

Aggregates that don't have a per-wholesaler split:

- `canonical.agent_profile` — onboarding profile, certifications, skills
- `canonical.onboarding_progress` — onboarding pipeline state
- `canonical.lead` — lead-gen common platform output (after P0-016 design)

Adapter: in-process `@TransactionalEventListener` in AH-Platform Spring services publishes to canonical event backbone after transaction commit. Identity-resolver merges to `canonical.party` / `canonical.account`.

### Track 2: non-Renegade-wholesaled CAP + billing + commissions + market

Aggregates already populated for Renegade-wholesaled in Phase A from SF; Phase B adds the non-Renegade-wholesaled rows from AH-Platform `crm` / `billing` / `market` schemas.

- `canonical.account`, `canonical.contact`, `canonical.policy`, `canonical.coverage`, `canonical.quote`, `canonical.endorsement`, `canonical.claim` with `wholesaler_id ≠ 'renegade'`
- `canonical.billing_*`, `canonical.commission`, `canonical.carrier_*` for non-Renegade wholesalers

Adapter: same `@TransactionalEventListener` mechanism. AH-Platform `crm` schema fill is a Phase B dependency.

### Constraint: AH-Platform `crm` schema must catch up

For Track 2 to work, AH-Platform `crm` schema needs to actually carry these aggregates (leads, opportunities, pipeline, accounts, contacts with the right shape). This is the **biggest Phase B dependency outside ARIA's control**.

Track 1 doesn't depend on `crm` fill — AH-unique aggregates are `agent_profile` / `onboarding_progress` which are already in AH-Platform's existing schemas.

## Why SF-only Phase A

- **Reduces surface area** to one source with mature ingestion patterns (CDC + Bulk API already understood).
- **Lets projector + canonical store mature** on one source before adding a second.
- **No AH-Platform team blocker** — Phase A can start the moment Renegade staffing lands; doesn't wait on AH-Platform `crm` schema fill.
- **Most of the immediate vendor value** (Renewal Agent canary) is on SF-wholesaled Renegade policies anyway.

## Why dual-wholesaler is the right framing

Earlier framing ("SF-only forever, AH as subset") was wrong because:
- It implied AH agencies' non-Renegade-wholesaled business doesn't matter to ARIA-as-Brain → false. Analytics Agent needs to compare books across wholesalers.
- It implied AH-Platform becomes second-class → false. AH-Platform remains SoR for non-Renegade-wholesaled flows; ARIA reads from AH-Platform for those.
- It implied Renegade becomes a permanent CRM → false. Renegade IS one wholesaler's system of record; that's not the same as being the only CRM.

Dual-wholesaler reflects reality: Renegade is one wholesaler among N; each agency picks per-policy where to place its business; ARIA's canonical store represents the union with `wholesaler_id` discriminator.

## Open questions specific to pilot scope

| ID | Question | Blocks? | Target |
|---|---|---|---|
| P0-014 | Producer identity in dual-wholesaler model — ADR-004 §6 clarification | not blocking Phase A | Phase B M4 |
| P0-015 | Renegade-wholesale-books-in-SF — product + finance ratification | not blocking Phase A | Phase B M4 |
| P0-016 | Lead-gen platform design — new service vs SF Lead extension vs fan-out | not blocking Phase A | Phase B M4 |

All three blocked Phase B aggregates, not Phase A. Tracked in `backlog.md`.

## References

- [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md §Bi-temporal pattern]] — `wholesaler_id` column
- [[services/plans/aria-as-brain/engineering/ingestion|ingestion.md]] — SF-only Phase A ingestion
- [[services/plans/aria-as-brain/product/roadmap|product/roadmap.md §Phase B]] — two-track AH integration
- [[services/plans/aria-as-brain/product/decisions|product/decisions.md §S1, §S2]] — locked decisions
