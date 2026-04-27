---
name: athena
owner: TBD  # confirm and update
tier: 2
repo: https://github.com/renegade-org/athena
oncall: TBD
slack_channel: TBD
dashboards:
  - TBD
runbooks:
  - "[[runbooks/ecs-fargate-deploy]]"  # to be created
language: go
last_reviewed: 2026-04-27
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

Hexagonal (ports & adapters):
- **Domain** — enrichment, scoring, fraud, cross-sell models
- **Ports** — interfaces in `internal/ports/` (or equivalent) for every external dependency
- **Adapters** — Fenris adapter, MongoDB adapter, Redis adapter, HTTP transport

Domain code never imports adapter packages. Stub adapters exist for `local` so the service runs without Fenris credentials.

**Key endpoints (local):**
- Health: `http://localhost:8099/athena/health/live`
- Swagger: `http://localhost:8099/athena/swagger/index.html`

## Dependencies

- **Upstream** (we call): Fenris Digital APIs (third-party)
- **Downstream** (these call us): TBD — confirm with team
- **Datastores**: MongoDB (enrichment cache + decisioning records), Redis (rate-limit + short-lived cache)
- **Deployment**: AWS ECS Fargate via [[services/terraform]] (`terraform/services/athena/`)

## Operational

- **Deploy**: ECS Fargate, Terraform-managed (see `~/projects/github/terraform/services/athena/`)
- **Scaling**: TBD — confirm autoscale rules with platform team
- **SLOs**: TBD — at minimum, define availability target for Fenris-dependent endpoints (degraded mode if Fenris is down)
- **Known issues**: TBD

## Security

- **Auth model**: TBD — confirm whether internal service-to-service auth (mTLS, JWT, IAM) is in place
- **PII handled**: enrichment payloads include name, address, vehicle/property data — never log raw payloads
- **Secrets**: Fenris credentials externalized via env; no hardcoded keys
- **Threat model**: TBD

## Recent incidents

(none recorded — link `[[incidents/YYYY-MM-DD-<short>]]` here as they occur)

## Local development

```bash
cp .env.example .env   # populate Fenris credentials (or rely on stub adapter)
make docker-up          # MongoDB + Redis + API
curl http://localhost:8099/athena/health/live
```

## Open questions

The following are placeholders pending confirmation from the team — update this note (and remove this section) once filled in:

- Service owner / primary maintainer
- Oncall rotation
- Slack channel for the service
- Production dashboards (latency, error rate, Fenris dependency health)
- SLOs and error budget policy
- Downstream consumers (which Renegade services depend on Athena)
