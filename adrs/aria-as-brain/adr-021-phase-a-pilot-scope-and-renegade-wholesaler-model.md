---
title: ADR-021 Phase A pilot scope — Salesforce-only; Renegade-as-wholesaler consolidates AH books into SF
status: proposed
date: 2026-05-18
deciders: parakram
supersedes: 
superseded_by: 
amends:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
tags: [adr, aria, pilot, scoping, salesforce, agencyheight, wholesale, source-of-authority]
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

# ADR-021: Phase A pilot scope — Salesforce-only; Renegade-as-wholesaler consolidates AH books into SF

## Context

The ARIA-as-Brain master plan was originally framed around three active source systems: Salesforce VRNA (regulated SoR), AgencyHeight-Platform (evolving), and AgencyHeight-legacy (frozen CRM). [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]] specified per-source ingestion mechanics for all three.

Two material clarifications from leadership (parakram, 2026-05-18):

1. **Phase A pilot = SF-only.** Validate the canonical-store + projector + agent surface against one source. If the pilot succeeds, AH integration in Phase B is narrowly scoped to aggregates AH uniquely owns.

2. **Renegade operates as a wholesale provider to AH agencies.** That re-shapes the source-of-authority matrix significantly: billing, commissions, licensing, and carrier-management (appointments, appetites, availability) all flow through Renegade's books, which live in SF. AH-Platform's previously-named `billing`, `licensing`, and `market` schemas no longer carry independent SoR weight.

## Decision

### Phase A scope: Salesforce only

Phase A (M1–M3) builds the ARIA-as-Brain substrate against **one source system**: Salesforce VRNA. Specifically:

- All three wire schemas — `policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1` — project from SF data only.
- The `sf-canonical-bridge` (CDC + Bulk API hybrid per ADR-013) is the only ingestion adapter built in Phase A.
- AH-Platform `@TransactionalEventListener` adapter and AH-legacy Kafka bridge are **deferred to Phase B** and **selectively scoped** (see below).
- All Phase A canonical aggregates (`canonical.policy`, `canonical.account`, `canonical.contact`, `canonical.party`, `canonical.quote`, `canonical.coverage`, `canonical.endorsement`, `canonical.claim`, plus child aggregates) project from SF.
- Identity service v1 derives `renegade_party_id` from SF Contact + Account; AH-Platform crosswalks added in Phase B if needed.

### Renegade-as-wholesaler — revised SoR matrix

Renegade operates as wholesale provider to AH agencies. Books, carrier relationships, licensing, and producer identity live in Renegade's regulated systems — i.e., SF.

| Domain | SoR | Notes |
|---|---|---|
| CAP — Contact, Account, Policy, Endorsement, Quote, Coverage, Claim | **SF** | Already regulated truth; no change |
| Billing — subscriptions, premium payments, invoice management | **SF** | Was previously framed as AH-Platform `billing` schema. Now: SF holds Renegade's books across both Renegade-direct and AH-agency policies. |
| Commissions — per-policy, per-producer commission tracking | **SF** | Was Phase 11 greenfield. Now: lives in SF as part of Renegade's wholesale books. |
| Licensing — NIPR state licenses, producer eligibility | **SF** | Was previously AH-Platform `licensing` schema. NIPR integration moves to SF. |
| Market — carrier directory, appointments, appetites, availability | **SF** | Was previously AH-Platform `market` schema. Carrier relationships are Renegade-managed. |
| Producer identity — NPN, license, appointment status | **SF** | Was AH-Platform `identity` per [[adrs/adr-004-canonical-domain-model\|ADR-004]] §6. **Amendment to ADR-004 needed** — producer identity SoR shifts to SF. |
| Profile — agent public marketplace profile (bio, photo, marketplace listing) | **AH** | AH product surface for the agency marketplace |
| Onboarding — agent signup lifecycle, agency affiliation flow | **AH** | AH product surface |
| Lead-gen — leads from various capture surfaces | **Shared platform** | Common lead-gen platform; each lead carries `source_of_reference ∈ {SF, AH}` attribution |

### Phase B AH integration: selective, not subset

When Phase B starts (M4), AH integration is **narrowly scoped to aggregates AH uniquely owns**:

- `canonical.agent_profile` (from AH `profile` schema): marketplace-facing agent profile data
- `canonical.onboarding_progress` (from AH `onboarding` schema): agent signup lifecycle state
- `canonical.lead` (from the shared lead-gen platform): leads with `source_of_reference` attribution

That's it. Three aggregates. Everything else AH-Platform was previously slated to own (billing, licensing, market, producer identity) consolidates into SF.

### What this means for AH-Platform `crm` cutover

The previously-planned AH-Platform `crm` schema fill (master plan Phase B M5 — Lead/Opportunity/Pipeline/Account/Contact) **is no longer needed for ARIA's purposes**. SF already holds CAP for both Renegade-direct and AH-agency policies. AH-Platform `crm` may still be built for AH product surfaces (the agency-facing portal), but ARIA does not project from it.

