---
title: ARIA-as-Brain — Engineering
owner: parakram
updated: 2026-05-18
---

# ARIA-as-Brain — Engineering

Engineering-hat folder. Everything here is about **how we build it**: architecture, schemas, code paths, the actionable backlog.

## In this folder

| Doc | What |
|---|---|
| [[services/plans/aria-as-brain/engineering/architecture|architecture.md]] | 3-layer model, monorepo structure, tech picks, topology |
| [[services/plans/aria-as-brain/engineering/canonical-store|canonical-store.md]] | Postgres schemas, aggregates, decomposition, bi-temporal |
| [[services/plans/aria-as-brain/engineering/ingestion|ingestion.md]] | SF CDC + Bulk + projector + idempotency |
| [[services/plans/aria-as-brain/engineering/wire-schemas|wire-schemas.md]] | 3 wires + governance (`policy-submission/v1`, `endorsement-event/v1`, `claim-event/v1`) |
| [[services/plans/aria-as-brain/engineering/agent-api|agent-api.md]] | GraphQL + SSE + REST shim + authorization + Analytics Agent |
| [[services/plans/aria-as-brain/engineering/decision-trace|decision-trace.md]] | 3-aggregate moat + retention |
| [[services/plans/aria-as-brain/engineering/pilot-scope|pilot-scope.md]] | Phase A SF-only + dual-wholesaler model |
| [[services/plans/aria-as-brain/engineering/backlog|backlog.md]] | Phase 0 + A actionable tasks |
| field-mappings/ | SF VRNA field describes (reference data) |
| cap/ | CAP API reference, LOB matrices, glossary |

## Where to start

**Phase 0 (this week → 2026-06-01):**
- See `backlog.md §Phase 0` for the 38 pre-flight tasks.
- Critical-path items: P0-010/012 (SF describes), P0-019 (scaffold `aria/libs/renegade-domain/`), P0-025 (first canonical migration).

**Phase A (2026-06-02 → 2026-08-31):**
- `architecture.md` is the orientation doc. Read it first.
- `canonical-store.md` + `ingestion.md` for the M1–M2 schema + projector work.
- `wire-schemas.md` for the 3 wire schemas to commit.
- `agent-api.md` for the M3 gateway v0.

## Where this folder ends and product begins

Schemas, code paths, ECS task defs, field mappings → live here.
Roadmap phasing, acceptance criteria, decision rationale → live in `product/`.
Cross-references in both directions; don't duplicate substance.

## Conventions

- **Commit messages**: `<type>(aria-as-brain): [P0-NNN | A-NNN] description`. Task IDs in `backlog.md`.
- **Branch**: `aria-as-brain` (not `main`).
- **Migrations**: live in `aria/migrations/{public,canonical}/` (central, not per-service).
- **Services**: each is its own module under `aria/services/` with its own Dockerfile + ECR + ECS task def + ECS service.
- **CI**: `dorny/paths-filter@v3` runs only affected modules.

## References

- [[services/plans/aria-as-brain/README|workspace README]]
- [[services/plans/aria-as-brain/product/README|product/README.md]] — PM-hat half
- [[services/aria]] — current ARIA service description
