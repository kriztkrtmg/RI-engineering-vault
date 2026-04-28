---
name: agencyheight-fe
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/agencyheight-fe
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: typescript
status: active
last_reviewed: 2026-04-28
tags: [service, "service/agencyheight-fe", frontend]
---

# agencyheight-fe

## What it does

Primary frontend monorepo for the AgencyHeight insurance marketplace. Serves two audiences: **agents** (CRM, subscription management, carrier marketplace via `apps/agencyheight` on port 3001) and **consumers** (HobNob public marketplace via `apps/marketplace` on port 3000). Extremely active — 376 commits in the last 6 months.

## Architecture

- **Monorepo**: Turborepo 1.5 + Yarn 1.x workspaces; shared code under `packages/` using the `@ri/` namespace
- **Apps**: both use Next.js 15 (pages router — NOT App Router) + React 18 + TypeScript strict
- **State**: TanStack React Query 4 (server state), Zustand 4 + immer (global client), React Hook Form 7 + Zod (forms), `useState`/`useReducer` (local UI)
- **Styling**: Tailwind CSS 3; shared preset in `packages/tailwind-config/`; `clsx`/`cn()` for conditional merging
- **Key shared packages**: `@ri/fe-auth` (auth), `@ri/services` (typed API client), `@ri/shadcn-ui` (component primitives), `@ri/hookform-inputs` (RHF field components)
- **Feature module shape** (`apps/agencyheight/features/<name>/`): `components/`, `hooks/`, `api-services/`, `schemas/`
- **Routing convention**: `pageExtensions` restricts Next.js to `*.page.tsx` — plain `.tsx` inside `pages/` are non-route modules

## Dependencies

- **Upstream** (we call): [[services/agencyheight]] (Java backend REST API via `@ri/services`), [[services/agencyheight-platform]] (platform API)
- **Downstream**: end users (agents, insurance consumers)
- **Datastores**: none (browser state only)
- **External**: Google Maps API (`NEXT_GOOGLE_MAPS_API_KEY`), Stripe (via backend), Keycloak (auth via backend)

## Operational

- **Deploy**: Azure Pipelines → Docker (multi-stage, Turborepo prune) → AWS ECR → ECS Fargate
  - `develop` → DEV ECS cluster (`agencyheight-azure-pipeline-dev.yaml`)
  - `staging` → STAGING (`agencyheight-azure-pipeline-staging.yaml`)
  - `main` → PROD (`agencyheight-azure-pipeline-main.yaml`)
- **Env vars**: injected at container runtime via `entrypoint.sh` sed-loop (replaces `APP_NEXT_*` placeholders). Do NOT rely on `process.env` at build time unless the var is an explicit Docker build arg.
- **CI tooling**: no test runner configured (no Jest, Vitest, or Playwright); pre-commit hooks run ESLint + Prettier + `tsc`
- **SLOs**: TBD
- **Known issues**:
  - Volta pins Node 16.17.0 (`package.json`), but Next.js 15 requires Node ≥ 18 — latent compatibility issue; runtime container base image determines actual Node version

## Security

- **Auth model**: delegated to `@ri/fe-auth` package; server-side enforcement is the source of truth
- **PII**: must never be logged (enforced by CLAUDE.md convention)
- **Open finding**: plaintext Google Maps API key (`AIzaSyDu…`) committed in `docs/docker.md` line 24 — rotate key, replace with placeholder (tracked in docs-refresh-2026-04 security findings)

## Open questions

- No test runner configured — no unit, integration, or E2E tests; risk surface for regressions on a Tier 1 app
- Hardcoded Google Maps API key in `docs/docker.md` (security finding — rotate before next deploy)
- Tier confirmed as 1 (flagship agent-facing surface); oncall rotation and Teams channel TBD
- Relationship and feature boundary between `apps/agencyheight` and [[services/agency-next]] (sibling FE, newer stack)

## Related

- [[services/agencyheight]] — Java backend (Spring Boot 2.7, PostgreSQL + Kafka)
- [[services/agencyheight-platform]] — platform backend (Spring Boot 3.x)
- [[services/agency-next]] — sibling Next.js 15 App Router frontend (newer stack, pnpm)
- [[services/insured-fe]] — sibling frontend (factfinder)
