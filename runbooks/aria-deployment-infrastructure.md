---
title: ARIA — deployment + infrastructure reference
owner: parakram
updated: 2026-05-20
related_services: [aria, agencyheight-platform]
related_plans:
  - "[[services/plans/aria-as-brain/engineering/architecture]]"
related_runbooks:
  - "[[runbooks/aria-as-brain-canonical-migrations]]"
tags: [runbook, aria, infrastructure, deployment, aws, terraform, ecs]
---

# ARIA — deployment + infrastructure

How the ARIA platform runs in production, what AWS services each component depends on, what happens when code lands on `main`, and what changes during a deploy.

Audience: engineers debugging a deploy, on-call investigating a production issue, anyone evaluating the blast-radius of a proposed change.

Scope: the production-today ARIA stack (7 services) **plus** the ARIA-as-Brain extensions (8 new services + canonical-store substrate) currently on `develop`. Where the two diverge in deploy state, this doc says so explicitly.

---

## TL;DR

- ARIA is a multi-service Go + Python platform on **AWS ECS Fargate** behind an **Application Load Balancer** (path-based routing under `/aria/*`), with **RDS PostgreSQL 17 + pgvector** as the primary store and **ElastiCache Redis 7** for session state.
- Code on `main` deploys via `.github/workflows/deploy.yml` — a paths-filtered job graph: **detect-changes → build-*** (parallel per service) **→ migrate** (one-shot ECS task) **→ deploy-*** (parallel ECS service updates) **→ smoke-test**. Migrations always run before service deploys.
- Service-to-service: orchestration calls estimation-engine over the VPC; everything reads/writes Postgres; orchestration reads/writes Redis; embedding-pipeline talks to **Salesforce** (read-only); orchestration optionally calls **Anthropic** (dev) / **AWS Bedrock** (prod) and the **Athena enrichment API** (optional).
- Zero-downtime is achieved by **ALB target-group health checks** during ECS rolling deploys. New task version registers, ALB health-checks it, traffic flips, old tasks drain (30s connection-draining) then stop. If new tasks fail health, ECS leaves old tasks serving traffic.
- All secrets live in **AWS Secrets Manager** under `aria-<env>/<service>` (one JSON blob per service). ECS task defs reference individual keys via `valueFrom: <arn>:<key>::`.
- **ARIA-as-Brain services** (`aria-agent-gateway`, `aria-projector`, `sf-canonical-bridge`, `aria-renewal-emitter`, `aria-rag-populator`, `aria-command-router`, `aria-eval-runner`) are **not yet deployed**. Their Go code is on `develop`; their ECS Terraform (task defs, services, schedules, ECR repos) hasn't been written. Glue Schema Registry + MSK topics + IAM policies are written but pending `terraform apply`.

---

## High-level topology

```
  Internet
     │
     ▼  (TLS termination)
 ┌───────────────────────────────────────────────────────────────┐
 │   Application Load Balancer  (public subnets, multi-AZ)       │
 │   - Path-based listener rules under /aria/*                   │
 │   - HTTPS listener (ACM cert); :80 → :443 redirect            │
 └───────────┬───────────────────────────────────────────────────┘
             │ (rules ordered by priority; specific paths first)
             │
   ┌─────────┼────────────┬────────────────────────┐
   ▼         ▼            ▼                        ▼
 /aria/mcp  /aria/*     (ui — separate path or CloudFront)   …
   │         │
   │     (orchestration target group)
   │
 (mcp-server target group)

   ┌───────────────────────────────────────────────────────────┐
   │   ECS Fargate cluster  (private subnets, multi-AZ)        │
   │   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    │
   │   │  orch    │ │ estim    │ │   mcp    │ │   ui     │    │
   │   │ task(s)  │ │ task(s)  │ │ task(s)  │ │ task(s)  │    │
   │   └─────┬────┘ └──────┬───┘ └─────┬────┘ └────┬─────┘    │
   │         │             │           │           │          │
   │         │  pipeline (scheduled ECS task — rate(1h))      │
   │         │  ┌──────────┐                                   │
   │         │  │ pipeline │ ← invoked by EventBridge          │
   │         │  │  task    │   Scheduler; runs, exits          │
   │         │  └────┬─────┘                                   │
   └─────────┼───────┼───────────────────────────────────────┬─┘
             │       │                                       │
             ▼       ▼                                       ▼
       ┌──────────────────┐                          ┌──────────────┐
       │  RDS PostgreSQL  │                          │  Salesforce  │
       │     + pgvector   │                          │  (READ-ONLY) │
       └──────────────────┘                          └──────────────┘
             ▲
             │
       ┌─────┴─────┐
       │ElastiCache│
       │  Redis    │
       └───────────┘

External: Anthropic API (dev), AWS Bedrock (prod), OpenAI API, Athena
enrichment API, Auth0, NIPR. Outbound via NAT gateway.
```

