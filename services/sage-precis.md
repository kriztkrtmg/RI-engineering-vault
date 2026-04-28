---
name: sage-precis
owner: renegade-system
tier: TBD
repo: https://github.com/Renegade-System/sage-precis
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/sage-precis", "status/active"]
---

# sage-precis

## What it does

Renegade Insurance form-flow and outreach orchestration service. Manages insurance quote fact-finding (`FactTransaction`), campaign and outreach workflows, policy templates, dynamic form page/question rendering (`WorkStep/Page/Header/Question`), completion-percentage tracking, OTP, document upload, and summary PDF generation.

UI flows are metadata-driven, stored in MongoDB collections (`md_templates`, `md_worksteps`, `md_pages`, `md_headers`, `md_questions`, `md_workstep_results`). Adding a new product line is largely a metadata-config exercise plus a small Java touch (`DocumentFile`/`FileType` enum in `precis-service`).

> **Sibling service:** [[services/precis]] — same Gradle root project name (`sage-precis`), same module names, same package root (`com.sage.precis`). The ownership/responsibility boundary is **TBD**. Do not assume split without confirming with the team. See open questions.

## Architecture

- **Stack**: Java 11, Spring Boot 2.4.5, Spring Data MongoDB, Spring Cloud (Eureka client, Config, Sleuth), Spring Security OAuth2 Resource Server (JWT), Redis/Caffeine caching, AWS S3, Twilio, SendGrid, Gradle 6.8, Docker
- **Modules** (`settings.gradle` root: `sage-precis`):

| Module | Purpose |
|---|---|
| `precis-app` | Controllers, filters, Spring Boot entry point (`PrecisApplication`) |
| `precis-service` | Business logic — campaign, outreach, completion, OTP, summary, PDF |
| `precis-dao` | MongoDB repositories and domain models |
| `precis-common` | Shared utilities and common types |
| `precis-integration` | External integration clients (AgencyHeight, Salesforce, SalesforceCRM, Synergy, Lookup) |
| `precis-dragee` | Dynamic form-flow engine (WorkStep, Page, Header, Question, WorkStepResult) |

- **Package root**: `com.sage.precis`
- **Pipelines**: Azure Pipelines (`azure-pipeline-gradle-*.yml`, `azure-pipeline-eks-*.yml`, `azure-pipeline-docker-build.yaml`) + Bitbucket Pipelines
- **Profiles**: `local, feature, devaws, qaaws, docker, uataws, prod` (Spring Cloud Config server at `http://localhost:8888`; tolerant of unreachability)
- **Internal packages**: `sage-commons-*` and `sage-security` on Azure Artifacts; `gradle.properties` must have valid `username` + `vstsMavenAccessToken`
- **Code style**: Google Java Format via `./gradlew goJF`; JaCoCo coverage via `./gradlew test`; SonarQube plugin present

## Key concepts

- **FactTransaction** — central document representing one insurance quote session
- **OutreachTransaction** — links a FactTransaction to an outreach campaign
- **CompletionPercentage** — tracks form completion at block/header/sub-header granularity
- **FlowProgress** — persisted progress state through a workflow

## Dependencies

- **Upstream** (we call): [[services/agencyheight]], [[services/renegade-synergy]], [[services/lookup]]; Salesforce (via `SalesforceCRM` integration client); Twilio (SMS/OTP); SendGrid (email); AWS S3 (documents/PDFs)
- **Downstream** (these call us): TBD — likely [[services/insured-fe]] (factfinder UI)
- **Datastores**: MongoDB (`precisMetadataDB` for flow metadata + per-env data DBs), Redis/Caffeine (caching)
- **External config**: Spring Cloud Config server (optional), Spring Cloud Eureka

## Operational

- **Deploy**: AWS EKS via Azure DevOps pipelines + Docker
- **Activity**: 0 commits on `master`/default branch in last 6 months; `develop` tip 2026-03-12; active feature branches (`lsa`, `life-insurance`, `agent-acquisition`, others)
- **Scaling/SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: OAuth2 Resource Server (JWT via `sage-security:4.0.0`); `ServiceUserAuthFilter` enforces outreach transaction validation and OTP page redirection; auth is server-side only
- **PII handling**: factfinder collects insured PII — never log raw request/response bodies or flow payloads
- **Secrets approach**: externalized via Spring profiles and Config Server; `gradle.properties` credentials never committed

## Local development

```bash
# Prereqs: openjdk 11, Gradle 6.8, MongoDB, Redis, Docker
sudo mkdir -p /opt/sage/logs && sudo chmod -R 777 /opt/sage/logs
./gradlew :precis-app:bootRun      # run locally
./gradlew test                     # tests only (JUnit 5 + Mockito; JaCoCo report in build/reports/jacoco)
./gradlew goJF                     # Google Java Format (required before commit)
./gradlew build                    # compile + test
```

## Adding a new product / policy line

1. `md_templates` — add template document
2. `md_worksteps` — add WorkStep; capture its `_id`
3. Link WorkStep ID into the template's `workStep` field
4. `md_pages` — add Page referencing the WorkStep
5. `md_headers` — add Header/SubHeader referencing the Page
6. `md_questions` — add/update Question documents referencing the Header
7. `md_workstep_results` — add routing rules linking to the new WorkStep
8. Java: update `DocumentFile` and `FileType` enum in `precis-service` if the policy has file uploads

## Recent incidents

(none recorded)

## Open questions

- **sage-precis vs precis boundary (TBD)**: same Gradle root name + modules + package root. Which is canonical / actively deployed? Is this a deploy-variant fork or historical split? Update both vault notes and write an ADR once confirmed.
- Primary maintainer / owner team
- Tier, oncall, Teams channel, dashboards
- Confirm upstream/downstream service graph and factfinder UI consumer
- Spring Boot 2.4.5 is EOL (2021-09); upgrade path to 3.x is an ADR candidate

## Related

- [[services/precis]] — sibling with identical codebase root; relationship TBD (fork / mirror / deploy variant)
- [[services/aegis]] — cross-link (boundary TBD)
- [[services/agencyheight]] — external integration target
- [[services/renegade-synergy]] — external integration target
- [[services/lookup]] — external integration target
- [[services/insured-fe]] — likely factfinder UI consumer
