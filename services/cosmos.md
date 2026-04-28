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

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

CAPT — Contact, Accounts, Policy and Transaction service. Handles all CAPT data for agents and their customers. Stack: Java, Spring Boot, Gradle, PostgreSQL, MongoDB, Kafka.

## Open questions

- Owner / primary maintainer, oncall, Teams channel
- Tier
- Kafka topics owned + consumers
- Relationship to [[services/agencyheight-platform]] CRM module — overlap or distinct?
- Migration status / deprecation plan (if any)

## Related

- [[services/cosmos-schema]] — schema artifacts consumed by this service
- [[services/agencyheight-platform]] — overlapping CRM domain
