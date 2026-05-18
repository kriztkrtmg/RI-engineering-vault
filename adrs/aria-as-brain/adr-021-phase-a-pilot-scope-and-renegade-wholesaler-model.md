---
title: ADR-021 Phase A pilot scope — Salesforce-only; dual-wholesaler model (Renegade is one of N wholesalers)
status: accepted
date: 2026-05-18
accepted: 2026-05-18
revised: 2026-05-18
deciders: parakram
supersedes: 
superseded_by: 
amends:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
tags: [adr, aria, pilot, scoping, salesforce, agencyheight, wholesale, multi-wholesaler, source-of-authority]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
predecessor_adrs:
  - "[[adrs/adr-004-canonical-domain-model]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
---

# ADR-021: Phase A pilot scope — Salesforce-only; dual-wholesaler model (Renegade is one of N wholesalers)

## Context

The ARIA-as-Brain master plan was originally framed around three active source systems: Salesforce VRNA (regulated SoR), AgencyHeight-Platform (evolving), and AgencyHeight-legacy (frozen CRM). [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]] specified per-source ingestion mechanics for all three.

Three material clarifications from leadership (parakram, 2026-05-18):

1. **Phase A pilot = SF-only.** Validate the canonical-store + projector + agent surface against one source. If the pilot succeeds, AH integration in Phase B is scoped per the dual-wholesaler model below.

2. **Renegade operates as a wholesale provider** in the AH ecosystem. For policies Renegade wholesales, billing, commissions, and carrier-management (appointments, appetites, availability) flow through Renegade's books, which live in SF.

3. **Renegade is one of N wholesalers, not the only one.** AH agencies can use other wholesalers in addition to (or instead of) Renegade. For policies wholesaled through non-Renegade providers, AH-Platform retains SoR for the agency's view of CAP + billing + commissions + carrier relationships. AH-Platform's `billing` / `market` / `licensing` schemas continue to exist; they just don't claim Renegade's wholesale flows.

> **Revision note (2026-05-18, same day).** Initial draft of this ADR overstated the consolidation as "Renegade-as-wholesaler consolidates AH books into SF" — implicitly assuming Renegade was the only wholesaler. Corrected to the dual-wholesaler framing throughout: SoR splits by wholesaler-of-the-policy; canonical aggregates gain a `wholesaler_id` discriminator; Phase B AH integration scope expands beyond the 3 AH-unique aggregates the first draft cited.

## Decision

### Phase A scope: Salesforce only

Phase A (M1–M3) builds the ARIA-as-Brain substrate against **one source system**: Salesforce VRNA. Specifically:

- All three wire schemas — `policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1` — project from SF data only.
- The `sf-canonical-bridge` (CDC + Bulk API hybrid per ADR-013) is the only ingestion adapter built in Phase A.
- AH-Platform `@TransactionalEventListener` adapter and AH-legacy Kafka bridge are **deferred to Phase B** and **selectively scoped** (see below).
- All Phase A canonical aggregates (`canonical.policy`, `canonical.account`, `canonical.contact`, `canonical.party`, `canonical.quote`, `canonical.coverage`, `canonical.endorsement`, `canonical.claim`, plus child aggregates) project from SF.
- Identity service v1 derives `renegade_party_id` from SF Contact + Account; AH-Platform crosswalks added in Phase B if needed.

### Dual-wholesaler SoR matrix

SoR splits by **wholesaler-of-the-policy**. For Renegade-wholesaled policies, SF is regulated truth. For policies wholesaled through other providers, AH-Platform tracks the agency's view.

