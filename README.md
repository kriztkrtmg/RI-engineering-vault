# Renegade Engineering Vault

The shared engineering brain for Renegade. One Git-backed Obsidian vault, used by every engineer across every team.

## Why this exists

Knowledge at Renegade has been scattered across Confluence, Notion, Slack threads, repo READMEs, and people's heads. This vault consolidates the engineering-facing parts — ADRs, runbooks, service catalog, incidents, onboarding — into one searchable, linkable, diffable place.

Markdown + Git means: PR-reviewable, version-controlled, AI-readable. Every Claude Code session in every repo can read this vault for institutional context.

## Structure

| Folder | Purpose |
|---|---|
| `00-rollout/` | Rollout plan, onboarding, team todos (start here) |
| `adrs/` | Architecture Decision Records — the "why" behind big choices |
| `runbooks/` | Operational guides — deploys, incidents, oncall procedures |
| `services/` | One note per service: owner, repo, oncall, dashboards |
| `incidents/` | Postmortems, tagged by severity and service |
| `onboarding/` | New-hire guides, team-specific entrypoints |
| `decisions/` | Lightweight decisions that don't warrant a full ADR |
| `people/` | Who owns what, team rosters, oncall rotations |
| `templates/` | Templater templates (ADR, runbook, service, postmortem) |
| `daily/` | Personal daily notes |

## Conventions

- **Wikilinks over paths**: `[[service-billing]]` not `services/billing.md`
- **Tags**: `#service/<name>`, `#severity/sev1`, `#team/<team>`, `#status/draft|approved|deprecated`
- **Frontmatter required** on services, ADRs, runbooks (templates enforce this)
- **One concept per note** — split aggressively, link liberally
- **Edit in place** — don't create v2 notes; use Git history

## Quickstart

1. Read [[00-rollout/rollout-plan]]
2. Run through [[00-rollout/onboarding-checklist]]
3. Find your team in [[00-rollout/team-todos]]
