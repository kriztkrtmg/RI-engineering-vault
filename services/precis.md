---
name: precis
owner: "@renegade-org/precis-team"
tier: active
repo: https://github.com/renegade-org/precis
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/precis", "status/active"]
---

# precis

## What it does

Spring Boot service backing the Sage/Renegade **factfinder + outreach + campaign** flows for personal-lines insurance (auto, home, flood, boat, etc.). Drives a metadata-driven UI flow stored in MongoDB collections (`md_templates`, `md_worksteps`, `md_pages`, `md_headers`, `md_questions`, `md_workstep_results`) — adding a new product line of business is largely a metadata-config exercise plus a small Java touch (add a `FileType` enum + DTO field).

See [[services/sage-precis]] — same Gradle root project name (`sage-precis`), same modules, same package root (`com.sage.precis`). Relationship (fork / mirror / diverged copy) is **TBD**; confirm with the team before treating either repo as canonical.

## Architecture

- **Stack**: Java 11 (eclipse-temurin:11-jre-alpine), Spring Boot 2.4.5, Spring WebFlux, Spring Data MongoDB, Spring Security (OAuth2 resource server / JOSE), Redis/Caffeine cache, Spring Cloud (Eureka client, Sleuth, Config bootstrap, Kubernetes), AWS S3, Twilio, SendGrid, Gradle 6.8, Docker
- **Modules** (`settings.gradle`): `precis-app` (boot), `precis-common`, `precis-service`, `precis-dao`, `precis-integration`, `precis-dragee` (factfinder/flow engine — present in this repo only, absent from sage-precis)
- **CI/CD**: GitHub Actions (`.github/workflows/deploy-master.yml`, `deploy-qa.yml`) replacing legacy Bitbucket Pipelines
- **Profiles**: `local, feature, devaws, qaaws, docker, uataws, prod` (Config Server at `http://localhost:8888`; tolerant of being unreachable locally — startup proceeds with a WARN)
- **Code style**: Google Java Format via `gradle goJF`; log path `/opt/sage/logs/precis-app.log` must exist with write perms

## Dependencies

- **Upstream** (we call): TBD — campaign/outreach external integrations via `precis-integration`; AgencyHeight lead-submission webhook (URL configurable per env as of recent PR)
- **Downstream** (these call us): TBD — likely [[services/insured-fe]] (factfinder UI)
- **Datastores**: MongoDB (`precisMetadataDB` for flow metadata + per-environment data DBs), Redis/Caffeine (caching)
- **External**: Spring Cloud Config server (optional), Twilio (SMS), SendGrid (email), AWS S3 (documents/PDFs)

## Ownership

- **CODEOWNERS**: `@renegade-org/precis-team` (default); `@renegade-org/devops-team` for `.github/` and `scripts/`
- **Activity**: ~56 commits in last 6 months (as of 2026-04-28)

## Local development

```bash
# Prereqs: openjdk 11, Gradle 6.8, MongoDB, Redis, Docker
sudo mkdir -p /opt/sage/logs && sudo chmod -R 777 /opt/sage/logs
./gradlew goJF          # Google Java Format (required before commit)
./gradlew bootRun       # or run com.sage.precis.PrecisApplication from IDE
./gradlew test
./gradlew build
```

## Open questions

- **precis vs sage-precis split (TBD)**: same Gradle root project name + same modules + same package root. Determine which is canonical, which is fork/mirror, and whether both are actively deployed. Cross-link: [[services/sage-precis]].
- **Config Server local setup**: startup log shows Config Server connect failure at `http://localhost:8888` on every local run; no local Config Server setup documented. ADR or runbook needed.
- **Spring Boot 2.4.5 EOL**: upstream support ended 2021-09. Upgrade path to 3.x is an ADR candidate — blocking on reactive (WebFlux) migration complexity.
- Confirm upstream/downstream service graph and factfinder UI consumer.

## Related

- [[services/sage-precis]] — sibling with same codebase root; relationship TBD
- [[services/insured-fe]] — likely factfinder UI consumer