| Domain | Renegade-wholesaled SoR | Non-Renegade-wholesaled SoR | Notes |
|---|---|---|---|
| CAP — Contact, Account, Policy, Endorsement, Quote, Coverage, Claim | **SF** (VRNA) | **AH-Platform** `crm` | Same canonical aggregates; `wholesaler_id` discriminator |
| Billing — subscriptions, premium payments, invoice management | **SF** | **AH-Platform** `billing` | Renegade's books in SF; non-Renegade wholesalers' billing flows through AH-Platform's view |
| Commissions — per-policy, per-producer commission tracking | **SF** | **AH-Platform** `billing` | Renegade-paid commissions in SF; non-Renegade commissions in AH-Platform |
| Carrier market — directory, appointments, appetites, availability | **SF** (Renegade's carriers) | **AH-Platform** `market` (other wholesalers' / direct carriers) | Same canonical aggregate; `wholesaler_id` discriminator |
| Producer identity — NPN, license, appointment status | **shared concern** (TBD) | **shared concern** (TBD) | NPN is producer-attribute, not wholesaler-attribute. Likely a canonical-store concern with SF + AH-Platform both publishing observations; identity service reconciles. Requires ADR-004 §6 amendment or follow-up ADR. |
| Profile — agent public marketplace profile (bio, photo, marketplace listing) | n/a (AH product surface) | **AH-Platform** `profile` | AH product surface — wholesaler-independent |
| Onboarding — agent signup lifecycle, agency affiliation flow | n/a | **AH-Platform** `onboarding` | AH product surface — wholesaler-independent |
| Lead-gen | **shared platform** | **shared platform** | Each lead carries `source_of_reference ∈ {SF, AH}` attribution |

### `wholesaler_id` discriminator on canonical aggregates

The dual-wholesaler model requires canonical aggregates to carry a `wholesaler_id` (or `wholesale_provider_id`) discriminator wherever the wholesaler-of-the-policy affects SoR. Affected aggregates:

- `canonical.policy` — `wholesaler_id` indicates which wholesaler is providing the wholesale relationship for this policy. Renegade-wholesaled rows project from SF; other-wholesaled rows project from AH-Platform `crm.policy` (when that schema fills, per master plan Phase B M5).
- `canonical.account` — an account may have policies with multiple wholesalers. Account-level `wholesaler_id` doesn't make sense; the discriminator lives on the policy.
- `canonical.billing_invoice` / `canonical.billing_subscription` — `wholesaler_id` indicates whose books this invoice belongs to.
- `canonical.commission` — `wholesaler_id` indicates which wholesaler is paying the commission.
- `canonical.carrier_appointment` — `wholesaler_id` indicates which wholesaler's appointment record. The carrier-directory entity (`canonical.carrier`) is shared reference data and doesn't carry the discriminator.

The discriminator is `wholesaler_id UUID NULL` — null is permitted for cases that don't involve wholesale (e.g., AH-direct policies where the agency writes direct with the carrier; or Renegade-direct retail policies).

### Phase B AH integration: two-track

When Phase B starts (M4), AH integration runs on two tracks:

**Track 1 — AH-unique aggregates (wholesaler-independent):**

- `canonical.agent_profile` (from AH `profile` schema): marketplace-facing agent profile data
- `canonical.onboarding_progress` (from AH `onboarding` schema): agent signup lifecycle state
- `canonical.lead` (from the shared lead-gen platform): leads with `source_of_reference` attribution

These project regardless of wholesaler — they're AH product-surface concerns.

**Track 2 — non-Renegade-wholesaled flows:**

For every canonical aggregate that carries `wholesaler_id` (policy, account-with-policy-context, billing, commission, carrier-appointment), Phase B adds AH-Platform projection paths so rows where `wholesaler_id != Renegade` (or null/other) land in canonical alongside Renegade-wholesaled rows.

- `canonical.policy` rows from AH-Platform `crm.policy` (when AH-Platform CRM schema fills per their roadmap)
- `canonical.billing_invoice` from AH-Platform `billing` for non-Renegade flows
- `canonical.commission` from AH-Platform `billing` (commission tracking) for non-Renegade flows
- `canonical.carrier_appointment` from AH-Platform `market` for non-Renegade wholesale + direct carrier appointments

### What this means for AH-Platform `crm` cutover

The previously-planned AH-Platform `crm` schema fill (master plan Phase B M5 — Lead/Opportunity/Pipeline/Account/Contact) **is still needed** for ARIA's purposes, specifically for projecting non-Renegade-wholesaled CAP into canonical. AH-Platform team's CRM timeline continues to be a Phase B dependency, but on a narrower scope:

- ARIA projects from AH-Platform `crm.policy`, `crm.account`, `crm.contact`, `crm.endorsement` for non-Renegade-wholesaled flows.
- Lead-tracking flows from the shared lead-gen platform (not from AH-Platform `crm.leads` exclusively).
- Opportunity tracking remains AH-Platform's product surface but is not a Phase B canonical aggregate (added later if vendor agents need it).

