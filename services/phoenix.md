---
name: phoenix
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/phoenix
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/phoenix"]
---

# phoenix

## What it does

Phoenix is the Renegade Insurance **Quoting-as-a-Service (QaaS)** engine. It resolves and serves questions from the Renegade Master Question pool, filtered and ordered by line of business (`AUTO`, `HOME`, `FLOOD`, `WCOM`, `GLIA`), carrier configuration, product, and in-flight policy data. Downstream quoting flows (e.g., `precis`) POST a structured policy-data request and receive a dependency-resolved, ordered question list in return. Phoenix does not rate or bind policies; it is a pure question-serving layer.

## Architecture

**Inputs:** REST `POST` from downstream quoting flows carrying a LOB-specific policy-data context (`AutoRequest`, `HomeRequest`, etc.)

**Core responsibilities:**
- Question pipeline: `ProcessBuilder` chains `Initiator`, `Preparer`, and `Processor` steps to filter and order questions per request context.
- Choice resolution: `ChoiceServiceFactory` dispatches to embedded, API-backed (`EzLynx`, `e2value`, `ITC Rater`), or typeahead implementations.
- Answer validation: `AnswerValidationService` (triggered via `?validate=true`).

**Outputs:** `QuestionDto` list; choice lookups; category and LOB metadata; health via Spring Actuator.

**Module breakdown** (multi-module Gradle, 6 subprojects):

| Module | Role |
|---|---|
| `api-schema` | Request/response DTOs, policy-data model |
| `web` | Spring Boot entry point, controllers, OpenAPI config |
| `service` | Business logic: question pipeline, choice resolution, validation |
| `domain` | MongoDB document models, assemblers |
| `repository` | MongoTemplate-based query layer |
| `common` | Shared utilities |

Context path: `/phoenix`. Port: `9088`. Default Spring profile: `qa` (set in `bootstrap.yml`).

**Deploy:** AWS ECS Fargate via GitHub Actions (`deploy-qa.yml`); GitHub OIDC for AWS auth (no long-lived keys). Production deploy workflow (`deploy-master.yml`) is TBD.

## Dependencies

- **Upstream (we call these):**
  - [[services/aegis]] — auth via `sage-security` OAuth2 / Keycloak JWT validation
  - `lookup` service (internal JAR `com.renegade:lookup:1.0.2`) — TBD (relationship to [[services/precis]] lookup flow unclear)
  - `gms` (internal JAR `com.renegade:gms:1.0.3`) — TBD
  - `sage-security` (JAR `com.sage:sage-security:4.0.0`) — Spring Security OAuth2 Resource Server integration
  - `sage-commons-*` (JAR `com.sage:sage-commons-util:3.3.11`) — shared utilities
- **Downstream (these call us):**
  - [[services/precis]] — quote/form flow; likely primary consumer (TBD — not confirmed in code)
- **Datastores:**
  - MongoDB Atlas (`devPhoenixDB` / `qaSageSecurityDB` per profile); accessed via `MongoTemplate`
- **External:**
  - e2value (property replacement cost estimation)
  - EzLynx (vehicle VIN lookup, home prefill)
  - ITC Rater (auto rating)
  - USPS API (address validation)
  - Keycloak (`auth.renegadeinsurance.com`) — JWT issuer

## Operational

- **Deploy:** Push to `release/**` or `hotfix/**` triggers `deploy-qa.yml` → ECS Fargate (non-prod, `project-phoenix-nonprod` ECR). Production path TBD.
- **Activity:** ~6 commits in the last 6 months (low churn; stable service).
- **Kafka:** `spring-kafka` and `kafka-clients` declared as dependencies; no `@KafkaListener` or `KafkaTemplate` usage found in code — likely legacy or planned (TBD).
- **SLOs:** none defined.
- **Known issues:** `deploy-master.yml` prod deploy workflow is TBD; Kafka dependency status unresolved.

## Security

- Auth: OAuth2 Resource Server (JWT). Tokens validated server-side via `sage-security`; `policy-enforcement-mode` is set to `DISABLED` in the default (qa) properties — confirm this is intentional for non-prod only.
- PII: question/answer data may include policy applicant details; do not log raw request/response bodies.
- **Note:** `application.properties` contains committed plaintext credentials (e2value, EzLynx, ITC Rater, USPS, Keycloak client secret, MongoDB Atlas URIs). See security findings in the rollout tracking note. Rotate and move to secrets manager.

## Recent incidents

(none recorded)
