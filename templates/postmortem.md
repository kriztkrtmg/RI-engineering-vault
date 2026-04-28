---
title: "Incident <% tp.date.now('YYYY-MM-DD') %>: REPLACE WITH SHORT SUMMARY"
date: <% tp.date.now("YYYY-MM-DD") %>
severity: sev2  # sev1 | sev2 | sev3
duration_min: 
services: []  # e.g., ["[[services/affected-service]]"]
authors: 
status: draft  # draft | reviewed | published
tags: [incident, "severity/sev2"]
---

# Incident: <short summary>

## Summary

2-3 sentences. What broke, who was affected, how long.

## Impact

- Customers affected: <number, percentage, or scope>
- Revenue / SLA impact: <if known>
- Internal impact: <oncall hours, blocked teams>

## Timeline

All times <timezone>.

- HH:MM — <event>
- HH:MM — <event>
- HH:MM — resolved

## Root cause

What actually went wrong. Not "the deploy failed" — *why* the deploy failed in a way that wasn't caught.

## Detection

How did we find out? Page? Customer report? How long from cause to detection?

## Response

What worked well. What didn't. Where did we lose time?

## What went well

(Always include this — credit the wins.)

## What didn't

Blameless. Focus on systems, not people.

## Action items

- [ ] <owner> — <action> — <due date>
- [ ] <owner> — <action> — <due date>

## Lessons

What does this change about how we build or operate? Does this need an ADR? Does a runbook need to update?