## Rationale

- **Pilot velocity**: SF-only Phase A drops AH-Platform + AH-legacy ingestion adapters in Phase A. Faster ship; earlier validation of the canonical-store + projector + agent surface against one source.
- **Renegade-wholesale flows in SF**: for the policies Renegade wholesales, SF holds the regulated truth (CAP) and Renegade's books (billing, commissions, carrier appointments). This subset is what Phase A pilots against.
- **Dual-wholesaler reality**: AH agencies can use other wholesalers. AH-Platform retains SoR for non-Renegade-wholesaled CAP + billing + commissions + market. ARIA's canonical store needs the `wholesaler_id` discriminator to faithfully represent the agency's full book in Phase B.
- **AH-Platform `crm` cutover still matters**: not for ARIA Phase A (deferred), but for Phase B canonical-policy / canonical-account projections of non-Renegade-wholesaled records. AH-Platform team's CRM schema fill remains a Phase B dependency on a narrower scope (projection target, not the whole aggregate family).
- **Producer identity is shared concern, not SF-only**: NPN/license is a producer attribute. A producer may work with both Renegade and other wholesalers. Producer identity SoR is therefore a shared concern; ADR-004 §6's "AH-Platform identity service" framing remains valid for the agency-portal producer view, with SF publishing observations from its own producer roster. The two views are reconciled by the identity service (which canonical_party UUIDs end up the same regardless of which source observed the producer first).
- **Lead-gen as a shared platform with attribution**: respects that leads can originate from either Renegade-direct flows (SF Lead) or AH marketplace flows (AH lead). One canonical aggregate with a `source_of_reference` discriminator handles both.

## Consequences

### Locked ADRs that need amendment

- **[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]]**: Phase A ingestion drops to SF-only; Phase B AH integration covers both AH-unique aggregates AND non-Renegade-wholesaled CAP/billing/commissions/market. Revised 2026-05-18.
- **[[adrs/adr-004-canonical-domain-model|ADR-004]] §6**: states "identity resolution service in AH-Platform `identity` schema." Under the dual-wholesaler model, producer identity is a shared concern — AH-Platform retains its identity service for the agency-portal producer view, with SF publishing producer observations from its own roster, reconciled into canonical_party via the identity service. The ADR-004 framing largely stands; a minor clarification noting SF as an additional source of producer observations may be useful but is not the major rewrite the first draft of ADR-021 implied.

### Direct downstream impact

- **Three-wire implementation plan**: Phase A timeline tightens (AH adapters deferred). The three wires (`policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`) need `wholesaler_id` discriminator added to the payload shape so AH-Platform can later publish non-Renegade-wholesaled events using the same wires.
- **Master plan aggregate priorities**: re-shuffle. canonical.policy / canonical.billing / canonical.commission / canonical.carrier_appointment all gain `wholesaler_id` discriminator. Phase A populates Renegade-wholesaled rows only; Phase B fills in non-Renegade rows from AH-Platform.
- **Identity service v1**: scope is shared. SF Contact/Account → `canonical_party` bootstrap in Phase A. AH-Platform observations join in Phase B; identity service reconciles into the same `renegade_party_id` UUID.
- **AH-Platform team's CRM timeline**: still matters. ARIA Phase B M5–M6 projection of non-Renegade-wholesaled CAP depends on AH-Platform `crm` schema being populated for non-Renegade flows.

### Risk

