---
title: Team-by-Team Todo List
status: draft
created: 2026-04-27
---

# Team Todos — First 60 Days

Each team has a steward. Steward's job: drive these to done, file PRs, escalate blockers. Items are intentionally chunky — break them into Linear tickets if useful.

## Platform / Infra

- [ ] Service notes for: Kubernetes clusters, CI/CD pipelines, secrets management, observability stack
- [ ] Migrate Terraform module decisions → ADRs (`adrs/infra-*`)
- [ ] Runbooks: cluster upgrade, secret rotation, on-call escalation, prod break-glass
- [ ] Cost dashboards index in `services/_dashboards.md`
- [ ] Document chosen IaC patterns (one ADR per: state backend, module structure, env layout)

## Backend — Java/Spring

- [ ] One service note per Spring Boot service (start with tier-1)
- [ ] ADRs for: auth model (JWT/OAuth), DB connection pooling, observability (logging/tracing), API versioning
- [ ] Postmortems for last 3 backend incidents
- [ ] Spring Boot upgrade playbook in `runbooks/`
- [ ] Maven/Gradle convention doc

## Backend — Go

- [ ] Service notes for every Go microservice
- [ ] ADRs for: error handling, dependency injection, testing strategy, module layout
- [ ] Goroutine/concurrency guidelines doc
- [ ] gRPC vs. REST decision (if applicable)

## Backend — Python

- [ ] Service notes per FastAPI/Django/Flask service
- [ ] ADRs for: framework choice per service, async patterns, packaging (poetry/uv), type-checking strategy
- [ ] Data pipeline runbooks (if applicable)

## Frontend — React

- [ ] Component library decision → ADR
- [ ] Accessibility guidelines doc (`runbooks/a11y.md`)
- [ ] Build/deploy runbook (Vite/Next/whatever)
- [ ] State management ADR (Redux/Zustand/Context)
- [ ] Design system → vault link (point to Figma/Storybook)

## Salesforce

- [ ] LWC conventions doc
- [ ] Apex governor-limit playbook (`runbooks/apex-governor-limits.md`)
- [ ] Flow ownership map: which flows, which team, which trigger
- [ ] SOQL performance ADR
- [ ] Deployment process runbook (CI/CD or manual)

## Data — Postgres

- [ ] Schema decisions → ADRs (one per major domain)
- [ ] Index strategy doc
- [ ] Migration runbook (zero-downtime patterns)
- [ ] Backup/restore runbook
- [ ] Query optimization examples in `runbooks/postgres-perf.md`

## Data — MongoDB

- [ ] Collection design ADRs per domain
- [ ] Aggregation pipeline patterns doc
- [ ] Sharding/replica set runbook (if applicable)
- [ ] Atlas operational runbook

## SRE / Oncall

- [ ] Sev1 / Sev2 / Sev3 incident response runbooks
- [ ] Pager rotation in `people/oncall.md` (auto-updated from PagerDuty if possible)
- [ ] Service health dashboards index
- [ ] Status page playbook
- [ ] Postmortem template + review cadence

## Security

- [ ] Threat model per tier-1 service → `services/<name>.md` security section
- [ ] Auth/authz ADRs (centralize the model)
- [ ] Secrets handling runbook
- [ ] Vulnerability response runbook
- [ ] OWASP review cadence + checklist

## QA / Test

- [ ] Test strategy ADR (unit/integration/e2e split)
- [ ] Flaky test runbook
- [ ] Test data management doc

## Cross-team / Eng leadership

- [ ] `people/teams.md` — team rosters with managers, leads, stewards
- [ ] `decisions/tooling.md` — agreed tools (IDE, language versions, linters)
- [ ] Quarterly vault review checklist
- [ ] Dataview index pages: services by tier, ADRs by status, incidents by severity

---

## Definition of done (per item)

- Note exists in vault with required frontmatter
- Linked from at least one index/parent note
- PR'd, reviewed by steward, merged
- Discoverable via search and graph
