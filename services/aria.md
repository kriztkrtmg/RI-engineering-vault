---
name: aria
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/aria
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/aria", "status/stub"]
---

# aria

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

ARIA — Insurance Analytics & Quote Estimation Platform. RAG-powered chatbot that collects 3-5 inputs and returns Low/Mid/High premium ranges with a confidence score in under 3 seconds. Uses pgvector against historical Salesforce policy data (~60K policies, VRNA/Vertafore namespace). Same dataset powers a reporting API and MCP server. Lines: Auto, Home, SMB/Commercial, Life. Target accuracy: ≥ 90% within ±15%.

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards
- Embedding model + version pinning
- SLOs (response time, accuracy floor)

## Related

- [[services/salesforce-renegadevrna]] — upstream policy data source
- [[services/kaleidoscope]] — sibling document-intelligence platform
- [[services/qa-automation]]