---

## Service catalog

### 1. orchestration

| | |
|---|---|
| Language / Framework | Go 1.23 (Gin v1.11) |
| Container port | 8000 |
| Health endpoint | `GET /aria/health` |
| ALB path | `/aria/*` |
| Replicas | staging: 2, prod: 2-6 (auto-scaling on CPU) |
| Task size | 512 vCPU / 1024 MB |
| Role | HTTP front door. Routes `/aria/sessions`, `/aria/conversation/turn`, `/aria/analytics/*`, `/aria/webhook/*`. Owns the conversation loop, LOB-aware required-field collection, Auth0 JWT validation for analytics endpoints. Calls estimation-engine over the VPC. |
| Postgres | Reads `policy_embeddings`, `policy_reporting`, `aria_sessions`, all 5 active matviews. Writes `aria_sessions`, `audit_log`. |
| Redis | Conversation session state, 30-min TTL. |
| External | Anthropic API (`claude-sonnet-4-6`) in dev / AWS Bedrock in prod. Optional Athena enrichment API. Auth0 for JWT validation (`/aria/analytics/*`). |
| Secrets (Secrets Manager `aria-<env>/orchestration`) | `ANTHROPIC_API_KEY`, `REDIS_URL`, `POSTGRES_DSN`, `POSTGRES_DSN_READONLY`, `SF_CLIENT_ID`, `SF_CLIENT_SECRET`, `SF_INSTANCE_URL`, `CORS_ALLOWED_ORIGINS`, `AUTH0_DOMAIN`, `AUTH0_AUDIENCE`, `ESTIMATION_API_KEY`, `ATHENA_*` |
| CloudWatch log group | `/ecs/aria-<env>/orchestration` |
| Terraform | `infra/terraform/service_orchestration.tf` |

### 2. estimation-engine

| | |
|---|---|
| Language / Framework | Python 3.13 (FastAPI / uvicorn) |
| Container port | 8001 |
| Health endpoint | `GET /health` |
| ALB path | None — internal-only. Reached by orchestration at `http://estimation-engine:8001` via ECS service-discovery (Cloud Map) or VPC DNS. |
| Replicas | staging: 1, prod: 2-4 (auto-scaling on CPU) |
| Task size | 512 vCPU / 1024 MB |
| Role | Premium estimation. `POST /estimate` returns Low/Mid/High premium range + confidence tier (HIGH ≥15 matches / MEDIUM ≥5 / LOW ≥1 / MARKET 0). Falls back to industry averages when no SF matches. |
| Postgres | Reads `policy_embeddings`. Vector-search via pgvector HNSW cosine. |
| External | OpenAI `text-embedding-3-small` (dev) / self-hosted Nomic embedding service (prod) for query-vector generation. |
| Secrets | `OPENAI_API_KEY` (dev), `NOMIC_BASE_URL` (prod), `POSTGRES_DSN`, `ESTIMATION_API_KEY` (shared with orchestration for inter-service auth). |
| Terraform | `infra/terraform/service_estimation.tf` |

### 3. embedding-pipeline

