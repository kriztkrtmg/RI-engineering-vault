---
name: renegade-helix
owner: renegade-system
tier: 2
repo: https://github.com/renegade-org/renegade-helix
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: python
status: active
last_reviewed: 2026-04-28
tags: [service, "service/renegade-helix", automation]
---

# renegade-helix

## What it does

AI-powered RPA service that orchestrates headless-Chromium workflows across insurance carrier
portals. Given a carrier + policy number, it logs into the portal, navigates to the relevant
section, and returns the requested document (dec page, cancellation letter, endorsement, etc.)
as base64-encoded bytes. The **Renegade Cortex** layer drives navigation via GPT-4o/GPT-4o-mini;
once a portal run succeeds the full action sequence is templatized and persisted so subsequent
same-carrier+doc requests replay entirely without LLM calls. If the portal UI changes mid-replay,
AI repair kicks in from the failing step and overwrites the stored sequence on success.
Navigation prefixes are borrowed across flow types for the same carrier (e.g. login steps are
shared between `cancellation` and `declarations` flows).

## Architecture

```
FastAPI (main.py)
  └─ BrowserPool  ──  warm Chromium instances (BROWSER_POOL_SIZE)
       └─ BrowserAgent (core/browser_agent.py)
            ├─ replay path  →  carrier_configs/<carrier>.json  |  S3
            └─ AI path      →  OpenAI (gpt-4o-mini mechanical, gpt-4o doc-finding)

tasks/
  document_fetch/      POST /documents/fetch[/file]
  cancellation_bot/    POST /cancellation/fetch[/file]

carrier_configs/       local JSON (dev); CARRIER_CONFIG_BUCKET S3 object in prod
```

Credentials loaded exclusively from env vars (`<CARRIER>_URL/USERNAME/PASSWORD/MFA_*`).
MFA: `none` | `totp` (pyotp auto-generates) | `email`/`sms` (caller retries with code, HTTP 428
on first attempt). Deployed on Render (`standard` plan, Docker, health check `/health`).

## Stack

Python 3.12 · FastAPI ≥0.111 · Pydantic v2 · Playwright ≥1.44 (async Chromium) ·
OpenAI SDK ≥1.30 (gpt-4o + gpt-4o-mini) · pyotp · boto3 · uvicorn · Docker (Render)

## Dependencies

- **Upstream** (we call these): OpenAI API; AWS S3 (prod workflow store); carrier portals (external)
- **Downstream** (callers): [[services/king-kong]] (gateway, assumed primary caller)
- **Datastores**: `carrier_configs/` local JSON (dev) or S3 bucket (prod); no persistent DB
- **External**: carrier portal sites (AtlasBridge / UNIVERSALPC confirmed); OpenAI; AWS S3
- **Cross-service context**: [[services/salesforce]] (carrier portal credentials source?); [[services/aria]] (premium estimation — possible paired caller)

## Operational

- **Deploy**: Docker image on Render `standard` plan (≥1 GB RAM required for Chromium); env vars set as secrets (`sync: false`); `render.yaml` defines service
- **Scaling**: `BROWSER_POOL_SIZE` warm instances; one isolated `BrowserContext` per request (no cookie bleed)
- **Health check**: `GET /health` → `{"status":"ok","tasks":[...]}`
- **Active development** (as of 2026-04-28): `cancellation_bot` merged (PR #1 / VRNA-11326); `document_fetch` live; `credential_validation` task referenced in task prompt but directory does not yet exist on `develop`
- **No automated test suite** — only manual verification via Swagger UI (`/docs`)

## Security

- Credentials are env-var only; never in API payloads; `carrier_creds.py` is the sole load point
- `_log()` redacts `username` and `password` before any log or step string
- Templatizer in `carrier_config.py` replaces real values with `{placeholders}` before persisting flows; raw credentials never written to `carrier_configs/` or S3
- Debug screenshots written to `/tmp/portal_*.png` only; never committed or returned to callers
- **OPEN SECURITY FINDING**: `BrowserAgent.run()` builds a `context` string
  (`core/browser_agent.py` ~line 1448) that includes `Password: {self.password}` in
  plain text and passes it verbatim to every OpenAI LLM call for the lifetime of the
  request. The `_log()` scrubbing invariant does NOT protect this path — the password
  travels to OpenAI's API. Needs a dedicated fix (scrub `password` from context before
  LLM dispatch, or remove it entirely — the login instruction already supplies it via
  the `fill` action value).

## Recent incidents

(none yet)
