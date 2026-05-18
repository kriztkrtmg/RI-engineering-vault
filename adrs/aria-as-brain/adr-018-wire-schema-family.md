---
title: ADR-018 Wire-schema family — governance, versioning, registry
status: accepted
date: 2026-05-17
accepted: 2026-05-18
revised: 2026-05-18
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, aria, wire-schema, governance, json-schema, glue-registry, versioning, monorepo]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]]"
  - "[[adrs/aria-as-brain/adr-014-aria-agent-surface]]"
  - "[[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]]"
  - "[[adrs/aria-as-brain/adr-020-claim-event-wire-schema]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
---

# ADR-018: Wire-schema family — governance, versioning, registry

## Context

ADR-011 charter decision 4 (locked 2026-05-06) committed to a hybrid wire-schema family:

- `policy-submission/v1` (existing) — published, in use across services for CAP submissions
- `endorsement-event/v1` (planned, this ADR's sibling) — Greenfield wire schema for post-bind policy changes
- `claim-event/v1` (planned, this ADR's sibling) — Greenfield wire schema for claim FNOL + minimal lifecycle

Everything else (cancellation, renewal, payment, commission, activity, communication) flows as canonical Kafka events per `canonical-events-v0.md`, not as wire schemas.

The charter decision named the family but did not specify governance: how schemas are authored, where they live, how they are registered, how versions evolve, who owns approval, and what the migration window is for breaking changes. This ADR closes that governance gap before `endorsement-event/v1` and `claim-event/v1` are committed.

## Decision

**Wire schemas are JSON Schema documents authored in a single `renegade-domain` repository, registered to AWS Glue Schema Registry, and versioned per a published policy.**

### Authoring and storage

> **Revised 2026-05-18.** First draft specified a separate `github.com/renegade-org/renegade-domain` repo. Revised per the monorepo decision (separate ADR-022) to fold wire schemas into the existing ARIA monorepo as `aria/libs/renegade-domain/`. Publication artifacts to external registries (npm / Maven / PyPI / Go modules) remain unchanged; only the source location moves.

- All wire schemas live inside the ARIA monorepo at `aria/libs/renegade-domain/schemas/`. One directory per wire family:
  - `aria/libs/renegade-domain/schemas/policy-submission/v1.json`
  - `aria/libs/renegade-domain/schemas/endorsement-event/v1.json`
  - `aria/libs/renegade-domain/schemas/claim-event/v1.json`
- JSON Schema Draft 2020-12 is the authoring format.
- Generated client artifacts (JVM Maven, TypeScript npm, Go module, Python PyPI) live alongside under `aria/libs/renegade-domain/clients/`. CI generates and publishes on every merge to `main` from a `paths-filter`-triggered job watching `libs/renegade-domain/**`.
- Publishing the generated clients to external registries does not require the source repo to be public — CI publishes from a private repo using registry credentials. If raw `.json` schemas need to be public for vendor consumers (e.g., Prixa), a separate workflow step publishes them to a public S3 bucket or GitHub release on every merge.
- Schemas are owned by Renegade core engineering (architectural authority per ADR-007 P7). Vendors propose; cannot decide. CODEOWNERS entry for `libs/renegade-domain/` enforces core-eng review.

### Registration

- Every published wire schema is registered to **AWS Glue Schema Registry** in the same AWS account that hosts MSK (`108362741642`, us-east-1).
- Registry naming convention: `renegade-{wire-family}-v{N}`. E.g., `renegade-policy-submission-v1`, `renegade-endorsement-event-v1`, `renegade-claim-event-v1`.
- Glue compatibility mode: `BACKWARD` (new schema can read old data). Forces additive-only changes within a version.

### Versioning policy

Two classes of change:

| Change class | Rule |
|---|---|
| **Additive** — new optional field, new optional enum value, new optional nested object | Same version. Schema in Glue updates in place under `BACKWARD` compatibility. No ADR required. |
| **Breaking** — removed field, renamed field, required-field added, type change on existing field, enum value removed | New version (`vN+1`). Both versions co-published for a **dual-publish window**. Requires ADR amendment + consumer impact doc. |

**Dual-publish window**: **minimum 6 months** for any breaking change. The owning team:
1. Publishes `vN+1` schema and Glue registers it as a new registry entry.
2. Updates producers to emit `vN+1` events alongside `vN` (dual-publish).
3. Notifies all known consumers (catalogued in the wire-schema's consumer registry, see below).
4. Tracks consumer migration via the consumer registry until all consumers acknowledge migration.
5. At end of 6-month window — or when all consumers have migrated, whichever is later — producer drops `vN` emission. Glue retains the `vN` schema entry for historical replay.

For `policy-submission` specifically (already in production): a `v2` is not anticipated near-term. When it lands, the rules above apply.

### Consumer registry

Each wire schema's directory in `renegade-domain` carries a `CONSUMERS.md` file listing every known consumer:

- Service / agent name
- Owning team
- Last confirmed migration version
- Migration status (current, lagging, migrated)

This becomes the source of truth for "is the dual-publish window safe to close?"

### Hybrid family scope

The charter locked the hybrid family at 3 wires:

- `policy-submission/v1` (existing)
- `endorsement-event/v1` (greenfield, see [[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]])
- `claim-event/v1` (greenfield, FNOL-only scope, see [[adrs/aria-as-brain/adr-020-claim-event-wire-schema]])

**Adding a fourth wire schema requires a new ADR.** The threshold for adding one: the corresponding canonical event has external consumers (vendors, partners, integrators) who need a stable, well-typed contract beyond what raw canonical Kafka events provide. Internal-only consumers of canonical events do not justify a wire schema.

### Wire schema vs canonical event — when to use which

| Use canonical event (Kafka topic) when… | Use wire schema (this family) when… |
|---|---|
| Consumer is internal Renegade infra (projector, eval harness, archive) | Consumer is external (vendor agents like Prixa, partner integrations, ARIA's GraphQL recomposition for service-to-service compatibility) |
| Shape is simple, atomic, single-aggregate | Shape is a bundled multi-aggregate transactional payload, OR a high-stakes lifecycle event with regulatory exposure |
| Stable enough that schema drift can be tolerated with envelope-level metadata | Stable contract is required; consumers code against the JSON Schema directly |

Wire schemas are a **superset** of canonical events for high-stakes flows: every wire schema's payload structure corresponds to one or more canonical events, but with a published, versioned, code-generated client surface.

## Rationale

- **JSON Schema over Avro / Protobuf**: matches the existing `policy-submission/v1` format. Industry-standard for inter-service contracts; readable; tooling is mature.
- **AWS Glue Schema Registry over Confluent**: ADR-013's hybrid CDC+Bulk strategy uses AWS MSK; Glue integrates natively. Confluent Schema Registry would be a parallel managed service to operate. Glue is the existing org choice.
- **`renegade-domain` as a module inside the ARIA monorepo** (revised 2026-05-18): keeps wire schemas + canonical event taxonomy + generated clients in one place AND co-located with the services that consume them (projector + gateway). Atomic PRs across schema, projector mapping, and GraphQL resolver. Avoids the cosmos-schema fate (JVM-only library, narrow adoption). See ADR-022 for the broader monorepo decision.
- **6-month dual-publish window**: balances vendor lift (Prixa) with Renegade's right to evolve the contract. Shorter windows force consumers into firefighting; longer windows let stale code linger.
- **Consumer registry as a file in the schema directory**: low-tech, code-reviewable, lives next to the schema it tracks. Better than a separate ticket system or spreadsheet.

## Consequences

- **Renegade core engineering owns `renegade-domain` repo.** CODEOWNERS configured so wire-schema directories require core-eng review.
- **Vendors and partners code against generated clients**, not against raw JSON Schema documents. The generated TypeScript / Go / Python / JVM clients are versioned and published per the CI pipeline.
- **Phase A pre-flight**: ADR-018 lands before `endorsement-event/v1` or `claim-event/v1` are committed. Both depend on the governance rules in this ADR.
- **`policy-submission/v1` retroactively gains a CONSUMERS.md**: existing consumers (Kaleidoscope, Phoenix, AH-Platform, any external partner) need to be enumerated when this ADR is ratified.
- **Risk: schema sprawl** — additional wire schemas added without rigor. Mitigation: the "adding a fourth wire requires an ADR" rule above forces the threshold to be argued.
- **Risk: dual-publish window not honored** — producer drops `vN` before consumers migrate. Mitigation: consumer registry + Glue retains old schemas for replay; broken consumers can still consume archived events.

## Implementation

| Phase | Action |
|---|---|
| Phase A (pre-coding) | ADR-018 ratified at engineering meeting. `aria/libs/renegade-domain/` directory created with `schemas/` + `clients/` structure and CI path-filter for client generation. `policy-submission/v1` migrated into it. |
| Phase A (M3) | `endorsement-event/v1` and `claim-event/v1` schemas committed per their own ADRs (019, 020). Glue Schema Registry entries created. Generated clients published. |
| Phase A | `CONSUMERS.md` files populated for all 3 wires. |
| Phase B–D | Schema evolution per the additive/breaking rules above. First breaking-change scenario tests the 6-month dual-publish window discipline. |

## Open questions

- Where does `renegade-domain` repo live in terms of permissions/access? Confirm Renegade-org GitHub repo, who has merge rights. - renegade-org, Lives in aria as a separate module. - Monorepo
- Generated-client publication targets — Maven Central or Renegade-internal Maven repo? npm public or private? Default: internal where available; public for clients vendors need to fetch without auth (Prixa's Python client may need to be on a public repo or via signed download URL). - Will not think of Publication targets as the based is across larger spectrum of tech used such as python, go, salesforce apex, java, etc. 
- Whether `policy-submission/v1` needs a quick CONSUMERS.md retro-fill before this ADR moves to `accepted`. Recommendation: yes, do it during the engineering meeting. Go as per recommendations

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[adrs/aria-as-brain/adr-011-aria-as-brain-charter]] — charter decision 4 (hybrid wire family)
- [[adrs/aria-as-brain/adr-013-canonical-sync-mechanisms]] — MSK + Glue choice
- [[adrs/aria-as-brain/adr-014-aria-agent-surface]] — wire-schema responses on GraphQL + REST
- [[adrs/aria-as-brain/adr-019-endorsement-event-wire-schema]] — first companion wire spec
- [[adrs/aria-as-brain/adr-020-claim-event-wire-schema]] — second companion wire spec
- [[renegade_roadmap/zero-touch/canonical-events-v0]] — broader event taxonomy

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-17 | ADR drafted; governance + versioning + Glue registry proposed | parakram |
| 2026-05-18 | Engineering meeting ratified (P0-003 ✅). Status proposed → accepted. | parakram |
| 2026-05-18 (revised) | `renegade-domain` folded into ARIA monorepo as `aria/libs/renegade-domain/` per ADR-022. Generated client publication targets remain external registries; only source location moves. Publication target choice deferred (per user note in open questions: "across larger spectrum of tech used"); decided per-language per-consumer at first publish. | parakram |