| | |
|---|---|
| Language / Framework | Python 3.13 |
| Pattern | **Scheduled ECS task** (not a service — fires, runs, exits) |
| Schedule | `rate(1 hour)` via EventBridge Scheduler |
| Replicas | n/a — task duration ~5-20 min per invocation |
| Task size | 2 vCPU / 4096 MB (the `aria-staging-fullsync` task family — bumped from 2GB after an OOM during full-sync mode) |
| Role | Source-of-truth sync from Salesforce to ARIA's Postgres. 5 modes: `incremental` (delta since checkpoint — default), `--full` (full resync, skip re-embed), `--full --reembed` (force re-embed after model change), `--reporting-only` (analytics columns only), `--reconcile` (SF vs ARIA diff + backfill). Refreshes 5 matviews after each run. |
| Postgres | Writes `policy_embeddings`, `policy_reporting`, `opportunity_embeddings`, `policy_claims`, `policy_endorsements`, `policy_commissions`, `agency_metrics_snapshot`, `distribution_snapshot`, `trend_data`, `sync_checkpoint`. Refreshes 5 matviews. |
| External | **Salesforce READ-ONLY** (SOQL SELECT + Bulk API 2.0 query jobs). OpenAI / Nomic for re-embedding. |
| Secrets (Secrets Manager `aria-<env>/pipeline`) | `OPENAI_API_KEY` (or `NOMIC_BASE_URL`), `POSTGRES_DSN`, `SF_CLIENT_ID`, `SF_CLIENT_SECRET`, `SF_INSTANCE_URL` |
| Terraform | `infra/terraform/task_embedding_pipeline.tf` |
| EventBridge rule | `aria-<env>-pipeline-schedule` invokes `RunTask` on the latest task-def revision. |

### 4. mcp-server

| | |
|---|---|
| Language / Framework | Go 1.23 |
| Container port | 8003 |
| Health endpoint | `GET /health` |
| ALB path | `/aria/mcp` |
| Replicas | staging: 1, prod: 1-2 |
| Task size | 256 vCPU / 512 MB |
| Role | MCP (Model Context Protocol) server for Claude Desktop. Exposes 7 intent-shaped tools (`run_report`, `search_policies`, `get_book_of_business`, `compare_quote`, `find_renewals`, `get_agency_health`, `run_sql` escape hatch). |
| Postgres | Reads `policy_embeddings`, all 5 matviews. |
| External | Calls orchestration `/aria/analytics/*` for some tools (intended to be the MCP→orchestration path in production). |
| Secrets | `POSTGRES_DSN`, `ARIA_AUTH_TOKEN` (for calling orchestration) |
| Terraform | `infra/terraform/service_mcp_server.tf` |

### 5. ui

| | |
|---|---|
| Stack | React 18 + TypeScript + Vite |
| Production serving | Static bundle behind nginx running on ECS Fargate (one container) OR served from CloudFront + S3 (depending on environment; check `terraform.tfvars`) |
| Container port (when ECS) | 3000 |
| Health endpoint | `GET /` (nginx default) |
| Role | Conversational chatbot frontend. Collects 3-5 inputs per LOB, renders Low/Mid/High estimate, shows confidence + match-count. |
| External | Calls orchestration via `VITE_ORCHESTRATION_URL` (set at build time; points at the ALB hostname). |
| Terraform | (deployable as needed; no separate `service_ui.tf` in repo today — typically deployed as static assets) |

### 6. RDS PostgreSQL

| | |
|---|---|
| Engine | PostgreSQL 17 + pgvector extension |
| Instance class | staging: `db.t4g.medium`, prod: `db.m6g.xlarge` (multi-AZ) |
| Storage | gp3 SSD, auto-expanding |
| Schema scope today | `public` schema only (legacy tables). After ARIA-as-Brain deploys: `canonical`, `agent`, `rag` schemas added (per [[runbooks/aria-as-brain-canonical-migrations]]). |
| Backups | RDS automated snapshots, 7-day retention. Point-in-time recovery enabled. |
| Network | Private subnets only; access via ECS security group. |
| Migration application | One-shot ECS task running `scripts/migrate.py` against `POSTGRES_DSN` (from Secrets Manager). |

### 7. ElastiCache Redis

| | |
|---|---|
| Engine | Redis 7 |
| Instance class | staging: `cache.t4g.micro` single node, prod: `cache.r6g.large` cluster mode if `REDIS_CLUSTER=true` |
| Use | Conversation session state (30-min TTL), rate-limit counters, idempotency-key dedup |
| Network | Private subnets only |

---

## ARIA-as-Brain services — not yet deployed

