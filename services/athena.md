---
name: athena
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/athena
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: go
status: active
last_reviewed: 2026-04-28
tags: [service, "service/athena"]
---

# athena

## What it does

Centralized data enrichment platform for insurance underwriting at Renegade. Athena integrates with Fenris Digital APIs to:

- Prefill insurance applications with third-party data
- Calculate risk scores
- Automate underwriting decisions
- Detect fraud signals
- Power cross-sell intelligence across lines of business

Athena is **not** in the request-critical path for quoting — it's an enrichment/decisioning layer that other services call asynchronously or as part of multi-step workflows. Tier 2.

## Architecture

Hexagonal (ports & adapters), Go 1.24, Gin v1.11 HTTP server. **MongoDB 7 is live** (`MONGO_ENABLED`; opt-in, defaults off in dev) — persists Fenris response archives, audit logs, and cross-sell results. Redis 7 remains the hot cache / token store.

- **Domain** — `internal/domain/model/`, `port/inbound/` (services), `port/outbound/` (adapters)
- **Application** — `prefill/` (auto/home/life/commercial), `scoring/` (6-component weighted risk model), `underwriting/` (STP engine + manual-review queue), `fraud/` (8 patterns), `crosssell/`, `fenriscache/`
- **Adapters** — `fenrisclient/` (OAuth 2.0 + circuit breaker + retries), `rediscache/`, `mongostore/` (mongo-driver v2.5), `openaiclient/`, `geminiclient/`, `ariaclient/`, Gin HTTP handlers, mocks for tests

Domain code never imports adapter packages. Mock adapters exist for local dev so the service runs without Fenris credentials. ~47 endpoints under `/athena/api/v1/` (prefill, risk, underwriting, fraud, crosssell, lead-score).

**Resilience per Fenris endpoint:** circuit breaker (50% failure rate over 10-req window, 60s open), exponential retry (1/2/4s on 408/429/5xx), 5s/15s request/total timeout, stale-cache fallback with `"stale": true`.

**STP thresholds:** auto-approve ≥ 700, auto-decline ≤ 250, manual review 251–699 or premium > $50K. Risk tiers 1–5 mapped to loss-ratio bands.

**Key endpoints (local):**
- Health: `http://localhost:8080/athena/health/live` (liveness), `/health/ready` (Redis check)
- Swagger: `http://localhost:8080/athena/swagger/index.html`

## AI Providers

Three AI providers wire into the cross-sell and premium-estimation flow (all opt-in via env flags):

| Provider | Adapter | Purpose | Toggle |
|---|---|---|---|
| OpenAI | `openaiclient/` | Cross-sell need analysis | `OPENAI_ENABLED=true` |
| Google Gemini | `geminiclient/` | Cross-sell need analysis (preferred) | `GEMINI_ENABLED=true` |
| ARIA | `ariaclient/` | Premium estimation | `ARIA_BASE_URL=<url>` |

## Dependencies

- **Upstream** (we call): Fenris Digital APIs — `/auto/prefill`, `/property/prefill`, `/commercial/prefill`, `/life/prefill`, `/dri`, `/license/lookup`, `/lead/score` (TTLs 1h–72h); OpenAI, Google Gemini, [[services/aria]]
- **Downstream** (these call us): [[services/agency-next]] (cross-sell adapters); confirm full consumer list with team
- **Datastores**: MongoDB 7 (`mongostore` adapter, mongo-driver v2.5) — Fenris data, audit logs, cross-sell results; Redis 7 (hot cache + rate limiting)
- **Deployment**: AWS ECS Fargate via Terraform (`terraform/services/athena/`)

## Operational

- **Deploy**: ECS Fargate, Terraform-managed (see `~/projects/github/terraform/services/athena/`)
- **Scaling**: TBD — confirm autoscale rules with platform team
- **SLOs**: TBD — at minimum, define availability target for Fenris-dependent endpoints (degraded mode if Fenris is down)
- **Known issues**: `AUTH0_AUDIENCE` defaults to a staging URL containing `joinhobnob.com` — verify this is intentional before promoting to production

## Security

- **Auth model**: Auth0 JWT (`Authorization: Bearer <token>`) or `X-API-Key`; toggle via `AUTH0_ENABLED` (off in dev)
- **Correlation/idempotency**: every request/response carries `X-Correlation-ID`; writes accept `X-Idempotency-Key`; `X-Workflow-Source` captured in audit trail
- **PII handled**: enrichment payloads include name, address, vehicle/property data — never log raw payloads
- **Secrets**: Fenris credentials externalized via env (`FENRIS_CLIENT_ID/SECRET`, token URL, base URL); SSM-backed in Terraform (`/athena-production/`)
- **Threat model**: TBD

## Recent incidents

(none yet)

## Local development

```bash
cp .env.example .env       # populate Fenris credentials (or rely on mock adapter)
make infra-up              # MongoDB + Redis via docker-compose
make run                   # Gin server on :8080 (or `make dev` for air hot-reload)
make test                  # unit; `make test-integration` needs infra up
curl http://localhost:8080/athena/health/live
```

## Open questions

- Teams channel for the service
- Production dashboards (latency, error rate, Fenris dependency health)
- SLOs and error budget policy
- Full downstream consumer list (beyond [[services/agency-next]])
- `AUTH0_AUDIENCE` staging default (`joinhobnob.com`) — intentional or leftover?

## Related

- [[services/oracle]] — sibling Go service
- [[services/aria]] — ARIA premium estimation; also an optional consumer (property enrichment + cross-sell)
- [[services/agency-next]] — consumes Athena via cross-sell adapters
- [[services/terraform]] — deployment
