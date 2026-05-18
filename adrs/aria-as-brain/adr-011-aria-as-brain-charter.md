---
title: ADR-011 ARIA-as-Brain charter
status: proposed
date: 2026-05-06
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, canonical, charter, agentic]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-012-cosmos-disposition]]"
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]"
  - "[[adrs/aria-as-brain/adr-016-analytics-agent-and-authorization]]"
  - "[[adrs/aria-as-brain/adr-017-canonical-schema-namespace]]"
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
  - "[[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-020-claim-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-021-phase-a-pilot-scope-and-renegade-wholesaler-model]]"
  - "[[adrs/aria-as-brain/adr-022-monorepo-multi-module-structure]]"
predecessor_adrs:
  - "[[adrs/adr-003-zero-touch-co-build-model]]"
  - "[[adrs/adr-004-canonical-domain-model]]"
  - "[[adrs/adr-007-renegade-platform-vision]]"
---

# ADR-011: ARIA-as-Brain charter

## Context

ADR-003, ADR-004, and ADR-007 collectively reposition ARIA from a single product (quote RAG + 9 analytics reports + MCP server) into Renegade's canonical intelligence substrate. Each ADR addresses a slice — co-build model, canonical domain model, platform vision — but none of them frames ARIA-as-Brain as a coherent multi-quarter program.

The user's stated vision (2026-05-06): expand ARIA into the central data + intelligence substrate of Renegade. Hold canonical data; expose APIs and event streams that abstract Salesforce / AgencyHeight / Cosmos away from the agent layer; carry multiple purpose-built RAG indexes; capture every agent decision; serve near-realtime; offer time-travel.

This charter promotes the ARIA-as-Brain framing **above** ADR-003 / ADR-004 / ADR-007 as the operating program for the next 12 months. The companion ADRs (012–015) lock the architectural patterns the charter requires; the master plan ([[services/plans/aria-as-brain/master-plan]]) carries the phasing, capacity, sequencing, and verification details.

## Decision

ARIA expands into a five-concern program — canonical store, projector, multi-RAG, agent gateway, decision-trace store — owned by Renegade core engineering, non-delegable to vendors. The four locked architectural decisions confirmed 2026-05-06:

1. **Three-layer model: wire schema → canonical store → agent API.** `policy-submission/v1` (and the future endorsement / claim wire schemas) is the contract between services. ARIA's canonical store decomposes wire payloads into purpose-built aggregates for analytical/agentic/temporal reads. The agent API recomposes either wire-shape or per-aggregate views on demand.

2. **SF ingestion — hybrid CDC + Bulk.** Salesforce streaming for ~10 hot event types (sub-minute reactions); Bulk API 2.0 pull every 5 minutes for the long tail. No SF add-on license needed at this stage. See [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]].

3. **Agent transport — events primary.** Agents subscribe to canonical events; the request/response API serves stateful enrichment; no polling for change. See [[adrs/aria-as-brain/adr-014-aria-agent-surface|ADR-014]].

4. **Wire-schema family — hybrid.** Publish wire schemas only for high-stakes flows (`policy-submission/v1` exists; `endorsement-event/v1` and `claim-event/v1` planned). Everything else flows as canonical events.

A fifth decision — Cosmos disposition (freeze + migrate) — is addressed in [[adrs/aria-as-brain/adr-012-cosmos-disposition|ADR-012]].

## Rationale

- **ADR-004 framing is too narrow.** It treats canonical store as an extension of ARIA. Calling it the program lets the team reason about decision-trace, multi-RAG, agent surface, ingestion strategy, and identity as one coherent thing rather than four overlapping ones.
- **The wire schema reveal changes the substrate input.** Cosmos-schema-the-library was always the sketch; `policy-submission/v1` is what services actually use. The charter formalizes the wire schema as Layer 1 and lets the team build codegen rather than hand-written DTOs.
- **The agent surface reframe matters.** Polling REST for change is the antipattern; events-primary with stateful enrichment is the correct shape. This drives auth, scope narrowing, decision-trace logging, and vendor integration design.
- **SF capacity research changes ingestion economics.** With Bulk API 2.0's separate budget, hybrid CDC + bulk avoids the 25K/day event cap entirely without requiring an add-on license.
- **Decision-trace as moat is non-negotiable** (ADR-007 P3). The charter promotes it from "extension of `aria_sessions`" to first-class concern with its own retention tiering, schema, and eval-harness integration.

## Consequences

- **ARIA team scales to 3 by M3.** Owns canonical store, projector, multi-RAG, decision-trace, agent gateway. AH-Platform team owns identity-resolver and command-router (per ADR-004 §6).
- **AH-legacy CRM feature freeze enforced** through M6 to free engineering capacity for canonical model.
- **Cosmos sunset begins in Phase B** post-disposition execution.
- **Vendor (Prixa) cannot contribute to substrate** (ADR-007 P3). They build agents on top.
- **Existing ARIA chat / 9 reports / MCP server stay green** through the expansion — every migration tagged additive-only with kill-switches.
- **Five new ADRs (011–015) are created** to lock the architectural patterns. Tech choices (event backbone, schema registry, vector store, request/response framework, observability stack) are deferred to engineering meeting and build phase.

## Open questions

This ADR is `proposed` until the engineering meeting addresses the open questions listed in the [[services/plans/aria-as-brain/master-plan#Open questions for engineering review|master plan]]. The 4 user-confirmed decisions are locked; the 20 open questions require team alignment before the ADR flips to `accepted`.

## References

- [[services/plans/aria-as-brain/master-plan]] — full plan, phasing, capacity, verification
- [[adrs/aria-as-brain/adr-012-cosmos-disposition]]
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]]
- [[adrs/aria-as-brain/adr-015-decision-trace-schema-and-retention]]
- [[adrs/adr-003-zero-touch-co-build-model]] — co-build engagement model
- [[adrs/adr-004-canonical-domain-model]] — Option C; predecessor canonical-store framing
- [[adrs/adr-007-renegade-platform-vision]] — platform principles P1–P10
- [[services/aria]] — current service note
- [[renegade_roadmap/zero-touch/source-of-authority]] — 21 canonical aggregates
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — 75+ canonical events
- [[renegade_roadmap/zero-touch/identity-resolution]] — `renegade_party_id` + crosswalk

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-06 | Charter created; 4 architectural decisions locked; 20 open questions parked for engineering meeting | parakram |
