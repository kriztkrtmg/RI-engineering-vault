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

Hexagonal (ports & adapters), Go 1.24, Gin HTTP server. **Stateless by design in v0.1 — no DB.** All persistence is via Redis cache only.

- **Domain** — `internal/domain/model/`, `port/inbound/` (services), `port/outbound/` (adapters)
- **Application** — `prefill/` (auto/home/life/commercial), `scoring/` (6-component weighted risk model), `underwriting/` (STP engine + manual-review queue), `fraud/` (8 patterns), `crosssell/`, `fenriscache/`
- **Adapters** — `fenrisclient/` (OAuth 2.0 + circuit breaker + retries), `rediscache/`, Gin HTTP handlers, mocks for tests

Domain code never imports adapter packages. Mock adapters exist for local dev so the service runs without Fenris credentials. ~47 endpoints under `/athena/api/v1/` (prefill, risk, underwriting, fraud, crosssell, lead-score).

**Resilience per Fenris endpoint:** circuit breaker (50% failure rate over 10-req window, 60s open), exponential retry (1/2/4s on 408/429/5xx), 5s/15s request/total timeout, stale-cache fallback with `"stale": true`.

**STP thresholds:** auto-approve ≥ 700, auto-decline ≤ 250, manual review 251–699 or premium > $50K. Risk tiers 1–5 mapped to loss-ratio bands.

**Key endpoints (local):**
- Health: `http://localhost:8099/athena/health/live` (liveness), `/health/ready` (Redis check)
- Swagger: `http://localhost:8099/athena/swagger/index.html`

## Dependencies

- **Upstream** (we call): Fenris Digital APIs — `/auto/prefill`, `/property/prefill`, `/commercial/prefill`, `/life/prefill`, `/dri`, `/license/lookup`, `/lead/score` (TTLs 1h–72h)
- **Downstream** (these call us): [[services/aria]] (optional Athena enrichment for property/cross-sell), and any Renegade quoting flow needing prefill/scoring — confirm full list with team
- **Datastores**: Redis 7+ only (cache + token store); **no MongoDB in v0.1** despite earlier docs
- **Deployment**: AWS ECS Fargate via [[services/terraform]] (`terraform/services/athena/`)

## Operational

- **Deploy**: ECS Fargate, Terraform-managed (see `~/projects/github/terraform/services/athena/`)
- **Scaling**: TBD — confirm autoscale rules with platform team
- **SLOs**: TBD — at minimum, define availability target for Fenris-dependent endpoints (degraded mode if Fenris is down)
- **Known issues**: TBD

## Security

- **Auth model**: Auth0 JWT (`Authorization: Bearer <token>`) — toggle via `AUTH0_ENABLED` (off in dev)
- **Correlation/idempotency**: every request/response carries `X-Correlation-ID`; writes accept `X-Idempotency-Key`
- **PII handled**: enrichment payloads include name, address, vehicle/property data — never log raw payloads
- **Secrets**: Fenris credentials externalized via env (`FENRIS_CLIENT_ID/SECRET`, token URL, base URL); SSM-backed in [[services/terraform]]
- **Threat model**: TBD

## Recent incidents

(none recorded — link `[[incidents/YYYY-MM-DD-<short>]]` here as they occur)

## Local development

```bash
cp .env.example .env       # populate Fenris credentials (or rely on mock adapter)
make docker-up             # Redis via docker-compose
make run                   # Gin server on :8099 (or `make dev` for air hot-reload)
make test                  # unit; `make test-integration` needs Redis up
curl http://localhost:8099/athena/health/live
```

## Open questions

The following are placeholders pending confirmation from the team — update this note (and remove this section) once filled in:

- Teams channel for the service
- Production dashboards (latency, error rate, Fenris dependency health) — when stood up
- SLOs and error budget policy
- Downstream consumers (which Renegade services depend on Athena)
- v0.2 roadmap: MongoDB persistence, renewal intelligence, life-events, async workers — currently absent

## Related

- [[services/aria]] — optional consumer (property enrichment + cross-sell)
- [[services/terraform]] — deployment
