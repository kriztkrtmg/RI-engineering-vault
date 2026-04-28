---
marp: true
title: Renegade Engineering Vault + Claude Code Plugin
description: Team onboarding presentation — why, how, what
theme: default
paginate: true
size: 16:9
---

<!-- _class: lead -->

# Renegade Engineering Vault
# + Claude Code Plugin

**The single brain for engineering — humans and AI on the same page.**

Team onboarding • ~30 minutes

---

<!-- _class: lead -->

# WHY

---

## Where does engineering knowledge live today?

- Confluence pages
- Azure DevOps wikis
- Bitbucket wikis
- Slack / Teams threads
- Per-repo READMEs
- Inside engineers' heads

**Six places. Zero source of truth.**

---

## What that costs us

| Symptom | Real cause |
|---|---|
| New hires take 6+ weeks to ramp | Knowledge isn't discoverable |
| Same architectural debate every quarter | The "why" was never written down |
| Stale diagrams, broken runbooks | Nobody owns updates |
| Claude Code starts cold every session | AI can't read Confluence / Slack |
| Postmortems vanish into Slack threads | One-off; never indexed |

---

## What we want instead

A single, **versioned**, **AI-readable** knowledge layer that:

- Engineers can search, link, and PR-review
- Every Claude Code session auto-reads
- Syncs across the team in &lt; 10 minutes
- Has a visible diff for every change
- Lives where the code lives — in Git

---

<!-- _class: lead -->

# HOW

---

## Three layers stacked

```
┌─────────────────────────────────────────────────┐
│  Personal Claude memory      (per-user, ~/.claude/)
└─────────────────────────────────────────────────┘
                      ↓ reads
┌─────────────────────────────────────────────────┐
│  Repo + global CLAUDE.md     (per-repo / per-user)
└─────────────────────────────────────────────────┘
                      ↓ points at
┌─────────────────────────────────────────────────┐
│  Engineering Vault           (team-shared, ~/vaults/renegade/)
│  Obsidian + Git
└─────────────────────────────────────────────────┘
```

Each layer reads from the one below. Combined = the single brain.

---

## What "single brain" means in practice

Engineer in any renegade-org repo runs `claude`:

1. Auto-loads the repo's `CLAUDE.md` → finds the vault path
2. Reads `~/vaults/renegade/services/<repo>.md`
3. Cross-references related ADRs, runbooks, sibling services
4. Answers with full team context — **never starts cold**

The same vault is read by every engineer's Claude session, simultaneously.

---

## The vault-sync ritual

The workflow that keeps the brain accurate as code evolves:

```
/renegade:vault-sync
```

Claude:
1. Reads the vault note for this repo
2. Audits the live repo state (commits, files, README, CLAUDE.md)
3. Reports **missing**, **stale**, and **resolved** items
4. Offers to update the vault note

Run it weekly per repo you actually touch.

---

## Proof it works (real audit, this week)

Engineer ran `/renegade:vault-sync` in `kaleidoscope`. Claude:

✓ Read the vault service note
✓ Found undocumented features: source-aware model routing, audit-log service, gap-analysis, ACORD 125 fixes — citing **commit hashes**
✓ Caught a stale Claude model ID (`opus-4-1-20250414` → 4.7)
✓ Pulled in `[[project_acord25_gaps]]` from **personal memory**

**Three layers. One answer. Real bugs caught.**

---

<!-- _class: lead -->

# WHAT

---

## Two repos to know

| Repo | What it is |
|---|---|
| **`renegade-org/engineering-vault`** | The vault — ADRs, runbooks, service catalog, incidents, onboarding |
| **`renegade-org/renegade-claude-plugin`** | Claude Code marketplace + plugin: `vault-sync` skill + 13 standard agents |

---

## What's already in the vault

