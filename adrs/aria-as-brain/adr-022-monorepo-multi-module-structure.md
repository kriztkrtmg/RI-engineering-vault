---
title: ADR-022 Monorepo multi-module structure — all ARIA-as-Brain services in the existing aria repo
status: accepted
date: 2026-05-18
deciders: parakram
supersedes: 
superseded_by: 
amends:
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
tags: [adr, aria, monorepo, structure, governance, build, deployment]
master_plan: "[[services/plans/aria-as-brain/master-plan]]"
charter: "[[adrs/aria-as-brain/adr-011-aria-as-brain-charter]]"
related_adrs:
  - "[[adrs/aria-as-brain/adr-017-canonical-schema-namespace]]"
  - "[[adrs/aria-as-brain/adr-018-wire-schema-family]]"
related_plans:
  - "[[services/plans/aria-as-brain/three-wire-implementation-plan]]"
  - "[[services/plans/aria-as-brain/phase-0-pre-flight]]"
---

# ADR-022: Monorepo multi-module structure — all ARIA-as-Brain services in the existing `aria` repo

## Context

The ARIA-as-Brain master plan + ADRs 011–021 implicitly assumed polyrepo for net-new services:

- `aria-projector` — new deployable (canonical event consumer)
- `aria-agent-gateway` — new deployable (GraphQL gateway + REST shim + SSE)
- `sf-canonical-bridge` — new deployable (SF CDC + Bulk → MSK)
- `renegade-domain` — separate repo for wire schemas + generated clients (ADR-018 first draft)

The existing ARIA repo at `github.com/renegade-org/aria` is **already a monorepo** running multiple independent ECS services from one git repository:

```
aria/services/
├── embedding-pipeline/   (Python — hourly SF sync)
├── estimation-engine/    (Python FastAPI — premium estimation)
├── mcp-server/           (Go — MCP surface)
├── orchestration/        (Go Gin — chat orchestration)
└── ui/                   (React/Vite)
```

