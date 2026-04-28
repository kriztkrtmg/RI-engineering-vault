---
name: project-datum
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/project-datum
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/project-datum", data-tooling]
---

# project-datum

## What it does

Data engineering toolbox for the Renegade Insurance platform. Contains five discrete
tools — not a single deployed service. Salesforce → Salesforce/Supabase ETL
(AgencyMetrics Lambda), Commission Statement sync Lambda, MongoDB schema generators for
Personal and Commercial Lines, a MongoDB config seeder, and a cross-environment
collection migrator. Six Azure Pipelines definitions manage schema deploy and migration
runs; all pipelines assemble a `datum.zip` from this repo plus source CSVs from
**DataSOT** and execute via AWS CodeDeploy.

## Architecture

NOT a standard Python package. Each subdirectory is an independent script set with its
own `requirements.txt`. No tests.

**AgencyMetrics ETL** (primary Lambda) — 4-phase pipeline:
`Connector → Extractor → Transformer → Loader`. `lambda_handler.py` spawns
`agency_metrics_runner.py` as a subprocess via a streaming-thread pattern so CloudWatch
receives real-time log output (no `capture_output=True`). 14-minute Lambda timeout guard
must stay in sync with the configured AWS timeout. Mapper logic lives in
`Transformer/mapper_factory.py`.

**CommissionStatementDetails Lambda** — syncs Commission Statement Detail records from
Salesforce. Separate `requirements.txt`; migrated from ECS Fargate (PR #16/17).

**PL / CL schema generators** — deploy MongoDB documents for questions/choices/coverages.
Source CSVs come exclusively from the DataSOT repo (checked out at pipeline time — never
committed here).

**DataMigration** — copies named MongoDB collections across DEV → QA → UAT via
`environment_migration.py`. Manual-trigger only.

**Configurations** — seeds `md_carrierInformation`, `md_ezlynx_templates`,
`md_line_of_business` via `deploy_configurations.py`.

## Dependencies

- **Upstream** (we call): Salesforce SOQL (source org prod/qa), Supabase (destination)
- **Downstream** (these call us): AWS Lambda event triggers (AgencyMetrics, CSD)
- **Datastores**: MongoDB (schema deploy + migration targets — DEV/QA/UAT/PROD clusters);
  Supabase (AgencyMetrics destination); AWS S3 (CodeDeploy artifact bucket; S3Loader in
  AgencyMetrics partially implemented — not yet production)
- **External**: Salesforce orgs (prod, qa, dev via `agency_config.ini`); AWS CodeDeploy;
  Azure Pipelines (6 pipeline definitions active)

**Key Python deps** (across modules): `pandas`, `pymongo`, `simple-salesforce`,
`supabase`, `boto3`, `python-dotenv`, `openpyxl`, `jsondiff`

## Operational

- **Deploy**: AWS Lambda (AgencyMetrics, CSD) via AWS CodeDeploy; schema/migration scripts
  via Azure Pipelines manual trigger. No automated deploy on push.
- **CI**: GitHub Actions is active (`.github/`). `bitbucket-pipelines.yml` and
  `azure-pipelines-sonarqube.yml` are legacy/inactive — three CI systems coexist;
  Azure Pipelines definitions are the live ones for schema/migration work.
- **Scaling**: Lambda concurrency; no known bottlenecks documented
- **SLOs**: TBD
- **Known issues**: S3Loader intermediate-save in AgencyMetrics is partially implemented
  and not production-ready. Confirm status before enabling.

## Security

- All Salesforce credentials loaded from `*.ini` files at runtime (gitignored)
- MongoDB connection strings loaded from `.env` (gitignored)
- Supabase `url`/`key` loaded from `agency_config.ini` (gitignored)
- No committed credentials found during doc-refresh audit (correct pattern)
- Never commit `*.ini`, `*.env`, `*.csv`, or `*.xlsx` — all gitignored

## Recent incidents

(none yet)

## Open questions

- S3 intermediate-save in `Loader/` — partially implemented; confirm roadmap/ownership
- Three CI systems present (`GitHub Actions` active, `Bitbucket Pipelines` + `Azure
  Pipelines SonarQube` legacy) — determine which to remove
- No test suite; TBD on whether unit tests are in scope given script-toolbox nature

## Related

- [[services/datasot]] — source-of-truth CSV repo checked out at pipeline time for PL/CL
- [[services/salesforce]] — Salesforce source/destination orgs
- [[services/terraform]] — AWS infrastructure (Lambda, CodeDeploy, S3)
