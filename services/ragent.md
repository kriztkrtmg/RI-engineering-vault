---
name: ragent
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/ragent
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: TBD
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/ragent", "status/archived", "lifecycle/greenfield-not-started"]
---

# ragent

> **Greenfield placeholder.** Empty repo (only `.gitignore` from initial commit 2026-02-27). No source code yet. Marked `archived` because it's the closest enum match for "greenfield-not-started"; revisit when work actually begins.

## What it (intends to) do

GitHub repo description: **"Renegade AI Chatbot."** No further detail in-repo.

## Status

- Initial commit only; `.gitignore` is the sole tracked file.
- No language stack chosen, no framework, no design doc in-repo.
- No dependencies, deploy target, or owner committed yet.

## Open questions

- Owner / primary maintainer.
- Stack — Python (LangChain/FastAPI)? Node? Inherit from [[services/aria]] / [[services/renegade-helix]] patterns?
- Scope vs existing AI surfaces ([[services/aria]] orchestrator, [[services/renegade-helix]] browser agent, [[services/kaleidoscope]] AI-DI pipeline) — is this overlapping or net-new?
- Deployment target.

## Recommended follow-up

- Either start the project and re-promote to `active` with a proper note, or formally archive in GitHub if the AI Chatbot effort moved elsewhere.

## Related

- [[services/aria]] — existing AI orchestrator
- [[services/renegade-helix]] — existing AI browser-agent
- [[services/kaleidoscope]] — existing AI-DI pipeline
