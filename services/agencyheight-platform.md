---
name: agencyheight-platform
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/agencyheight-platform
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: java
status: active
last_reviewed: 2026-04-28
tags: [service, "service/agencyheight-platform", "status/active"]
---

# agencyheight-platform

## What it does

Backend platform for AgencyHeight — Renegade's B2B insurance marketplace and agency-management platform for independent P&C insurance agents. Powers identity/onboarding, agency CRM (contacts, accounts, opportunities, pipelines, policies, drivers, vehicles, properties, activities), billing/subscriptions, lead generation, marketplace search, carrier marketplace, admin tooling, and real-time SSE push. Pairs with the [[services/agency-next]] frontend.

## Architecture

- **Stack**: Java 17, Spring Boot 3.5.13, Gradle multi-module, PostgreSQL 16 (Flyway, schema-per-bounded-context), Redis 7, Auth0, Stripe, Brevo (email)
- **Modules**: `common/` (shared kernel: BaseEntity, ports, events, security), `directory/` (identity, onboarding, billing, profile, leadgen), `crm/`, `market/`, `admin/`, `app/` (boot + SSE + Flyway migrations), `api-spec/` (OpenAPI). Dependency flow: `app → all modules; crm/directory/admin → common + market; common → no internal deps`
- **Hexagonal / ports & adapters**: cross-module communication via interfaces in `common/port/` (e.g. `LeadLookupPort`, `EmailServicePort`, `AgentEligibilityPort`); adapters in implementing modules; domain code never imports adapters
- **Multi-tenancy**: every tenant-scoped entity extends `BaseEntity` (id, agencyId, agentId, audit fields, soft-delete `deletedAt`); `TenantContext` thread-local + `SecurityUtils` extract principal
- **Event-driven**: domain events in `common/event/` published via `ApplicationEventPublisher`, consumed by `@TransactionalEventListener` on commit. Key flows: `UserRegisteredEvent` → AgentProfile + OnboardingProgress + default Pipeline; `LeadSubmittedEvent` → qualification + matching → `LeadQualifiedEvent` → CRM record creation; `OpportunityWonEvent` → account `PROSPECT → CUSTOMER`
- **SSE push**: `SseConnectionRegistry` + `SseEventController` in `app/` deliver real-time events to connected clients (added ~2025)
- **Per-domain layout**: `controller → service → repository → entity → dto → mapper` (records for DTOs, MapStruct, `deletedAt IS NULL` enforced in queries)
- **Insurance domain**: account lifecycle Prospect → Customer (event-driven only); every policy traces to an opportunity; assets (drivers/vehicles/properties) account-scoped, many-to-many with policies via join tables

## Dependencies

- **Upstream** (we call): Auth0 (RBAC + tokens), Stripe (subscriptions, webhook), NIPR (license lookup — stubbed locally), Brevo (email — `EmailServicePort` adapter; `LocalEmailAdapter` for local profile)
- **Downstream** (these call us): [[services/agency-next]] via `/api/v1/**`; possibly other Renegade services — confirm
- **Datastores**: PostgreSQL 16 (schemas: `identity`, `onboarding`, `billing`, `profile`, `licensing`, `market`, `crm`, `admin`, `leadgen`, `reference`); Redis 7 (caching, rate limiting)

## Operational

- **Deploy**: TBD (Terraform / ECS pipeline) — confirm with platform; see [[services/terraform]]
- **Profiles**: `local` (stubbed Auth0/Stripe/NIPR/email), `dev` (real Auth0/Stripe/Brevo via `.env.dev`), `test` (TestContainers)
- **Scaling/SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: stateless JWT bearer from Auth0. Public: `/public/**`, `/actuator/health`, `/api/v1/auth/**`, `/api/v1/billing/plans`, `/api/v1/stripe/webhook`. Admin-only: `/api/v1/admin/**`. Else authenticated.
- **RBAC**: roles (`AGENT`, `AGENCY_OWNER`, `ADMIN`) managed via Auth0 RBAC. Login Action injects roles as `https://agencyheight.com/roles` claims; `Auth0JwtConverter` maps to `ROLE_` authorities. Role IDs in `Auth0RoleProperties` — never hardcode.
- **ZAP hardening**: security-header values externalized (PR #109); hardcoded values removed.
- **PII**: never logged. Secrets gitignored; `.env.example` committed.

## Local development

```bash
cp .env.example .env.dev    # populate Auth0 + Stripe (or skip for local profile)
make up                     # full Docker Compose: postgres + redis + app
make logs                   # tail app
make down                   # stop everything

# Without Docker
make infra                  # postgres + redis only
make run                    # gradle bootRun, dev profile (needs .env.dev)
make run-local              # local profile, stubs Auth0/Stripe/NIPR/email

make test                   # all tests
make db-reset               # destroy schemas (greenfield only)
```

Server: `http://localhost:8080`. Postman collection in `docs/`.

## Recent incidents

(none yet)

## Open questions

- Owner / primary maintainer
- Oncall rotation, Teams channel, production dashboards
- Deploy pipeline (CI? approvals? blue/green?)
- SLOs (latency, availability per critical endpoint)
- Downstream consumers beyond `agency-next`
- **Spring Boot 3.5.13**: `build.gradle` pins this explicitly. The previous stub noted 3.2.5 — 3.5.13 is the confirmed current version (as of PR #114 docs refresh). Verify this is intentional and not a premature forward-pin if 3.5.x is not yet GA in your release cycle.
- Relationship to [[services/cosmos]] — both have a CRM/policy domain; clarify the boundary

## Related

- [[services/agency-next]] — paired React frontend
- [[services/athena]] — may share insurance/agent domain concepts; confirm overlap
- [[services/cosmos]] — overlapping CRM/policy domain (CAPT)
- [[services/terraform]] — deployment
