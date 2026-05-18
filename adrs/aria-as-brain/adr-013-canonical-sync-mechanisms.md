---
title: ADR-013 Canonical sync mechanisms — per-source ingestion strategy
status: accepted
date: 2026-05-06
revised: 2026-05-18
amended_by:
  - "[[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model]]"
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, sync, ingestion, salesforce, agencyheight, cosmos, cdc, bulk-api, pilot]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-012-cosmos-disposition]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
predecessor_adrs:
  - "[[adrs/adr-004-canonical-domain-model]]"
related_services:
  - "[[services/aria]]"
  - "[[services/salesforce]]"
  - "[[services/agencyheight]]"
  - "[[services/agencyheight-platform]]"
  - "[[services/cosmos]]"
---

# ADR-013: Canonical sync mechanisms — per-source ingestion strategy

## Context

> **Revised 2026-05-07.** Cosmos removed (already deprecated; see [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012]]).
>
> **Revised 2026-05-18 ([[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model|ADR-021]]).** Phase A scope narrowed to **Salesforce only**. Phase B AH integration runs on two tracks: (1) AH-unique aggregates `canonical.agent_profile`, `canonical.onboarding_progress`, `canonical.lead`; (2) non-Renegade-wholesaled CAP + billing + commissions + market via AH-Platform `crm` / `billing` / `market` schemas. Dual-wholesaler model: Renegade is one of N wholesalers; AH agencies may use others. Canonical aggregates carry `wholesaler_id` discriminator.

The ARIA-as-Brain canonical store ([[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]]) projects from three heterogeneous source systems with very different change-feed mechanics:

- **Salesforce VRNA** — REST/SOAP API ~300K calls/day, Bulk API 2.0 ~150M records/day (separate budget), CDC + Platform Events delivery 25K/day combined (binding constraint), 1000 concurrent CometD/Pub-Sub subscribers.
- **AgencyHeight-Platform** — in-process Spring `@TransactionalEventListener` on transaction commit; no external publishing yet.
- **AgencyHeight-legacy** — existing Kafka producer + 70+ consumer handlers in `worker` module.

The user's near-realtime requirement plus the SF event-delivery cap forced a re-evaluation: a single CDC-everything strategy hits the 25K/day cap fast as the agent fleet scales. The right shape is a hybrid that respects each source's strengths and avoids the cap without paying for an SF add-on license.

## Decision

**Hybrid mixed-cadence ingestion, source-specific.**

**Phase A (SF-only pilot per [[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model|ADR-021]]):**

| Source | Hot path | Long-tail path | Drift repair |
|---|---|---|---|
| Salesforce | Salesforce streaming (CDC or Pub/Sub API) for the enumerated hot-set below (6 events Phase A + 4 events Phase B = 10 total) | 5-min Bulk API 2.0 pull (or custom Batched Platform Event carrying changed IDs in JSON) | 15-min Bulk API reconciler against `LastModifiedDate > :checkpoint` |

**Phase B AH integration (per [[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model|ADR-021]]) — two tracks:**

*Track 1: AH-unique aggregates (wholesaler-independent):*

| Source | Aggregates owned | Mechanism |
|---|---|---|
| AgencyHeight-Platform `profile` | `canonical.agent_profile` | `@TransactionalEventListener(phase = AFTER_COMMIT)` adapter |
| AgencyHeight-Platform `onboarding` | `canonical.onboarding_progress` | same adapter |
| Lead-gen shared platform | `canonical.lead` (with `source_of_reference` attribution) | Design TBD — see ADR-021 open questions |

*Track 2: non-Renegade-wholesaled flows (depends on AH-Platform `crm` / `billing` / `market` schema fill):*

| Source | Aggregates (where `wholesaler_id != Renegade`) | Mechanism |
|---|---|---|
| AgencyHeight-Platform `crm` | `canonical.policy`, `canonical.account`, `canonical.contact`, `canonical.endorsement` rows (non-Renegade-wholesaled subset) | `@TransactionalEventListener` adapter on AH-Platform CRM domain events |
| AgencyHeight-Platform `billing` | `canonical.billing_invoice`, `canonical.commission` rows (non-Renegade-wholesaled) | same adapter |
| AgencyHeight-Platform `market` | `canonical.carrier_appointment` rows (non-Renegade wholesale + AH-direct carrier appointments) | same adapter |

