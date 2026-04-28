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
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/oracle", "status/stub"]
---

# oracle

## What it does

Microservice for resolving National Producer Numbers (NPNs) against NIPR (National Insurance Producer Registry), enriching agent profiles with NIPR data (license info, lines of authority, status), and bridging that into Renegade's internal platforms. Also generates agent bios via an AI provider (Gemini or OpenAI).

## Architecture

- **Stack**: Go 1.21+, Chi v5 router, MongoDB (`npn_intelligence` DB), Redis, Viper config, Zap structured logging
- **Hexagonal layout** (`Adapters → Application → Ports ← Domain`):
  - `internal/domain/` — entities (Agent, NPN), value objects, sentinel errors. Zero imports from other layers
  - `internal/ports/{services,repositories,clients}/` — interface contracts
  - `internal/application/services/` — orchestration; calls ports, never adapters
  - `internal/adapters/` — HTTP handlers, MongoDB/Redis repos, NIPR/AI clients
  - `internal/infrastructure/` — config, Zap logger, DI container, factories
- **DI container** wires concrete adapters at startup based on config (mock vs real NIPR; Redis vs in-memory cache; Gemini vs OpenAI vs mock AI)
- **Endpoints** (all under `/oracle`; `/oracle/api/v1/*` Auth0-protected; admin routes need admin scope):
  - `POST /api/v1/npn/resolve`, `/validate`; `GET /api/v1/npn/{npn}`
  - `POST /api/v1/agents/{id}/enrich`, `/sync`, `/schedule-sync`
  - `POST /api/v1/agents/batch-enrich`
- **Health**: `/health`, `/ready`, `/live`. Port `8098`. Swagger at `/oracle/swagger`

## Dependencies

- **Upstream** (we call): NIPR XML API (`internal/adapters/clients/nipr/` with retry/backoff; `NIPR_USE_MOCK=true` for offline dev), Gemini, OpenAI
- **Downstream** (these call us): TBD — likely [[services/agencyheight-platform]] (`directory/` + `crm/`) and [[services/salesforce-renegadevrna]] consumers
- **Datastores**: MongoDB 7+ (`npn_intelligence`), Redis 7+ (caching with `NPN_EXPIRATION=24h`, `AGENT_EXPIRATION=12h`; in-memory mock fallback)
- **External**: NIPR, Auth0, Gemini, OpenAI

## Operational

- **Deploy**: AWS ECS Fargate via [[services/terraform]] (`services/oracle/`), ALB listener priority 8, port 8098, path `/oracle/*`. SSM-managed secrets via `setup-ssm-secrets.sh`
- **Scaling/SLOs**: TBD; circuit-breaker / retry on NIPR built into the adapter
- **Known issues**: TBD

## Security

- **Auth model**: API key via `X-API-Key` header (per README) and Auth0 JWT for `/api/v1/*` (per CLAUDE.md routing) — confirm precedence with team. Admin routes require admin scope
- **PII handling**: NPN, license info, agent demographics — never log raw responses; structured Zap logging only
- **Secrets approach**: env vars (`NIPR_API_KEY`, `MONGODB_URI`, `REDIS_ADDRESS`, AI provider keys); SSM-backed in prod via `/oracle-{env}/*`

## Local development

```bash
make setup            # deps + tools + pre-commit hooks
cp .env.example .env  # set NIPR_API_KEY (or NIPR_USE_MOCK=true)
make local            # docker-compose up Mongo + Redis, then air hot-reload
make verify           # fmt + vet + lint + gosec + test (run before every commit)
make test             # race detection + coverage
make swagger          # build + open OpenAPI docs
```

Service: `http://localhost:8098/oracle/health`. Mongo Express at `:8081`, Redis Commander at `:8082` via `make infra-tools`.

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Tier, oncall, Teams, dashboards
- Auth precedence (API key vs Auth0 JWT) — clarify
- Confirmed downstream consumers (AH platform? Salesforce? Both?)
- Relationship to [[services/athena]] (also Go + Mongo + Redis hex-arch) — both enrich agent/policy data; clarify boundary in an ADR
- NIPR rate-limit / quota policy
- Prometheus metrics — README marks them "planned"

## Related

- [[services/athena]] — sibling Go service with similar stack and concerns
- [[services/agencyheight-platform]] — likely consumer (agent directory + onboarding)
- [[services/terraform]] — deployment
