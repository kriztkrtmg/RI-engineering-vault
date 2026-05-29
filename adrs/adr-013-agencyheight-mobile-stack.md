---
title: ADR-013 AgencyHeight mobile app — React Native (Expo) + TypeScript in a standalone repo
status: proposed
date: 2026-05-29
deciders: parakram, agencyheight-eng
supersedes: 
superseded_by: 
tags: [adr, mobile, agencyheight, react-native, expo, polyrepo]
---

# ADR-013: AgencyHeight mobile app — React Native (Expo) + TypeScript in a standalone repo

## Context

We are kickstarting a mobile app for **AgencyHeight** at `github.com/renegade-org/agencyheight-mobile`. The product is **producer/agent tooling** — quoting, binding, and CRM workflows that producers need while they're away from a desk (client visits, conferences, in-field servicing). The backend is the existing [[services/agencyheight-platform]]; no separate mobile BFF is planned for v1. The web frontend is [[services/agency-next]] — a Next.js 15 monorepo (Turborepo + pnpm) with mature shared packages (`api`, `state`, `types`, `regex`, `utils`, `config`, `analytics`, `tailwind-config`, `ui`, `stories`).

Forces shaping the decision:

1. **Time to market** — producers want mobile access yesterday. We need a path that gets a testable build into TestFlight / internal Android tracks in weeks, not quarters.
2. **Team skills** — AgencyHeight engineering already ships React + TypeScript (see [[services/agencyheight-platform]] and the `agencyheight-fe` web client). Hiring or retraining for Swift/Kotlin/Dart would slow v1 significantly.
3. **Logic reuse with the web client** — auth flow, API client, validation schemas, domain types — most of this already exists in `agencyheight-fe` and is identical on mobile. A non-JS stack would force us to maintain it twice.
4. **Producer working conditions** — field producers work in basements, parking lots, rural areas, and client conference rooms with flaky Wi-Fi. The app must work offline-first for the quote flow and sync when connectivity returns.
5. **Native capabilities producers need** — camera (declarations-page capture, ID scanning), push notifications (lead alerts, underwriter approvals), biometric auth (Face ID / fingerprint for fast re-auth between client visits), secure token storage (Keychain/Keystore).
6. **OTA update agility** — when an agent hits a bug mid-quote at a client's kitchen table, we want to ship the fix in hours, not wait days for App Store review.
7. **Consistency with the org** — we are deliberately not introducing a new language ecosystem unless the product demands it. Our backend mix is Java/Go/Python; our frontend is React + TS. A second frontend language (Dart, Swift, Kotlin × 2) is a real long-term cost.

## Decision

Build `agencyheight-mobile` with **React Native (Expo SDK) + TypeScript** in its **own standalone repo** (not a new app inside the `agency-next` monorepo). Target iOS and Android from a single codebase. Use EAS Build for CI artifacts and EAS Update for over-the-air JS updates.

**Repo layout: polyrepo, with a 3-phase code-sharing strategy with [[services/agency-next]]:**

