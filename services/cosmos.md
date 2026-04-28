---
name: cosmos
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/cosmos
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/cosmos", "status/stub"]
---

# cosmos

## What it does

CAPT — Contact, Account, Policy, Transaction service. Owns CAPT data for agents and their customers across the Sage/Renegade product line. Origin: legacy "Covered-By-Sage" Azure DevOps workspace; jar artifact name is `capt.jar`.

## Architecture

- **Stack**: Java ≥ 8, Spring Boot, Gradle ≥ 6, PostgreSQL ≥ 10, MongoDB ≥ 3.6, Kafka
- **Modules** (`settings.gradle`): `domain`, `repository`, `service`, `web`, `common`, `migration`
- **Schema artifacts**: published from [[services/cosmos-schema]] — treat as a contract
- **Conventions**: domain logic in services (not controllers/repositories); validate at boundaries (controller, Kafka consumer); Google Java Format auto-applied via pre-commit hook (`./gradlew installGitHooks`); 80% unit-test coverage required for PR merge; 2 reviewer approvals required
- **Build pipelines**: Azure DevOps (`azure-pipeline-gradle-{dev,qa,uat,prod,feature}.yml`); CodeDeploy via `appspec.yml`

## Dependencies

- **Upstream** (we call): TBD
- **Downstream** (these call us): TBD — confirm Kafka consumers + REST callers
- **Datastores**: PostgreSQL (DB name `cosmos`, user `cosmos`), MongoDB
- **Messaging**: Kafka — topics owned + consumer groups TBD

## Operational

- **Deploy**: AWS via Azure DevOps pipelines + CodeDeploy (appspec.yml present); see [[services/terraform]]
- **Scaling/SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: TBD
- **PII handling**: contact + policy data — never log raw payloads
- **Secrets approach**: TBD

## Local development

```bash
# Prerequisites: Postgres ≥ 10, Mongo ≥ 3.6, Java ≥ 8, Gradle ≥ 6, Kafka
# Create local DB `cosmos` with user/pass `cosmos`/`cosmos`
gradle clean build
java -jar build/libs/capt.jar

./gradlew goJF      # Google Java Format
./gradlew verGJF    # verify formatting
./gradlew test
```

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer, oncall, Teams channel
- Tier (likely tier-1 if it's the source of truth for policies)
- Kafka topics owned + consumers
- Relationship to [[services/agencyheight-platform]] CRM module — overlap or distinct domain? CAPT vs AH-CRM split needs an ADR
- Migration status — is this still active or being absorbed into AH platform?
- Whether `appspec.yml` (CodeDeploy) is current or being replaced by Terraform/ECS

## Related

- [[services/cosmos-schema]] — schema artifacts consumed by this service
- [[services/agencyheight-platform]] — overlapping CRM/policy domain
- [[services/terraform]] — deployment
