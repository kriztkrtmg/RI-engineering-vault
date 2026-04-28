---
name: qa-automation
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/qa-automation
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/qa-automation", "status/stub"]
---

# qa-automation

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Zero-touch AI-driven QA automation platform. YAML test specs → auto-generated pytest tests → live self-healing selectors → AI failure classification → auto-quarantine → Jira escalation. Stack: Python, Playwright, pytest, Claude API. Currently covers Renegade Salesforce Lightning ("My Agency") and AgencyHeight React CRM.

(Full conventions in `~/projects/github/qa-automation/CLAUDE.md`.)

## Open questions

- Owner / primary maintainer
- Teams channel, dashboards
- Coverage targets (% of features with regression specs)
- Flaky-test SLO

## Related

- [[services/salesforce-renegadevrna]] — system under test
- [[services/agency-next]] — system under test
- [[services/insured-fe]] — possible system under test
