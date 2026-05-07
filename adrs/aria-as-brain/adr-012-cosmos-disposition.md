---
title: ADR-012 Cosmos service disposition — already deprecated
status: accepted
date: 2026-05-06
revised: 2026-05-07
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, cosmos, sunset, canonical, party, asset]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
predecessor_adrs:
  - "[[adrs/adr-004-canonical-domain-model]]"
related_services:
  - "[[services/cosmos]]"
  - "[[services/cosmos-schema]]"
  - "[[services/aria]]"
  - "[[services/agencyheight-platform]]"
---

# ADR-012: Cosmos service disposition — already deprecated

> **Revised 2026-05-07.** Original disposition was "freeze + migrate." User clarified that **Cosmos is already deprecated and out of use** — there is no active data sitting in Cosmos awaiting migration. The disposition is therefore not a planned action but a recognition of current state.

## Context

[[services/cosmos]] (CAPT — Contact, Account, Policy, Transaction) was historically the authoritative source for Party (person/organization), Asset (vehicle/dwelling), Driver, and Coverage data. It ran on Java 11, Spring Boot 2.4. As of 2026-05-07 the service is deprecated and out of active use; no live consumers depend on it; no live producers write to it.

[[services/cosmos-schema]] (the library) was earlier proposed as the seed for `renegade-domain`. That direction is superseded by `policy-submission/v1` (the JSON Schema family the team has already published for service-to-service communication). cosmos-schema-the-library is JVM-only and was never adopted broadly; it is sunset alongside the running Cosmos service.

`canonical_party` / `canonical_asset` / `canonical_vehicle` / `canonical_dwelling` source from Salesforce (via `policy-submission/v1` wire payloads + VRNA objects) and AgencyHeight-Platform identity, not from Cosmos.

## Decision

**Cosmos service is already deprecated. No migration project is needed.** Mark the service as decommissioned in the service inventory; archive the repo; remove from active monitoring.

cosmos-schema-the-library is sunset; the JSON Schema wire-format family supersedes it.

## Rationale

- **Cosmos is already out of use.** No live producers, no live consumers; nothing to migrate. The earlier "freeze + migrate" framing assumed live data; that assumption is wrong as of 2026-05-07.
- **The schema library was never the contract.** `cosmos-schema` published only JVM JARs; consumers were limited to Cosmos itself. The `policy-submission/v1` JSON Schema family is what services actually use today.
- **Cosmos modernization is irrelevant** — the ARIA-as-Brain charter ([[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]) consolidates intelligence and read substrate under ARIA. Reviving a deprecated service has no benefit.

## Implementation

The "migration" reduces to administrative cleanup:

| Action | Owner |
|---|---|
| Mark Cosmos service status `deprecated` in service inventory ([[services/cosmos]]) | Service-note maintainer |
| Archive Cosmos repo on GitHub (read-only) | Cosmos repo owner |
| Remove Cosmos from active monitoring / dashboards / alerting | Ops |
| Confirm zero outstanding consumer references | All teams (audit) |

`canonical_party` / `canonical_asset` / `canonical_vehicle` / `canonical_dwelling` data flows from Salesforce (`policy-submission/v1` payloads + VRNA objects) and AgencyHeight-Platform identity, per [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms|ADR-013]].

## Consequences

- **No migration project.** Phase A and B don't carry a Cosmos workstream.
- **`canonical_asset` timeline simplifies** — sourced from SF directly; not blocked on Cosmos disposition.
- **One fewer service in the active inventory.** Service note and platform docs updated to reflect deprecation.
- **Risk: undiscovered Cosmos dependency surfaces.** Mitigation: cross-team audit during Phase A; if a live consumer is found, address that consumer's path off Cosmos as a one-off, not as a program-blocking issue.

## References

- [[services/plans/aria-as-brain/master-plan]] — phasing, verification, dependencies
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — umbrella charter
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — Cosmos polling-only ingestion during transition
- [[adrs/adr-004-canonical-domain-model]] §6 — predecessor framing of Cosmos disposition as a deferred ADR
- [[services/cosmos]] — service note
- [[services/cosmos-schema]] — library note (also being sunset)
- [[services/aria]] — destination canonical store

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-06 | Freeze + migrate option chosen over modernize-and-keep or defer-to-Phase-B | parakram |
| 2026-05-07 | Revised: Cosmos already deprecated and out of use; no migration project needed; reduce to administrative cleanup (mark service deprecated, archive repo, remove from monitoring) | parakram |