AH-legacy Kafka bridge: only-if-needed for historical lead backfill or pre-AH-Platform `crm` schema data.

**Streaming push (SSE / WebSocket / etc.) is consumer-facing only.** Agents and UIs subscribe to streams from ARIA's gateway; ingestion between source systems and ARIA happens on the canonical event backbone. The choice of backbone technology is deferred (see Charter [[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]] open question 1).

### Salesforce hot-set enumeration (locked 2026-05-11)

**Phase A — 6 events GA by M3:**

1. `policy.bound` (`VRNA__Policy__c` status → Bound/Pending)
2. `policy.cancelled` (`VRNA__Policy__c` status → Cancelled)
3. `policy.lapsed` (`VRNA__Policy__c` status → Lapsed/Expired)
4. `policy.endorsement_applied` (`VRNA__Change_Request_Endorsement__c` CRUD)
5. `quote.received` (`Quote__c` with carrier response)
6. `account.merged` (SF duplicate-management merge)

**Phase B — +4 events GA by M6:**

7. `account.created` — AI Receptionist greeting
8. `lead.created` — AI Receptionist response (if Lead in SF; else AH event)
9. `submission.created` (`Underwriting_Submission__c`)
10. `claim.fnol_filed` — slot reserved; activates with Claims aggregate

**Everything else** flows via 5-min Bulk API 2.0 pull (Contact, Driver, Vehicle, Property, Document, Task, picklist tweaks, Commission, NIPR, Compliance). 15-min Bulk reconciler for drift repair.

**Volume estimate at current SF activity (60K policies, ~5-year avg lifecycle):**
- Phase A 6 events: ~405 events/day × 3 subscribers (projector + eval harness + archive) ≈ 1,215/day
- Phase B 10 events: ~525 × 3 ≈ 1,575/day

Both well under the 25K/day CDC cap with >10× margin.

**Gate G2 (end M2, ~2026-06-30):** Measure real pre-prod CDC volume. If trending past 5K/day with 3 subscribers, narrow before Phase B expansion. **Pattern A (batched custom Platform Event) — deferred unless Gate G2 shows >15K/day burning cap.**

## Rationale

**SF capacity model (research 2026-05-06):**
- REST/SOAP: ~300K/day — plenty for hourly admin jobs, on-demand reads, but not for agent-read substrate.
- Bulk API 2.0: ~150M records/day, 15K batches/day — independent of the event budget; effectively unlimited at our scale.
- CDC + Platform Events: 25K/day combined, count per subscriber. Binding constraint.
- Custom Platform Event payload max ~256KB — can carry thousands of changed IDs in one event delivery.

**Why not pure CDC for everything:** the agent fleet at full Renewal + Endorsement + Bind + Cross-sell + Cancellation scale will exceed 25K/day deliveries. Procuring an add-on license (~150K/day equivalent, 4.5M/month) costs money recurring; the hybrid avoids that.

**Why not pure batched/bulk:** the AI Receptionist and Bind-confirmation flows need sub-minute reactions. 5-min latency is a poor experience for "the customer is on the phone right now" workflows.

**The hot set is small** — ~10 sObject types where sub-minute matters. Most SF state changes (LastModifiedDate touches, picklist tweaks, premium recalcs) don't need real-time; 5-min cadence via Bulk API is fine.

**Why bridge AH-legacy directly instead of waiting for AH-Platform `crm` cutover:** legacy AH owns active Lead/Opportunity/Pipeline data today. Waiting for AH-Platform's `crm` schema fill (M5) before any canonical lead/opportunity events flow means Phase A and B canonical lead modeling is empty. Bridging legacy is throwaway code by design — it's deleted when AH-Platform `crm` accepts writes.

**Cosmos is no longer in the source-system list** (revised 2026-05-07; see [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012]]). Party / asset / vehicle / dwelling data flows from SF (`policy-submission/v1` payloads + VRNA objects) and AH-Platform identity.

**Why "streaming consumer-facing only":** mixing inbound and outbound streaming protocols on the same primitive is a footgun. Salesforce streaming (CometD or gRPC Pub/Sub) is the mechanism for SF→ARIA. The agent gateway's SSE channel is the mechanism for ARIA→agents. Different transports for different concerns.

## Implementation

