---
name: ascend
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/ascend
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/ascend"]
---

# ascend

## What it does

FastAPI service that automates the Salesforce Ascend checkout process via Playwright browser automation. A caller posts a billing URL and billing number; the service launches a headless Chromium session, navigates the checkout modal (including TOTP MFA if configured), and returns a structured JSON result indicating whether checkout succeeded, the confirmation email was sent, and whether Ascend already had the record synced. A fire-and-forget async variant (`POST /api/v1/checkout/async`) returns 202 immediately and completes the browser session as a FastAPI `BackgroundTask`.

## Architecture

```
Caller (HTTP POST) → FastAPI (app/main.py)
  → auth: X-API-Key (app/core/auth.py)
  → rate-limit: slowapi (app/core/limiter.py)
  → CheckoutService (app/services/checkout.py)
    → SalesforceAutomation (app/services/checkout_service.py)
      → Playwright async_playwright / Chromium
        → Salesforce instance (headless browser)
  → CheckoutResponse (app/schemas.py) — always HTTP 200; check `success` flag
```

Single Gunicorn worker (`WEB_CONCURRENCY=1`), 300 s timeout — each Chromium instance is ~300 MB, additional workers are unsafe without verified memory headroom.

## Dependencies

- **Upstream** (we call these): Salesforce instance (URL via `SALESFORCE_BASE_URL` env var)
- **Downstream** (these call us): `renegade-automations` n8n workflow (`Prod/Ascend/Product [Prod] - Ascend Automation.json` on `feature/add-ascend-flow` — no vault note yet); other callers TBD
- **Datastores**: none — `app/db/` (SQLAlchemy scaffolding) exists but is unused
- **External**: Playwright / Chromium runtime; `pyotp` for TOTP MFA auto-fill

## Operational

- **Deploy**: Render Docker web service (`render.yaml`, `Dockerfile`); `render-build.sh` is an alternative non-Docker build path also present in the repo — dual-path not reconciled (open question below)
- **Runtime image**: `mcr.microsoft.com/playwright/python:v1.41.0-jammy`; both Chromium and Firefox installed
- **Scaling**: single worker by design; horizontal scaling requires memory audit per additional instance
- **SLOs**: none defined
- **Known issues**: 48 commits over 6 months; active development as of 2026-04

## Security

- Auth: `X-API-Key` header via `verify_api_key` FastAPI dependency; disabled in dev when `API_KEY` env var is unset
- PII: billing contact names and emails flow through the browser session; do not log
- Minor: `app/core/auth.py` logs API-key prefix on auth failure (info disclosure in logs — no committed credential)
- No committed secrets found in repo

## Open questions

- Routes return HTTP 200 on checkout failure — intentional; callers must inspect `success` field. Do not "fix" without understanding downstream consumers.
- Two deploy paths coexist: `render-build.sh` (non-Docker Render native build) and `Dockerfile` (Docker web service). Which is active in production?

## Related

- [[services/salesforce]] — Salesforce org that ascend automates against
- `renegade-automations` — n8n workflow calling this service (no vault note yet; see tracking note)
