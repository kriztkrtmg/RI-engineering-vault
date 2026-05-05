---
name: insured-fe
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/insured-fe
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: typescript
status: active
last_reviewed: 2026-05-05
tags: [service, "service/insured-fe", "status/active"]
---

# insured-fe

## What it does

Lerna 6 monorepo hosting the insured-facing frontend for Renegade Insurance. Single deployable package today: **factfinder** (`packages/factfinder`) — a Next.js 13 app guiding insureds through multi-step fact-finding and quote-request flows. Served on port 3000, deployed to AWS ECS Fargate.

## Architecture

- **Stack**: Next.js 13 (pages router, standalone output), React 18, TypeScript 5 strict, Chakra UI v2 + Framer Motion, TanStack React Query v4, XState v4, React Hook Form + Yup, i18next (EN/ES), Jest + RTL (unit), Cypress 12 (E2E/component), Lerna 6, Docker (`node:22-alpine`), GitHub Actions → AWS ECS Fargate
- **Notable**:
  - XState machines (`src/machines/`) orchestrate the multi-step quote flow — all multi-step state lives there; no ad-hoc bypass
  - **dragee** (`src/dragee/`) is a block-based form framework rendering server-driven question groups; localization is keyed by English title to prevent cross-policy text bleed
  - i18n via `src/i18n/` — locale detected via session storage; covers Yup validation messages, dragee blocks, campaign and error pages
- **Source layout** (`packages/factfinder/src/`): `api/` `components/` `contexts/` `dragee/` `hooks/` `i18n/` `machines/` `pages/` `providers/` `theme/` `types/` `utils/`
- **Monorepo**: Lerna independent versioning; one package today — new packages get their own service note when independently deployed

## Dependencies

- **Upstream** (we call):
  - [[services/precis]] — form-flow / transactions (`PrecisHttpClient`)
  - [[services/renegade-synergy]] — CRM / policy data (`SynergyHttpClient`)
  - [[services/lookup]] — DOT lookup (`src/api/dot/`, `src/api/lookup/`)
  - Auth endpoints via `PublicHttpClient` (unauthenticated surface — backend TBD)
- **Downstream**: end users (insureds completing factfinder flows)
- **Datastores**: none (browser state only; locale in `sessionStorage`)
- **External**: `NEXT_PUBLIC_BASE_URL` (API gateway), `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`

## Operational

- **Deploy**: GitHub Actions → AWS ECS Fargate (account `120058716796`, `us-east-1`). OIDC auth — no long-lived AWS keys.
  - Push to `qa` → auto build + deploy to QA (cluster `ri-api-qa`, service `qa-insured-fe-svc`, ECR `insured-fe-nonprod`)
  - Push to `main` → auto build + deploy to UAT (cluster `ri-api-uat`, service `ri-uat-insured-fe-service-2dhhhx06`, ECR `insured-fe-uat`)
  - Production is manual: **Actions → Deploy to UAT/Production → Run workflow** with `target=Production` (cluster `ri-api-prod`, service `prod-insured-fe-svc`, ECR `insured-fe-prod`)
  - Each workflow exposes `workflow_dispatch` for manual rebuild/redeploy of the same env (rollback / retry escape hatch)
- **CI bootstrap**: `scripts/setup-github-oidc.sh` (IAM role + policies) and `scripts/setup-github-vars.sh` (15 per-env repo vars)
- **Scaling**: ECS-managed (replicas TBD)
- **SLOs**: TBD
- **Commit volume**: ~230 commits / 6 months; active feature delivery

## Security

- **Auth model**: AuthContext + server-side token refresh; client never trusted for authz decisions
- **PII handling**: factfinder collects insured data — never log PII or include it in analytics events
- **Secrets**: env vars only; `NEXT_PUBLIC_*` for non-sensitive client-exposed values; AWS access via GitHub OIDC; one GitHub repo secret (`AWS_ROLE_ARN`)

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

- **Node version mismatch**: Dockerfile base is `node:22-alpine`; root README still says "node 16" — fix the README
- **`bitbucket-pipelines.yml` still on disk**: GitHub Actions is the active pipeline; old YAML retained transitionally — confirm safe to delete
- **Helm chart**: `chart/` directory present but deploy is ECS, not k8s — confirm whether Helm is active or stale
- **Tier**: assign once package ownership / SLO is established

## Related

- [[services/precis]] — primary transaction backend
- [[services/renegade-synergy]] — CRM / policy data backend
- [[services/lookup]] — DOT / vehicle lookup backend
- [[services/agency-next]] — sibling agent-facing frontend