These services exist as Go code on `develop` and run locally via `make local-aria-as-brain`. Their AWS infrastructure (ECS task defs, ECS services, EventBridge schedules, ECR repos, ALB target groups) **has not been written yet**.

| Service | Pattern | Deploy as | AWS deps when deployed |
|---|---|---|---|
| **aria-agent-gateway** | Long-running, public | ECS service + ALB target group (path `/aria/v1/*` or new host) | RDS Postgres, MSK (SSE consumer), Auth0, Secrets Manager |
| **aria-projector** | Long-running, internal | ECS service, no ALB | RDS Postgres, MSK (consumer) |
| **sf-canonical-bridge** | Long-running, internal | ECS service, no ALB | RDS (checkpoint state), MSK (producer), Salesforce, Secrets Manager |
| **aria-renewal-emitter** | Cron-style | EventBridge `rate(1 hour)` → ECS task | RDS, MSK (producer) |
| **aria-rag-populator** | Cron-style | EventBridge `rate(24 hours)` → ECS task | RDS, OpenAI / Nomic, Secrets Manager |
| **aria-command-router** | Long-running, public | ECS service + ALB target group | RDS (audit), AH-Platform command-router API, Auth0 |
| **aria-eval-runner** | Cron-style | EventBridge `rate(7 days)` → ECS task | RDS |
| **prixa-demo-client** | Reference only | Not deployed | n/a |

Pending infrastructure (Terraform written, not applied):

| Resource | File | Status |
|---|---|---|
| AWS Glue Schema Registry + 3 wire schemas | `infra/terraform/glue_schema_registry.tf` | Terraform ready, awaiting `terraform apply` |
| AWS MSK topic family (12 topics × 12 partitions × 7d retention) | `infra/terraform/msk_topics.tf` | Same; reuses AH-team's existing MSK cluster — needs AH grant of `kafka-cluster:Connect` to ARIA's deploy role |
| IAM policies (glue-read, msk-produce, msk-consume) | `infra/terraform/aria_as_brain_iam.tf` | Same |

Phase-2 work (not started):

- `service_aria_agent_gateway.tf`, `service_aria_projector.tf`, `service_sf_canonical_bridge.tf`, `service_aria_command_router.tf` — ECS task defs + services
- `task_aria_renewal_emitter.tf`, `task_aria_rag_populator.tf`, `task_aria_eval_runner.tf` — scheduled tasks
- ECR repo per new service
- Secrets Manager entries (`aria-<env>/{agent-gateway,projector,bridge,renewal-emitter,rag-populator,command-router,eval-runner}`)
- New listener rules on the ALB for gateway + command-router public surfaces
- Real MSK adapters in projector + bridge + gateway SSE backend (Go code, replacing the in-memory stubs)
- `build-<service>` and `deploy-<service>` jobs added to `.github/workflows/deploy.yml`

Estimated effort: ~3 days end-to-end. Can be parallelised across multiple agents the same way Phase A/B/C was built.

---

## AWS infrastructure components

### Compute

- **ECS Fargate cluster** — `aria-<env>-ecs`. One cluster per environment. All app services run here. No EC2 instances.
- **Fargate task families** — one per service. Task def revision bumps on every deploy. ECS retains the previous revision in case of rollback.

### Networking

- **VPC** — single per environment; `vpc_id` is a Terraform variable. Three CIDR ranges (staging uses `10.1.0.0/16`, prod uses `10.0.0.0/16` per `terraform.tfvars.example`).
- **Public subnets** — host the ALB. Multi-AZ.
- **Private subnets** — host ECS tasks + RDS + ElastiCache. Multi-AZ. Outbound internet via NAT gateway.
- **Security groups**:
  - ALB SG: allows :443 from internet
  - ECS SG: allows :8000 / :8001 / :8003 from ALB SG; allows :5432 outbound to RDS SG; allows :6379 outbound to ElastiCache SG; allows :443 outbound to internet (via NAT)
  - RDS SG: allows :5432 from ECS SG only
  - ElastiCache SG: allows :6379 from ECS SG only
- **ALB** — single ALB per environment (`aria-<env>-alb`), HTTPS listener on :443 with ACM cert, HTTP listener on :80 redirects to :443. Routes via listener rules ordered by priority (specific paths win):
  - `/aria/mcp` → mcp-server target group
  - `/aria/*` → orchestration target group
  - default → 404 or UI (depending on env)
