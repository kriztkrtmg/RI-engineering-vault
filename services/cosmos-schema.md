---
name: cosmos-schema
owner: renegade-system
tier: active
repo: https://github.com/agency-height/cosmos-schema
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [library, "service/cosmos-schema", "status/active"]
---

# cosmos-schema

**This is a library, not a deployable service.** It publishes a versioned JAR to an internal Azure Artifacts Maven feed. No HTTP server is started at runtime.

## What it does

Defines the canonical DTO and enum contracts for the **cosmos** (CAPT) service and any other consumers in the Renegade Insurance platform. Every change here is a potential breaking API change that ripples to all consumers.

- `com.cosmos.schema.dto` — ~20 DTOs (`PolicyDto`, `LeadDto`, `InsuredDto`, `PersonDto`, `VehicleDto`, `PolicyAutoDto`, `PolicyHomeDto`, `DriverDto`, `AddressDto`, `LocationDto`, and more)
- `com.cosmos.schema.dto.base` — `BaseDto` (abstract base with `id`, `createdDate`, `modifiedDate`, `createdBy`, `modifiedBy`)
- `com.cosmos.schema.enums` — ~70 domain enumerations (lines of business, construction types, vehicle/driver attributes, payment)
- `com.cosmos.schema.enums.system` — cross-cutting enums (`Source`, `OpportunityStatus`, `EntityType`, `ContactType`, `SourceInfoEntityType`)

## Architecture

- **Artifact coordinates**: `com.cosmos:cosmos-schema:0.0.1-SNAPSHOT`
- **Stack**: Java 11, Gradle wrapper, Spring Boot 2.4.4 (dep management only — no HTTP), Lombok, `jackson-dataformat-xml` 2.11.3
- **Publish**: `maven-publish` plugin → internal Azure Artifacts Maven feed
- **Credentials**: `username`, `vstsMavenAccessToken`, `url` sourced from `~/.gradle/gradle.properties` (never committed — correct pattern)
- **Activity**: 1 commit in last 6 months (docs refresh); migrated from Azure DevOps

## Dependencies

- **Upstream**: none (pure artifact)
- **Downstream / consumers**: [[services/cosmos]] is the only confirmed consumer
- **Datastores**: none
- **External**: Azure Artifacts Maven feed (internal)

## Operational

- **Deploy**: `./gradlew publish` — pushes JAR/sources/Javadoc to feed; no runtime deployment
- **Scaling/SLOs**: N/A (build-time artifact)
- **Security findings**: NONE — credentials correctly referenced via project properties from `~/.gradle/gradle.properties`; nothing committed

## Local development

```bash
./gradlew build          # compile + test
./gradlew test           # tests only
./gradlew fatJar         # explicit fat JAR
./gradlew publish        # publish snapshot to Azure Artifacts feed
```

Requires JDK 11 and `~/.gradle/gradle.properties` with `username`, `vstsMavenAccessToken`, `url`.

## Versioning and compatibility

| Change type | Policy |
|---|---|
| Additive (new optional field, new enum value, new DTO) | Safe — bump patch version |
| Rename / removal / type change / required field added | Breaking — ADR required before merge; coordinate with all consumers; bump minor/major |

Breaking changes require an ADR in `~/vaults/renegade/adrs/` documenting the migration strategy and full consumer impact.

## Open questions

- Contract / schema-evolution conventions are undocumented in the repo (the README added in docs-refresh documents intent but no formal process exists)
- Full consumer list beyond `cosmos` — unverified
- Release cadence / version promotion process (currently pinned at `0.0.1-SNAPSHOT`)
- Owner / primary maintainer

## Related

- [[services/cosmos]] — primary (only confirmed) consumer; depends on this library at compile time
