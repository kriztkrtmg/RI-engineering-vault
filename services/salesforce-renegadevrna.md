---
name: salesforce-renegadevrna
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/salesforce
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: apex
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/salesforce-renegadevrna", "status/stub"]
---

# salesforce-renegadevrna

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Salesforce DX project for Renegade Insurance (package name: `RenegadeVRNA`). Comprehensive insurance platform — 62+ feature modules, modular feature-based architecture using Lightning Web Components (LWC) and Apex. Built on Vertafore-managed namespace.

(Full conventions in `~/projects/github/salesforce/CLAUDE.md`.)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards
- Tier-1 critical paths (which 62+ modules are tier-1?)
- Governor-limit hot spots — link to Apex governor-limit playbook (TODO: write one)

## Related

- [[services/aria]] — reads policy data from this org
- [[services/qa-automation]] — Renegade Lightning system under test
- [[services/kaleidoscope]] — possible policy-document source