| Folder | Status |
|---|---|
| `services/` | **18 service notes** — every active renegade-org repo has one |
| `adrs/` | 1 (ADR-001: adopt the vault) — more incoming per the rollout plan |
| `runbooks/` | Templates ready; teams write the first ones in their domain |
| `incidents/` | Template ready; postmortems land within 5 business days of resolution |
| `templates/` | ADR, service, runbook, postmortem (Templater-driven) |
| `00-rollout/` | Plan, onboarding checklist, team todos |

---

## The plugin: `renegade@renegade-org`

**1 skill**

- `/renegade:vault-sync` — audits a repo against its vault note

**13 agents** (`renegade:<name>`)

- **Stack experts**: java-spring, go-dev, python-dev, salesforce-dev, react-dev, mongodb-dev, postgres-dev
- **Cross-cutting**: code-reviewer, debugger, architect, security-audit, test-writer, doc-writer

---

## Onboarding — 30 minutes, day 1

```bash
# 1. Clone the vault at the canonical path
git clone git@github.com:renegade-org/engineering-vault.git ~/vaults/renegade

# 2. Open in Obsidian → install plugins
#    Dataview · Templater · Obsidian Git · Excalidraw

# 3. Install the Renegade Claude Code plugin
claude plugin marketplace add renegade-org/renegade-claude-plugin
claude plugin install renegade@renegade-org

# 4. Update ~/.claude/CLAUDE.md (snippet in plugin README)

# 5. Run /renegade:vault-sync in your most-edited repo
```

Full step-by-step: **`00-rollout/onboarding-checklist.md`**

---

## When to write what

| Situation | Where | Template |
|---|---|---|
| Architectural choice | `adrs/adr-NNN-<title>.md` | `templates/adr.md` |
| Production incident resolved | `incidents/<date>-<short>.md` | `templates/postmortem.md` |
| New service or major change | `services/<name>.md` | `templates/service.md` |
| Operational procedure | `runbooks/<topic>.md` | `templates/runbook.md` |
| Lightweight decision | `decisions/<topic>.md` | (short note) |

---

## Maintenance rhythm

**Every engineer, weekly**

- Run `/renegade:vault-sync` in the repos you touched
- Capture decisions **same-day** — wait, and you lose the *why*

**Vault steward (one per team), weekly**

- Review PRs to your services (CODEOWNERS routes them)
- Reaffirm stale `last_reviewed` dates (>90 days)

**Each team, quarterly**

- 30-min vault review: stale notes, deprecations, tier reclassification

---

## Push policy

- **Auto-pull**: on (every 10 minutes)
- **Auto-push**: **OFF** — push explicitly with a real commit message
- **`main` branch**: PR-required, CODEOWNERS-routed, eng-leadership reviews
- **Conventional commits**: `feat(services): ...`, `docs(adr): ...`, `fix(rollout): ...`

---

## Common pitfalls

❌ Cloning the vault anywhere except `~/vaults/renegade` — every `CLAUDE.md` references this exact path

❌ Enabling Obsidian Git **auto-push** — it races real commits and litters history with `vault backup: ...` messages

❌ Committing the `.obsidian/` plugin folder — gitignored for a reason (megabytes of plugin source)

❌ Writing 500-line service notes — distill, link out, aim for &lt; 60-second read time

---

## What to do today

1. **Run the onboarding checklist** — 30 minutes, before EOD
2. **First contribution this week** (mandatory): pick one stale service note, fix one broken wikilink, or capture one decision. PR + review + merge
3. **Find your vault steward** in `people/<team>.md` — say hi, ask what's stale

---

## Resources

- **Vault**: `github.com/renegade-org/engineering-vault`
- **Plugin**: `github.com/renegade-org/renegade-claude-plugin`
- **Onboarding checklist**: `~/vaults/renegade/00-rollout/onboarding-checklist.md`
- **The "why" in detail**: `~/vaults/renegade/adrs/adr-001-adopt-obsidian-vault.md`
- **Questions**: your team's vault steward

---

<!-- _class: lead -->

# Thank you

**Questions?**

Slack/Teams: `#engineering`
Vault steward list: `people/teams.md`
