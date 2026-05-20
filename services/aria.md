---
name: aria
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/aria
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: go, python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/aria", "status/active"]
---

# aria

## What it does

Insurance Analytics & Quote Estimation Platform for Renegade. Three surfaces over the same Salesforce policy corpus (60K+ policies synced from Salesforce VRNA namespace, ~48K active per the Radar dashboard filter). 109 commits in 6 months.

1. **RAG quote chatbot** — collects 3–5 inputs conversationally, retrieves similar historical policies via pgvector, returns Low/Mid/High premium ranges with a confidence score in under 3 seconds.
2. **Analytics platform** — 9 pre-built reports, branch/agency/LOB filtering, NL → SQL queries, Claude-narrated results.
3. **MCP server** — 7 tools + 6 prompts exposing the analytics platform to Claude Desktop / web connectors (stdio or HTTP `:8003`).

Lines of business: Auto, Home, SMB/Commercial, Life. Target accuracy: ≥ 90% within ±15% of bound premium.

## Architecture

Four services + UI (Docker Compose locally, ECS Fargate in prod):

- **Go orchestration** (`:8000`, Gin) — sessions, conversation turns, analytics API, SF webhook, Auth0 JWT validator, optional Athena enrichment
- **Python estimation engine** (`:8001`, FastAPI) — pgvector top-N similarity search, premium-range computation; internal-only via ECS Service Connect
- **Python embedding pipeline** — ECS scheduled task (EventBridge `rate(1 hour)`); 5 modes: `incremental` (default), `--full`, `--full --reembed`, `--reporting-only`, `--reconcile`. Single-fetch skip-embed architecture; binary-split fallback isolates bad rows
- **Go MCP server** (`:8003`) — stdio or HTTP, API mode (calls orchestration) or DB mode (direct read-only PG)
- **React 18 + Vite UI** (`:3000`)

**Data layer**: PostgreSQL 17 + pgvector + pgcrypto. Tables: `policy_embeddings` (1536d HNSW cosine, embeddable + premium populated), `policy_reporting` (analytics-only), `opportunity_embeddings`, `aria_sessions`, `sync_checkpoint`, `policy_claims/endorsements/commissions`, `audit_log`, `audit_events`, `agency_metrics_snapshot`, `distribution_snapshot`, `trend_data`. Six matviews refreshed hourly. Read-only role `aria_readonly` isolates analytics.

**Confidence tiers**: HIGH ≥15 matches, MEDIUM ≥5, LOW ≥1 (60% SF median + 40% industry avg blend), MARKET = industry avg ±20%.

**Radar active filter** (canonical): `ccv_policy=false AND package_type IN ('Monoline','Package Parent') AND record_type_name LIKE 'Written%' AND is_test_data=false`. A partial index makes branch-level rollups index-only scans.

**Env switching**: `LLM_PROVIDER=claude|bedrock`, `EMBEDDING_PROVIDER=openai|nomic`. Switching embedding dim (1536 → 768) requires `ALTER TABLE` + full reembed.

## Dependencies

- **Upstream** (we call): [[services/salesforce]] (VRNA-namespaced policy/opportunity data via SOQL — single source of truth for field names is `services/embedding-pipeline/field_mapping.py`), Anthropic Claude API (dev) / AWS Bedrock (prod), OpenAI embeddings (dev) / self-hosted Nomic (prod), optional [[services/athena]] (Fenris property enrichment + cross-sell)
- **Downstream**: chat UI users, Claude Desktop (via MCP), and any internal analytics caller hitting `/aria/analytics/*`
- **Datastores**: PostgreSQL 17 (RDS in prod), Redis 7 (sessions, 30-min TTL; ElastiCache in prod)
- **External**: Salesforce Platform Events (`ARIA_Policy_Change__e`), EventBridge Scheduler (hourly pipeline)

## Operational

