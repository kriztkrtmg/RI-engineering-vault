---
name: project-8x8
owner: renegade-system
tier: 3
repo: https://github.com/renegade-org/project-8x8
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/project-8x8"]
---

# project-8x8

## What it does

Pulls call-centre interaction records and recordings from the **8x8** cloud contact-centre platform (Analytics API, Work API, Storage API) and syncs them into Salesforce as `Call_Log__c` objects. A secondary pipeline retrieves call recordings, transcribes and diarizes them via OpenAI, and writes summaries, sentiment, call reason, and resolution back to the same Salesforce records. Both pipelines run as a single **AWS Lambda** function invoked by GitHub Actions on a 15-minute cron.

## Architecture

```
GitHub Actions (cron: */15 * * * *)
    └── AWS Lambda (Python 3.11, Docker on ECR)
            ├── ebe process  →  8x8 Analytics/Work APIs  →  Salesforce Call_Log__c
            └── openai process  →  8x8 Storage API  →  OpenAI  →  Salesforce
```

- Entry points: `ebe_runner.py` (CLI) and `lambda_handler.py` (Lambda; shells out via subprocess).
- No web framework. No test suite.
- Async I/O in `EBERecordingServiceClass` only (`asyncio.gather` + `Semaphore(10)`).
- 4 commits in last 6 months.

## Dependencies

- **Upstream (we call)**: 8x8 Analytics API, 8x8 Work API, 8x8 Storage API, OpenAI API
- **Downstream (sync target)**: [[services/salesforce]] — upserts `Call_Log__c` via `simple-salesforce`
- **Datastores**: none (stateless Lambda; pandas DataFrames as in-flight row transport)
- **Infra**: AWS Lambda + ECR; GitHub Actions for CI/CD (cron schedule + push-to-master deploy)

## Stack

| Layer | Detail |
|---|---|
| Runtime | Python 3.11 |
| Key libs | `simple-salesforce 1.12.5`, `openai 1.59`, `pandas 2.2`, `httpx 0.27`, `boto3 1.34` |
| Packaging | `requirements.txt` + Docker (`public.ecr.aws/lambda/python:3.11`) |
| CI/CD | GitHub Actions — `schedule-run.yml` (cron), `deploy-master.yml` (push), `docker-build-update-lambda.yml` (manual) |

## Operational

- **Deploy**: push to `master` triggers `deploy-master.yml` — builds Docker image, pushes to ECR, updates Lambda.
- **Scaling**: single Lambda, 14-minute timeout (1-minute buffer before next 15-minute fire).
- **SLOs**: none defined.
- **Known issues**: no automated tests; subprocess-based Lambda dispatch is fragile.

## Security

- Runtime credentials (`SF-PROD`, `SF-DEV`, `EBE`, `WORK-API`, `OPENAI`) read from `Config/creds_config.ini` (gitignored via `*.ini`); CI values injected via GitHub Actions secrets.
- **Open question — hardcoded OpenAI Assistant IDs in `Config/openai_config.py`**: should move to environment variables or AWS SSM Parameter Store.
- **Open question — `Config/agentMap.json`**: maps 8x8 agent IDs to employee names (PII-adjacent); committed to source. Evaluate whether this should move to a managed store or be anonymised.

## Recent incidents

(none recorded)
