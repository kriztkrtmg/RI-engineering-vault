---
name: renegade-automations
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/renegade-automations
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: typescript
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/renegade-automations", "status/archived", "lifecycle/greenfield"]
---

# renegade-automations

> **Greenfield n8n repo.** `master` is empty (only `.gitignore`); active work-in-progress lives on `feature/add-ascend-flow` (2 commits, last 2026-04-21 — within the past week). Marked `archived` for the master-tracked service; revisit and promote if/when the feature branch lands.

## What it (intends to) do

Repo for n8n workflow JSON exports. The active feature branch adds an Outlook + AI + Ascend automation pipeline under `Prod/Ascend/` (workflow: "Product [Prod] - Ascend Automation"). Intended to ingest Outlook email, route through an AI step, and post into [[services/ascend]].

`language: typescript` reflects n8n's underlying runtime; the repo itself is workflow JSON, not application code.

## Architecture

- **Platform**: n8n (workflow automation)
- **Format**: exported workflow JSON committed under `Prod/<system>/<workflow>.json`
- **Branches**: `master` empty; `feature/add-ascend-flow` has the only real content

## Dependencies

- **Upstream** (triggers from): Outlook (Microsoft 365)
- **Downstream** (writes to): [[services/ascend]]
- **External**: an AI provider node (OpenAI/Anthropic — TBD from workflow JSON), n8n hosting platform

## Operational

- **Deploy**: TBD — n8n instance hosting these workflows (self-hosted vs n8n.cloud) is not documented in-repo.
- **Promotion path**: feature branch → master is the implicit gate but hasn't run yet.
- **Owners**: TBD.

## Security

- **[SECURITY FINDING — separate ticket, HIGH]** `Prod/Ascend/Product [Prod] - Ascend Automation.json` on `feature/add-ascend-flow` has a hardcoded `X-API-Key` header value (`4aGLLlLQ8i67qkEiSULU6wSyBbyFMWokIIE_0OVOIx0`) — raw header instead of using n8n's credentials store. **Rotate the key and refactor to use n8n credentials before merging to master.**

## Open questions

- Owner / primary maintainer.
- n8n hosting target.
- Whether `master` should track the deployed-set or whether feature-branch-per-workflow is the convention.
- Which AI provider the workflow uses (and where its credential lives).

## Related

- [[services/ascend]] — target system for the in-flight feature branch automation
