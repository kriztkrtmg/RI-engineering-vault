---
title: ADR-001 Adopt Obsidian + Git as the engineering knowledge vault
status: accepted
date: 2026-04-27
deciders: parakram, eng-leadership
supersedes: 
superseded_by: 
tags: [adr, knowledge-management]
---

# ADR-001: Adopt Obsidian + Git as the engineering knowledge vault

## Context

Renegade engineering knowledge has been scattered across multiple systems for historical reasons:

- **Confluence** — some product and process docs
- **Azure DevOps wikis** — legacy `cosmos`, `prism`, and pre-renegade-org documentation
- **Bitbucket wikis** — legacy `renegade-synergy` placeholder content
- **Slack threads** — operational decisions, incident chatter, oncall context
- **Per-repo READMEs** — varies wildly in quality; many are still TODO templates
- **Individual heads** — institutional knowledge that walks out the door with attrition

Three forces make this expensive:

1. **Discoverability** — engineers don't know where to look, so they re-derive or re-decide
2. **AI-readability** — Claude Code, our standard AI assistant, can't `Read` Confluence or Slack. Without a local, file-based knowledge layer, every AI session starts cold
3. **Consolidation moment** — we just migrated to a single GitHub org (`renegade-org`). Consolidating the knowledge layer in the same move is cheaper than doing it later

We need a single, version-controlled, AI-readable home for engineering ADRs, runbooks, service catalog, incidents, and onboarding.

## Decision

Adopt a **Git-backed Obsidian vault** at `github.com/renegade-org/engineering-vault` as the canonical home for engineering knowledge.

- Notes are plain Markdown with YAML frontmatter
- Bidirectional `[[wikilinks]]` between notes
- Templates enforced via the Templater plugin (ADR, service, runbook, postmortem)
- Live indexes via the Dataview plugin
- Sync via the Obsidian Git plugin (auto-commit + auto-pull)
- Every repo's `CLAUDE.md` references vault paths so Claude Code sessions share the same institutional memory

## Alternatives considered

- **Confluence (status quo)** — pros: in place, non-engineers can read it; cons: not version-controlled, not AI-readable, search is mediocre, no enforced structure, no graph view, drifts toward stale content with no diff visibility. Rejected.
- **Notion** — pros: nicer UX than Confluence, decent search; cons: vendor lock-in, not Git-backed, weak local-file story, AI-readability requires API integration. Rejected.
- **Per-repo GitHub wiki / `docs/`** — pros: lives next to the code; cons: no cross-repo linking, no single source of truth for cross-cutting decisions (auth, rating logic, carrier integrations span multiple repos). Rejected as the *primary* layer; kept for repo-local docs.
- **Backstage TechDocs** — pros: purpose-built for service catalogs; cons: heavyweight to host, opinionated, requires platform investment we haven't made yet. Reconsider in 12 months if scale demands.

## Consequences

**Easier:**
- Engineers and AI assistants share the same source of truth
- Cross-repo decisions live in one place; the graph view exposes connections
- Diff-reviewable knowledge — bad updates can be reverted, audit trail is free
- Onboarding accelerates: new engineers read the vault, then read the code

**Harder:**
- Engineers must learn Obsidian conventions (templates, wikilinks, frontmatter) — mitigated by `00-rollout/onboarding-checklist.md`
- Permissions are coarse: anyone with repo access has full read+write — sensitive HR/legal/customer content stays out of the vault
- Markdown limits rich embeds; Excalidraw plugin and externally-linked diagrams cover most cases
- Initial migration effort — top 20 docs from Confluence will take real time

**Follow-up work:**
- Per-team service-catalog blitz (see `00-rollout/team-todos.md`)
- Confluence cutover policy (open question — see `00-rollout/driver-checklist.md`)
- Quarterly stale-note review process

**Blast radius if wrong:** low. The vault is markdown in Git — if Obsidian itself becomes unsuitable, the content trivially exports to any other markdown-based tool (Logseq, Foam, Quartz, plain MkDocs).

## References

- [[00-rollout/rollout-plan]]
- [[00-rollout/onboarding-checklist]]
- [[00-rollout/team-todos]]
- [[onboarding/claude-code-integration]]