This is a material reduction in cross-team dependency for ARIA's Phase B timeline.

## Rationale

- **Pilot velocity**: SF-only Phase A drops two of three ingestion adapters (~30% of M3 deliverables). Faster ship; earlier validation of the model.
- **Renegade-wholesale-model alignment**: if Renegade is the wholesale provider, billing/commissions/licensing/market belong in Renegade's regulated systems, not in the agency-portal product (AH). Consolidating into SF matches business reality.
- **Reduces AH-Platform critical path**: previously the AH-Platform `crm` schema fill was a Phase B M5 blocker for canonical lead/opportunity/pipeline. Now those aggregates source from SF; AH-Platform's `crm` work proceeds at its own pace for AH product surfaces.
- **Producer identity in SF, not AH-Platform**: licensing (NIPR) lives where the regulated identity lives. Splitting producer identity across two SoRs was always going to require crosswalks; consolidating in SF eliminates the crosswalk for the bulk of producer attributes (NPN, license, appointment), leaving AH-Platform `identity` as a thin layer for AH product-surface-specific identity only.
- **Lead-gen as a shared platform with attribution**: respects that leads can originate from either Renegade-direct flows (SF Lead) or AH marketplace flows (AH lead). One canonical aggregate with a `source_of_reference` discriminator handles both.

## Consequences

### Locked ADRs that need amendment

- **[[adrs/adr-004-canonical-domain-model|ADR-004]] §6**: states "identity resolution service in AH-Platform `identity` schema." Producer identity now in SF. Needs amendment by core engineering authority (Renegade core eng owns ADR-004; this ADR-021 cannot directly amend it but flags the discrepancy).
- **[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]]**: Phase A ingestion drops to SF-only. Revised 2026-05-18 (this ADR's effective date) to reflect the new Phase A scope.

### Direct downstream impact

- **Three-wire implementation plan**: Phase A timeline tightens. M3 deliverables drop AH-Platform adapter and AH-legacy bridge. Ready-to-start checklist still has the 8 items; one item simplifies (no AH-Platform team coordination needed).
- **Master plan aggregate priorities**: re-shuffle. Billing, commissions, licensing, market, producer-identity aggregates move from "Phase B/C AH-sourced" to "Phase B/C SF-sourced" (still SF-CDC + Bulk hybrid path; just simpler SoR mapping).
- **Identity service v1**: scope shrinks. SF Contact/Account → `renegade_party_id` bootstrap is sufficient for Phase A. AH-Platform crosswalk to onboarding/profile-specific identity becomes a Phase B optional add-on.

### Risk

- **Risk: "consolidation into SF" is a larger product decision than ARIA scope.** Moving billing, commissions, licensing, and market into SF is not strictly an ARIA call — it requires product, engineering, and finance alignment. ARIA's plan should *assume* this and proceed, but with an explicit dependency tracked: "Renegade-wholesaler operational model in SF must be ratified by product/finance before Phase B aggregates that depend on these domains land in canonical." If product/finance say "actually, billing stays in AH," ARIA's Phase B AH-integration scope expands accordingly.
- **Risk: SF data quality for the consolidated domains.** Today's SF VRNA holds CAP cleanly but doesn't yet hold billing/commissions/licensing/market data in the shape Renegade-wholesale model implies. Those records may need to be created or migrated into SF before they can be canonical sources. Tracked as part of the wholesale-operational-model rollout, not as an ARIA Phase A blocker.
- **Risk: pilot success criteria.** The pilot judges Phase A on SF-only ingestion → canonical store → GraphQL/SSE → one Renewal-Agent canary. The multi-source claim from ADR-007 P1 ("canonical platform layer abstracts agents from underlying CRMs") is not validated until Phase B AH integration lands. Acceptable for a pilot; documented here.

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
- **Renegade wholesale entity setup in SF**: is SF the only system of record for wholesale books, or does an external accounting system (NetSuite, etc.) also play a role? Affects `canonical.billing_invoice` and `canonical.commission` aggregate sourcing.
- **Producer identity migration**: NPN/license data currently exists in AH-Platform `licensing` (per ADR-004 §6) — does that data already mirror to SF, or does it need to be migrated? Affects identity service v1 timing.
- **Carrier-management migration**: carrier appointments / appetites / availability currently in AH-Platform `market` — same question. Migrate or mirror?
- **AH product-surface implications**: if billing/licensing/market move out of AH-Platform, what stays in AH-Platform's roadmap? Out of ARIA scope but worth flagging for product/engineering alignment.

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
| 2026-05-18 | Phase A SF-only pilot scope. Renegade-as-wholesaler model consolidates billing / commissions / licensing / market into SF. AH retains profile + onboarding. Lead-gen shared with source-of-reference attribution. | parakram |
| TBD | ADR-021 ratified at engineering meeting; ADR-004 §6 amendment authored separately by core engineering | — |
