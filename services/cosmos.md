---
name: cosmos
owner: renegade-system
tier: TBD
repo: https://github.com/agency-height/cosmos
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/cosmos", "status/active"]
---

# cosmos

> Note: cosmos lives in the **agency-height** GitHub org, not renegade-org. All PRs and repo links go to `github.com/agency-height/cosmos`.

## What it does

CAPT — Contact, Account, Policy, Transaction service. Authoritative record for party (person/organization), asset (vehicle/dwelling), coverage, and opportunity data within the Renegade Insurance platform. Origin: legacy "Covered-By-Sage" Azure DevOps workspace; jar artifact name is `cosmos-0.0.1-SNAPSHOT.jar`, package root `com.sage.capt`.

## Architecture

- **Stack**: Java 11, Spring Boot 2.4.3, Spring Data JPA, Spring Batch, Spring Kafka, PostgreSQL (>= 10), MongoDB (>= 3.6), Kafka (AWS MSK), Keycloak 12 (Spring Security adapter), MapStruct 1.4, Lombok
- **Modules** (`settings.gradle`): `web` (controllers, filters, entry point, port 9191) · `service` (business logic, MapStruct mappers) · `repository` (Spring Data JPA) · `domain` (entities, models) · `common` (shared utilities) · `apiSchema` · `migration` (Kafka consumer + Flyway migrations)
- **Datastores**: PostgreSQL — host `localhost:5432`, DB `cosmos`, user `cosmos`, schema `sage` (Flyway-managed); MongoDB — DB `sageDB`
- **Kafka**: consumer group `capt-migration-events`, event constant `EVENT_ENTITY_MODIFIED` (`KafkaEvents.java`), `JsonDeserializer<Map>` via `KafkaConfiguration.java` in the `migration` module; no producer currently active (commented out)
- **Schema artifacts**: published from [[services/cosmos-schema]] — treat as a contract; any change to topic/consumer group/event payload **must** be coordinated there first
- **Conventions**: constructor injection; DTOs at all API boundaries; `@Transactional` at service layer; `@Valid` at controller + Kafka consumer; soft-delete aware repositories; Google Java Format (`./gradlew goJF` / `verGJF`) enforced via pre-commit hook; 80% unit-test coverage + 2 reviewer approvals required for PR merge
- **Build**: Azure DevOps pipelines (`azure-pipeline-gradle-{dev,qa,uat,prod,feature}.yml`) + CodeDeploy (`appspec.yml`); internal dependency `sage-commons-util:3.1.9` on Azure Artifacts (requires `gradle.properties` credentials)

## Dependencies

- **Upstream** (we call): Keycloak (`devaws-auth.coveredbysage.com`), `sage-user-management` REST endpoint
- **Downstream** (these call us): TBD — confirm REST callers; no Kafka producers active
- **Auth**: Keycloak (`sage-cosmos` client, realm `dev`); migration to Aegis TBD — no ADR yet

## Operational

- **Deploy**: AWS via Azure DevOps + CodeDeploy (`appspec.yml`); Terraform integration via [[services/terraform]] (confirm whether CodeDeploy is being replaced)
- **Activity**: 2 commits total (initial Azure DevOps migration + docs-refresh-2026-04 PR #1); low commit velocity but classified active
- **Scaling/SLOs**: none documented
- **Known issues**: `application.yaml` default profile points MongoDB at a hardcoded private IP (`172.16.10.243`) — confirm devaws profile overrides this

## Security

- **Auth model**: Keycloak 12 Spring Security adapter; client secret externalized via Spring profiles (never hardcode)
- **PII handling**: contact + policy data — never log raw request/response payloads (names, emails, phone, policy identifiers, financial data)
- **Secrets**: DB credentials, Keycloak secret, Azure Artifacts token — all externalized; `gradle.properties` in `.gitignore`

## Local development

```bash
# Prerequisites: Java 11, Gradle >= 6, Postgres >= 10, Mongo >= 3.6, Kafka
# 1. Create local DB
psql -c "CREATE USER cosmos WITH ENCRYPTED PASSWORD 'cosmos';"
psql -c "CREATE DATABASE cosmos OWNER cosmos;"

# 2. Add Azure Artifacts credentials to gradle.properties (do not commit)
#    username=<azure-devops-username>
#    vstsMavenAccessToken=<PAT>

./gradlew clean build          # installs pre-commit hook on first run
java -jar web/build/libs/cosmos-0.0.1-SNAPSHOT.jar

./gradlew goJF                 # auto-format
./gradlew verGJF               # verify formatting (runs in CI)
./gradlew test
```

Swagger UI: `http://localhost:9191/swagger-ui` (enabled by default in local profile).

## Open questions

- Owner / primary maintainer, oncall, Teams channel
- Tier (likely tier-1 as source of truth for policies)
- Keycloak → Aegis auth migration — needs ADR before implementation
- Whether `appspec.yml` (CodeDeploy) is current or being replaced by Terraform/ECS
- Full list of REST callers + Kafka consumers downstream
- Relationship to [[services/agencyheight-platform]] CRM module — CAPT vs AH-CRM split needs an ADR

## Related

- [[services/cosmos-schema]] — Kafka event schema artifacts consumed by this service (sibling repo)
- [[services/agencyheight-platform]] — overlapping CRM/policy domain
- [[services/terraform]] — deployment
