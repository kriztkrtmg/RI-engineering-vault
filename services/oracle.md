---
name: oracle
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/oracle
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: go
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/oracle", "status/stub"]
---

# oracle

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Go service. Stack: Go, MongoDB, Redis, Docker. Local dev: `make local` runs infra + hot reload.

## Open questions

- What does Oracle do? (capture in one paragraph)
- Owner / primary maintainer
- Tier, oncall, Teams, dashboards
- Upstream / downstream services
- Relationship to [[services/athena]] (also Go + Mongo + Redis) — overlap or distinct?

## Related

- [[services/athena]] — sibling Go service with similar stack
- [[services/terraform]] — deployment
