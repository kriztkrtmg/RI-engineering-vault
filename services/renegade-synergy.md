---
name: renegade-synergy
owner: Renegade-System
tier: TBD
repo: https://github.com/Renegade-System/renegade-synergy
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/renegade-synergy", "status/active"]
---

# renegade-synergy

Backend gateway service for Renegade Insurance. Issues and validates JWTs for the customer portal and agent-facing applications; proxies requests to Salesforce, NIPR, Kaleidoscope (VRNA), LenderDock, Docuseal, and VDoc; owns insured-app onboarding and service-request flows.

**Context path:** `/synergy` on port `9058`.

## Stack

| Concern | Detail |
|---|---|
| Language | Java 17 (Eclipse Temurin) |
| Framework | Spring Boot 3.3.2 + Spring MVC + Spring WebFlux (mixed mode) |
| Security | Spring Security 6 + custom JWT filter (jjwt 0.9.1 — pre-split legacy API) |
| Database | Spring Data MongoDB → Atlas (`synergyDB`) |
| Caching | Caffeine 3.1.8 (in-process, Spring Cache) |
| HTTP clients | `WebClient` (preferred) + `RestTemplate` (legacy paths only) + `force-rest-api 0.0.46` |
| API docs | SpringDoc OpenAPI 2.6.0 (`/synergy/swagger-ui.html`) |
| Build | Gradle multi-project (6 modules) — all deps from Maven Central, no Azure Artifacts |
| CI/CD | Bitbucket Pipelines → AWS ECR → ECS (Fargate) |

## Module Layout

| Module | Responsibility |
|---|---|
| `synergy-commons` | Shared DTOs, constants, Jackson XML support |
| `salesforce-veruna` | Salesforce OAuth + REST connector, `ForceApiProvider`, service-request async |
| `insured-app` | Insured onboarding domain, assets, service-request logic |
| `lender-dock` | LenderDock policy search and detail connectors |
| `veruna-docs` | VDoc (Veruna document API) and Docuseal integration |
| `agent-sync` | NIPR PDB license sync, agent-record reconciliation |

Entry point: `com.renegade.synergy.SynergyApplication`.

## External Integrations

| System | Module | Notes |
|---|---|---|
| Salesforce | `salesforce-veruna` | OAuth 2.0 JWT bearer; `SalesforceConnectorImpl` + `ForceApiProvider` |
| NIPR (NPN) | `agent-sync` | XML-based PDB web service; credentials externalized |
| Kaleidoscope (VRNA) | main / `synergy-commons` | Internal REST at `kaleidoscope.*` properties |
| LenderDock | `lender-dock` | Policy search and detail proxy |
| Docuseal | `veruna-docs` | E-sign template and submission API |
| VDoc (Veruna) | `veruna-docs` | Document fetch/upload; token-based auth |
| Aegis | main | Token exchange for Sage-group JWTs |
| Precis (NAICS) | main | Internal REST via `naics.api.base.url` |

## API Surface

Key path prefixes: `/api/v1/auth/token` (JWT issuance, public), `/api/v1/otp/**`, `/api/v1/insured/**`, `/api/v1/onboarding/**`, `/api/v1/lenderdock/**`, `/api/v1/vdocs/**`, `/api/v1/docuseal/**`, `/api/v1/agentsync/**`, `/api/v1/cache/**`.

Swagger UI: `/synergy/swagger-ui.html`. Health: `GET /synergy/actuator/health`.

## Notable Concerns

- **Zero tests** in the main `synergy` app module despite ~62 source files; submodule test coverage unknown.
- **jjwt 0.9.1** is the pre-split legacy API (`io.jsonwebtoken:jjwt` monolith); current library is `jjwt-api / jjwt-impl / jjwt-jackson` 0.12.x.
- **Mixed Spring MVC + WebFlux** on the same servlet context — both starters active; verify thread-model assumptions before adding reactive chains.
- **Credentials committed in `application.properties`** (non-prod values, but in source) — tracked in docs-refresh-2026-04 security section; do not reproduce values here.
- `develop` tip: `9d4722a` (2026-03-20, docs-refresh commit). Active feature-branch development continues; `master`/`develop` tip has been stable for ~5 weeks.
- Spring profiles: `default` (local), `non-prod`, `prod`. All env-specific values must be injected — never hardcoded.

## Open Questions

- Tier assignment (likely 1 or 2 given integration surface — confirm with team).
- Owner / primary maintainer.
- Oncall rotation, Teams channel, dashboards.
- Whether `lender-dock` and `salesforce-veruna` could be independently deployed in future.

## Related

- [[services/aegis]] — auth service; Synergy calls Aegis for Sage-group JWT exchange
- [[services/insured-fe]] — consumer of Synergy's insured portal APIs
- [[services/sf-vrna-migration-test]] — calls Synergy's VDocs API (`/api/v1/vdocs/**`)
- [[services/kaleidoscope]] — policy/account data provider via VRNA APIs
