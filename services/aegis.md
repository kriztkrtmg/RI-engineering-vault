---
name: aegis
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/aegis
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/aegis"]
---

# aegis

## What it does

Stateless JWT auth service for the Sage service group. Issues RS256-signed JWTs via a JSON login endpoint (`POST /aegis/auth/login`) and a Keycloak-compatible password-grant endpoint (`POST /aegis/oauth/token`). Exposes a JWKS endpoint (`/.well-known/jwks.json`) so resource servers verify tokens independently without calling back to aegis. Single hardcoded user; credentials and RSA key paths are fully externalised via environment variables.

## Architecture

- **Stack**: Java 11 source / Java 17 runtime, Spring Boot 2.7, Spring Security, jjwt 0.11 (RS256)
- **Port / context path**: `9070` / `/aegis`
- **Packages**: `com.renegade.auth.{controller, service, config, dto}`
- **No persistence layer** — stateless; no database
- **Deploy**: Bitbucket Pipelines → AWS ECR → ECS Fargate; prod deploy is a manual trigger on `main`
- Ephemeral RSA key pair generated at startup if key paths are not set (dev only)

## Dependencies

- **Upstream** (we call): none
- **Downstream** (these call us): TBD — likely [[services/sage-precis]], [[services/precis]] and other Sage-group services that validate JWTs via JWKS
- **Datastores**: none
- **External**: none

## Operational

- **Deploy**: `./gradlew build` → ECR push → ECS task-def update via Bitbucket Pipelines; manual gate on `main` for prod
- **Scaling**: ECS Fargate — TBD (no autoscale config confirmed)
- **SLOs**: TBD
- **Known issues**:
  - Zero test coverage — no unit or integration tests exist; new logic must ship with JUnit 5 + Mockito tests
  - Java version mismatch: `build.gradle` sets `sourceCompatibility = '11'`; Dockerfile and runtime are Java 17 (Temurin)
  - Setter injection (`@Autowired`) used throughout — should be migrated to constructor injection

## Security

- **Auth model**: issues RS256 JWTs; resource servers verify offline via JWKS endpoint — no per-request callback
- **PII / sensitive data**: logs usernames only; passwords and tokens must never be logged (enforced in `AuthController`)
- **Secrets**: credentials and RSA key paths externalised via env vars; nonprod defaults in `application-nonprod.yml`; never hardcoded
- **Threat-model link**: TBD

## Recent incidents

(none yet)