1. **Phase 1 — POC (now):** Standalone `agencyheight-mobile` repo. Mirror agency-next's conventions (feature-module shape, Biome, Zod schemas, TanStack Query + Zustand split, deny-by-default auth model, `data-testid` → `testID` QA convention). Copy a small, audited set of RN-safe code from `agency-next/packages/` directly into the mobile repo: `types`, `regex`, `state`, `api`, `config` copy as-is; `utils` copies with the `storage` helper replaced by an Expo SecureStore wrapper. `analytics`, `ui`, and `tailwind-config` do not port (web-only).
2. **Phase 2 — Post-POC (mobile in production):** Extract the truly cross-platform surface (`@agencyheight/shared` — types, regex, validation schemas, pure utils, domain models, the framework-agnostic API client) into a published private package consumed by both web and mobile. Removes the copy-drift risk that Phase 1 accepts.
3. **Phase 3 — Long-term:** Only reconsider a monorepo if cross-repo coordination becomes a measurable bottleneck (which, given the org's existing per-service repo convention, is unlikely).

Initial architecture choices for the mobile repo:

- **Routing** — Expo Router (file-based, matches the Next.js App Router mental model from [[services/agency-next]])
- **Server state** — TanStack Query (React Query)
- **Client state** — Zustand
- **Forms** — React Hook Form + Zod (same pattern as web)
- **Linting/formatting** — Biome v2 (same as web, no ESLint/Prettier)
- **Styling** — Nativewind (Tailwind for React Native), re-authoring the token values from `agency-next/packages/tailwind-config` so brand stays consistent
- **Local storage** — `react-native-mmkv` for hot key/value; SQLite (via `expo-sqlite` or WatermelonDB) if/when the quote flow needs richer offline persistence
- **Auth** — same JWT/session model as [[services/agencyheight-platform]]; access tokens in Expo SecureStore (Keychain/Keystore), biometric unlock via `expo-local-authentication`. Refresh-token cookie semantics from web don't carry over — mobile uses a refresh-token-in-SecureStore variant
- **Telemetry** — Sentry React Native SDK from day one (Datadog RUM does not have an RN SDK; field-crash visibility is non-negotiable)
- **Feature flags** — wired in v0 so we can dark-launch producer workflows
- **QA hooks** — `testID="{ElementType}-{Feature}-{ElementName}"` mirroring the web `data-testid` convention from `agency-next/QA_SELECTORS.md`
- **CI** — GitHub Actions for lint/typecheck/test on PR; EAS Build on main for iOS + Android artifacts; EAS Update for OTA JS updates

## Alternatives considered

### Framework alternatives

- **Native (Swift for iOS + Kotlin for Android)** — pros: best performance, full platform fidelity, no abstraction tax; cons: two codebases, two skillsets we don't currently have on the team, double the maintenance, no leverage from existing React/TS investment in [[services/agency-next]]. Overkill for forms/lists/CRM workflows that dominate producer tooling. Rejected.
- **Flutter (Dart)** — pros: single codebase, excellent UI fidelity, mature tooling; cons: new language ecosystem (Dart) with zero current usage at Renegade, no logic reuse with the existing React web client, hiring pool inside the org is zero. The performance/UI edge over RN is real but not decisive for this product. Rejected on org-fit grounds.
- **React Native (bare/CLI, no Expo)** — pros: full native module flexibility from day one; cons: heavier setup, manual CI/CD plumbing, no EAS Update OTA story without bolting on CodePush. Worth it only if we know we'll need deep custom native modules — we don't for v1. Rejected for now; `expo prebuild` keeps the door open later.
- **Capacitor / Ionic (web view wrapper around `agency-next`)** — pros: maximum reuse of the existing web app; cons: producer tooling needs camera-heavy flows, biometrics, push, and offline-first behavior that webview wrappers handle awkwardly; UX feels web-y, which producers will notice. Rejected.
- **Progressive Web App only** — pros: zero new infrastructure, ships from `agency-next`; cons: iOS PWA push and background sync remain second-class; no App Store presence, which producers expect; biometric and camera UX are weaker. Considered as a fallback if mobile investment ever stalls, not as the primary path.

### Repo layout alternatives

- **Add mobile as `apps/agencyheight-mobile` inside the [[services/agency-next]] monorepo** — pros: atomic cross-app PRs, free package reuse, single CI convention; cons: (1) bundler-toolchain friction — Next.js uses Turbopack/Webpack; React Native uses Metro, which needs careful `watchFolders` / `nodeModulesPaths` / symlink handling in a pnpm workspace; (2) the "free reuse" is overstated — `@agencyheight/ui` (shadcn + Radix), `tailwind-config`, and `analytics` (Datadog RUM) are web-only and would force a parallel `mobile-ui` package; (3) auth model differs (`localStorage` + `BroadcastChannel` on web vs. Keychain/Keystore on mobile) — the `auth` package isn't drop-in shareable; (4) CI complexity — EAS Build and Vercel/Next would have to coexist; mobile changes could block web PRs and vice versa; (5) onboarding cost — mobile devs land in a 20+ package Next.js monorepo that's mostly irrelevant to them; (6) agency-next is hot (hundreds of commits/quarter); coupling greenfield mobile velocity to that cadence slows both. Rejected.
- **Standalone repo with a Git submodule pointing at agency-next** — pros: code visibility into web; cons: submodules are notoriously hard to work with, double the clone cost, no real reuse benefit because the web code isn't directly importable into RN anyway. Rejected.
- **Standalone repo, copy a small audited subset for v0, extract to a published `@agencyheight/shared` package post-POC** — pros: fast POC, clean Metro toolchain, EAS Build owns the pipeline, mobile team has its own merge cadence, matches org polyrepo convention, reuse cost is bounded and deferrable; cons: 30–40% of code-reuse upside is deferred until the shared package is extracted, and there's a copy-drift window during Phase 1. **Selected.**

## Consequences

**Easier:**
- One codebase for iOS + Android, written in TypeScript that the existing AgencyHeight team can review and own.
- Logic reuse with `agencyheight-fe` — API client, domain types, validation, feature-flag client — drops directly in.
- OTA updates via EAS Update mean producer-facing bug fixes ship in hours.
- Expo SDK covers the producer-tooling native surface (camera, biometrics, push, secure storage, file system) without writing custom native modules.
- Hiring stays inside the React/TS pool we already recruit from.

**Harder:**
- Pure-native performance ceiling — fine for our workflows, but heavy graphics or real-time video processing would force `expo prebuild` and custom native code. Not on the v1 roadmap.
- Expo managed workflow constrains some native customization; if we ever need a niche native library not supported by Expo SDK or community modules, we eject via `expo prebuild`.
- Mobile-specific concerns we now own: App Store / Play Store review cycles, signing certificates, provisioning profiles, push notification certs, store listing assets, privacy manifests.
- We need a mobile-aware QA discipline — device matrix, OS version coverage, accessibility on touch surfaces. Likely a follow-up in [[services/qa-automation]].

**Follow-up work:**
- Scaffold the standalone repo: Expo + TS + Expo Router, Biome (mirror `agency-next/biome.json`), `tsconfig` matching `agency-next/tsconfig.base.json` strict mode.
- Phase-1 copy from `agency-next/packages/` into the mobile repo: `types`, `regex`, `state` (Zustand stores), `api` (the fetch-based client — RN-safe as-is), `config`; copy `utils` minus the `storage` helper (replace with an Expo SecureStore wrapper).
- Re-author design tokens from `agency-next/packages/tailwind-config` into `tailwind.config.ts` for Nativewind so brand stays consistent.
- Stand up EAS Build + EAS Update; wire GitHub Actions for PR checks (lint + typecheck + test).
- Define the offline-sync contract for the quote flow with the [[services/agencyheight-platform]] team.
- Add `agencyheight-mobile` to the services catalog once v0 is on TestFlight / internal Android track.
- Phase-2 trigger: when shared surface stabilizes and mobile is in production, extract `@agencyheight/shared` as a published private package consumed by both repos.
- Wire Sentry RN, a feature-flag provider, and analytics — pick consistent vendors with the web client where possible (note: Datadog RUM has no RN SDK; use Sentry Performance or another RN-native APM for mobile).

**Blast radius if wrong:** medium. The TS/React investment carries over even if we later split to native — UI rewrites would be the cost, not domain logic. `expo prebuild` provides a one-way exit to bare RN without rewriting from scratch. The two scenarios that would force a re-evaluation: (a) the app evolves into a media-heavy or AR product, or (b) Expo's roadmap diverges from our needs. Both are unlikely in the producer-tooling lane.

## References

- Repo: `github.com/renegade-org/agencyheight-mobile`
- Linked services: [[services/agencyheight-platform]], [[services/agency-next]]
- Related ADRs: [[adrs/adr-001-adopt-obsidian-vault]]
- Web conventions to mirror: `agency-next/CLAUDE.md`, `agency-next/QA_SELECTORS.md`, `agency-next/biome.json`, `agency-next/tsconfig.base.json`
- RN-safe packages to copy from agency-next (Phase 1): `packages/types`, `packages/regex`, `packages/state`, `packages/api`, `packages/config`; `packages/utils` minus `storage.ts`
- Web-only packages to skip: `packages/ui` (shadcn + Radix), `packages/analytics` (Datadog RUM has no RN SDK), `packages/tailwind-config` (re-author tokens for Nativewind)
- External: Expo docs (https://docs.expo.dev), EAS Build/Update, Expo Router, TanStack Query, Nativewind, Sentry React Native SDK
