---
name: salesforce
owner: "@renegade-org/salesforce-team"
tier: 1
repo: https://github.com/renegade-org/salesforce
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: apex
status: active
last_reviewed: 2026-04-28
tags: [service, "service/salesforce", "status/active"]
---

# salesforce

## What it does

Salesforce DX project for Renegade Insurance — package name `RenegadeVRNA`, no namespace (uses `RI_` Apex prefix and `ri_` LWC prefix), API version 66.0, built on the Vertafore-managed `VRNA__` namespace. The org is the system of record for policies, opportunities, accounts/contacts, and the Lightning "My Agency" agent UX. It hosts 62+ feature modules covering policy lifecycle (cancellation/renewal/policy pipelines), quoting (quotingTool, ratingAndQuoting, quoteAssist), document workflows (documentRequest, documentUpload), carrier management, new business + submission flows, plus technical-framework modules for shared utilities, selectors, LWC primitives, network/HTTP, logging, and custom exceptions.

(Full module list and per-pattern conventions live in `~/projects/github/salesforce/CLAUDE.md`.)

## Architecture

- **Stack**: Salesforce DX, Apex, LWC (Lightning Web Components), SOQL, Flows; package `RenegadeVRNA`, API 59.0 target / `sourceApiVersion` 66.0
- **Layered Apex**: `LWC → Controller (@AuraEnabled) → Service (business logic) → Helper (utilities) → Selector (data access with CRUD/FLS) → DB`
- **Naming**:
  - Apex classes: `RI_<Feature>Controller`, `RI_<Feature>Service`, `RI_<Feature>Helper`, `RI_<Object>Selector`, `RI_<Feature>DTO`; tests `RI_<ClassName>_TEST`
  - LWC: `ri_<featureName>` or `ri_<ComponentPurpose>`; base components in `lwcUtils/` may omit the prefix
  - Custom objects use the managed `VRNA__` namespace; custom fields `Field_Name__c`
- **Selector pattern**: all SOQL goes through `force-app/main/selectors/` with CRUD/FLS checks — no inline queries in controllers
- **Shared cross-feature modules**: `shared/` (`RI_Utils`, `RI_PolicyHelper`, `RI_SFObjectDTO`, ~43 files), `lwcUtils/` (30+ base components, `tableService`), `networkFramework/` (`RI_HttpCalloutUtility`), `logging/`, `customExceptions/`, `default/` (30 triggers)
- **External integrations**: `briza`, `enigma`, `twilio`, `tinyUrl` modules; HTTP callouts orchestrated via `RI_HttpCalloutUtility`
- **Pipeline UX**: cancellation/renewal/policy pipelines share a consistent table/drawer pattern; user prefs (column widths, filters) stored in localStorage
- **Volume**: flagship repo, ~1218 commits/6 months (extreme)

## Branch & CI conventions

- `develop` — integration branch; all PRs target here
- `master` — production; merge to `master` triggers UAT + production pipeline
- CI: GitHub Actions on `salesforce/cli:latest-full`; pre-commit via Husky + Prettier (Apex, LWC, HTML, XML); Jest for LWC unit tests (`jest.config.js`); Salesforce Code Analyzer / PMD (`code-analyzer.yml`); Teams notifications on QA and production deployments
- Validation: `validatePullRequest.sh` validates only changed classes/triggers per PR

## Dependencies

- **Upstream** (we call): Briza, Enigma, Twilio, TinyURL, carrier/integration endpoints via `RI_HttpCalloutUtility`
- **Downstream** (these call or depend on us): [[services/aegis]] (auth?), [[services/agencyheight]] (sync?), [[services/precis]] / [[services/phoenix]] (form/lookup), [[services/lookup]], [[services/sf-vrna-migration-test]], [[services/qa-automation]] (Renegade Lightning system under test), [[services/project-8x8]], [[services/project-datum]] (data flow)
- **Possible**: [[services/kaleidoscope]] (doc parsing / policy documents)
- **Datastores**: Salesforce platform DB (managed); Vertafore VRNA managed package
- **Managed package deps** (`sfdx-project.json`): 6 subscriber package versions pinned by `04t…` IDs

## Operational

- **Deploy**: `sf project deploy start` via Salesforce DX; CI/CD in `CI-CD-Pipeline-Documentation.md`; pre-package metadata in `prePkg/`
- **Code analyzer**: `code-analyzer.yml` — results in `scanner-results.json`
- **Async validation**: `sf-async-validation-plan.md` — review before changing async patterns; cron-based polling (replaced self-dispatch poller, PR #13)
- **Scaling/SLOs**: TBD; Apex governor limits are the dominant operational constraint
- **Known issues**: TBD

## Security

- **Auth model**: standard Salesforce auth; `with sharing` enforced on controllers and selectors; CRUD/FLS checks in selector classes
- **PII handling**: insured PII present throughout — never emit raw payloads to logs or external systems without redaction
- **SOQL hygiene**: `String.escapeSingleQuotes()` for any dynamic SOQL; PMD violations only with `@SuppressWarnings('PMD.ApexCRUDViolation')` + justification
- **Secrets approach**: external service credentials via Salesforce Named Credentials / Custom Metadata — never hardcoded in Apex

## Local development

```bash
# Apex / class formatting (auto on pre-commit via Husky)
npx prettier --write "**/*.{cls,trigger,html,js,css,json,xml}"

# LWC unit tests (Jest)
npm run test:unit
npm run test:unit -- path/to/component/__tests__/

# Apex tests
sf apex run test --test-level RunLocalTests --wait 10
sf apex run test --class-names RI_ClassName_TEST --wait 10

# Deploy
sf project deploy start
sf project deploy start --source-dir force-app/main/<module-name>
sf project deploy start --dry-run --test-level RunLocalTests   # validate
sf project retrieve start
```

## Recent incidents

(none yet)

## Open questions

- Oncall, Teams channel, production dashboards
- Tier-1 critical paths (which of the 62+ modules are tier-1?)
- Governor-limit hot spots — write Apex governor-limit playbook in `runbooks/`
- Async validation rollout status (`sf-async-validation-plan.md`)
- Confirm cross-links: aegis (auth), agencyheight (sync), precis/phoenix/lookup (form)

## Related

- [[services/aegis]] — auth integration (unconfirmed)
- [[services/agencyheight]] — agency data sync (unconfirmed)
- [[services/precis]] — form/lookup integration
- [[services/phoenix]] — form/lookup integration
- [[services/prism-next ]]— form/rater integration
- [[services/lookup]] — lookup service
- [[services/sf-vrna-migration-test]] — migration test harness
- [[services/qa-automation]] — Renegade Lightning system under test
- [[services/project-8x8]] — 8x8 phone integration (`eightByEightPhoneCall` module)
- [[services/project-datum]] — data flow
- [[services/kaleidoscope]] — doc parsing / policy-document source
