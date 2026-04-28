---
name: oracle
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/oracle
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: go
status: active
last_reviewed: 2026-04-28
tags: [service, "service/oracle", "status/active"]
---

# oracle

## What it does

Microservice for resolving National Producer Numbers (NPNs) against NIPR (National Insurance Producer Registry), enriching agent profiles with NIPR data (license info, lines of authority, status), and bridging that into Renegade's internal platforms. Also generates agent bios via an AI provider (Gemini or OpenAI).

Sibling of [[services/athena]]: oracle = agent NPN enrichment via NIPR; athena = quote enrichment via Fenris. Both share `setup-ssm-secrets.sh` and a similar hexagonal Go stack.

## Architecture

- **Stack**: Go 1.24, Chi v5 router, MongoDB (`npn_intelligence` DB), Redis, Zap structured logging. No Viper — env-only config since commit `fa4d877`
- **Hexagonal layout** (`Adapters → Application → Ports ← Domain`):
  - `internal/domain/` — entities (Agent, NPN), value objects, sentinel errors. Zero imports from other layers
  - `internal/ports/{services,repositories,clients}/` — interface contracts
  - `internal/application/services/` — orchestration; calls ports, never adapters
  - `internal/adapters/` — HTTP handlers, MongoDB/Redis repos, NIPR XML client, Gemini/OpenAI clients
  - `internal/infrastructure/` — config (env loader), Zap logger, DI container, factories
- **DI container** wires concrete adapters at startup (mock vs real NIPR; Redis vs in-memory cache; Gemini vs OpenAI vs mock AI)
- **Routing** (all under `/oracle`; `/oracle/api/v1/*` Auth0 JWT-protected; admin routes require admin scope):
  - `POST /oracle/api/v1/npn/resolve`, `/validate`; `GET /oracle/api/v1/npn/{npn}`
  - `POST /oracle/api/v1/agents/{id}/enrich`, `/sync`, `/schedule-sync`
  - `POST /oracle/api/v1/agents/batch-enrich`
- **Health**: `/oracle/health`, `/oracle/ready`, `/oracle/live`. Port `8098`. Swagger at `/oracle/swagger`
- **Gateway**: served via [[services/king-kong]] (Kong). oracle on port 8098 under `/oracle`; athena on 8099 under `/athena`

## Dependencies

- **Upstream** (we call): NIPR XML API (`internal/adapters/clients/nipr/` with retry/backoff; `NIPR_USE_MOCK=true` for offline dev), Gemini, OpenAI
- **Downstream** (these call us): TBD — likely [[services/agencyheight-platform]] (`directory/` + `crm/`) and [[services/salesforce]] consumers
- **Datastores**: MongoDB 7+ (`npn_intelligence`), Redis 7+ (NPN TTL 24h, agent TTL 12h; in-memory mock fallback)
- **External**: NIPR, Auth0, Gemini, OpenAI

## Operational

- **Deploy**: AWS ECS Fargate; SSM-managed secrets via `setup-ssm-secrets.sh --service oracle --env <staging|production>`
- **SSM prefix**: `/oracle-{env}/` (auth0-domain, auth0-audience, auth0-enabled, mongodb-uri, redis-cluster, redis-nodes, nipr-username, nipr-password, ai-gemini-api-key, ai-openai-api-key)
- **Scaling/SLOs**: TBD; circuit-breaker / retry on NIPR built into the adapter
- **Known issues**: TBD

## Security

- **Auth model**: Auth0 JWT (`Authorization: Bearer <token>`) for `/api/v1/*`; toggle via `AUTH0_ENABLED`. Admin routes additionally require admin scope
- **PII handling**: NPN, license info, agent demographics — never log raw responses; structured Zap logging only
- **Secrets**: env vars loaded at startup; SSM-backed in prod via `/oracle-{env}/*` path

## Local development

```bash
make setup            # deps + tools + pre-commit hooks
cp .env.example .env  # set APP_NIPR_USERNAME/PASSWORD (or NIPR_USE_MOCK=true)
make local            # docker-compose up Mongo + Redis, then air hot-reload
make verify           # fmt + vet + lint + gosec + test (run before every commit)
make test             # race detection + coverage
```

Service: `http://localhost:8098/oracle/health`. Mongo Express at `:8081`, Redis Commander at `:8082` via `make infra-tools`.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Tier, oncall, Teams channel, dashboards
- Confirmed downstream consumers (AH platform? Salesforce? Both?)
- NIPR rate-limit / quota policy
- Prometheus metrics — README marks them "planned"

## Related

- [[services/athena]] — sibling Go service (quote enrichment via Fenris; athena=8099/`/athena`, oracle=8098/`/oracle`)
- [[services/king-kong]] — Kong API gateway routing both services
- [[services/agencyheight-platform]] — likely consumer (agent directory + onboarding)
- [[services/terraform]] — deployment
