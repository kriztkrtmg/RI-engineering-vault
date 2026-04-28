---
name: lookup
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/lookup
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/lookup"]
---

# lookup

## What it does

Lookup is a Spring Boot microservice that aggregates prefill and validation data for insurance quoting flows. It exposes a unified REST API (context path `/lookup`, port `9089`) consumed by downstream quoting services. Two external providers are integrated: **EzLynx** handles vehicle detail lookups (by YMM or VIN), home prefill, and address validation; **Fenris Digital** handles auto and property prefill. A MongoDB crosswalk (via `CrosswalkService` + `HomeLookupMapping`) maps internal data during home lookups — schema is not yet formally documented (TBD).

## Architecture

```
Downstream quoting services
        │  JWT (Aegis)
        ▼
[VehicleDetailsController | HomeLookupController |
 AddressValidatorController | FenrisController]
        │
[Service layer]  ←── Caffeine cache (lookupCache, 100-day TTL)
        │
[EzLynx SOAP APIs | Fenris REST API | MongoDB (CrosswalkService)]
```

- Layered: `controller` → `service` → external API / MongoDB
- `fenrisd/` sub-package: `adapter` (controller + gateway) → `domain` (service)
- No JPA — persistence is MongoDB via `MongoTemplate` and Spring Data repositories
- `CrosswalkService` performs Mongo aggregation against `HomeLookupMapping`; schema is undocumented — TBD

## Dependencies

- **Upstream (we call)**:
  - [[services/aegis]] — JWT issuer; all inbound requests validated as OAuth2 resource server
  - EzLynx SOAP APIs (external) — vehicle/home/address lookups
  - Fenris Digital REST API (external) — auto and property prefill
- **Downstream (call us)**: quoting services (TBD — not enumerated in repo)
- **Datastores**: MongoDB Atlas (`devLookupDB` / prod equivalent); separate `SageSecurityDB` instance for `sage-security` library
- **Internal libraries**: `com.sage:sage-security:4.0.0`, `com.sage:sage-commons-util:3.3.11` (Azure Artifacts)

## Operational

- **Deploy**: GitHub Actions; push to `release/**` or `hotfix/**` → non-prod ECS (ECR: `project-lookup-nonprod`); push to `master` → prod ECS (ECR: `project-lookup-prod`) gated by environment reviewer. AWS auth via GitHub OIDC — no long-lived credentials.
- **Health check**: `GET /lookup/actuator/health`
- **Scaling**: AWS ECS Fargate (TBD — no autoscale config found in repo)
- **SLOs**: none defined
- **CODEOWNERS**: `@renegade-org/lookup-team` (CI/CD paths: `@renegade-org/devops-team`)

## Security

- OAuth2 resource server; JWTs issued by [[services/aegis]]
- CORS allowed origins externalised in `application.properties` (`cors.allowed-origins`)
- Credentials and MongoDB URIs injected via ECS task definition secrets or env vars — never hardcoded in prod profiles
- PII must not be logged (enforced by convention in CLAUDE.md)

## Recent incidents

(none recorded)
