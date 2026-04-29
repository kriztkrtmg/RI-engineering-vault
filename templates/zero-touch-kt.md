---
title: KT — <vendor> — <topic> — <% tp.date.now("YYYY-MM-DD") %>
date: <% tp.date.now("YYYY-MM-DD") %>
session_number: <NN>
vendor: 
shadow: 
attendees: 
recording: 
tags: [zero-touch, kt]
---

# KT <% tp.date.now("YYYY-MM-DD") %> — <topic>

> One note per biweekly KT session. Required by [[adrs/adr-003-zero-touch-co-build-model]]. Written by the shadowing core engineer within 48 hours.

## Components transferred

What code, runbooks, configs, prompts, or eval data were handed off in this session. Be specific — repo paths, commit SHAs, artifact names. If the transfer was conceptual only (no artifact), say so explicitly.

- 

## Architectural decisions

For each notable design choice the vendor presented, capture: **what** was decided, **why** (their stated rationale), **what alternatives were considered**, and **whether Renegade pushed back or accepted**. This is the section that prevents prompts and policies becoming black-box tribal knowledge.

- 

## Eval data

What was tested, against what dataset, with what metrics, and what's still untested. Include links/refs to test outputs. Flag any "we'll evaluate this later" items — those are gaps, not green-lit.

- 

## IP boundary

What's vendor-owned, what's Renegade-owned, what's joint. For each component touched in the session, state who can modify it post-engagement. If unclear, flag for the SOW team.

| Component | Vendor IP | Renegade IP | Notes |
|---|---|---|---|
|  |  |  |  |

## Ownership transition timeline

When does Renegade take operational ownership of this component (deploy, debug in prod, modify in response to incidents)? "After full delivery" is not specific enough — name a date or a milestone.

- 

## Open questions / followups

Things the vendor couldn't answer, things Renegade needs to verify, and gaps surfaced this session that need follow-up before the next KT.

- 

## Risks surfaced

Anything that looks like a future lock-in, a fragile assumption, an undocumented dependency, or a compliance/security concern.

- 

## Action items

| # | Action | Owner | Due |
|---|---|---|---|
| 1 |  |  |  |

## Links

- Recording: 
- Slides / artifacts: 
- Related KTs: [[zero-touch/kt-YYYY-MM-DD]]
- Related ADRs: [[adrs/adr-003-zero-touch-co-build-model]], [[adrs/adr-004-canonical-domain-model]]
