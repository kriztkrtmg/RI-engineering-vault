# Renegade Engineering Vault

The shared engineering brain for Renegade. One Git-backed Obsidian vault, used by every engineer across every team. Pairs with [`renegade-claude-plugin`](https://github.com/renegade-org/renegade-claude-plugin) so every Claude Code session has the same institutional memory.

---

## Why this exists

Renegade engineering knowledge has been scattered across Confluence, Azure DevOps wikis, Bitbucket wikis, Slack/Teams threads, per-repo READMEs, and people's heads. This vault consolidates the engineering-facing parts — ADRs, runbooks, service catalog, incidents, onboarding — into one searchable, linkable, diffable place.

Three reasons it pays off:

- **Discoverability** — engineers stop re-deriving what someone already decided
- **AI-readability** — Claude Code can `Read` and `Grep` this vault, so every session starts with the team's full context (Confluence isn't a filesystem)
- **Versioned** — every change has a diff, an author, a reason; rollback is `git revert`

The full reasoning is in [[adrs/adr-001-adopt-obsidian-vault]].

---

## Current state (2026-05-20)

- **41 service notes** live under `services/` — every active and inactive Renegade service across the `renegade-org`, `Renegade-System`, and `agency-height` orgs is catalogued. See [[services/_index]] for the live Dataview. Recent additions: `glassview` (analytics ingestion microservice).
- **`vault-lookup` (auto)** + **`/renegade:vault-sync`** (explicit) are both shipping in [renegade-claude-plugin](https://github.com/renegade-org/renegade-claude-plugin). Project questions like "what does X do?" auto-consult the vault first; `vault-sync` updates a note from the live repo on demand.
- **Wider engineering rollout (started 2026-04-29) is live.** If you're reading this on day-1 of onboarding, follow [[00-rollout/onboarding-checklist]].
- **ARIA-as-Brain** is the first multi-month program documented end-to-end inside the vault — see [[services/plans/aria-as-brain/README|services/plans/aria-as-brain/]] for the working pattern (split: PM-hat `product/` + engineering-hat `engineering/`, with a consolidated [[services/plans/aria-as-brain/product/decisions|decisions log]] and a single-source-of-truth [[services/plans/aria-as-brain/engineering/backlog|backlog]]). Use this layout for future programs that span multiple phases / repos.
- New top-level ADRs since the April rollout: [[adrs/adr-011-glassview-analytics-service|ADR-011 glassview analytics service]]. ARIA-as-Brain's own ADRs were consolidated into the engineering folder rather than left as separate `adr-NNN-*.md` files — a deliberate choice for tightly-coupled program docs (see [[services/plans/aria-as-brain/product/decisions|product/decisions §P2]]).
- **Canonical migrations now auto-deploy.** `aria/migrations/canonical/*.sql` (000–034) is in the deploy paths-filter; the migrate ECS task runs `scripts/migrate.py --dir migrations-orch --dir migrations-canonical` with tracking in `schema_migrations`. Per-migration impact + rollback documented in [[runbooks/aria-as-brain-canonical-migrations]].
- Outstanding work (open in [[00-rollout/docs-refresh-2026-04]]): credential-rotation tickets surfaced during the catalog blitz, and the `vault-sync` Phase-3 vault-PR batch.

---

## Running ARIA-as-Brain locally (against QA Salesforce)

Quick recipe for testing all 8 new ARIA-as-Brain services on your laptop, hitting the **QA Salesforce sandbox** (`renegadeinsurancellc--qastageb`) for the SF READ-ONLY bridge. Full detail in [[services/plans/aria-as-brain/engineering/README|engineering/README]] + the aria repo `Makefile` (run `make aria-as-brain-help` for the live target list).

### 1. One-time setup

```bash
cd ~/projects/github/aria
cp .env.example .env
# Fill in SF_CLIENT_ID, SF_CLIENT_SECRET, SF_INSTANCE_URL (QA sandbox),
# OPENAI_API_KEY. Everything else has sane local-dev defaults.

pip install python-dotenv "psycopg[binary]>=3.1,<4"
# Or: make install-pipeline   (installs the full pipeline dev deps)
```

### 2. Bring up the substrate

```bash
make infra-canonical          # docker postgres + redis + auto-apply ALL canonical migrations
                              # (000–034 via scripts/migrate.py, tracked in schema_migrations)
make aria-as-brain-seed       # insert 1 sample policy + account + contacts + endorsement
                              # so the gateway has data to query without running the full
                              # bridge → projector flow (which still needs real MSK)
```

The migration runner is the **same code path** used by the deploy workflow against staging/prod RDS — a clean local run gives high confidence prod will behave identically. Local + staging + prod all share the `schema_migrations` tracking table; query it any time:

```bash
make db-shell
# postgres> SELECT filename, applied_at FROM schema_migrations ORDER BY applied_at;
```

### 3. Start the services (foreground; Ctrl+C stops all)

```bash
make local-aria-as-brain      # starts gateway + projector + bridge + renewal + cmd-router
```

Or one-by-one in separate terminals:

| Service | Make target | Port | Notes |
|---|---|---|---|
| aria-agent-gateway | `make local-gateway` | :8080 | GraphQL + REST + SSE |
| aria-projector | `make local-projector` | :8082 | in-memory event source (real MSK gated on Terraform) |
| sf-canonical-bridge | `make local-bridge` | :8083 | polls **QA SF READ-ONLY**, dumps envelopes to stdout |
| aria-renewal-emitter | `make local-renewal` | :8084 | scans canonical.policy for expirations |
| aria-command-router | `make local-cmd-router` | :8086 | idempotent commands; inproc-stub downstream |
| aria-rag-populator | `make local-rag-populator` | (CLI) | needs OPENAI_API_KEY |
| aria-eval-runner | `make local-eval` | (CLI) | writes agent.eval_run |
| prixa-demo-client | `make local-prixa-demo` | (CLI) | demos canary against local gateway |

### 4. Verify + smoke

```bash
make health-aria-as-brain     # curl /health on every service
make gateway-graphql          # sample GraphQL query against seeded data
make aria-as-brain-smoke      # migrate → seed → eval one pass
make sf-test-auth             # confirm QA SF connectivity (Connected App creds)
make clean-aria-as-brain      # kill anything stuck on the canonical ports
```

### What end-to-end currently means (and doesn't)

| Works locally today | Gated on Terraform apply |
|---|---|
| Migrations apply identically to prod via tracked runner | Bridge → MSK → projector real wire-up |
| Gateway answers GraphQL/REST/SSE against canonical.* | Gateway SSE backed by real MSK consumer |
| Bridge polls QA SF, maps to canonical envelopes, prints them | Glue Schema Registry validation on producer side |
| Renewal-emitter, command-router, eval-runner, rag-populator | Real EventBridge schedules + IAM role-based auth |

The Makefile is the source of truth; `make aria-as-brain-help` always shows the current targets.

---

## Prerequisites

Before you can use the vault, you need:

| Requirement | Why | How |
|---|---|---|
| **GitHub access to `renegade-org`** | Clone vault + plugin | Ask your manager / IT for org membership |
| **GitHub PAT with `read:repo`** | Plugin install + private clone | `gh auth login` (preferred) or generate a PAT in GitHub Settings |
| **Git** | Sync the vault | Built into macOS / standard on Linux |
| **Obsidian** | View, edit, link notes | `brew install --cask obsidian` (macOS) or [obsidian.md](https://obsidian.md) |
| **Claude Code** | AI sessions that read the vault | Already installed if you're reading this |
| **Vault cloned at `~/vaults/renegade`** | Every repo's `CLAUDE.md` references this exact path | See onboarding below |

---

## Onboarding (≈ 30 minutes, day-1)

The full step-by-step is in [[00-rollout/onboarding-checklist]]. The 30-second version:

1. **Clone the vault** at the canonical path:
   ```bash
   git clone git@github.com:renegade-org/engineering-vault.git ~/vaults/renegade
   ```
   *Don't* clone elsewhere — every `CLAUDE.md` in renegade-org repos references `~/vaults/renegade`.
2. **Open in Obsidian**: `File → Open vault → ~/vaults/renegade`. Trust the vault when prompted.
3. **Install plugins**: Settings → Community plugins → Browse:
   - Dataview (live tables)
   - Templater (consistent ADR/service/runbook templates)
   - Obsidian Git (auto-pull every 10 min; auto-push **off** — push explicitly)
   - Excalidraw (architecture diagrams)
4. **Install the Renegade Claude Code plugin** (gives `/renegade:vault-sync`, automatic `vault-lookup`, and 13 standard agents):
   ```bash
   claude plugin marketplace add renegade-org/renegade-claude-plugin
   claude plugin install renegade@renegade-org
   ```
   To pull plugin updates later:
   ```bash
   claude plugin marketplace update renegade-org
   claude plugin update renegade@renegade-org
   ```
5. **Update your `~/.claude/CLAUDE.md`** with the agent table from the [plugin README's "After install" section](https://github.com/renegade-org/renegade-claude-plugin#after-install--update-your-global-claudemd) so Claude prefers `renegade:<agent>` over same-named agents from other plugins.
6. **Read the rollout plan** in [[00-rollout/rollout-plan]] and your team's section in [[00-rollout/team-todos]].
7. **Read the service notes for services your team owns** end-to-end. Ask your steward what's stale.
8. **First contribution within week 1** (mandatory): pick one stale service note, fix one broken wikilink, or capture one team decision in `decisions/`. PR + review + merge.

---

## How to use the vault

### Daily — as a reader

- **Search** with `Cmd+O` (filename) or `Cmd+Shift+F` (full-text)
- **Graph view** (`Cmd+G`) — see how knowledge connects; orphan notes (no links) are a smell
- **Daily note** (`Cmd+P → Daily note`) — capture decisions and questions as they happen; private to you (gitignored)
- **Before architectural changes**: search the vault first. Someone may have written an ADR you missed

### Daily — with Claude Code

Every renegade-org repo's `CLAUDE.md` already references this vault. So in any Claude session:

```bash
cd ~/projects/github/<some-repo>
claude
```

…will auto-load the relevant vault notes. The most powerful workflow is the **vault-sync ritual** — first session in any repo each week:

```
/renegade:vault-sync
```

Claude reads the repo's docs, compares with `services/<repo>.md`, lists what's missing/stale/resolved, and offers to update the note. This is how the vault stays accurate as code evolves.

### When to write to the vault

| Situation | Where to write | Template |
|---|---|---|
| Architectural choice (DB engine, framework, auth model, schema break) | `adrs/adr-NNN-<title>.md` | `templates/adr.md` |
| Production incident resolved | `incidents/<YYYY-MM-DD>-<short>.md` | `templates/postmortem.md` (≤5 business days) |
| New service spinning up or major change | `services/<name>.md` | `templates/service.md` |
| Operational procedure (deploy, recovery, scaling) | `runbooks/<topic>.md` | `templates/runbook.md` |
| Lightweight decision (tooling, naming, small process tweak) | `decisions/<topic>.md` | none — short note |
| Team rosters, oncall, ownership map | `people/<team>.md` | none |
| Multi-month program with its own phasing + ADRs | `services/plans/<program>/{product,engineering}/` | see [[services/plans/aria-as-brain/README\|aria-as-brain]] as a working example |

### How to write well

- **Wikilinks over paths**: `[[services/athena]]` not `services/athena.md`
- **One concept per note** — split aggressively, link liberally; merge conflicts go down, search relevance goes up
- **Frontmatter required** on services, ADRs, runbooks, postmortems (templates enforce this)
- **Tags**: `#service/<name>`, `#severity/sev1`, `#team/<team>`, `#status/draft|approved|deprecated`
- **Edit in place** — don't create v2 notes; Git history is the version log
- **Distill, don't paste** — the README/CLAUDE.md is the source; the service note is the digest. Aim for ≤60 seconds to read

---

## Maintenance process

The vault rots if no one tends it. These are the rituals that keep it accurate.

### Per engineer — every week

- **Pull updates** at session start: Obsidian Git auto-pulls every 10 min, but verify with `Cmd+P → Git: Pull`
- **Run `/renegade:vault-sync`** in any repo you do real work in. Catch drift while context is fresh
- **Capture decisions same-day** — if you wait, you lose the *why*. Daily notes are good drafts; promote them to ADRs/decisions/services within a week

### Per team steward — every week

Each team has a vault steward (see [[people/teams]]). The steward:

- Reviews PRs to their team's `services/` notes (CODEOWNERS routes automatically)
- Resolves stale `last_reviewed` dates (>90 days) by reaffirming or updating
- Closes Open Questions that the team has answered

### Per team — every quarter

Block 30 minutes for a vault review:

- Run `services/_index.md` Dataview queries — review the "Stale" and "Stubs needing ownership" lists
- Confirm tier classifications still match operational reality
- Promote durable lessons from the quarter's incidents into runbooks
- Archive deprecated services (status → `deprecated`, link successor)

### Per eng leadership — every release / month

- Confirm new architectural decisions made in the cycle have ADRs
- Review postmortems batch — what becomes a runbook? what becomes an ADR?
- Spot ADRs that should be `superseded` and link them to their replacements

### Push policy

- **Auto-pull**: on (every 10 min)
- **Auto-push**: **off** — push explicitly with `Cmd+P → Git: Push` after meaningful chunks of editing. Avoids clobbering teammates' edits and gives you a chance to write a real commit message
- **Branch protection**: `main` requires PR + 1 review (CODEOWNERS routes; eng-leadership team members can approve)
- **Conventional commits**: `feat(services): ...`, `fix(rollout): ...`, `docs(adr): ...` — keep history scannable

---

## Structure

| Folder | Purpose |
|---|---|
| `00-rollout/` | Rollout plan, onboarding, team todos, driver checklist (start here) |
| `adrs/` | Architecture Decision Records — the "why" behind big choices |
| `runbooks/` | Operational guides — deploys, incidents, oncall procedures |
| `services/` | One note per service: owner, repo, dependencies, operational profile |
| `incidents/` | Postmortems, tagged by severity and service |
| `onboarding/` | New-hire guides, team-specific entrypoints, Claude Code integration |
| `decisions/` | Lightweight decisions that don't warrant a full ADR |
| `people/` | Team rosters, vault stewards, oncall rotations (link out to PagerDuty etc.) |
| `templates/` | Templater templates (ADR, runbook, service, postmortem) |
| `daily/` | Personal daily notes (gitignored) |

---

## Companion projects

- **[renegade-org/renegade-claude-plugin](https://github.com/renegade-org/renegade-claude-plugin)** — Claude Code marketplace + plugin shipping `/renegade:vault-sync` and the 13 standard agents
- **[renegade-org](https://github.com/renegade-org)** — every repo whose service note lives in this vault

---

## Quickstart for engineers already onboarded

1. `cd ~/vaults/renegade && git pull`
2. Open `services/_index.md` to see the live catalog
3. Run `/renegade:vault-sync` in your most-edited repo this week
4. Review your team's section in [[00-rollout/team-todos]]
