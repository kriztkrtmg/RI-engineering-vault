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
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/agencyheight-platform", "status/stub"]
---

# agencyheight-platform

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Backend platform for AgencyHeight — multi-tenant insurance marketplace and agency-management platform. Spring Boot 3.2.5, Java 17, multi-module Gradle (common, directory, crm, market, admin, app, api-spec). Auth via Auth0 (RBAC); billing via Stripe; PostgreSQL 16 with schema-per-bounded-context.

## Architecture highlights

- Hexagonal / ports & adapters — domain code never imports adapter packages
- Multi-tenancy via `BaseEntity` + `TenantContext` thread-local
- Event-driven via `ApplicationEventPublisher` + `@TransactionalEventListener`
- Soft deletes enforced in repository queries

(See `~/projects/github/agencyheight-platform/CLAUDE.md` for full conventions.)

## Open questions

- Owner / primary maintainer
- Oncall rotation, Teams channel, production dashboards
- SLOs (latency, availability)
- Downstream consumers — confirm and link

## Related

- [[services/agency-next]] — paired frontend
