---
name: insured-fe
owner: renegade-system
tier: TBD
repo: https://github.com/Renegade-System/insured-fe
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: typescript
status: active
last_reviewed: 2026-04-28
tags: [service, "service/insured-fe", "status/active"]
---

# insured-fe

## What it does

Lerna 6 monorepo hosting the insured-facing frontend for Renegade Insurance. Single deployable package today: **factfinder** (`packages/factfinder`) — a Next.js 13 app guiding insureds through multi-step fact-finding and quote-request flows. Served on port 3000 via Docker; ECR image pushed to `560545616536.dkr.ecr.us-east-2.amazonaws.com/sage-insured-fe-factfinder`.

## Architecture

- **Stack**: Next.js 13 (pages router, standalone output), React 18, TypeScript 5 strict, Chakra UI v2 + Framer Motion, TanStack React Query v4, XState v4, React Hook Form + Yup, Jest + RTL (unit), Cypress 12 (E2E/component), Lerna 6, Docker (`node:22-alpine`), Bitbucket Pipelines → AWS ECS
- **Notable**: XState machines (`src/machines/`) orchestrate the multi-step quote flow — all multi-step state lives there; no ad-hoc bypass
- **Source layout** (`packages/factfinder/src/`): `api/` `components/` `contexts/` `hooks/` `machines/` `pages/` `providers/` `theme/` `types/` `utils/`
- **Monorepo**: Lerna independent versioning; one package today — new packages get their own service note when independently deployed

## Dependencies

- **Upstream** (we call):
  - [[services/precis]] — form-flow / transactions (`PrecisHttpClient`)
  - [[services/synergy]] — CRM / policy data (`SynergyHttpClient`)
  - [[services/lookup]] — DOT lookup (`src/api/dot/`, `src/api/lookup/`)
  - Auth endpoints via `PublicHttpClient` (unauthenticated surface — backend TBD)
- **Downstream**: end users (insureds completing factfinder flows)
- **Datastores**: none (browser state only)
- **External**: `NEXT_PUBLIC_BASE_URL` (API gateway), `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`

## Operational

- **Deploy**: Bitbucket Pipelines → AWS ECS. `qa` branch: manual deploy to QA. `main`: auto-deploy to UAT, manual trigger to Production. Pipeline updates ECS task definition and waits for stability.
- **Scaling**: ECS-managed (replicas TBD — old README cited 3 replicas under Docker Swarm; that path is retired)
- **SLOs**: TBD
- **Commit volume**: ~230 commits / 6 months; active feature delivery

## Security

- **Auth model**: AuthContext + server-side token refresh; client never trusted for authz decisions
- **PII handling**: factfinder collects insured data — never log PII or include it in analytics events
- **Secrets**: env vars only; `NEXT_PUBLIC_*` for non-sensitive client-exposed values; all CI credentials in Bitbucket repo variables

## Local development

```bash
node --version   # must be 22 (matches node:22-alpine Dockerfile)
npm install
npm run bootstrap                      # lerna bootstrap — links packages
cd packages/factfinder
cp .env.example .env.local             # or get from a teammate
npm install && npm run dev             # → http://localhost:3000
npm run test-all                       # lint + typecheck + Jest before pushing
```

## Open questions

- **Node version mismatch**: Dockerfile base is `node:22-alpine`; old README said Node 16; README now says 22 — confirm minimum local dev version with team and close this out
- **CI on Bitbucket, repo on GitHub**: pipeline is `bitbucket-pipelines.yml` despite the repo living under `Renegade-System` on GitHub — intentional dual-hosting or migration in flight?
- **Helm chart**: `chart/` directory present but README documents ECS, not k8s — confirm whether Helm is active or stale
- **Synergy service**: `SynergyHttpClient` confirmed; vault note `[[services/synergy]]` may not exist yet — create if missing
- **Tier**: assign once package ownership / SLO is established

## Related

- [[services/precis]] — primary transaction backend
- [[services/synergy]] — CRM / policy data backend
- [[services/lookup]] — DOT / vehicle lookup backend
- [[services/agency-next]] — sibling agent-facing frontend
