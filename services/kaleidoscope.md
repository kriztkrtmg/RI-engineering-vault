---
name: kaleidoscope
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/kaleidoscope
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/kaleidoscope", "status/active"]
---

# kaleidoscope

## What it does

Insurance document intelligence platform. Parses policy documents (PDFs, JPEGs), extracts structured data, generates summaries, and compares policies/quotes. Two API versions coexist:

- **v1** — Azure Document Intelligence + OpenAI GPT-4o multi-step pipeline (analyze → result → summary → compare). Returns HTML.
- **v2** — Anthropic Claude single-shot extraction with a richer 40+ Pydantic-model schema. SHA-256 content-hash caching in MongoDB (`v2Submissions`) makes repeat uploads free. **Source-aware model routing** picks Haiku/Sonnet/Opus based on the `X-Request-Source` header (see Architecture). Every request is **audit-logged** to `v2_audit_logs` (request_id, user, source, model, file count, cache hit, tokens, latency).
- **v2 coverage gap analysis** (`POST /api/v2/docuparser/coverage_analysis`) — produces a unified `findings[]` output (id, category, severity, coverage_area, current/required/recommended values, trigger, recommendation, applies_to) plus a `CoverageHealthScoreService` 0–100 score and a 2–3 sentence LLM narrative summary. Severity and finding IDs are deterministic via `SEVERITY_MAP`; the LLM writes only the narrative. Supported policy types: `personal_auto`, `personal_home`. Uses external connectors for earthquake / FEMA flood / wildfire (incl. Oregon-specific) risk overlays.

Supported v2 document types: ACORD 25 COI, ACORD 125 / 140 commercial, HO-3/HO-5/DP-3 dec pages, personal auto dec, cancellation notices, quote documents. LOBs use the exact Salesforce `VRNA__Policy_Type__c` picklist values across departments Personal / Commercial / Trucking / Benefits — same vocabulary as [[services/aria]] and [[services/salesforce-renegadevrna]].

## Architecture

- **Stack**: Python 3.11+, FastAPI, MongoDB (local or Atlas), Docker; `uvicorn main:app` on port 8002, context root `/kaleidoscope`
- **Layout**: `app/api/` (controllers — `docu_parser_controller`, `v2_submission_controller`, `v2_gap_analysis_controller`, `health_controller`), `app/services/v2/` (`claude_extraction_service`, `v2_extraction_prompt`, `v2_submission_service`, `v2_mongo_service`, `audit_log_service`), `app/services/` (`gap_analysis_service_v2`, `gap_analysis_prompt_v2`, plus connectors for earthquake / flood / wildfire risk), `app/models/v2/submission_schema.py` (40+ Pydantic models), `app/auth/` (JWT)
- **v2 pipeline**: validate `X-Request-Source` → resolve model (query `?model=` overrides; else `SOURCE_MODEL_MAP[source]`; else `CLAUDE_MODEL` default) → per-file SHA-256 → cache check → if miss, PDF ≤ 15 pages goes as native PDF block, else converted to per-page JPEG (150 DPI, capped at 50 pages / ~90 MB) → Claude single-shot (temperature=0) → response normalization (strip fabricated flags/premium, parse addresses, coerce numbers, reconcile term vs annual premium, promote `fees[]` → `lineItems[]`) → Pydantic validation → store + audit-log + return
- **Source → model routing** (defaults from `.env.example`):
  - `ui_upload` → `claude-haiku-4-5-20251001` (human-in-loop review, faster/cheaper)
  - `email_parser` / `webhook` / `batch` / `api` → `claude-sonnet-4-20250514`
  - `?model=claude-opus-4-1-20250414` (or newer Opus) for high-accuracy override
- **Auth**: JWT (HS256) with bootstrap admin credentials in env
- **Page filtering**: do **not** aggressively pre-filter PDF pages — Claude needs surrounding pages for correct insured identification. See [[feedback_page_filter]].

## Dependencies

- **Upstream** (we call): Azure Document Intelligence (v1), OpenAI GPT-4o (v1), Anthropic Claude (v2 — Sonnet 4 default, Haiku 4.5 for `ui_upload`, Opus on demand), FEMA flood / earthquake / wildfire (incl. Oregon) risk APIs (gap analysis), Mapbox (token used somewhere — verify scope)
- **Downstream**: TBD — likely [[services/aria]] or [[services/salesforce-renegadevrna]] consumers
- **Datastores**: MongoDB (`kaleidoscope` DB) — collections: `v2Submissions` (extraction cache), `v2_audit_logs` (per-request audit trail, name from `AUDIT_LOG_COLLECTION` env)
- **External**: Azure, OpenAI, Anthropic, Mapbox, FEMA, USGS / wildfire risk providers

