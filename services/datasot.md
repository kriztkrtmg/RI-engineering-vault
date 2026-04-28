---
name: datasot
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/datasot
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/datasot", data-tooling]
---

# datasot

## What it does

Source-of-truth CSV repository for Renegade Insurance configuration data. Stores
questions, choices, coverages, carrier filters, agency standards, and
appointment/authorization config across Personal Lines (AUTO, HOME) and Commercial Lines
(WC, GL). Python tooling converts between Excel master files and the canonical CSVs,
runs a pytest-based validation suite, and generates carrier Data Specification Documents
(DSDs). Not a deployed service — a data artifact repo that downstream deploy pipelines
consume at deploy time.

## Architecture

No application server. Workflow is local:

`Excel master (per product folder)` → `runner.py` → `SplitExcel.py` → `sorted CSVs`

`CSVs` → `runner.py -r` → `MergeCSV.py` → `Excel master`

`runner.py` (without `-r`) also runs `test_cases/TestCase` (PL) and
`test_cases/ConfigTestCase` (configurations), writes `*_test_result.xlsx` and
`overview.ini`, and the pre-commit hook (`test_hooks.py`) gates commits on that result.

CI (GitHub Actions) detects CSV changes on `develop` / `release/*` and packages a
`datum.zip` (CSVs + deployment scripts) uploaded to S3. `project-datum` pipelines clone
this repo at deploy time and use the CSVs to drive MongoDB schema generation.

## Dependencies

- **Upstream** (we call): none at runtime
- **Downstream** (consumes our artifacts): [[services/project-datum]] — checks out this
  repo during Azure Pipelines schema-deploy runs to source PL/CL CSVs
- **Datastores**: AWS S3 (artifact bucket — `datum.zip` uploaded by GHA)
- **External**: none

**Key Python deps**: `pandas 1.3.5`, `openpyxl 3.0.9`, `jsonschema 4.6.0`,
`pymongo 4.1.1`, `GitPython 3.1.29`, `python-dotenv 1.0.0`, `pre-commit 2.20.0`

## Operational

- **Deploy**: GitHub Actions packages and uploads `datum.zip` to S3 on CSV changes;
  prod deploy is manual-trigger only on `master`. Deploy scripts live in
  [[services/project-datum]].
- **CI**: Three CI systems coexist — GitHub Actions (active), Bitbucket Pipelines
  (`bitbucket-pipelines.yml`, legacy), Azure Pipelines (`azure-pipelines-*.yml`,
  legacy). Only GitHub Actions workflows are wired to current S3 buckets.
- **Scaling**: n/a (static data repo)
- **SLOs**: TBD
- **Known issues**: `utilities/MergeCSV.py` line 24 has typo `__solits__` instead of
  `__slots__` — cosmetic, no runtime impact.

## Security

- AWS credentials (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_*`) stored
  in GitHub Actions secrets; never committed
- Bitbucket pipeline vars not committed
- No MongoDB URIs or credentials committed (correct pattern)
- Do not commit `.xlsx` master files or `*_test_result.xlsx` output files

## Recent incidents

(none yet)

## Open questions

- Two legacy CI configs (Bitbucket Pipelines, Azure Pipelines) coexist with GitHub
  Actions — determine which to remove to reduce confusion
- `pymongo` is a declared dependency but no direct MongoDB calls found in utilities;
  confirm whether it is a transitive requirement or leftover from an older version

## Related

- [[services/project-datum]] — sibling repo; consumes DataSOT CSVs for MongoDB schema
  deploys and configuration seeding
- [[services/salesforce]] — Salesforce orgs that consume carrier config
  produced from these CSVs
