---
title: Source-of-authority matrix v0
status: draft
date: 2026-04-29
tags: [zero-touch, sor, ownership, canonical, contract]
---

# Source-of-authority matrix v0

Companion to [[adrs/adr-004-canonical-domain-model]]. Authoritative answer to "who owns this aggregate?" — for every entity an agent might read or mutate.

**Reading the matrix:**
- **SoR (today)** — where the truth currently lives in production. Reality, not aspiration.
- **SoR (target)** — where the truth should live after ADR-004 is implemented.
- **Mutation path** — how a vendor agent or human action changes this aggregate. Always routed through the command router; the router knows which downstream system to write.
- **Canonical projection** — what gets materialized in the canonical read store on ARIA's substrate.
- **Migration** — how we get from "today" to "target" without breaking production.

## Insurance domain — regulated

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Policy** | Salesforce `VRNA__Policy__c` | Salesforce (unchanged — regulated) | Command router → SF REST + Briza/QuoteRush side effects | `canonical_policy` table (carries `primary_producer_id` + `sub_producer[]` with commission-split fields); `policy.bound.v1` and lifecycle events | SF Platform Events for every state change; new bridge service publishes to canonical bus |
| **Coverage** | Salesforce `VRNA__Coverage__c` (managed) | Salesforce (unchanged) | Command router → SF (read-only on managed object except via supported APIs) | `canonical_coverage` (denormalized for query) | Same as Policy — Platform Event fan-out |
| **Endorsement** | Salesforce `VRNA__Change_Request_Endorsement__c` | Salesforce (unchanged) | Command router → SF | `canonical_endorsement`; `policy.endorsement.requested/applied.v1` | Platform Events |
| **Quote** | Salesforce `Quote__c` + carrier integrations (Briza, QuoteRush) | Salesforce (carrier responses normalized in canonical) | Command router → SF + carrier API/RPA | `canonical_quote`; `quote.requested/received/normalized.v1` | New Platform Events for `Quote__c` state changes |
| **Quote_Request** | Salesforce `Quote_Request__c` | Salesforce (unchanged) | Command router → SF | `canonical_quote_request` | Same |
| **Underwriting Submission** | Salesforce `Underwriting_Submission__c` | Salesforce (unchanged) | Command router → SF | (denormalized into Quote projection) | Same |
| **Renewal** | Salesforce status picklists (it's a *view*, not a table) | Canonical store + cron → emits `policy.renewal.window.opened.v1` from canonical projection | Cron job that scans `canonical_policy` for upcoming expirations | `canonical_renewal` (synthetic aggregate, computed) | New — invent the renewal aggregate as a first-class canonical entity since SF doesn't have one |
| **Cancellation** | SF status picklist | Canonical (synthetic, like renewal) | Command router → SF + canonical cancellation event | `canonical_cancellation` | New |
| **Claim** | **Does not exist anywhere** | Renegade-built service (Phase 12 from ADR-003 backlog) | Direct to claims service; canonical events | `canonical_claim` | Greenfield — no migration |

## Customer / party / asset

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Party / Insured** (Person or Org) | Cosmos `party` + `person` + `organization` (cleanest model); shadowed in SF `Account`+`Contact` and AgencyHeight `Account`+`Contact` | Cosmos until sunset; then canonical `canonical_party` table | Command router → identity service for create/merge; legacy writes to Cosmos until decoupled | `canonical_party` | Cosmos publishes existing `EVENT_ENTITY_MODIFIED` into canonical bus; canonical_party seeded from Cosmos with crosswalks established |
| **Account / Customer** (the policy-holder bundle) | SF `Account` (40+ custom fields) + AgencyHeight `Account` (separate, redundant) | SF `Account` for policy-holder context; AgencyHeight `Account` deprecated for *insureds*; AgencyHeight `Account` retained only for *agency entity* (different concept) | Command router | `canonical_account` (insured) — distinct from `canonical_agency` | Crosswalk SF.Account ↔ AH.Account; retire AH.Account-as-insured shape; keep AH.Account-as-agency |
| **Contact** | SF `Contact` + AgencyHeight `Contact` + Cosmos `contact` (phone/email/address as separate rows) | Canonical `canonical_party` is the human; contact channels are projections | Command router → identity service | Channels embedded in `canonical_party` | Crosswalk all three; deprecate AgencyHeight.Contact for insureds |
| **Vehicle (Asset — auto)** | SF `Vehicle__c` (insured/policy-bound) + Cosmos `vehicle` (canonical with 70+ columns) + AgencyHeight `Vehicle` (rater context) | Cosmos as authoritative master; SF holds policy-bound pointer | Command router writes to Cosmos master; SF link maintained via projection | `canonical_asset` (with `asset_type=vehicle` discriminator) | Reconcile three Vehicle records per VIN; canonical key = `(vin, party_id)` |
| **Driver** | SF `Driver__c` + Cosmos `driver` + AgencyHeight `Driver` | Cosmos as authoritative; canonical model bridges | Command router | `canonical_party` (driver is a person sub-type) | Cosmos.driver inherits from Cosmos.person — preserve the relationship |
| **Property / Dwelling** | SF `Property__c` + Cosmos `dwell` (with legacy carrier JSONB blobs to drop) + AgencyHeight `Property` | Cosmos master (sanitized); SF link via projection | Command router | `canonical_asset` (with `asset_type=dwelling`) | Drop `safeco_jb`, `mercury_jb`, `encompass_jb` JSONB columns during migration; preserve data only if any active carrier consumer exists (verify and document) |

## Lead / opportunity / pipeline

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Lead** | AgencyHeight `Lead` (Spring Boot 2.7) | AgencyHeight (legacy migrates to AH-Platform `crm.leads` once schema implemented; canonical events publish from whichever is current) | Command router → AgencyHeight (today) → AH-Platform (target) | `canonical_lead` | AgencyHeight (SB 2.7) feature-frozen for CRM; new lead features land in AH-Platform `crm` schema |
| **Opportunity** | AgencyHeight `Opportunity` + SF `Opportunity` (separate concepts!) | AH-Platform `crm.opportunities` for marketplace; SF `Opportunity` for binder workflow | Command router resolves which | `canonical_opportunity` (unified) | Document the AH-Opp vs. SF-Opp semantic split; canonical model collapses them via discriminator |
| **Pipeline** | AgencyHeight `Pipeline` + `PipelineStage` tables (real entities) + SF picklist-views (synthetic) | AgencyHeight as SoR; SF picklist-views generate canonical events at transition | Command router writes to authoritative system | `canonical_pipeline_stage_transition` | New events: SF picklist changes emit `opportunity.stage.changed.v1` |
| **Submission** (the marketplace concept, distinct from underwriting submission) | AgencyHeight `Submission` (with carrier rater context) | AgencyHeight (unchanged) | Command router | `canonical_quote_request` (the canonical view collapses marketplace submission + SF quote_request) | Crosswalk by reference number |

## Producer / agency / identity

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Agent / Producer** | SF `User` + AgencyHeight `Agent` + Auth0 user | AH-Platform `identity` schema as authoritative; Auth0 as auth provider; SF user mirrored | Command router → AH-Platform identity service | `canonical_producer` | Bootstrap: Auth0 sub + NPN as canonical key; crosswalk to SF.UserId and AgencyHeight.Agent.Id |
| **Agency** | AgencyHeight `Agency` + SF `Agency__c` (custom) + AgencyHeight Platform (intended) | AH-Platform `identity.agencies` | Command router | `canonical_agency` | Federate from AgencyHeight; SF Agency__c becomes projection |
| **User identity (auth)** | Four systems (SF native, Keycloak ×2, Auth0) | Auth0 only | Auth0 RBAC | `canonical_party` w/ `auth0_sub` crosswalk | Phased migration; SF gets SAML federation; Cosmos + AgencyHeight (old) migrate off Keycloak |

## Subscription / billing / commission

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Subscription** (agency's subscription to AgencyHeight) | AgencyHeight `Subscription` + Stripe | AgencyHeight (unchanged) — different concept from policy premium | Command router → AgencyHeight + Stripe | `canonical_subscription` (separate from `canonical_payment` for premium) | None |
| **Premium Payment** | AgencyHeight (agency-bill via Ascend) + carrier (direct-bill) | AgencyHeight for AB; canonical for DB via carrier event ingestion | Command router | `canonical_payment` | Add carrier-side ingestion adapters |
| **Commission Statement** | None — manual today, Phase 11 of vision | Canonical service to be built | Command router | `canonical_commission` | Greenfield; phase-11 vision |

## Documents

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Policy documents** (declarations, ID cards) | SF Files / `Document_Item__c` + Kaleidoscope parsing | SF Files for binding; canonical references for retrieval | Command router | `canonical_document_ref` (pointer with metadata, not contents) | Inventory existing storage; standardize on S3 with SF references |
| **E-sign packages** | DocuSeal + `ESign_Submission__c` | DocuSeal (unchanged); canonical ref | Command router | `canonical_document_ref` (e-sign type) | None |
| **Loss runs / supplemental apps** | Mostly email + ad-hoc | Canonical document service (Phase 12 / commercial-lines complexity) | Command router | `canonical_document_ref` | Greenfield |

## Communication

| Aggregate | SoR (today) | SoR (target) | Mutation path | Canonical projection | Migration |
|---|---|---|---|---|---|
| **Outbound communication** (email, SMS, voice) | SF + Twilio + ad-hoc | Communication Agent (vendor-built per ADR-003) writes to canonical events | Vendor agent → canonical events | `canonical_communication` | Greenfield via vendor build |
| **Customer communication preferences** | Scattered (SF prefs, AgencyHeight prefs) | `canonical_party` preferences attribute | Command router → identity service | Embedded in `canonical_party` | Reconcile; conservative defaults |

## Aggregates explicitly NOT in scope for v0

- **Marketing automation / campaigns** — separate AgencyHeight concept; not part of customer lifecycle agents.
- **HR / org chart** — out of scope.
- **Internal financial accounting** — Renegade's GL is not part of this surface.
- **Internal Renegade product analytics** — separate event spine, doesn't need canonical model.

## Decision rights

- **Adding an aggregate to the matrix**: requires update to this doc + ADR if it changes SoR for an existing aggregate.
- **Changing a SoR target**: ADR required. Migration plan must include events-replay impact and any vendor-agent contract impact.
- **Vendor cannot designate SoR.** Renegade core engineering is sole authority. Per ADR-003, this is non-negotiable.

## Open questions

- AH `Account` vs. `Agency` semantic — confirm exactly when they overlap and when they don't.
- Do we treat "Driver" as a sub-type of `canonical_party` or as its own aggregate? Cosmos models it as Person→Driver inheritance; SF as `Driver__c` distinct entity. Recommend Person-sub-type to avoid duplication, but flag risk that LLMs may confuse the two.
- Which carrier statements does Phase 11 commission service need to read first? Drives MVP scope.
- Is `Submission` (marketplace) the same canonical thing as `Underwriting_Submission__c` in SF? Probably no — but the names will mislead vendor developers without clear documentation.
- How long do we run dual-write (AH old + AH-Platform new) for `Lead`, `Opportunity`, `Pipeline`?
