---
title: Service Catalog
tags: [index]
---

# Service Catalog

Auto-generated from service-note frontmatter. Every Renegade service gets one note in this folder.

## All services

```dataview
TABLE
  owner AS "Team",
  tier AS "Tier",
  language AS "Lang",
  status AS "Status",
  last_reviewed AS "Reviewed"
FROM "services"
WHERE name
SORT tier ASC, name ASC
```

## Stubs needing ownership

Service notes still flagged `status: stub` — owning team should claim and fill in. Source-of-truth for the service-catalog blitz in [[00-rollout/team-todos]].

```dataview
TABLE
  language AS "Lang",
  repo AS "Repo"
FROM "services"
WHERE status = "stub"
SORT name ASC
```

## Tier 1 (critical)

```dataview
LIST
FROM "services"
WHERE tier = 1
SORT name ASC
```

## Stale (last reviewed > 90 days ago)

```dataview
LIST last_reviewed
FROM "services"
WHERE date(last_reviewed) < date(today) - dur(90 days)
SORT last_reviewed ASC
```
