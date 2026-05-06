---
title: ADR-012 Cosmos service disposition — freeze and migrate
status: accepted
date: 2026-05-06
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

# ADR-012: Cosmos service disposition — freeze and migrate

## Context

[[services/cosmos]] (CAPT — Contact, Account, Policy, Transaction) is the current authoritative source for Party (person/organization), Asset (vehicle/dwelling), Driver, and Coverage data. It is also dormant — 2 commits in the last 6 months — running on Java 11, Spring Boot 2.4. ADR-004 §6 punted on Cosmos's future ("either modernize or migrate-and-freeze").

[[services/cosmos-schema]] (the library) was earlier proposed as the seed for `renegade-domain`. That direction is now superseded by `policy-submission/v1` (the JSON Schema family the team has already published for service-to-service communication). cosmos-schema-the-library is JVM-only and was never adopted broadly; it is sunset alongside the running Cosmos service.

The disposition decision is a hardstop for `canonical_asset` (vehicle + dwelling) at M8, because the canonical store needs an authoritative source.

## Decision

**Freeze the Cosmos running service. Migrate party / asset / vehicle / dwelling data into ARIA's canonical store. Sunset the running Cosmos service.**

cosmos-schema-the-library is also sunset; the JSON Schema wire format family supersedes it.

## Rationale

- **Cosmos-the-service is dormant.** Modernizing it (Java 11→17, Spring Boot 2.4→3.x, drop legacy carrier JSONB blobs in place) costs ~2 FTE for Q3–Q4. Migrating its data into ARIA costs less and consolidates the canonical store under one team.
- **Two canonical-ish stores is worse than one.** If Cosmos modernizes and stays as Party/Asset SoR, ARIA still has to project from it. The canonical store now has two upstream sources of truth for the same aggregates, plus the SF/AH dependencies. Single-store consolidation is operationally simpler.
- **Legacy carrier JSONB blobs (`safeco_jb`, `mercury_jb`, `encompass_jb`)** on the `dwell` entity must be dropped regardless of disposition. Migrating those out of Cosmos is the same work whether the service stays or sunsets.
- **The schema library was never the contract.** `cosmos-schema` published only JVM JARs; consumers were limited to Cosmos itself. The `policy-submission/v1` JSON Schema family is what services actually use today. Investing more in cosmos-schema is wasted effort.
- **Cosmos modernization fights the program goal.** The ARIA-as-Brain charter ([[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]) consolidates intelligence and read substrate under ARIA. Reviving a dormant service to keep it as a peer SoR is the opposite direction.

## Implementation

| Phase | Action |
|---|---|
| Phase A (M1–M3) | Disposition ADR finalized (this document); stakeholders notified; freeze enforced at PR-review for Cosmos repo. Plan migration approach against `policy-submission/v1` and canonical aggregates. |
| Phase B (M4–M6) | Migration executed. `canonical_party` (the parts owned by Cosmos), `canonical_asset` (vehicle), `canonical_asset` (dwelling), `canonical_driver` populated from Cosmos via one-time hydration plus 5-min reconciler during transition. Parity checker validates fidelity. Carrier JSONB blobs dropped during transit; only structured fields preserved. |
| Phase C (M7–M9) | Cosmos service decommissioned. ARIA-canonical is the SoR for Party / Asset / Driver. Read paths cut over. Cosmos repo archived. |

Specific tooling for migration (one-time hydration script, parity checker, decommission steps) is determined at build time, not in this ADR.

## Consequences

- **One fewer service to operate.** Java 11 / SB 2.4 stack stops being a security and maintenance liability.
- **`canonical_asset` timeline holds at M8** because Phase B executes the migration.
- **cosmos-schema library users** (currently Cosmos itself) need to be migrated to the JSON Schema codegen path. Low impact since adoption was narrow.
- **Cosmos-team capacity freed** — those engineers can be redirected (or off-boarded) once the migration completes.
- **Risk: data loss during transit.** Mitigation: parity checker compares ARIA canonical against Cosmos truth for the migration window; cutover only after parity holds for 30 days; reversibility via event replay.
- **Risk: undiscovered consumers of Cosmos data.** Mitigation: enumerate Cosmos's current read paths in Phase A; communicate the freeze widely; provide ARIA-canonical equivalents before decommission.
- **Risk: legacy carrier JSONB still needed by some carrier integration.** Mitigation: audit Cosmos's `safeco_jb` / `mercury_jb` / `encompass_jb` references in Phase A; if active consumer found, treat as a separate migration.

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