| Phase | Deliverable |
|---|---|
| Phase A (M1–M3) | **SF only** (per ADR-021). SF streaming bridge for the 6 Phase A hot-set events end-to-end (CDC subscriptions, canonical projections). 15-min reconciler MVP. AH adapters deferred. |
| Phase B (M4–M6) | Hot set expanded to the full 10 SF events (adds account.created / lead.created / submission.created / claim.fnol_filed). 5-min Bulk API 2.0 pull or custom Batched Platform Event in production. Sync SLO p95 source→canonical <60s. **AH integration begins on two tracks**: (1) AH-unique aggregates (agent_profile, onboarding_progress, lead); (2) non-Renegade-wholesaled CAP / billing / commissions / market from AH-Platform `crm` / `billing` / `market` schemas, projected with `wholesaler_id != Renegade` discriminator. **AH-Platform `crm` schema fill remains a Phase B dependency** for non-Renegade-wholesaled projection. |
| Phase C (M7–M9) | AH-legacy bridge retained only if historical backfill demands it; otherwise skipped. Non-Renegade-wholesaled aggregates continue filling as AH-Platform `crm` populates. |
| Phase D (M10–M12) | Production hardening; backpressure tuning; gate G2 review of CDC volume vs the 25K cap; add-on license decision if needed. |

## Consequences

- **No SF add-on license required at this stage.** Reduces recurring SF cost; defers the procurement decision until measured volume warrants it.
- **Hybrid means two ingestion paths to operate per source.** Slightly more operational surface than single-path; mitigated by uniform canonical event output.
- **5-min latency for the long tail is acceptable for workflow agents** but **not** for AI Receptionist on chat / voice. The hot-set CDC subscription is therefore non-negotiable.
- **The custom Batched Platform Event approach requires a small Apex scheduled job** in Salesforce. This counts against Apex governor limits but is well within them at 5-min cadence.
- **Bridge code for AH-legacy is throwaway.** Engineering time is not lost when AH-Platform takes over; the legacy code path is removed cleanly.
- **Risk: hot-set CDC drift past 25K/day in production.** Mitigation: gate G2 in Phase A measures real volume; narrow the hot set further (move borderline event types to batched-PE) before procuring an add-on license.
- **Risk: bulk pull misses point-in-time changes** between cycles. Mitigation: 15-min reconciler catches anything CDC missed.

## References

- [[services/plans/aria-as-brain/master-plan]] — full SF capacity model, sync architecture, gate G2
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-012-cosmos-disposition]] — Cosmos sunset (dependency)
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — consumer-facing streaming
- [[adrs/adr-004-canonical-domain-model]] — predecessor canonical-store framing
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — event taxonomy + envelope
- [[services/aria]] — current ingestion path (hourly SOQL); to be extended
- [[services/salesforce]] — VRNA namespace, RI_ Apex patterns
- [[services/agencyheight-platform]] — `@TransactionalEventListener` boundary
- [[services/agencyheight]] — legacy CRM source

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-06 | Hybrid SF (CDC hot + Bulk long-tail) chosen over pure CDC, pure Bulk, or full-CDC + add-on license | parakram |
| 2026-05-06 | AH-legacy bridge throwaway before AH-Platform cutover | parakram |
| 2026-05-07 | Cosmos removed from source-system list (already deprecated per [[adrs/aria-as-brain/adr-012-cosmos-disposition\|ADR-012]] revision) | parakram |
| 2026-05-18 | Phase A scope narrowed to SF-only; AH integration deferred to Phase B and selectively scoped to 3 aggregates (agent_profile, onboarding_progress, lead). Renegade-as-wholesaler model consolidates billing/commissions/licensing/market into SF. See [[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model\|ADR-021]]. | parakram |
| 2026-05-18 (revised) | Dual-wholesaler correction: Renegade is one of N wholesalers; AH-Platform retains SoR for non-Renegade-wholesaled CAP / billing / commissions / market. Phase B AH integration expands to two tracks. Canonical aggregates gain `wholesaler_id` discriminator. AH-Platform `crm` schema fill remains a Phase B dependency. | parakram |
| 2026-05-11 | Hot-set enumerated: 6 Phase A events (policy.bound/cancelled/lapsed, endorsement_applied, quote.received, account.merged) + 4 Phase B events (account.created, lead.created, submission.created, claim.fnol_filed). Volume estimate 1,215/day Phase A, 1,575/day Phase B — both well under 25K cap. Gate G2 validates at end M2. Pattern A deferred unless cap pressure observed. | parakram |