- **Deploy**: AWS Fargate via [[services/terraform]] (`infra/terraform/`). CI: `ci.yml` (lint+test); `deploy.yml` (build → migrate Fargate task → deploy → smoke). Deploy job updates EventBridge target to new image (root cause of the `:latest` tag drift)
- **Scaling**: pipeline `--full --reembed` needs 2 vCPU / 4 GB (default 1 vCPU / 2 GB)
- **SLOs**: TBD; conversational latency target < 3s
- **Known issues**:
  - VRNA Claims/Endorsements/Commissions field names are placeholders in `field_mapping.py` — verify with `make sf-describe`
  - Agency-name fragmentation (3+ variants of "Renegade Insurance") — exact-match analytics filters miss rows
  - `department` column is empty post-migration 007 — backfill from `metadata->>'department'`
  - 81 policies have NULL `record_type_name`
  - Don't add `entryPoint` overrides to EventBridge Scheduler — unsupported; pipeline detects `python` as `$1` and execs

## Security

- **Auth model**:
  - Chatbot endpoints: no auth
  - Estimate proxy + webhook: `X-API-Key` shared secret
  - Analytics endpoints: Auth0 JWT with `analytics:read` scope (NL query also needs `analytics:query`)
  - Dev mode bypass: leave `AUTH0_DOMAIN` empty
- **JWT scoping**: `aria_agency`, `aria_branch`, `aria_producer` claims auto-narrow analytics queries — users can narrow but not widen
- **PII handling**: insured names + addresses present in policy data; never log raw payloads. The `run_sql` MCP tool is allowlisted (SELECT only, table allowlist, 5s timeout, LIMIT 1000)
- **Secrets approach**: SF SOAP creds (dev/sandbox) or Connected App (prod/CI); Anthropic/OpenAI keys; `ESTIMATION_API_KEY`; managed via Secrets Manager in prod

## Local development

```bash
make setup        # cp .env.example -> .env
# Edit .env: ANTHROPIC_API_KEY, OPENAI_API_KEY, SF_*, ESTIMATION_API_KEY
make up           # postgres + redis + 4 services + UI
make health
make smoke-test
open http://localhost:3000

# Salesforce sync
make sf-test-auth
make sf-audit            # writes docs/salesforce-schema.md, data-quality-report.md
make db-migrate
make sf-sync-full        # ~17 min on r7g.large for 60K policies
make sf-validate

# Without Docker
make infra
make local-api && make local-engine && make local-ui   # or `make local`
```

Detailed docs: `docs/resources/{architecture,database-schema,pipeline-operations,api-reference}.md`.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards (latency, accuracy, sync lag, embedding cost)
- Embedding model + version pinning policy
- SLOs (response time, accuracy floor, sync freshness)
- Phase 7 accuracy measurement job — not yet implemented (open item)
- LWC agent desktop surface — not started
- Consent language for PII collection in chat (legal)

## Related

- [[services/salesforce]] — upstream policy data source (VRNA namespace); 60K+ policies, SOQL via VRNA__ namespace
- [[services/athena]] — optional property enrichment; Fenris prefill + async cross-sell premium after estimate
- [[services/agency-next]] — primary UI surface consuming ARIA analytics API and quote chatbot
- [[services/kaleidoscope]] — sibling document-intelligence platform (shares VRNA policy-type vocabulary)
- [[services/terraform]] — deployment
- [[services/qa-automation]]

## Operational documentation

- [[runbooks/aria-deployment-infrastructure]] — full deployment + AWS infrastructure reference: per-service AWS dependencies, deploy workflow walkthrough, zero-downtime mechanics, blast radius per service, rollback, environment differences
- [[runbooks/aria-as-brain-canonical-migrations]] — per-migration impact + rollback for the ARIA-as-Brain canonical store
- [[services/plans/aria-as-brain/README|ARIA-as-Brain program docs]] — charter, roadmap, decisions log, engineering backlog, per-service designs
