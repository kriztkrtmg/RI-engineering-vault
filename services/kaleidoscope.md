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
tags: [service, "service/kaleidoscope", "status/stub"]
---

# kaleidoscope

## What it does

Insurance document intelligence platform. Parses policy documents (PDFs, JPEGs), extracts structured data, generates summaries, and compares policies/quotes. Two API versions coexist:

- **v1** — Azure Document Intelligence + OpenAI GPT-4o multi-step pipeline (analyze → result → summary → compare). Returns HTML.
- **v2** — Anthropic Claude single-shot extraction with a richer 40+ Pydantic-model schema. SHA-256 content-hash caching in MongoDB (`v2Submissions`) makes repeat uploads free.

Supported v2 document types: ACORD 25 COI, HO-3/HO-5/DP-3 dec pages, personal auto dec, ACORD 125/140 commercial, cancellation notices, quote documents. LOBs use the exact Salesforce `VRNA__Policy_Type__c` picklist values across departments Personal / Commercial / Trucking / Benefits — same vocabulary as [[services/aria]] and [[services/salesforce-renegadevrna]].

## Architecture

- **Stack**: Python 3.11+, FastAPI, MongoDB (local or Atlas), Docker; `uvicorn main:app` on port 8002, context root `/kaleidoscope`
- **Layout**: `app/api/` (controllers — `docu_parser_controller`, `v2_submission_controller`, `health_controller`), `app/services/v2/` (`claude_extraction_service`, `v2_extraction_prompt`, `v2_submission_service`, `v2_mongo_service`), `app/models/v2/submission_schema.py` (40+ Pydantic models), `app/auth/` (JWT)
- **v2 pipeline**: per-file SHA-256 → cache check → if miss, PDF ≤ 15 pages goes as native PDF block, else converted to per-page JPEG (150 DPI, capped at 50 pages / ~90 MB) → Claude single-shot (temperature=0) → response normalization (strip fabricated flags/premium, parse addresses, coerce numbers, reconcile term vs annual premium, promote `fees[]` → `lineItems[]`) → Pydantic validation → store + return
- **Auth**: JWT (HS256) with bootstrap admin credentials in env

## Dependencies

- **Upstream** (we call): Azure Document Intelligence (v1), OpenAI GPT-4o (v1), Anthropic Claude (v2 — `claude-opus-4-1-20250414` available for high-accuracy mode), Mapbox (token used somewhere — verify scope)
- **Downstream**: TBD — likely [[services/aria]] or [[services/salesforce-renegadevrna]] consumers
- **Datastores**: MongoDB (`kaleidoscope` DB; v2 cache in `v2Submissions` collection)
- **External**: Azure, OpenAI, Anthropic, Mapbox

## Operational

- **Deploy**: Docker (`docker-compose.yml`, `Dockerfile`), Bitbucket Pipelines (`bitbucket-pipelines.yml`); see [[services/terraform]] if/when migrated to ECS
- **Scaling/SLOs**: TBD
- **Known issues**: TBD; v1 deprecation timeline TBD; `PIPELINE_MIGRATION_TODO.md` exists at repo root — read before touching v1
- **Caching**: order-independent file-hash cache short-circuits Claude calls for repeat uploads

## Security

- **Auth model**: JWT (HS256). All `/api/v1/*` and `/api/v2/*` endpoints require `Authorization: Bearer <token>` (token from `POST /api/v1/auth/token` with admin creds)
- **PII handling**: documents contain insured PII + financial data — never log raw document content; use redacted fixtures in tests
- **Secrets approach**: env vars (`AZURE_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `JWT_SECRET_KEY`, `ADMIN_PASSWORD`, `MAPBOX_TOKEN`); `.env` gitignored; admin password must be rotated from default in production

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

Health: `http://localhost:8002/kaleidoscope/health`. Swagger: `/kaleidoscope/docs`. Postman collections in `postman/`.

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards (Claude latency, token spend, cache hit rate, extraction accuracy)
- v1 deprecation timeline — see `PIPELINE_MIGRATION_TODO.md`
- Accuracy benchmarks per version per document type
- Downstream consumers (which services post documents here?)

## Related

- [[services/aria]] — shares VRNA `Policy_Type` vocabulary
- [[services/salesforce-renegadevrna]] — possible source of policy documents
