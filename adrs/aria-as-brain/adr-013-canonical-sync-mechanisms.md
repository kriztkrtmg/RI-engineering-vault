---
title: ADR-013 Canonical sync mechanisms — per-source ingestion strategy
status: accepted
date: 2026-05-06
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, sync, ingestion, salesforce, agencyheight, cosmos, cdc, bulk-api]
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

The ARIA-as-Brain canonical store ([[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]]) projects from four heterogeneous source systems with very different change-feed mechanics:

- **Salesforce VRNA** — REST/SOAP API ~300K calls/day, Bulk API 2.0 ~150M records/day (separate budget), CDC + Platform Events delivery 25K/day combined (binding constraint), 1000 concurrent CometD/Pub-Sub subscribers.
- **AgencyHeight-Platform** — in-process Spring `@TransactionalEventListener` on transaction commit; no external publishing yet.
- **AgencyHeight-legacy** — existing Kafka producer + 70+ consumer handlers in `worker` module.
- **Cosmos** — dormant; Kafka consumer-only for `EVENT_ENTITY_MODIFIED`; no producer; sunsetting per [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012]].

The user's near-realtime requirement plus the SF event-delivery cap forced a re-evaluation: a single CDC-everything strategy hits the 25K/day cap fast as the agent fleet scales. The right shape is a hybrid that respects each source's strengths and avoids the cap without paying for an SF add-on license.

## Decision

**Hybrid mixed-cadence ingestion, source-specific.**

| Source | Hot path | Long-tail path | Drift repair |
|---|---|---|---|
| Salesforce | Salesforce streaming (CDC or Pub/Sub API) for ~10 hot event types: Policy bind/cancel/lapse, Endorsement applied, Quote received, Account merge | 5-min Bulk API 2.0 pull (or custom Batched Platform Event carrying changed IDs in JSON) | 15-min Bulk API reconciler against `LastModifiedDate > :checkpoint` |
| AgencyHeight-Platform | `@TransactionalEventListener(phase = AFTER_COMMIT)` adapter publishes onto canonical event backbone; `BaseEntity.agencyId` resolved to canonical agency ID before publish | — (single mechanism is sufficient) | — |
| AgencyHeight-legacy | Bridge from existing internal Kafka topics directly onto canonical event backbone; do not wait for AH-Platform `crm` cutover | — | — |
| Cosmos | Polling-only — 5-min reconciler reads `updated_at`-watermark on `party`, `vehicle`, `dwell` tables, publishes canonical events. Dies when Cosmos sunsets. | — | — |

**Streaming push (SSE / WebSocket / etc.) is consumer-facing only.** Agents and UIs subscribe to streams from ARIA's gateway; ingestion between source systems and ARIA happens on the canonical event backbone. The choice of backbone technology is deferred (see Charter [[adrs/aria-as-brain/adr-011-aria-as-brain-charter|ADR-011]] open question 1).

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

**Why polling-only for Cosmos:** Cosmos is dormant and sunsetting per [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012]]. Adding a producer to a Java 11 / SB 2.4 service that's about to be decommissioned is wasted effort. Polling reconciler is simpler and dies with the service.

**Why "streaming consumer-facing only":** mixing inbound and outbound streaming protocols on the same primitive is a footgun. Salesforce streaming (CometD or gRPC Pub/Sub) is the mechanism for SF→ARIA. The agent gateway's SSE channel is the mechanism for ARIA→agents. Different transports for different concerns.

## Implementation

| Phase | Deliverable |
|---|---|
| Phase A (M1–M3) | SF streaming bridge for `policy.bound.v1` end-to-end (one CDC subscription, one canonical projection). 15-min reconciler MVP. AH-legacy bridge for lead/opportunity/account events. AH-Platform `@TransactionalEventListener` adapter for `UserRegisteredEvent` / `LeadSubmittedEvent` etc. Cosmos polling reconciler if disposition is migrate (per ADR-012). |
| Phase B (M4–M6) | Hot set expanded to ~10 sObject types. 5-min Bulk API 2.0 pull or custom Batched Platform Event in production. Sync SLO p95 source→canonical <60s. AH-Platform `crm` writes flow into canonical via the adapter once AH-Platform team's schema fill lands. |
| Phase C (M7–M9) | AH-legacy bridge retired in favor of AH-Platform-only writes. Cosmos data migration completed; reconciler decommissioned. |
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
| 2026-05-06 | Cosmos polling-only confirmed; aligned with [[adrs/aria-as-brain/adr-012-cosmos-disposition\|ADR-012]] sunset path | parakram |
