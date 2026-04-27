---
title: Wiring the Vault into Claude Code
audience: all-engineers
status: approved
created: 2026-04-27
---

# Wiring the Vault into Claude Code

The whole point of this vault is that **Claude Code in every repo can read it**. This is how every dev's AI session shares the same institutional memory.

## One-time setup

1. Vault is cloned at `~/vaults/renegade` (per onboarding checklist)
2. That's it — Claude Code can `Read` and `Grep` any file under your home directory

## Per-repo setup

Add this section to the repo's `CLAUDE.md` (create one if it doesn't exist):

```markdown
## Engineering Vault

Renegade's shared engineering knowledge lives at `~/vaults/renegade`.
Before making architectural changes, doing incident response, or onboarding
context, check the vault for relevant prior art:

- Service notes: `~/vaults/renegade/services/<service>.md`
- ADRs: `~/vaults/renegade/adrs/`
- Runbooks: `~/vaults/renegade/runbooks/`
- Recent incidents: `~/vaults/renegade/incidents/`

For this service specifically, see:
- [[services/<this-service>]]
- Related runbook: `~/vaults/renegade/runbooks/<runbook>.md`
```

Replace `<this-service>` and `<runbook>` with the actual paths for your repo.

## Verification

In your repo, start a Claude Code session and ask:

> "Read the service note for <this-service> in the vault and summarize the dependencies."

If Claude reads `~/vaults/renegade/services/<this-service>.md` and answers from it, you're wired up.

## What to put in the vault vs. the repo

| Goes in vault | Stays in repo |
|---|---|
| ADRs (decisions) | Implementation code |
| Service overviews | Repo-specific README |
| Cross-service runbooks | Local dev setup |
| Incident postmortems | CONTRIBUTING.md |
| Org-wide conventions | Per-package docs |

Rule of thumb: **if more than one repo cares about it, vault it.**