## Operational

- **Deploy**: GitHub Actions → AWS ECS (ECR for images), GitHub OIDC → IAM (no static keys). Workflows: `.github/workflows/ci.yml` (push to feature/develop, PRs), `deploy-staging.yml` (push to `main`), `deploy-prod.yml` (manual `workflow_dispatch`, `production` env approval). IAM roles: `kaleidoscope-{staging,prod}-deploy`. See `PIPELINE_MIGRATION_TODO.md` and [[services/terraform]]. Local: Docker (`docker-compose.yml`, `Dockerfile`). Legacy `bitbucket-pipelines.yml` still in tree but unused.
- **Scaling/SLOs**: TBD
- **Known issues**:
  - ACORD 25 extraction gaps — producer/insured confusion, missing cert holder, form basis, endorsement linking. See [[project_acord25_gaps]].
  - v1 deprecation timeline TBD; `PIPELINE_MIGRATION_TODO.md` at repo root — read before touching v1
- **Caching**: order-independent file-hash cache short-circuits Claude calls for repeat uploads
- **Audit trail**: every `/api/v2/submission/extract` request writes one record to `v2_audit_logs` + a structured JSON log line. Best-effort writes (audit failures never block extraction).

## Security

- **Auth model**: JWT (HS256). All `/api/v1/*` and `/api/v2/*` endpoints require `Authorization: Bearer <token>` (token from `POST /api/v1/auth/token` with admin creds). `X-Request-Source` header is required on `/api/v2/submission/extract` (validated against the `VALID_REQUEST_SOURCES` env var — JSON array, separate from `SOURCE_MODEL_MAP`); optional on coverage_analysis (logged as `unknown` if absent).
- **PII handling**: documents contain insured PII + financial data — never log raw document content; use redacted fixtures in tests. Audit log captures filenames + token counts but not document content.
- **Secrets approach**: env vars (`AZURE_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `JWT_SECRET_KEY`, `ADMIN_PASSWORD`, `MAPBOX_TOKEN`, `CLAUDE_MODEL`, `SOURCE_MODEL_MAP`, `VALID_REQUEST_SOURCES`, `ALLOWED_ORIGINS`, `ALLOWED_ORIGIN_REGEX`); `.env` gitignored; admin password must be rotated from default in production. `AUDIT_LOG_COLLECTION` is a settings field with a default — no longer in `.env.example`.

## Local development

```bash
make setup        # venv + deps + .env.example -> .env
# Edit .env: at minimum ANTHROPIC_API_KEY, MONGO_URI, MONGO_DB_NAME, JWT_SECRET_KEY
make start-mongo  # MongoDB via docker-compose
make dev          # http://localhost:8002/kaleidoscope/docs
make test         # full pytest (mocked — no live Claude or Mongo needed)
make test-v2      # v2 extraction tests only
make docker-up    # full stack (app + Mongo) in Docker
```

Health: `http://localhost:8002/kaleidoscope/health`. Swagger: `/kaleidoscope/docs`. Postman collections in `postman/`. In-repo design docs in `docs/`: `v2-architecture.md`, `v2-submission-api.md`, `v2-coverage-gap-api.md`, `PRD-v2-api-integration.md`.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards (Claude latency, token spend per source/model, cache hit rate, extraction accuracy, audit log query patterns)
- v1 deprecation timeline — see `PIPELINE_MIGRATION_TODO.md`
- Accuracy benchmarks per version per document type per model (Haiku 4.5 vs Sonnet 4 vs Opus on the same fixtures — required by repo convention before model swaps)
- Downstream consumers (which services post documents here? which sources map to which routing key?)
- Mapbox token scope — still unverified
- ADRs needed: source-aware model routing, gap analysis severity model, v2 schema versioning policy, GitHub Actions + ECS deploy migration, Coverage Health Score formula

## Related

- [[services/aria]] — shares VRNA `Policy_Type` vocabulary
- [[services/salesforce-renegadevrna]] — possible source of policy documents
