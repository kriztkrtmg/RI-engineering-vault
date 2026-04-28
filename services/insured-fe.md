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
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/insured-fe", "status/stub"]
---

# insured-fe

## What it does

Parent monorepo for the `insured-fe` family of frontend packages — the consumer/insured-facing surfaces in the legacy "Covered-By-Sage" stack. Currently contains a single deployable package: `factfinder` (a Next.js app served via Docker Swarm). Per-package READMEs live inside each package directory.

## Architecture

- **Stack**: Node (16+ per the existing README — confirm before upgrading), npm + lerna-style monorepo (`lerna.json`), Docker, Bitbucket Pipelines (`bitbucket-pipelines.yml`)
- **Packages**: `packages/factfinder` — Next.js app exposing port 3000; ECR image pushed to `560545616536.dkr.ecr.us-east-2.amazonaws.com/sage-insured-fe-factfinder`
- **Helm**: `chart/` directory present — likely Kubernetes deploy target (verify; existing README documents Docker Swarm, not k8s)
- **Conventions**: match the package you're editing — drift in monorepos is real; auth checks belong server-side

## Dependencies

- **Upstream** (we call): TBD — likely [[services/precis]] / [[services/sage-precis]] (factfinder is a precis flow concept) and [[services/cosmos]] for CAPT
- **Downstream**: end users (insureds completing factfinder flows)
- **Datastores**: none (browser state only)
- **External**: Google Maps API (`NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`), backend API at `NEXT_PUBLIC_BASE_URL`

## Operational

- **Deploy**: Docker Swarm service per the README (`docker service create … factfinder --replicas 3 --update-delay 30s`) on us-east-2 ECR. Helm chart present — confirm whether deployment migrated to k8s
- **Scaling**: 3 replicas in dev per the README
- **SLOs**: TBD
- **Known issues**: README documents Docker Swarm but `chart/` and `bitbucket-pipelines.yml` suggest a different deploy path — clarify

## Security

- **Auth model**: TBD — auth checks belong on the server, never trusted from the client
- **PII handling**: factfinder collects insured data — never log PII or include it in analytics
- **Secrets approach**: env vars only; `NEXT_PUBLIC_*` for client-exposed (non-sensitive) values

## Local development

```bash
nvm use 16        # confirm Node version with team before upgrading
npm install
npm run bootstrap                       # lerna bootstrap
# per-package: cd packages/factfinder && follow that package's README
```

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Tier (likely depends on which package — split per package if independently deployed)
- Active package list and ownership per package — currently only `factfinder` lives in `packages/`
- Build / deploy pipeline of record — Docker Swarm vs k8s/Helm
- Node version target for upgrade
- Upstream backend the factfinder UI consumes (precis? cosmos? AH platform?)

## Related

- [[services/agency-next]] — sibling frontend
- [[services/precis]] / [[services/sage-precis]] — likely factfinder upstream
- [[services/qa-automation]] — possible system under test