- **AZ filtering** — the deploy workflow defensively filters private subnets to only AZs the ALB covers (`describe-load-balancers → availability_zones`), to avoid the "Target is in an AZ not enabled for the load balancer" error.

### Data

- **RDS PostgreSQL** — described above
- **ElastiCache Redis** — described above
- **AWS Secrets Manager** — one secret per service (`aria-<env>/<service>`); ECS task defs reference individual JSON keys via `valueFrom: <arn>:<key>::`. Rotation handled per-secret (Postgres password rotation is on a cron).
- **ECR** — one repo per service: `aria/orchestration`, `aria/estimation-engine`, `aria/embedding-pipeline`, `aria/mcp-server`. Build job tags with `<git-sha>` and `:latest`. (After Phase 2 of ARIA-as-Brain deploy work: one more repo per new service.)

### Observability

- **CloudWatch Logs** — one log group per service: `/ecs/aria-<env>/<service>`. 30-day retention.
- **CloudWatch Alarms** — defined in `infra/terraform/cloudwatch.tf`. Service-level CPU + memory thresholds, ALB 5xx rate, RDS connection count. Alerts to `alarm_email`.
- **CloudTrail** — 90-day retention. Used during the 2026-05 IAM RCA when CloudWatch had already rotated.
- **AWS X-Ray** — distributed tracing target per ARIA-as-Brain spec. Today's services emit X-Ray segments via the agent in the task def. Trace ID propagated via the envelope `trace_id` field once MSK is live.

### Schedulers

- **EventBridge Scheduler** — invokes `embedding-pipeline` task on `rate(1 hour)`. After Phase 2 of ARIA-as-Brain: similar schedules for `aria-renewal-emitter` (1h), `aria-rag-populator` (24h), `aria-eval-runner` (7d).

### Streaming (pending)

- **AWS MSK** — Kafka cluster reused from the AH-Platform team's deployment (per ADR-013 sync mechanism decision). 12 topics for the canonical event family. SASL/IAM auth. Pending Terraform apply.
- **AWS Glue Schema Registry** — 3 wire schemas registered with `BACKWARD` compatibility mode. Pending Terraform apply.

---

## External integrations

| Integration | Used by | How | Auth |
|---|---|---|---|
| **Salesforce** | embedding-pipeline, sf-canonical-bridge, orchestration (CAP webhooks) | **READ-ONLY** SOQL SELECT + Bulk API 2.0 query jobs + CDC subscriptions (Pub/Sub API) — never POST/PUT/PATCH/DELETE | OAuth2 client_credentials (Connected App) |
| **Anthropic API** (dev) | orchestration | HTTPS to `api.anthropic.com` | `ANTHROPIC_API_KEY` env |
| **AWS Bedrock** (prod) | orchestration | AWS SDK via task IAM role | Task role policy `bedrock:InvokeModel` |
| **OpenAI API** (dev) | estimation-engine, embedding-pipeline, rag-populator | HTTPS to `api.openai.com/v1/embeddings` | `OPENAI_API_KEY` |
| **Nomic** (prod) | estimation-engine, embedding-pipeline | HTTPS to internal `NOMIC_BASE_URL` | Service-mesh or VPC peering |
| **Auth0** | orchestration, aria-agent-gateway, aria-command-router | RS256 JWT validation; JWKS fetched + cached 1h | `AUTH0_DOMAIN` + `AUTH0_AUDIENCE` |
| **Athena enrichment** | orchestration (optional cross-sell flow) | HTTPS to `ATHENA_BASE_URL`; auth disabled in dev, client_credentials in prod | Auth0 client_credentials |
| **AH-Platform command-router** (future) | aria-command-router | HTTPS POST `/v1/quotes`, `/v1/policies/:id/bind`, etc. | API key from Secrets Manager |
| **NIPR** | agencyheight-platform only, not ARIA | n/a from ARIA's side | n/a |

---

## Deployment workflow walkthrough

### Trigger

