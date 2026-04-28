---
name: agencyheight
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/agencyheight
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/agencyheight"]
---

# agencyheight

## What it does

AgencyHeight is the insurance marketplace backend connecting insurance clients with agents and managing subscriptions, lead flows, and carrier integrations. It is a multi-module Spring Boot 2.7.18 monorepo (Java 17) with two deployable applications: **web** (REST API, port 8080) and **worker** (Kafka consumers + Quartz schedulers). The Gradle root project name is `hobnob-agencyheight`. Actively developed — approximately 125 commits in the last 6 months.

## Architecture

- **Stack**: Java 17 (Eclipse Temurin), Spring Boot 2.7.18, Gradle wrapper, PostgreSQL + JPA/Hibernate + Flyway, Redis, Apache Kafka, OpenSearch 2.6, Quartz (JDBC-backed, clustered), Keycloak (OAuth2/JWT), Stripe SDK 26.x, Sentry, AWS ECS Fargate
- **Modules**: `commons-config`, `commons-util`, `dao`, `dto`, `service`, `integration`, `oauth` (libraries) + `web` and `worker` (bootJar deployables)
- **Dependency flow**: `web`/`worker` → `service` → `dao`, `dto`, `integration`, `commons-*`
- **Routes**: `/api/**` (authenticated), `/public/**` (open), `/admin/**` (ADMIN/SUPER_ADMIN)
- **Response pattern**: all endpoints return `GenericResponse<T>` via `ResponseBuilderUtil`
- **Kafka**: 70+ consumer event handlers in `worker`; producers via `EventProducerServiceImpl` (idempotent, Snappy-compressed, ACK=all)
- **Tracing**: Spring Cloud Sleuth + Zipkin Brave; error tracking via Sentry

## Dependencies

- **Upstream** (we call): Keycloak (OAuth2/JWT auth), Stripe (payments/subscriptions), Salesforce (via `agencyheight-integration`), NIPR (license lookup), CRM integration
- **Downstream** (these call us): TBD — confirm consumers beyond [[services/agencyheight-platform]] and frontend clients
- **Datastores**: PostgreSQL (Flyway migrations, JSONB via Hibernate Types); Redis (multi-TTL caches: 5 min, 24 h, 48 h, 72 h); OpenSearch 2.6 (search/indexing)
- **External**: Apache Kafka, Keycloak, Stripe, Sentry, AWS ECR/ECS Fargate

## Operational

- **Deploy**: GitHub Actions — `develop` push → DEV (`dev-api-hn`); `release/*` / `hotfix/*` → STAGING (`stg-api-hn`); `main` push → PROD (`prod-api-hn`, requires `Prod` environment approval)
- **Build**: `./gradlew build -x test` → Docker (`eclipse-temurin:17-jdk-jammy`) → AWS ECR → ECS Fargate; both containers run non-root, UTC timezone
- **Profiles**: `local`, `dev`, `staging`, `prod`; all env-specific values via `${VAR_NAME:default}`
- **Scaling/SLOs**: TBD
- **Known issues**: `scripts/docker-compose/docker.yml` referenced in README but not present in repo (TBD — local infra setup unresolved)

## Security

- **Auth model**: Keycloak OAuth2 Resource Server; stateless JWT; authority claim: `authorities`; Spring Security filter chain in `agencyheight-web`
- **PII**: never logged (enforced by convention)
- **Note**: `gradle.properties` contains a plaintext `vstsMavenAccessToken` (Azure DevOps PAT) — flagged in security findings, rotation recommended

## Open questions

- `scripts/docker-compose/docker.yml` referenced in legacy scripts and README but does not exist in the repo (TBD)
- `CLAUDE.md` and the old README incorrectly claimed Java 11 and MySQL; reality is Java 17 and PostgreSQL (corrected in PR #3)
- Confirm downstream consumers beyond `agencyheight-platform` and frontend clients
- Oncall rotation, Teams channel, production dashboards (none configured yet)
- SLOs (latency, availability per critical endpoint)
- Relationship to [[services/agencyheight-platform]] — both serve the AgencyHeight product; clarify API/domain boundary

## Related

- [[services/agencyheight-platform]] — paired platform backend (Spring Boot 3.x, Auth0, hexagonal architecture); Tier 1
- [[services/agency-next]] — AgencyHeight frontend (Next.js 15)
- [[services/athena]] — Go microservice in the same platform ecosystem
- [[services/cosmos]] — overlapping domain (CRM/policy); confirm boundary
