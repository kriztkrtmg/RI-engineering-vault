---
title: Engineer Onboarding Checklist
status: approved
audience: all-engineers
created: 2026-04-27
---

# Onboarding Checklist (Every Engineer)

Target: complete in your first week. Print it, check items off, push back if anything's broken.

## Day 1 — Setup (30 min)

- [ ] Install [Obsidian](https://obsidian.md) (free, all platforms)
- [ ] Clone the vault: `git clone git@github.com:renegade-org/engineering-vault.git ~/vaults/renegade`
- [ ] Open vault in Obsidian: `File → Open vault → ~/vaults/renegade`
- [ ] Trust the vault when prompted (enables community plugins)
- [ ] Settings → Community plugins → Browse → install:
  - [ ] **Dataview** (queryable notes)
  - [ ] **Templater** (consistent templates)
  - [ ] **Obsidian Git** (auto-sync to GitHub)
  - [ ] **Excalidraw** (architecture diagrams)
- [ ] Templater settings → set author name
- [ ] Obsidian Git settings → enable auto-commit (every 10 min) + auto-pull on startup

## Day 1 — Orient (30 min)

- [ ] Read [[README]] (root of vault)
- [ ] Read [[00-rollout/rollout-plan]]
- [ ] Skim `services/` — find the services your team owns
- [ ] Skim 5 most recent ADRs in `adrs/`
- [ ] Open the graph view (`Cmd+G`) — get a feel for how notes connect

## Days 2-3 — Team-specific

- [ ] Read your team's onboarding doc in `onboarding/<team>.md`
- [ ] Read every service note your team owns end-to-end
- [ ] Read the last 3 postmortems tagged with your team's services
- [ ] Find your vault steward (in `people/<team>.md`); say hi

## Day 4 — Claude Code wiring

- [ ] Open one repo you'll work in
- [ ] Confirm its `CLAUDE.md` references vault paths (e.g., `~/vaults/renegade/services/<service>.md`)
- [ ] If it doesn't, add a section — see [[onboarding/claude-code-integration]]
- [ ] Install the Renegade Claude Code plugin (gives you `/renegade:vault-sync`, automatic vault-first lookups via `vault-lookup`, and the 13 standard agents). Two steps — register the marketplace, then install the plugin:
  ```bash
  claude plugin marketplace add renegade-org/renegade-claude-plugin
  claude plugin install renegade@renegade-org
  ```
  Requires a GitHub PAT with `read:repo` on `renegade-org` (or run `gh auth login` first). To pull plugin updates later: `claude plugin marketplace update renegade-org && claude plugin update renegade@renegade-org`.
- [ ] **Update your `~/.claude/CLAUDE.md`** with the agent table from the [plugin README's "After install" section](https://github.com/renegade-org/renegade-claude-plugin#after-install--update-your-global-claudemd) — this tells Claude to prefer `renegade:<agent>` over same-named agents from other plugins (e.g., `feature-dev:code-reviewer`).
- [ ] Run a Claude Code session, confirm it can read the vault
- [ ] Ask Claude a project question (e.g. "what does this service do?") — `vault-lookup` should auto-trigger and consult the vault note before grepping the repo
- [ ] Run `/renegade:vault-sync` in your repo — sanity-checks that your repo's vault note matches reality

## Day 5 — First contribution

Pick one (mandatory):

- [ ] Update a stale service note (anything with `last_reviewed` >90 days)
- [ ] Add a missing fact you noticed (e.g., a dashboard URL, an oncall handle)
- [ ] Write a short decision note in `decisions/` for something your team chose this week
- [ ] Fix a broken wikilink (Obsidian shows them in red)

Open a PR. Get it reviewed by your steward. Merge.

## Ongoing habits

- [ ] **Daily note**: `Cmd+P → Daily note` — capture decisions and questions as they happen
- [ ] **Before big design work**: search the vault first; you may not be the first to think about it
- [ ] **After every incident**: postmortem in `incidents/` within 5 business days
- [ ] **After every architectural decision**: ADR in `adrs/` before merging the implementation
- [ ] **Weekly**: pull (`Cmd+P → Git: Pull`) — auto-pull is good but not infallible

## Troubleshooting

| Symptom | Fix |
|---|---|
| Plugins won't load | Settings → Community plugins → Turn on (you said no the first time) |
| Git plugin asks for auth | `gh auth login` or set up SSH keys; vault uses your GitHub identity |
| Templates don't appear | Templater → Template folder location → set to `templates/` |
| Merge conflict on pull | Resolve in your editor of choice; vault is just markdown |
