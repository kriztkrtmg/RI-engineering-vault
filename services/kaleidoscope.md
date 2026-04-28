---
name: kaleidoscope
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/kaleidoscope
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/kaleidoscope", "status/stub"]
---

# kaleidoscope

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Insurance document intelligence platform. Parses policy documents, extracts structured data, generates summaries, and compares policies. Two API versions: **v1** uses Azure Document Intelligence + OpenAI GPT-4o (multi-step pipeline); **v2** uses Anthropic Claude (single-step extraction with richer schema). Stack: Python 3.11+, MongoDB, Docker.

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards
- v1 deprecation timeline
- Accuracy benchmarks per version
- Downstream consumers

## Related

- [[services/aria]] — sibling data platform
- [[services/salesforce-renegadevrna]] — possible policy-document source