CI at `.github/workflows/ci.yml` uses `dorny/paths-filter@v3` (permission bug fixed in PR #5 last week) to selectively trigger builds per service path. Deploy uses one build job + one ECR push + one ECS service per service, all in the same workflow. The pattern works.

Leadership pushed back on the polyrepo assumption (parakram, 2026-05-18): "Every service and module should remain inside ARIA for now as a monorepo multi-module system." The architect agent confirmed: monorepo wins decisively.

## Decision

**All ARIA-as-Brain services live as new modules under `aria/services/` in the existing `github.com/renegade-org/aria` monorepo. The `renegade-domain` wire schemas + generated clients live at `aria/libs/renegade-domain/`. Each service builds independently into its own ECR image and deploys to its own ECS service. CI uses `paths-filter` to selectively build only services whose paths changed.**

### Directory layout

```
aria/
├── .github/
│   └── workflows/
│       ├── ci.yml                          (extend paths-filter for 3 new services + libs)
│       └── deploy.yml                      (extend with 3 new build+deploy jobs)
│
├── libs/
│   └── renegade-domain/                    (NEW — wire schemas + generated clients)
│       ├── schemas/
│       │   ├── policy-submission/v1.json
│       │   ├── endorsement-event/v1.json
│       │   └── claim-event/v1.json
│       ├── clients/
│       │   ├── go/                         (Go module)
│       │   ├── python/                     (PyPI package)
│       │   ├── typescript/                 (npm package)
│       │   └── jvm/                        (Maven artifact)
│       ├── CONSUMERS.md
│       └── Makefile                        (codegen: make generate-clients)
│
├── migrations/                             (NEW — central migrations, not per-service)
│   ├── public/                             (existing orchestration/embedding-pipeline migrations move here)
│   │   └── 001…011_*.sql
│   └── canonical/                          (per ADR-017 schema namespace)
│       ├── 000_create_schemas.sql          (creates canonical, agent, rag schemas)
│       ├── 001_canonical_policy.sql
│       └── ...
│
├── services/
│   ├── embedding-pipeline/                 (existing — Python)
│   ├── estimation-engine/                  (existing — Python FastAPI)
│   ├── mcp-server/                         (existing — Go)
│   ├── orchestration/                      (existing — Go Gin)
│   ├── ui/                                 (existing — React/Vite)
│   ├── aria-projector/                     (NEW — Go; canonical event consumer)
│   ├── aria-agent-gateway/                 (NEW — Go; GraphQL + REST + SSE)
│   └── sf-canonical-bridge/                (NEW — Go; SF CDC + Bulk → MSK)
│
├── infra/
│   ├── terraform/                          (extend with task defs for 3 new services)
│   └── docker-compose.yml
│
├── scripts/
├── docs/
├── CODEOWNERS                              (per-directory ownership)
└── Makefile                                (extend with targets per new service)
```

### Each service stays an independent deployable

The monorepo gives shared git history + atomic cross-service PRs. It does NOT collapse the deployment model:

- Each service has its own `Dockerfile` in its service directory.
- Each service has its own ECR repository (`aria/aria-projector`, `aria/aria-agent-gateway`, `aria/sf-canonical-bridge`).
- Each service has its own ECS task definition + ECS service.
- Each service builds independently when only its path changes (via `paths-filter`); coordinated rollouts happen when cross-service PRs land.
- Each service has its own CloudWatch log group, X-Ray trace group, and autoscaling policy.

### Central migrations directory

Database migrations move from per-service (`services/orchestration/migrations/`) to **central `aria/migrations/`** with a per-schema subdirectory:

- `aria/migrations/public/` — existing tables (`policy_embeddings`, `policy_reporting`, `aria_sessions`, etc.); migrations 001–011 move here unchanged.
- `aria/migrations/canonical/` — new substrate per ADR-017 (canonical aggregates).
- `aria/migrations/agent/` — decision-trace tables per ADR-015.
- `aria/migrations/rag/` — embedding indexes.

The existing deploy hack at `deploy.yml:151` (`cp -r services/orchestration/migrations/ services/embedding-pipeline/migrations/`) is cleaned up: the `migrate` ECS task runs once from the central directory before any service deploy.

### `renegade-domain` is a sibling, not a separate repo

The wire-schema family + generated clients live at `aria/libs/renegade-domain/`. Publication artifacts (Go module, PyPI package, npm package, Maven JAR) ship to **external registries** via CI on every merge to `main` from a `paths-filter`-triggered job watching `libs/renegade-domain/**`. The clients are publishable without making the source repo public (CI uses registry credentials).

If raw `.json` schemas need to be visible to external vendors (Prixa) for human reference, a separate workflow step publishes them to a public S3 bucket or GitHub release on every merge. Source stays private; consumable artifacts go public per consumer need.

ADR-018 has been revised the same day to point at the new location.

## Rationale

The architect's brief (2026-05-18) made the case in detail:

- **Co-evolution is the deciding factor.** Wire-schema changes in `renegade-domain` need simultaneous changes in the projector's mapping code AND the gateway's GraphQL resolvers. Polyrepo forces these into cross-repo PR chains with merge ordering hazards; monorepo lands them as a single atomic commit reviewed once.
- **`paths-filter@v3` already provides polyrepo-like CI isolation.** The pattern is established and working — extending it for three new services + one library costs four lines of YAML.
- **Deployment independence is already a solved problem in this repo.** Each service has its own Dockerfile, ECR image, ECS task definition, and deploy job. Adding new services follows the established pattern.
- **Permissions are handled by CODEOWNERS.** Per-directory ownership in monorepo is identical in granularity to per-repo ownership.
- **Open-sourcing the wire schemas does not require a separate repo.** CI can publish raw `.json` schemas to a public S3 bucket / GitHub release on merge — keeping source private — and publish generated clients to public language registries.

The polyrepo case rested on assumptions that don't hold here: that services evolve independently (they don't — they're tightly coupled by the canonical schema), that ownership boundaries differ (they don't — all are Renegade-core), and that the wire schemas need a public repo (they don't — only the artifacts).

## Consequences

### Direct downstream impact

- **ADR-018 revised** (same day): `renegade-domain` lives at `aria/libs/renegade-domain/`, not a separate repo. Generated-client publication unchanged.
- **Phase 0 tasks P0-019, P0-022, P0-023, P0-024 restated**: from "scaffold new repo" to "add new module under `aria/services/` (or `aria/libs/`)". No new GitHub repos to create or manage. See phase-0-pre-flight.md.
- **Three-wire implementation plan**: the "ARIA repo — new deployables" section clarified — they are new directories under `services/`, not new repositories. Word "deployable" describes the ECS task / Docker image, not the repo boundary.
- **CI workflow extensions**: add three service paths to `paths-filter` + add `libs/renegade-domain/**`. Pattern established.
- **Deploy workflow extensions**: add three build+deploy job pairs following the existing pattern (`build-orchestration`, `build-estimation`, etc.). One ECR push + one ECS service update per build job.
- **Central migrations directory**: move `services/orchestration/migrations/` to `aria/migrations/public/`; new `aria/migrations/canonical/` houses Phase A schema. Cleans up the `deploy.yml:151` `cp -r` hack.
- **CODEOWNERS file**: add per-directory ownership entries for the new modules.

### Risks

- **Risk: monorepo eventually has slower clones / heavier CI checkouts.** At ARIA's current scale (~5 services, no large binary artifacts in repo) this is a decade-out problem. Tracked: revisit if repo exceeds 10GB or CI checkout exceeds 2 minutes.
- **Risk: shared `Makefile` / shared CI config drift between modules.** Mitigation: each service has its own Makefile section; shared targets at top-level use service-specific variables (`PROJECTOR_DIR`, `GATEWAY_DIR`, `BRIDGE_DIR`, `DOMAIN_DIR`). Easy to keep clean if discipline holds.
- **Risk: open-sourcing a single module later requires extracting it.** Mitigation: extraction is straightforward (`git filter-repo` keeps history); the option remains open. Not a near-term concern.

### Out of scope

- This ADR does not change anything about deployment topology, service boundaries, runtime authentication, or RBAC. Each service still runs as an independent ECS service with its own task role and execution role. The monorepo is a source-control choice, not a runtime architecture choice.
- This ADR does not preclude polyrepo for future services that genuinely have different ownership or lifecycle (e.g., a vendor-built service Renegade does not own). The current ARIA-as-Brain services are all Renegade-core; if that changes, the decision can be revisited per-service.

## Implementation

| Phase | Action |
|---|---|
| Phase 0 (in this checklist) | ADR-018 revised; phase-0-pre-flight.md tasks restated; three-wire plan section 7 updated; new CODEOWNERS entries. |
| Phase A (M1) | Scaffold `aria/services/aria-projector/`, `aria/services/aria-agent-gateway/`, `aria/services/sf-canonical-bridge/`, `aria/libs/renegade-domain/`. Move `services/orchestration/migrations/` to `aria/migrations/public/`. Create `aria/migrations/canonical/000_create_schemas.sql`. Extend CI + deploy workflows. |
| Phase A → D | All new services and library modules continue to live in the monorepo. New top-level directories (`agents/` for future agent code?) added as needed but always inside `aria/`. |

## Open questions

- **Top-level directory for future agent code** — when internal agents (Analytics Agent MCP tools, internal Renegade-built workflow agents) need their own code base in Phase B+, do they live under `aria/services/` or get a new top-level `aria/agents/`? Recommendation: `aria/agents/` to keep the boundary clear between substrate services and agent code, but defer until Phase B.
- **CODEOWNERS strategy for the libs/** — should the `renegade-domain` schemas require a more senior reviewer set than the consuming services? Default: same CODEOWNERS as core engineering on all new modules; tighten only if abuse emerges.
- **`renegade-domain` versioning when source moves** — `policy-submission/v1` is already published externally. Moving its source location does not affect the published artifact's version. Confirm no external consumers reference the old repo URL.

## References

- [[services/plans/aria-as-brain/master-plan]]
- [[services/plans/aria-as-brain/three-wire-implementation-plan]]
- [[services/plans/aria-as-brain/phase-0-pre-flight]]
- [[adrs/aria-as-brain/adr-018-wire-schema-family]] — amended by this ADR
- Existing aria repo: `/Users/parakram/projects/github/aria/`
- Existing CI: `aria/.github/workflows/ci.yml` (paths-filter pattern)
- Existing deploy: `aria/.github/workflows/deploy.yml` (multi-service build+deploy)

## Decisions log

| Date | Decision | Recorded by |
|---|---|---|
| 2026-05-18 | Monorepo decision ratified — all ARIA-as-Brain services + `renegade-domain` library inside the existing `aria` repo. Polyrepo assumption from ADR-018 first draft and three-wire plan reverted. | parakram (per architect brief + user direction) |
