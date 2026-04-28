---
name: veruna-content-migration
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/veruna-content-migration
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: archived
last_reviewed: 2026-04-28
tags: [service, "service/veruna-content-migration", "status/archived", "lifecycle/one-shot"]
---

# veruna-content-migration

> **Archive marker.** One-time Java Spring Batch migration of documents from a source Salesforce org into the Veruna SF org's document service. Last commit 2024-01-09 on `master`. No 2025+ activity on any branch.

## What it did

Bulk-migrated document content from a source Salesforce org into Veruna's document service running inside a separate Salesforce org. Pulled documents from source via SF APIs, pushed into Veruna via the **Veruna File API** and **Veruna Data API**, and tracked migration state (per-document status, retries, errors) in PostgreSQL on RDS.

Packaged as a Spring Batch application; deployable as an AWS Lambda for serverless execution.

## Architecture

- **Stack**: Java 17, Spring Boot 3.2, Spring Batch; deployable as AWS Lambda
- **State store**: PostgreSQL on AWS RDS (vdocmigration instance)
- **APIs consumed**: Veruna File API, Veruna Data API; source Salesforce REST

## Dependencies

- **Upstream** (read): source Salesforce org documents (S-Docs / Files / ContentDocument)
- **Downstream** (write): Veruna SF org document service (V-Docs)
- **Datastores**: PostgreSQL on RDS for migration state
- **External**: AWS Lambda runtime, AWS RDS

## Status notes

- Last commit 2024-01-09. Migration presumed complete.
- RDS `prostgres-vdocmigration` should be confirmed-decommissioned.

## Security

- **[SECURITY FINDING — separate ticket, CRITICAL]** Full secret dump in `src/main/resources/application.properties` on `master`: source + destination SF connected-app id/secret pairs, base64 JKS keystore (alias `renegade`, password `renegade`), Veruna API client + plaintext user password, RDS master password. **Rotate everything; scrub history; make repo private or archive.**

## Open questions

- Confirm RDS `prostgres-vdocmigration` is decommissioned.
- Confirm migration is complete (no straggler runs needed).
- Decide on archive-vs-delete after history scrub.

## Related

- [[services/sf-vrna-data-etl]] — sibling Python ETL (records + S-Docs → V-Docs); different stack, overlapping intent
