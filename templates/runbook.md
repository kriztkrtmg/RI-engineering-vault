---
title: <runbook title>
service: ""  # e.g., "[[services/your-service]]"
audience: oncall  # oncall | dev | sre
last_tested: <% tp.date.now("YYYY-MM-DD") %>
tags: [runbook]
---

# <runbook title>

## When to use this

The exact symptom or trigger. If oncall is paged with X, this is the doc.

## TL;DR

The 3-line version, for the half-asleep oncall at 3am.

## Steps

1. Verify the symptom: <command, dashboard, or check>
2. <action> — expected output: <...>
3. <action> — expected output: <...>
4. If <symptom-A>, escalate to <person/team>. If <symptom-B>, continue.

## Verification

How you know the issue is resolved.

## Rollback

If the steps above made things worse, here's how to undo.

## Related

- services/your-service (replace with `[[services/your-service]]` once filled in)
- (link related incidents once they exist)