`.github/workflows/deploy.yml` fires on:
- `push: branches: [main]` — automatic staging deploy
- `workflow_dispatch` with `environment` choice (`staging` or `production`) — manual; used for prod releases after staging soak

### Job DAG

```
       ┌──────────────────┐
       │  detect-changes  │   paths-filter outputs: orchestration | estimation
       │                  │   | pipeline | mcp-server | agent-gateway | projector
       │                  │   | sf-canonical-bridge | renewal-emitter | command-router
       │                  │   | migrations
       └──────────┬───────┘
                  │
   ┌──────────────┼──────────────────────────┐
   ▼              ▼              ▼           ▼
┌─────────┐ ┌─────────┐ ┌──────────┐  ┌──────────┐
│ build-  │ │ build-  │ │  build-  │  │  build-  │       PARALLEL
│  orch   │ │  estim  │ │   pipe   │  │   mcp    │       (each runs only if
│ ECR push│ │         │ │          │  │          │        its paths-filter is true)
└────┬────┘ └────┬────┘ └─────┬────┘  └────┬─────┘
     │           │            │             │
     └───────────┴────────────┼─────────────┘
                              ▼
                       ┌────────────┐
                       │  migrate   │  ECS Fargate one-shot task
                       │            │  /app/migrations-orch first
                       │            │  /app/migrations-canonical second
                       │            │  Writes schema_migrations rows
                       └─────┬──────┘
                             │  (gated: deploy-* needs migrate success)
                             │
       ┌───────────┬─────────┼──────────┐
       ▼           ▼         ▼          ▼
   ┌────────┐ ┌────────┐ ┌──────┐  ┌────────┐
   │ deploy-│ │ deploy-│ │deploy│  │ deploy-│       PARALLEL
   │  orch  │ │  estim │ │ pipe │  │  mcp   │       Each:
   └───┬────┘ └────┬───┘ └──┬───┘  └───┬────┘        1. Register new task def revision
       │           │        │           │             2. aws ecs update-service
       │           │        │           │             3. Wait for ALB target health
       └───────────┴────────┼───────────┘
                            ▼
                     ┌──────────────┐
                     │ smoke-test   │  curl https://<host>/aria/health → 200
                     │              │  Or: synthetic conversation /aria/sessions
                     └──────────────┘
```

### Per-job detail

**build-`<service>`** (one job per service):
1. Checkout repo at the commit
2. Configure AWS credentials via OIDC (no long-lived keys)
3. ECR login (`aws ecr get-login-password`)
4. `docker build -f services/<svc>/Dockerfile -t $REGISTRY/aria/<svc>:<git-sha>`
5. `docker push` (both `<git-sha>` and `:latest` tags)
6. Output: image URI

**migrate** (always runs after all builds when `migrations` paths-filter is true):
1. Build the `aria/embedding-pipeline:migrate-<git-sha>` image from `scripts/Dockerfile.migrate` (carries `scripts/migrate.py` + both migration directories)
2. Discover network config from the existing orchestration ECS service (subnets, security group, execution role, secret ARN)
3. Register a new task def family `aria-<env>-migration` referencing the just-built image
4. `aws ecs run-task` to launch the one-shot Fargate task
5. `aws ecs wait tasks-stopped` (timeout 15 min)
6. Inspect task exit code; fail the job if non-zero
7. Logs land in `/ecs/aria-<env>/pipeline` under stream prefix `migrate`

**deploy-`<service>`** (one job per service):
1. Configure AWS creds
2. `aws ecs describe-task-definition` to get the current task def for the service
3. Replace the image URI in the JSON with the new build output
4. `aws ecs register-task-definition` for the new revision
5. `aws ecs update-service --force-new-deployment --task-definition <new-arn>`
6. `aws ecs wait services-stable` (timeout 15 min)

**smoke-test**:
1. `curl -fsS https://<env-host>/aria/health` — expects 200
2. (Optional, expanded scope) Mint a sample session: `POST /aria/sessions` → `POST /aria/conversation/turn` → verify estimate comes back

---

## What happens during a deploy (impact analysis)

### Zero-downtime invariants

**ALB target-group blue-green** is the load-bearing mechanism:

