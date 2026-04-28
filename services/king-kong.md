---
name: king-kong
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/king-kong
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: lua
status: active
last_reviewed: 2026-04-28
tags: [service, "service/king-kong", gateway, infra]
---

# king-kong

## What it does

Kong API Gateway (v3.9, DB mode) — the single ingress for the Renegade Insurance microservices platform. Sits in front of the existing shared `hn-alb` and routes by path prefix to upstream services. Handles credential validation (API key OR Auth0 JWT signature + expiry); upstream services own authorization (audience/scopes/claims). Tier 1: every public/internal API call to Athena, Oracle, and AgencyHeight transits Kong.

The repo itself is Lua plugin config + Bash + Terraform + Docker — there is no application code; the runtime is the upstream `kong:3.9` image. ~15 commits over the last 6 months (steady, low-churn).

## Architecture

```
Client -> Route53 -> Kong Proxy ALB (HTTPS:443, internet-facing)
                       -> Kong Gateway (ECS Fargate)
                          -> hn-alb -> upstream service
```

- **Routes by path prefix**: `/athena/*` -> Athena (8099), `/oracle/*` -> Oracle (8098), `/agencyheight/*` -> AgencyHeight (8080, `strip_path: true`)
- **Host-based routes**: `s.aght.us` (staging) / `d.aght.us` (dev) -> AgencyHeight short-URL
- **Two services per upstream** (authenticated + unauthenticated) — `request-termination` is consumer+service scoped, so health/public routes need a separate plugin-free Kong service. Longest-prefix match wins.
- **Plugins**: `key-auth`, `jwt`, `rate-limiting` (Oracle 60/min — NIPR costs money; Athena 300/min; AgencyHeight 1000/min; global 120/min safety net), `cors`, `pre-function` (Lua prefix-strip for AH public), `request-termination`
- **ALBs**: Proxy ALB internet-facing; Admin ALB internal (configured via SSM port-forward or a one-shot ECS task launched by `.github/workflows/configure.yml`)
- **Optional Kong Manager GUI**: disabled by default; when enabled, exposed via the proxy ALB on a separate listener with IP allow-listing (`admin_gui_allowed_cidrs`)

## Auth Strategy (Layered)

| Caller | Kong | Service |
|---|---|---|
| Internal microservice / SaaS partner | API key (`X-API-Key`) | trusted |
| End user (browser/mobile) | JWT signature + expiry | Auth0 audience + scopes + claims |
| ALB health check | none (separate `*-health-service`) | none |

**Multi-tenant Auth0**: `AUTH0_DOMAINS=tenant1,tenant2,...` registers a JWT credential per tenant on the same consumer; Kong matches the token's `iss` claim against each credential's `key`. JWKS rotation handled by `scripts/rotate-jwks.sh`, looped per tenant by the `Configure Kong` workflow.

## Dependencies

- **Downstream** (Kong fronts these): [[services/athena]] (8099), [[services/oracle]] (8098), [[services/agencyheight]] (8080)
- **Upstream / external**: Auth0 (multi-tenant: `agencyheight-dev.us.auth0.com`, `renegade.us.auth0.com`), Route53, ACM (`*.joinhobnob.com`)
- **Datastore**: RDS PostgreSQL 16 (`db.t4g.micro` dev/staging, `db.t4g.small` Multi-AZ prod) — credentials auto-generated and stored in Secrets Manager
- **Infra**: AWS ECS Fargate, two ALBs (proxy + admin), shared `hn-alb` upstream

## Operational

- **Deploy**: Terraform via `infra/terraform/` (split-config, preferred) — `terraform init -backend-config=environments/<env>.tfbackend` + `-var-file=environments/<env>.tfvars`. An older self-contained layout under `terraform/environments/{dev,staging,production}/main.tf` still exists and is what `scripts/run-migrations.sh` reads via `terraform output`.
- **Migrations**: `./scripts/run-migrations.sh <env> [bootstrap|up]` — runs as a one-shot ECS Fargate task. `bootstrap` for first deploy, `up` for Kong upgrades.
- **Configure**: `config/setup-services.sh` (idempotent, PUT-based). Triggered locally via SSM port-forward to the internal Admin ALB, or in CI by `.github/workflows/configure.yml` (uploads scripts to S3, runs a transient ECS task per env).
- **Scaling**: dev 1-1, staging 1-3, prod 2-8. CPU/Mem 256/512 -> 512/1024 -> 1024/2048.
- **SLOs**: TBD (gateway availability target should be >= the strictest downstream service).

## Security

- All shell scripts use `set -euo pipefail`; `setup-services.sh` is idempotent.
- Local-dev Postgres password (`kong_local_dev`) is hardcoded for convenience — **local only**.
- No PII logged; access logs go to CloudWatch (retention 7d/14d/90d).
- Admin ALB is internal-only; no public path to the Admin API.

## Open questions

- **AWS account ID committed in tf files** — separate security finding; rotate/replace with variable.
- Two coexisting Terraform layouts (`infra/terraform/` vs `terraform/environments/`) — pick one and retire the other.
- Oncall, Teams channel, production dashboards.
- Phase 2 cutover: direct-to-service via Cloud Map vs current `hn-alb` indirection (`docs/load-balancing-approaches.md`).

## Recent incidents

(none yet)

## Related

- [[services/athena]] — `/athena/*` -> :8099
- [[services/oracle]] — `/oracle/*` -> :8098 (tightest rate limit; NIPR cost)
- [[services/agencyheight]] — `/agencyheight/*` -> :8080 + `s.aght.us` / `d.aght.us` host routes
- [[services/terraform]] — deployment tooling
