---
title: Service Catalog
tags: [index]
---

# Service Catalog

Auto-generated from service-note frontmatter. Every Renegade service gets one note in this folder.

## All services (Dataview)

```dataview
TABLE
  owner AS "Team",
  tier AS "Tier",
  language AS "Lang",
  oncall AS "Oncall",
  last_reviewed AS "Reviewed"
FROM "services"
WHERE name
SORT tier ASC, name ASC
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
