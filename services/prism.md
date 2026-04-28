---
name: prism
owner: renegade-system
tier: 2
repo: https://github.com/Renegade-System/prism
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/prism", "status/active", "lifecycle/active"]
---

# prism

## What it does

Personal lines rating orchestration service. Accepts quote requests for Auto, Home, Flood, and (stub) Workers Comp / General Liability, fans out to multiple carrier rater integrations in parallel, and returns aggregated results. Carrier credentials are AES-encrypted and retrieved via Salesforce Enigma.

**Coexistence with [[services/prism-next]]**: both services are currently active. `prism-next` (Python/FastAPI) provides a drop-in legacy compatibility layer (`X-Api-Format: legacy`) and describes itself as a "replacement," but this service had commits through 2026-03 with active `release/9.x` branches. The coexistence boundary — parallel experiment, phased cutover, product-line split — is **undocumented and TBD**.

## Architecture

- **Stack**: Java 11, Spring Boot 2.4.5, Spring WebFlux, Spring Data MongoDB, Spring Retry, Caffeine cache, Spring Cloud Eureka, springdoc OpenAPI, Lombok, Gradle multi-module, Docker, AWS ECS (Fargate), Helm
- **Gradle root project**: `sage-rating-service`; modules: `rating` (entry point, `PrismApplication`) and `rating-core` (all business logic)
- **Package root**: `com.renegade.rating` (logic), `com.renegade` (entry point). Port: `9099`
- **Pipeline**: `RatingInitiator` → `CarrierIneligibilityCheckService` → `PreProcessStage` → `FetchQuotesStage` (parallel) → `PostProcessStage`. Each stage runs on a dedicated thread pool (`RatingExecutorConfig`)
- **Carrier integrations**: EZLynx (SOAP + REST), Hippo, Branch, Neptune, ClearCover. Recent feature-branch integrations: NationalGeneral360 (VRNA-8163), Root Insurance (VRNA-7399)
- **API surface**: v2 `/api/v2/quote/{auto,home,flood,wc,gl}` (current, OpenAPI); v1 `/api/v1/quote/{auto,home,auto/soap}` (`@Hidden`, internal)

## Dependencies

- **Upstream**: EZLynx, Hippo, Branch, Neptune, ClearCover, NationalGeneral360, Root Insurance; Salesforce Enigma (credential retrieval); [[services/phoenix]] (reference data, `phoenixDB`)
- **Downstream**: external rating clients; [[services/prism-next]] consumers via the legacy compatibility layer
- **Datastores**: MongoDB `ratingDB` (read/write — transactions, carrier info, templates, ineligibility schemas); MongoDB `phoenixDB` (read-only — coverage/choices data)
- **Internal libraries**: `sage-commons-*`, `sage-security`, `sage-rest-template` via Azure Artifacts

## Operational

- **Deploy**: AWS ECS (Fargate) via Bitbucket Pipelines + ECR; `develop` → dev; `release/*` / `hotfix/*` → prod-tier. Helm chart at `chart/project-prism/` for `dev`/`qa`/`uat`/`prod`
- **Activity**: 0 commits/6mo on `origin/HEAD` (dead feature branch); `develop` last active 2026-02-23; `release/9.x` tags through 2026-03-12
- **Scaling/SLOs**: TBD
- **Known issues**: `gradle.properties` has plaintext `vstsMavenAccessToken` + Keycloak client secret; `application.properties` has hardcoded MongoDB credentials — rotate and move to secrets manager (tracked in security findings)

## Security

- **Auth**: Keycloak / `sage.security.keycloak.*`
- **PII handling**: rating requests carry insured demographic + property/vehicle data — never log raw payloads
- **Secrets approach**: carrier credentials AES-encrypted in MongoDB; Enigma for retrieval. Do not commit credentials or production URIs

## Local development

```bash
./gradlew build              # compile + test
./gradlew build -x test      # compile only
./gradlew :rating:bootRun    # run (profile: local)
./gradlew goJF               # apply Google Java Format
./gradlew test
```

`gradle.properties` requires `username` + `vstsMavenAccessToken` (Azure Artifacts) — obtain from team vault; never commit.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer; oncall; Teams channel
- **prism vs [[services/prism-next]] boundary** — parallel experiment, phased cutover, or product-line split? Confirm with team; record decision here and open an ADR before any migration/deprecation work
- Carrier parity list: prism-next today covers Branch, Clearcover, Hippo, Neptune, Progressive; prism adds NationalGeneral360, Root Insurance, EZLynx HomeOwners REST
- Active deploy path: ECS only, or Helm on EKS also live?

## Related

- [[services/prism-next]] — coexisting Python/FastAPI successor; boundary with this service is TBD
- [[services/aegis]] — likely downstream consumer (confirm)
- [[services/phoenix]] — upstream reference data (phoenixDB read)
