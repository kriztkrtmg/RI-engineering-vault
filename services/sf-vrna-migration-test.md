---
name: sf-vrna-migration-test
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/sf-vrna-migration-test
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/sf-vrna-migration-test", ops-tooling]
---

# sf-vrna-migration-test

## What it does

Operational Python toolbox for Salesforce VRNA migration and ongoing ops at Renegade Insurance.
Despite the `-test` suffix, this is an actively used collection of 30+ scripts — not a test
artifact. Covers branch mapping, AM reassignment, document transfer (PROD ↔ QA via Synergy
VDocs), revenue reconciliation, renewal shell analysis, policy data quality checks, and Apex
execution via Tooling API. Scripts target the Salesforce VRNA PROD and QA orgs using
`ENV` / `ORG` environment variables. No SLOs, no deployment pipeline, no API surface.

## Architecture

No application server. Each script is self-contained and run manually or periodically.

```
.env credentials
    ↓
utilities/connection.py (DBConnectionClass / APIConnectionClass)
    ↓
scripts/            — account/policy updates, branch mapping, AM reassignments, risk flagging
apex/               — Tooling API Apex execution
document_processor/ — VDocs HTTP API download/upload (uses config/auth.json)
revenue_reconciliation/ — monthly consolidated revenue reports
renewal_shell_analysis/ — broken link / circular ref / cross-account policy shell analysis
metadata/           — exported VRNA sObject metadata JSON + audit spreadsheet
utilities/          — shared SOQL helpers (helper.py), CSV/Excel I/O (filetools.py)
```

Credential convention: `{ENV}_{ORG}_USERNAME / PASSWORD / TOKEN` in `.env`.
Common combos: `ENV` = `PROD` | `QA`, `ORG` = `VRNA` | `VN`.

## Dependencies

- **Upstream** (we call): [[services/salesforce]] — VRNA PROD and QA orgs
  (SOQL, DML via REST, Tooling API, Apex execution); Renegade Synergy VDocs HTTP API
- **Downstream** (these call us): none — manual execution only
- **Datastores**: none (Salesforce is the system of record; output CSVs/XLSXs are local artefacts)
- **External**: Synergy VDocs API (document upload/download)

**Key Python deps** (`requirements.txt` — pinned):

| Package | Use |
|---|---|
| `simple-salesforce 1.12.6` | SOQL queries and DML via REST API |
| `salesforce-api 0.1.45` | Metadata / Tooling API operations |
| `pandas 2.2.2` / `openpyxl 3.1.2` | Data transformation and Excel report generation |
| `zeep 4.2.1` | SOAP API calls |
| `requests 2.31.0` | HTTP calls to Synergy VDocs API |
| `python-dotenv` (transitive) | `.env` credential loading |

## Operational

- **Deploy**: no deployment — scripts run locally against PROD/QA via `python <script>.py`
- **Env config**: `ENV` and `ORG` constants at the top of each script; override via shell env
- **Output artefacts**: CSVs and XLSXs written to local `output/` (gitignored); some migration
  run artefacts are checked in at repo root for auditability (may contain PII)
- **Activity**: 11 commits in the last 6 months
- **Scaling / SLOs**: n/a (ops toolbox)
- **Known issues**: no `.gitignore` entry for `document_processor/config/auth.json`
  (see Security below)

## Security

- **Auth model**: `.env` at repo root holds Salesforce credentials; loaded via `utilities/connection.py`
- **PII handling**: scripts regularly touch customer names, emails, and policy data — log counts
  and IDs only; never log full record contents
- **OPEN QUESTION — historical exposure risk**: `document_processor/config/auth.json` holds
  plaintext PROD/QA VDocs API credentials. Only `.env` and `.environment` are gitignored;
  `auth.json` is not. Audit git history for that path and add it to `.gitignore` immediately.
- Root-level `*.csv` / `*.xlsx` artefacts from prior migration runs are committed and may
  contain PII — handle with care

## Recent incidents

(none yet)

## Open questions

- Is `document_processor/config/auth.json` present in any historical commit? If yes, rotate
  VDocs credentials and scrub history (BFG / `git filter-repo`), then add to `.gitignore`.
- Identify primary maintainer — no CODEOWNERS team per-service handle; defaults to
  `@renegade-org/renegade-system`

## Related

- [[services/salesforce]] — target Salesforce org (VRNA PROD/QA)
- [[services/renegade-synergy]] — hosts the Synergy VDocs API consumed by `document_processor/`
