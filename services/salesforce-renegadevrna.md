---
name: salesforce-renegadevrna
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/salesforce
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: apex
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/salesforce-renegadevrna", "status/stub"]
---

# salesforce-renegadevrna

## What it does

Salesforce DX project for Renegade Insurance — package name `RenegadeVRNA`, no namespace (uses `RI_` Apex prefix and `ri_` LWC prefix), API version 59.0, built on the Vertafore-managed `VRNA__` namespace. The org is the system of record for policies, opportunities, accounts/contacts, and the Lightning "My Agency" agent UX. It hosts 62+ feature modules covering policy lifecycle (cancellation/renewal/policy pipelines), quoting (quotingTool, ratingAndQuoting, quoteAssist), document workflows (documentRequest, documentUpload), carrier management, new business + submission flows, plus technical-framework modules for shared utilities, selectors, LWC primitives, network/HTTP, logging, and custom exceptions.

(Full module list and per-pattern conventions live in `~/projects/github/salesforce/CLAUDE.md`.)

## Architecture

- **Stack**: Apex, LWC (Lightning Web Components), SOQL, Flows, Salesforce DX
- **Layered Apex**: `LWC → Controller (@AuraEnabled) → Service (business logic) → Helper (utilities) → Selector (data access with CRUD/FLS) → DB`
- **Naming**:
  - Apex classes: `RI_<Feature>Controller`, `RI_<Feature>Service`, `RI_<Feature>Helper`, `RI_<Object>Selector`, `RI_<Feature>DTO`; tests `RI_<ClassName>_TEST`
  - LWC: `ri_<featureName>` or `ri_<ComponentPurpose>`; base components in `lwcUtils/` may omit the prefix
  - Custom objects use the managed `VRNA__` namespace; custom fields `Field_Name__c`
- **Selector pattern**: all SOQL goes through `force-app/main/selectors/` with CRUD/FLS checks — no inline queries in controllers
- **Shared cross-feature modules**: `shared/` (`RI_Utils`, `RI_PolicyHelper`, `RI_SFObjectDTO`, ~43 files), `lwcUtils/` (30+ base components, `tableService`), `networkFramework/` (`RI_HttpCalloutUtility`), `logging/`, `customExceptions/`, `default/` (30 triggers)
- **External integrations**: `briza`, `enigma`, `twilio`, `tinyUrl` modules; HTTP callouts orchestrated via `RI_HttpCalloutUtility`
- **Pipeline UX**: cancellation/renewal/policy pipelines share a consistent table/drawer pattern; user prefs (column widths, filters) stored in localStorage

## Dependencies

- **Upstream** (we call): Briza, Enigma, Twilio, TinyURL, plus other carrier/integration endpoints via `RI_HttpCalloutUtility`
- **Downstream** (these call us): [[services/aria]] (reads ~413K policies via VRNA SOQL — see ARIA's `field_mapping.py`), [[services/oracle]] (NPN/agent enrichment), possibly [[services/kaleidoscope]] (policy documents), [[services/qa-automation]] (Renegade Lightning system under test)
- **Datastores**: Salesforce platform DB (managed)
- **External**: Vertafore VRNA managed package, Briza, Enigma, Twilio, TinyURL

## Operational

- **Deploy**: `sf project deploy start` via Salesforce DX; CI/CD documented in `CI-CD-Pipeline-Documentation.md`; pre-package metadata in `prePkg/`; PRs validated by `validatePullRequest.sh`
- **Main branch**: `develop` (PRs target `develop`, not `main`)
- **Code analyzer**: `code-analyzer.yml` (Salesforce Code Analyzer / PMD) — results in `scanner-results.json`
- **Async validation plan**: `sf-async-validation-plan.md` — review before changing async patterns
- **Scaling/SLOs**: TBD; Apex governor limits are the dominant operational constraint
- **Known issues**: TBD

## Security

- **Auth model**: standard Salesforce auth; `with sharing` enforced on controllers and selectors; CRUD/FLS checks in selector classes
- **PII handling**: insured PII present throughout — never emit raw payloads to logs or external systems without redaction
- **SOQL hygiene**: `String.escapeSingleQuotes()` for any dynamic SOQL; PMD violations only with `@SuppressWarnings('PMD.ApexCRUDViolation')` + justification
- **Secrets approach**: external service credentials live in Salesforce Named Credentials / Custom Metadata — never hardcoded in Apex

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

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Oncall, Teams channel, production dashboards
- Tier-1 critical paths (which of the 62+ modules are tier-1?)
- Governor-limit hot spots — write up an Apex governor-limit playbook in `runbooks/` (referenced in `CLAUDE.md` as a planned doc)
- Async validation rollout status (`sf-async-validation-plan.md`)
- Confirmed downstream consumers (in addition to ARIA, Oracle, QA-automation)

## Related

- [[services/aria]] — reads VRNA policy data
- [[services/oracle]] — agent NPN enrichment
- [[services/kaleidoscope]] — possible policy-document source
- [[services/qa-automation]] — Renegade Lightning system under test
- [[services/renegade-synergy]] — has a `salesforce-veruna` subproject that may interface with this org
