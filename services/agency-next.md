---
name: agency-next
owner: renegade-system
tier: TBD
repo: https://github.com/renegade-org/agency-next
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: typescript
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/agency-next", "status/stub"]
---

# agency-next

## What it does

Frontend web application for AgencyHeight — Renegade's B2B insurance marketplace and agency-management platform for independent P&C agents. Pairs with the backend in [[services/agencyheight-platform]]. The Next.js 15 App Router app surfaces auth, registration, starter-kit onboarding, subscription/billing flows, public agent profiles, and the authenticated dashboard (account, licenses, cancel-subscription).

## Architecture

- **Stack**: Next.js 15 (App Router, React 19), TypeScript strict, Turborepo + pnpm workspaces, Node ≥ 20
- **Monorepo packages**: `apps/agencyheight` (Next.js app), shared `packages/`: `ui` (shadcn + Radix), `api` (interceptor-based client), `auth` (token + refresh + cross-tab sync), `state` (Zustand), `regex`, `types`, `utils`, `config`, `tailwind-config`, `analytics` (Sentry + Datadog RUM), `stories` (Ladle)
- **Feature module shape** under `apps/agencyheight/features/<name>/`: `api/` (React Query hooks), `components/`, `hooks/`, `schemas/` (Zod), `utils/`, `index.ts`
- **State**: TanStack Query 5 for server state (`staleTime: 30s`), Zustand for global client state, RHF + Zod for forms — never mix server data into Zustand
- **Styling**: Tailwind 3 with design tokens in `packages/tailwind-config/`; `rem`-only arbitrary values; lint script enforces no-px in CSS
- **Tooling**: Biome v2 (sole formatter/linter — no ESLint/Prettier), Vitest, Playwright + axe-core E2E, Husky + commitlint
- **QA hooks**: every interactive element carries `data-testid="{feature}-{component}-{element}"` (kebab-case) — see `QA_SELECTORS.md` and [[services/qa-automation]]

## Dependencies

- **Upstream** (we call): [[services/agencyheight-platform]] via `packages/api/` (cookies-included, 30s timeout, automatic refresh)
- **Downstream**: end users (agents, admins)
- **Datastores**: none (browser state only)
- **External**: Auth0 (via backend), Stripe Checkout (via backend), Sentry, Datadog RUM, S3 brand assets (`agencyheight-assets.s3.amazonaws.com`)

## Operational

- **Deploy**: branch flow `feature → dev → qa → production`; CI runs `lint + typecheck → test + build → e2e → deploy` (GitHub Actions)
- **Performance targets**: LCP ≤ 2.5s, CLS ≤ 0.1, INP ≤ 200ms, public JS bundle ≤ 200kb
- **SLOs**: TBD
- **Known issues**: TBD

## Security

- **Auth model**: access token in `localStorage` (`ah_access_token`), refresh via HTTP-only cookie; `BroadcastChannel` cross-tab session sync; route protection in `apps/agencyheight/middleware.ts`
- **Roles**: `agent` | `admin` via `usePermissions()` hook (server-side enforcement is the source of truth — client checks are UX only)
- **PII**: never logged or sent to analytics
- **Secrets approach**: env vars Zod-validated in `lib/env.ts`; `NEXT_PUBLIC_` prefix only for non-sensitive client values; CSP, X-Frame-Options, Referrer-Policy set in `middleware.ts` and `next.config.ts`

## Local development

```bash
pnpm install
cp .env.example .env.local
pnpm dev                                    # all packages, Turbopack
pnpm --filter @agencyheight/web dev         # Next.js app only
pnpm --filter @agencyheight/stories dev     # Ladle component stories
pnpm test                                    # Vitest
pnpm test:e2e                                # Playwright
pnpm check                                   # Biome auto-fix
```

App runs at `http://localhost:3000`.

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- Tier (1/2/3) — likely tier 1 since it's the primary agent-facing surface
- Oncall rotation, Teams channel, production dashboards
- SLOs (page load, error rate, RUM Web Vitals)
- Auth0 tenant + audience used by the API client

## Related

- [[services/agencyheight-platform]] — paired backend
- [[services/insured-fe]] — sibling frontend monorepo (factfinder)
- [[services/qa-automation]] — Agency Height system under test (AH smoke + regression)
