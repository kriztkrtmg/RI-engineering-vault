---
title: Vault Rollout Plan
status: in-progress
owner: eng-leadership
created: 2026-04-27
last_reviewed: 2026-04-28
---

> **Status update (2026-04-28)**: catalog blitz done ahead of schedule via the `docs-refresh-2026-04` rollout (see [[00-rollout/docs-refresh-2026-04]]). All 39 active and inactive services across `renegade-org`, `Renegade-System`, and `agency-height` now have notes (21 created, 18 stub-reconciliations). Wider engineering team onboarding kicks off 2026-04-29.

# Renegade Engineering Vault — Rollout Plan

## Goal

Make Obsidian the single, shared source of truth for Renegade engineering knowledge: ADRs, runbooks, service catalog, incidents, decisions, onboarding. Every engineer reads from and writes to the same vault. Every Claude Code session in every repo references it.

## Non-goals

- Replacing Confluence for non-engineering docs (HR, sales, legal — they stay)
- Replacing Linear/Jira for ticket tracking
- Customer-facing documentation

## Success metrics (90 days)

- [x] 100% of active services have a `services/<name>.md` note with owner, repo, language, status (oncall + dashboards still TBD per service)
- [x] Every renegade-org repo's `CLAUDE.md` references at least one vault path (post `docs-refresh-2026-04`)
- [ ] 100% of incidents in last quarter have a postmortem in `incidents/`
- [ ] Every new ADR is PR'd to the vault — zero new ADRs in Confluence
- [ ] Weekly active editors >= 80% of engineering org

## Phased rollout (8 weeks)

### Week 1 — Pilot
- Pick one team (suggested: platform/infra)
- Set up Git remote, branch protection, PR-required workflow
- Pilot team seeds 5 docs: 1 ADR, 1 runbook, 2 service notes, 1 onboarding doc
- Decide hosting: GitHub repo (private), with an `obsidian-git` plugin for auto-sync

### Week 2 — Templates and tooling
- Finalize templates in `templates/`: ADR, runbook, service, postmortem, weekly review
- Configure Dataview queries for service catalog and incident index
- Wire Claude Code: add `CLAUDE.md` snippet to pilot team's repos
- Document plugin setup in `onboarding/plugin-setup.md`

### Weeks 3-4 — Service catalog blitz
- Every team produces one note per service they own
- Frontmatter required: `owner`, `repo`, `oncall`, `dashboards`, `teams_channel`, `tier`
- Dataview-powered index page auto-generates from frontmatter

### Weeks 5-6 — Migration
- Migrate the top 20 most-referenced Confluence pages (active runbooks, recent ADRs, oncall guides)
- Leave a one-line redirect on the old Confluence page pointing to the vault
- Stale/dead Confluence pages: archive, don't migrate

### Week 7 — All-hands rollout (target: 2026-04-29)
- 30-minute training session: vault tour, how to write an ADR, how to link
- Each team commits to a "first week" contribution per engineer
- Claude Code integration demo (`/renegade:vault-sync`, automatic `vault-lookup`)

### Week 8 — Retrospective
- What's working, what's not
- Decide what stays in Confluence vs. moves
- Set ongoing maintenance cadence (per-team vault steward)
- Resolve the open items from `docs-refresh-2026-04` security findings (credential rotation tickets)

## Roles

| Role | Responsibility |
|---|---|
| Vault steward (1 per team) | Reviews PRs to their team's areas, ensures hygiene |
| Eng leadership | Sponsor, removes blockers, sets policy |
| All engineers | Contribute, link, update — vault is everyone's job |

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Confluence stays the de facto source | Hard cutover for ADRs week 7; redirect old pages |
| Vault becomes a graveyard of stale notes | Quarterly review per team; `#status/deprecated` tag |
| Merge conflicts on heavily-edited notes | Split notes aggressively; one concept per note |
| Permissions / sensitive content | Sensitive HR/legal/customer docs stay out of vault |
| New hires don't discover it | `CLAUDE.md` references; onboarding checklist mandatory |

## Tooling decisions

- **Hosting**: Private GitHub repo `renegade/engineering-vault`
- **Sync**: `obsidian-git` plugin, auto-commit + auto-pull every 10 min
- **Plugins (required)**: Dataview, Templater, Git
- **Plugins (recommended)**: Excalidraw, Tag Wrangler, Outliner
- **Themes**: Engineer's choice — vault is the data, not the rendering
