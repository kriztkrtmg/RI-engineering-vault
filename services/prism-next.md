---
name: prism-next
owner: TBD
tier: 2
repo: https://github.com/renegade-org/prism-next
oncall: TBD
slack_channel: TBD
dashboards: []
runbooks: []
language: python
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/prism-next", "status/stub", "lifecycle/active"]
---

# prism-next

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

LLM-augmented insurance quote orchestration engine. Replaces the legacy [[services/prism]] (Java/Spring Boot) with a lightweight Python/FastAPI architecture. Stack: Python, FastAPI, MongoDB, Redis, Docker.

## Open questions

- Owner / primary maintainer
- Oncall, Slack channel, production dashboards
- LLM model + version pinning
- Carrier coverage parity vs. [[services/prism]]
- SLOs (latency, availability, accuracy)

## Related

- [[services/prism]] — predecessor (in cutover)