- **Risk: dual-wholesaler complexity in canonical store**. `wholesaler_id` discriminator on multiple aggregates increases schema surface and query complexity. Mitigation: discriminator is a single UUID column; queries for "agency's full book" filter on `account_id`, not `wholesaler_id`; queries for "Renegade-only view" add `WHERE wholesaler_id = renegade_uuid`. Familiar discriminator pattern; analytics impact minor.
- **Risk: SF data quality for Renegade-wholesaled billing/commissions/market**. SF VRNA holds CAP cleanly. Billing/commissions/market shapes for Renegade-wholesale flows may need to be created in SF before they can serve as canonical sources. Tracked as part of the wholesale-operational-model rollout, not as a Phase A blocker (Phase A pilots policy ingestion only).
- **Risk: AH-Platform `crm` schema fill remains a Phase B dependency.** Non-Renegade-wholesaled CAP projection into canonical depends on AH-Platform CRM schema being populated. If AH-Platform team's CRM timeline slips, Phase B M5–M6 deliverables for non-Renegade CAP slip with it. Mitigation: phase B M5 deliverables can ship Renegade-wholesaled aggregates first (already in canonical from Phase A); non-Renegade rows fill in as AH-Platform schema progresses.
- **Risk: pilot success criteria.** Phase A judges the model on Renegade-wholesaled-subset only. The full multi-source / multi-wholesaler claim from ADR-007 P1 isn't validated until Phase B AH integration lands. Acceptable for a pilot; documented here.

## Implementation

| Phase | Action |
|---|---|
| Pre-flight | ADR-021 ratified at engineering meeting. ADR-004 §6 amendment authored by core engineering authority covering producer-identity SoR shift to SF. |
| Phase A (M1–M3) | SF-only ingestion. ADR-013 updated. Three wires project from SF. AH integration deferred. |
| Phase A → Phase B handoff (M3–M4) | Decide whether the wholesale-operational-model SF data (billing, commissions, licensing, market) is sufficiently populated to source from in Phase B. If not, those aggregates wait. |
| Phase B (M4–M6) | AH integration starts, **selectively scoped to 3 aggregates** (`canonical.agent_profile`, `canonical.onboarding_progress`, `canonical.lead`). AH-Platform `@TransactionalEventListener` adapter built for just these three aggregates; AH-legacy bridge becomes only-if-needed (likely needed for lead-gen historical data). |
| Phase B → Phase C | Renewal Agent canary depends only on SF-sourced aggregates; AH-sourced aggregates feed Cross-sell Agent (which needs marketplace data) and any future Onboarding-Agent / Profile-Agent. |

## Open questions

- **Lead-gen platform design**: is the "common lead-gen platform" a new service, a SF extension (SF Lead with `source_of_reference__c` custom field), or an integration layer that fans out to both SF and AH? Resolution needed before Phase B `canonical.lead` projector design.
- **Renegade wholesale entity setup in SF**: does SF hold all of Renegade's wholesale books, or does an external accounting system (NetSuite, etc.) also play a role? Affects `canonical.billing_invoice` and `canonical.commission` sourcing for Renegade-wholesaled flows.
- **Non-Renegade-wholesale data in AH-Platform**: is AH-Platform's `billing` schema already tracking non-Renegade wholesaler relationships, or is this a future buildout? Affects Phase B M5–M6 timeline for non-Renegade billing/commission projection.
- **`wholesaler_id` reference data**: where is the canonical list of wholesalers maintained? `canonical.wholesaler` reference table; populated from where? (SF, AH-Platform, or a new admin source?)
- **AH-direct policies** (agency writes directly with a carrier, no wholesaler in between): does `wholesaler_id = NULL` represent that, or is there a "direct" sentinel value? Naming convention to lock during the engineering meeting.
- **Identity service producer reconciliation**: when SF observes a producer (via VRNA__User__c or similar) and AH-Platform observes the same producer (via NPN), how does the identity service merge them into one `canonical_party`? NPN-based deterministic match is the recommended primary key (per [[renegade_roadmap/zero-touch/identity-resolution]] design). Need to confirm.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] (amended by this ADR)
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]]
- [[adrs/adr-004-canonical-domain-model]] §6 (amendment flagged)
- [[adrs/adr-007-renegade-platform-vision]] P1 (abstraction validated in Phase B, not Phase A)

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-18 (initial draft) | Phase A SF-only pilot scope. Renegade-as-wholesaler. | parakram |
| 2026-05-18 (revised, same day) | Corrected to dual-wholesaler model: Renegade is one of N wholesalers; AH agencies can use others. SoR splits by wholesaler-of-the-policy; canonical aggregates gain `wholesaler_id` discriminator; Phase B AH integration scope expands to include non-Renegade-wholesaled CAP + billing + commissions + market. | parakram (per leadership correction) |
| TBD | ADR-021 ratified at engineering meeting | — |
