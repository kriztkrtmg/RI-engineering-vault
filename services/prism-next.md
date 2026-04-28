---
name: prism-next
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/prism-next
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/prism-next", "status/active", "lifecycle/active"]
---

# prism-next

## What it does

LLM-augmented insurance quote orchestration engine. Greenfield Python/FastAPI replacement for the legacy Java [[services/prism]] service. Accepts a quote request for `auto`, `home`, or `flood`, fans out to multiple carriers in parallel via integration-type-specific clients, normalizes responses, and streams results back via SSE. Includes a **legacy response-format compatibility layer** so it can serve as a drop-in replacement for the Java Prism API without consumer changes.

## Architecture

- **Stack**: Python 3.12, FastAPI (port `9099`), Motor (async MongoDB — dual database), Redis (aioredis), litellm + instructor (LLM), structlog, OpenTelemetry + Jaeger, Prometheus, Helm + Docker
- **Pipeline orchestrator** groups carriers by integration type (`EZLYNX`, `DIRECT`, `ACORD`) and runs them in parallel using `asyncio.TaskGroup`
- **Carrier clients** (`Neptune`/Flood, `EzLynx`/Progressive — Safeco is XSD-supported but not yet configured, `Hippo`/HOME-ACORD, `Branch`/HOME+AUTO-GraphQL, `Clearcover`/AUTO) implement `transform_request()` / `submit()` / `normalize_response()`. Mappers are either declarative-generated or native inline
- **LLM mapper generator** (`tools/generate_mapper.py`) creates deterministic Python mappers from carrier schemas at build time. **Runtime LLM enricher** uses `claude-haiku-4-20250414` with aggressive Redis caching to handle edge cases (occupation codes, address normalization)
- **APIs**:
  - v2 (primary): `POST /api/v2/quote/{product_type}`, `GET /api/v2/quote/result/{txn}`, status, SSE stream `/api/v2/quote/{txn}/stream`, `GET /api/v2/audit`
  - v1 (legacy debug): `/api/v1/quote/{product}/details`, `/quote/stage/dump`, `/quote/stage/stats`, `/admin/credentials/decode`
  - Admin: `/health`, `/health/readiness` (deep Mongo+Redis check), `/metrics` (Prometheus)
- **Legacy response format** (drop-in Java Prism compat) activates via three toggles: `X-Api-Format: legacy` header, `Accept: application/vnd.prism.v1+json`, or deployment-wide `DEFAULT_API_FORMAT=legacy`. SSE stream takes `?format=legacy` query param
- **Resilience per carrier**: 120s timeout, 6 retries with exponential backoff (initial 4s, multiplier 2.0), circuit breaker (5 failures → open, 60s half-open). Branch trims to 3 retries
- **Observability**: structured JSON logs (structlog → stdout), OpenTelemetry OTLP traces via gRPC, Prometheus metrics (per-carrier latency histogram, results counter, circuit-breaker state gauge, LLM enrichment counters), append-only audit trail in MongoDB (`audit_trail` 90-day TTL, queryable via `/api/v2/audit`)

## Dependencies

- **Upstream** (we call): Neptune, EzLynx (Progressive configured; Safeco schema-supported, not yet configured), Hippo, Branch, Clearcover; Anthropic Claude (`claude-sonnet-4-20250514` reasoning, `claude-haiku-4-20250414` enrichment); Phoenix reference data service (`phoenix_service_url`); Enigma data service (`enigma_service_url`)
- **Downstream** (these call us): legacy [[services/prism]] consumers via the legacy compatibility layer (`X-Api-Format: legacy` or `Accept: application/vnd.prism.v1+json`)
- **Datastores**:
  - **ratingDB** (read/write) — `rating_transactions` (30-day TTL), `md_carrierInformation`, `audit_trail` (90-day TTL), `_migrations`. Connection pool max 40 / min 5
  - **phoenixDB** (read-only) — `carrier_info` reference data. Pool max 20
  - **Redis** — LLM response cache, session/token cache, enrichment cache (max 50 connections)
- **External**: AWS Secrets Manager (carrier credentials), OTLP collector / Jaeger

## Operational

- **Deploy**: Two paths — (1) **Helm** (Kubernetes): `helm upgrade --install prism-next helm/ -f helm/values.yaml --namespace prod-prism-next`; (2) **Terraform** (ECS on shared ALB, path-prefix `/prism-next/*`): `cd infra/terraform && terraform apply -var-file=environments/production.tfvars`. CI/CD via `.github/workflows/deploy-main.yml` (prod) and `deploy-nonprod.yml`. Migrations run automatically on every app startup (idempotent, tracked in `ratingDB._migrations`)
- **Tooling**: `make carrier-health` (`tools/carrier_health_check.py`) probes upstream carrier connectivity; `make generate-mapper` / `make validate-mapper` for the LLM mapper toolchain; `make metrics` curls `/metrics`
- **Scaling/SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: Auth0 JWT (`AUTH0_ENABLED` toggle). Audit-trail query endpoint requires a valid token. CORS via `cors_allowed_origins`
- **Audit trail**: SOC 2 / HIPAA / ISO 27001-flavoured immutable append-only log; sanitizes `ssn`, `password`, `secret`, `token`, `creditcard`, `cvv`, `api_key`, `authorization`, `llm_api_key`, `client_secret` to `***REDACTED***`; payloads truncated to 32 KB
- **PII handling**: insured + driver + vehicle/property data passes through carrier requests — never log unsanitized payloads
- **Secrets approach**: env-driven (`pydantic_settings.BaseSettings`); LLM API key, Auth0 client/audience, MongoDB URIs all via env. Carrier credentials pulled from AWS Secrets Manager at runtime

## Local development

```bash
make run                  # one-touch: install + .env + infra + uvicorn live reload
# or step-by-step:
make install-dev
cp .env.example .env
make infra-up             # Mongo + Redis + Jaeger + OTel collector
make dev                  # uvicorn :9099 with reload

make test                 # unit (~380 tests)
make test-integration     # integration/E2E (~50 tests)
make test-all             # unit + integration with coverage
make test-legacy          # legacy compatibility layer tests
# tests/ also has a contract/ suite alongside unit/ and integration/

make health               # /health
make readiness            # /health/readiness
make db-shell             # MongoDB shell
make seed                 # re-run mongo-init.js
```

API: `http://localhost:9099`. Swagger: `/docs`.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards (Jaeger trace views, Prometheus boards)
- Full carrier parity with [[services/prism]] is TBD — boundary between the two services and any cutover plan must be confirmed with the team. Carrier set in prism-next today: Branch, Clearcover, Hippo, Neptune, Progressive (Safeco XSD-ready, not configured)
- SLOs (latency, availability, accuracy, success-rate per carrier)
- LLM model version pinning policy (currently sonnet-4 + haiku-4 per `config.py`)

## Related

- [[services/prism]] — coexisting predecessor; both services are active. prism-next provides a drop-in legacy compatibility layer (`X-Api-Format: legacy`), but the service boundary and any cutover plan are **TBD pending team confirmation** — do not treat prism as deprecated until that is resolved
- [[services/terraform]] — deployment
