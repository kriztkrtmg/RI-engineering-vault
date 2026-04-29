---
title: ADR-002 CLAUDE.md maintenance strategy across repos
status: proposed
date: 2026-04-29
deciders: parakram
supersedes: 
superseded_by: 
tags: [adr, ai-tooling, claude-code, context-engineering]
---

# ADR-002: CLAUDE.md maintenance strategy across repos

## Context

Every Renegade engineer uses Claude Code, and every active repo carries a `CLAUDE.md` that primes the assistant with project conventions, architecture pointers, and gotchas. The problem is **context drift**: as code evolves, `CLAUDE.md` claims fall out of sync with reality, and stale guidance is worse than no guidance — it actively misleads the agent.

Industry research backs this:
- An empirical study of agentic context files found **50% of `AGENTS.md` files were never updated** after creation, 23% updated once, only 21% updated more than once ([arxiv 2511.12884](https://arxiv.org/html/2511.12884v1)).
- Anthropic and others now frame this as **"context as code"** — a first-class artifact that must be maintained incrementally, not regenerated.
- Incremental updates beat regeneration by ~86% on drift/latency (ACE paper).

Renegade-specific forces:
- ~8 active repos across 3 GitHub orgs (`renegade-org`, `Renegade-System`, `agency-height`) — uneven adoption is guaranteed without central tooling.
- Engineers come from multiple teams; manual discipline alone won't hold.
- Claude Code is the standard assistant, so `CLAUDE.md` quality directly affects engineering throughput.

## Decision

**Proposed (not yet accepted — needs evaluation on a pilot repo first).**

Adopt a layered, non-blocking maintenance pattern:

1. **PR-time advisory CI check (primary)** — A reusable GitHub Action runs Claude headlessly on the PR diff, comparing changed code against `CLAUDE.md` claims. Posts a PR comment flagging stale sections; **does not block merge**.
2. **Weekly scheduled audit (safety net)** — A cron-triggered workflow runs Claude over the full repo, opens a single rollup PR if drift is detected, assigned to CODEOWNERS.
3. **Skip pre-commit hooks for this purpose** — pre-commit is reserved for fast deterministic checks (lint, secrets, conventional commits); LLM-judgement gates at commit time are too slow and too noisy.

Pilot on one repo (`aria` is a strong candidate — high churn, well-scoped) for ~4 weeks, then graduate to all active repos via the reusable workflow.

## Alternatives considered

- **Pre-commit hook (local, blocking)** — Runs Claude on staged diff before allowing commit. **Rejected.** Adds 5–30s LLM latency to every commit; blocks unrelated commits; runs N times for N engineers on the same change; not idiomatic — Anthropic doesn't ship native `PreCommit` hooks ([feature request #4834](https://github.com/anthropics/claude-code/issues/4834) is still open). Pre-commit is for deterministic gates, not judgement calls.
- **Post-merge auto-PR (server-side, autonomous edits)** — On merge to `main`, Claude analyzes diff and opens a follow-up PR updating `CLAUDE.md` directly. **Deferred, not rejected.** Stronger automation but higher blast radius — auto-PRs against `CLAUDE.md` need review discipline we haven't proven yet. Graduate to this once the advisory pattern earns trust, possibly scoped to low-judgement sections only (dependency lists, file-path indexes).
- **Scheduled audit alone** — Weekly drift detector with no PR-time signal. **Rejected as standalone** — drift can exist for up to a week before detection, and engineers lose the moment-of-context to fix it. Kept as the safety-net layer in the chosen approach.
- **Manual + Stop-hook nudge (status quo +)** — Claude Code Stop hook nudges "should `CLAUDE.md` change?" before the agent finishes a session. **Rejected as primary** — discipline-dependent; adoption will be uneven across 8+ repos and 3 orgs. Worth keeping as a *complement* (it costs nothing) but not as the main mechanism.
- **Do nothing (rely on engineer discipline)** — **Rejected.** The arxiv data is unambiguous: half of teams never update these files. We will be in the 50%.

## Consequences

**Easier:**
- Drift surfaces at the choke point (PR review) where context is freshest.
- Weekly audit catches accumulated drift without engineer-workflow disruption.
- Reusable GH Action means one piece of infra covers all 8+ active repos.
- Non-blocking advisory means zero risk of slowing down delivery.

**Harder:**
- Two more workflows to maintain per repo (or one reusable workflow + per-repo wiring).
- LLM cost — every PR runs Claude on the diff; weekly audit reads the whole repo. Need to scope models (Haiku for triage, Sonnet/Opus only on flagged drift) to keep spend reasonable.
- PR-comment fatigue if the advisory is too noisy — needs tuning thresholds during the pilot.
- Cross-org auth: workflows in `Renegade-System` and `agency-height` repos need the same Anthropic API key wiring as `renegade-org`.

**Follow-up work:**
- Pilot the PR advisory on `aria`. Define "drift" criteria (touched files referenced in `CLAUDE.md`? section staleness?). Measure noise vs. signal over 4 weeks.
- Build the reusable GH Action (`renegade-org/.github/workflows/claudemd-advisory.yml`).
- Decide on weekly-audit cadence and assignee policy (CODEOWNERS vs. last-toucher).
- Re-evaluate post-merge auto-PR option after pilot data is in.

**Blast radius if wrong:** low. Both layers are advisory/non-blocking. If the advisory is too noisy or the audit produces bad PRs, we disable the workflow and revert to status quo (manual updates) with no code changes needed.

## References

- [[adrs/adr-001-adopt-obsidian-vault]] — sibling decision; same "context as code" philosophy applied to the vault layer
- [[onboarding/claude-code-integration]] — current Claude Code rollout context
- External:
  - [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  - [Agent READMEs: An Empirical Study of Context Files for Agentic Coding (arxiv 2511.12884)](https://arxiv.org/html/2511.12884v1)
  - [Context Engineering Best Practices for AI-Powered Dev Teams (2026)](https://packmind.com/context-engineering-ai-coding/context-engineering-best-practices/)
  - [Claude Code Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
  - [Feature Request: PreCommit/PostCommit hooks (anthropics/claude-code#4834)](https://github.com/anthropics/claude-code/issues/4834)