1. `aws ecs update-service` registers the new task def. ECS begins launching new task version(s) according to the service's `deploymentConfiguration` (default: `minimumHealthyPercent=100, maximumPercent=200`).
2. New tasks register with the ALB target group as `initial` → `unhealthy`.
3. ALB executes the target group's health check (`HTTP GET /aria/health`, every 30s, 2 consecutive successes to mark healthy, 3 failures to mark unhealthy).
4. Once a new task is `healthy`, ALB starts routing requests to it.
5. ECS marks the old task for deregistration: ALB stops new requests, waits for `deregistration_delay.timeout_seconds` (default 30s) for in-flight requests to drain.
6. ECS stops the old task (SIGTERM → 10s grace → SIGKILL).
7. Repeats until all replicas have rolled.

**If new tasks fail health checks:**
- ECS detects `failed` tasks
- ECS keeps the old task version running indefinitely
- The deploy-`<service>` job times out (`aws ecs wait` returns non-zero)
- GitHub Actions marks the deploy step failed
- **No traffic interruption**; old version keeps serving until you fix and re-deploy

### Per-service blast radius

| What deploys | What's affected | What's NOT affected |
|---|---|---|
| **orchestration only** | Conversation API, analytics endpoints, webhook receiver. Existing sessions stored in Redis persist across the deploy (orchestration is stateless except for in-flight HTTP requests). | estimation-engine, mcp-server, pipeline. RDS + Redis untouched. |
| **estimation-engine only** | The `/estimate` proxy from orchestration. During the rolling deploy, orchestration's calls succeed (ALB sends them to healthy old or new tasks) — no user-facing impact. | orchestration, pipeline, mcp-server. |
| **embedding-pipeline only** | The next scheduled invocation uses the new task def. **No effect on a currently-running task** — EventBridge `RunTask` starts a new Fargate task per invocation. | Everything else. |
| **mcp-server only** | Claude Desktop MCP tool calls. Same blue-green via ALB. | Everything else. |
| **Migrations** | The DB schema. Additive migrations have ~zero locking impact (CREATE TABLE / CREATE INDEX on empty tables). ALTER TABLE ADD COLUMN holds `ACCESS EXCLUSIVE` briefly (catalog update only — no row rewrite for nullable columns without default). See [[runbooks/aria-as-brain-canonical-migrations]] for per-migration detail. | Application traffic continues; the orchestration/estimation read paths don't reference the new schemas yet. |

### What can go wrong

| Failure mode | Detection | Recovery |
|---|---|---|
| Build fails (compile error, test failure) | `build-<svc>` job non-zero exit | Fix code, re-push; nothing else has changed |
| Migration fails (SQL error) | `migrate` job times out / exit code non-zero | Fix migration; re-run job. Schema is at whatever state the failed migration left it; idempotency contract (CREATE IF NOT EXISTS) means re-running is safe |
| New task fails health check | ECS deploy step times out at 15 min | Old version keeps running. Inspect CloudWatch logs for the failing task; fix and re-deploy |
| Smoke test fails | Final job non-zero | New tasks are healthy but the synthetic test failed. Investigate via X-Ray traces + CloudWatch. Manually rollback if behavior is broken; otherwise treat as a smoke-test problem |
| RDS connection storm | CloudWatch alarm `RDS connection count` | Reduce service replica count temporarily; investigate connection pooling. Default pool: 25 per service replica |
| Secrets Manager rate-limited | Task fails to start ("ResourceInitializationError") | Rare. Stagger deploys; check Secrets Manager throttling metrics |

### Rollback

Manual rollback to a prior task-def revision:

```bash
# Find the last good revision
aws ecs describe-task-definition --task-definition aria-staging-orchestration

# Update the service back to it
aws ecs update-service \
    --cluster aria-staging-ecs \
    --service aria-staging-orchestration \
    --task-definition aria-staging-orchestration:<revision-N>
```

Or just push a `revert` commit; the standard deploy pipeline picks it up.

**Database rollback is harder.** Forward-only migrations are the working assumption. The canonical migrations runbook covers the safe rollback (`DROP SCHEMA ... CASCADE`) while no real data flows — see [[runbooks/aria-as-brain-canonical-migrations]] §Rollback.

---

## Environment differences

Same Terraform code; different `terraform.tfvars` values:

