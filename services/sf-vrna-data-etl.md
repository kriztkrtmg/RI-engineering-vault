---
name: sf-vrna-data-etl
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/sf-vrna-data-etl
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/sf-vrna-data-etl", "status/archived", "lifecycle/one-shot"]
---

# sf-vrna-data-etl

> **Archive marker.** One-time Python ETL for Salesforce → Veruna VRNA-managed-org migration. Last activity ~Jan 2024.

## What it did

Migrated data from a source Salesforce org into the Veruna VRNA-managed-org. Two passes:

1. **Transform-then-bulk-load** — extract source records, transform field shapes, bulk-load into VRNA target.
2. **S-Docs → V-Docs document migration** — extract document metadata from S-Docs, async upload payloads to V-Docs.

Used `simple_salesforce` for both source and target API access. Credentials were read from `cred.ini` via `configparser`.

## Architecture

- **Stack**: Python 3, `simple_salesforce`, `configparser`; scripted ETL (no service, no scheduler)
- **Branches**: `master` only `.gitignore`; code on `develop` + feature branches (`Prakash_script`, `Policy_status_update`, `sandeep_scripts`)

## Dependencies

- **Upstream** (read): source Salesforce org, S-Docs document store
- **Downstream** (write): Veruna VRNA-managed-org (records + V-Docs)
- **External**: Salesforce REST/Bulk APIs on both ends

## Status notes

- No commits in 2025+. Migration is presumed complete.
- Reusable as reference if another SF→VRNA tenant migration is ever needed.

## Security

- **[SECURITY FINDING — separate ticket]** Multiple credential files committed across feature branches (`cred.ini`, `credentials.json`, `creds.json`). Filenames imply live SF/VRNA creds. Rotate + scrub history; consider deleting/archiving the GitHub repo since it's dormant.

## Open questions

- Confirm migration is genuinely complete (no follow-up batches expected).
- Decide: archive in GitHub vs delete after history scrub.

## Related

- [[services/veruna-content-migration]] — sibling Java migration (different scope: documents-only, into Veruna SF org's document service)
- [[services/sf-vrna-migration-test]] — surviving SF migration toolbox (active)