| | staging | production |
|---|---|---|
| AWS account | shared with AgencyHeight non-prod | dedicated `108362741642` |
| ECS cluster | `aria-staging-ecs` | `aria-production-ecs` |
| RDS instance | `aria-staging-db` (`db.t4g.medium`, 1 AZ) | `aria-production-db` (`db.m6g.xlarge`, multi-AZ) |
| Redis | `aria-staging-redis` (single node) | `aria-production-redis` (cluster mode) |
| ALB | `aria-staging-alb` | `aria-production-alb` |
| Auth0 tenant | dev tenant | prod tenant |
| Salesforce | QA sandbox (`renegadeinsurancellc--qastageb`) | production org (`renegadeinsurancellc`) |
| LLM provider | `claude` (Anthropic API) | `bedrock` |
| Embedding provider | `openai` (1536d) | `nomic` (768d, internal) |
| Desired ECS task counts | 1-2 per service | 2-6 per service with auto-scaling |
| ECR image source | `<git-sha>` from main | Same — staging gates prod |
| Deploy trigger | Automatic on push to main | Manual `workflow_dispatch` with `environment=production` |

The staging-gates-prod model means production never sees a build that hasn't first deployed to staging. The same Docker image (same `<git-sha>` tag) is what runs in prod after staging soak.

---

## When new code lands on main — full timeline

1. **t+0:00** — PR merged into `main`. Push event fires `deploy.yml`.
2. **t+0:01** — `detect-changes` runs (~10s). Outputs: which paths-filters fired.
3. **t+0:01 → t+0:05** — Parallel `build-<svc>` jobs run. Typical wall-clock for one service: 3-5 min (Go) or 4-7 min (Python with pip install). Wall-clock for all builds = max of any one (parallel).
4. **t+0:05** — `migrate` job starts (if `migrations` paths-filter fired).
5. **t+0:05 → t+0:08** — Migration ECS task builds (~30s) + runs (1-2 min for typical additive migrations) + waits for stop. Job total: ~3 min.
6. **t+0:08** — `deploy-<svc>` jobs start in parallel.
7. **t+0:08 → t+0:15** — Each deploy job:
   - Register new task def: ~5s
   - `update-service`: instant
   - `wait services-stable`: 3-10 min (depends on healthcheck warm-up + drain time × replica count)
   - Wall-clock total: ~10 min for the slowest service.
8. **t+0:15** — All deploy jobs done. `smoke-test` runs (~10s).
9. **t+0:15** — Deploy SUCCESS. Engineers notified via Slack `#deploys` channel (if configured).

**Total wall-clock for a full-stack staging deploy: ~15 minutes.** Production deploys add the manual `workflow_dispatch` gate.

During this window:
- Old code keeps serving traffic until the moment each service's ALB targets flip
- Migrations have already applied (the schema is "ahead" of the running code) — additive guarantee means old code still works against the new schema
- No user-facing downtime

---

## What we do NOT yet have

Things this doc mentions but aren't yet built:

- **CloudFront + WAF** in front of the ALB for prod (not in current Terraform)
- **Multi-region failover** — both staging and prod are single-region (`us-east-1`)
- **Read replicas on RDS** — primary only; readonly DSN points at primary
- **Blue-green at the cluster level** (`aws-actions/amazon-ecs-deploy-task-definition` with CodeDeploy) — we use ECS rolling deploy via `update-service`, which is simpler but not strictly blue-green
- **Canary deploys** — no traffic-splitting today; either all-old or all-new after each service deploy
- **Automated rollback on smoke-test failure** — the failure is reported but rollback is manual
- **DataDog / external APM** — CloudWatch + X-Ray only today

These are all on the roadmap; flagged here so the doc is honest about current state.

---

## References

- Existing Terraform: `infra/terraform/*.tf`
- Deploy workflow: `.github/workflows/deploy.yml`
- Migration runner: `scripts/migrate.py` + `scripts/Dockerfile.migrate`
- Canonical-migration impact: [[runbooks/aria-as-brain-canonical-migrations]]
- ARIA-as-Brain target architecture: [[services/plans/aria-as-brain/engineering/architecture]]
- Local-dev recipe: aria repo `README.md` §Core Services + §ARIA-as-Brain
