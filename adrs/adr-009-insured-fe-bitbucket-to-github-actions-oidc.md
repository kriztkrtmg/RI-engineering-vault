---
title: ADR-008 Migrate insured-fe CI/CD from Bitbucket Pipelines to GitHub Actions with AWS OIDC
status: accepted
date: 2026-05-05
deciders: aman
supersedes: 
superseded_by: 
tags: [adr, ci-cd, aws, security, insured-fe]
---

# ADR-008: Migrate insured-fe CI/CD from Bitbucket Pipelines to GitHub Actions with AWS OIDC

## Context

`insured-fe` lived in two places: source on GitHub (`renegade-org/insured-fe`) and CI on Bitbucket Pipelines via `bitbucket-pipelines.yml`. The pipeline built the `factfinder` Docker image, pushed it to ECR, and updated three ECS services (QA / UAT / Production) using long-lived IAM access keys stored as Bitbucket repository variables.

Forces in play:

- **Dual-hosting friction.** Engineers reviewed code on GitHub but had to leave the platform to debug CI failures, manage pipeline variables, or trigger manual deploys. PRs and CI runs lived on different surfaces.
- **Long-lived AWS credentials.** `PROD_RI_AWS_ACCESS_KEY_ID` / `PROD_RI_AWS_SECRET_ACCESS_KEY` were static keys with broad scope. Rotation was manual; revocation in an incident would require coordinated edits across Bitbucket, AWS, and any other consumer of those keys.
- **Diverging team practice.** Sibling repos (`phoenix`, `project-phoenix`) had already moved to GitHub Actions with OIDC. Maintaining two CI patterns across the org makes shared tooling, knowledge transfer, and incident response harder.
- **Bitbucket pipeline ergonomics were poor.** The existing YAML duplicated 50+ lines of AWS CLI plumbing per environment (jq surgery on task definitions, manual `register-task-definition` + `update-service` + `wait services-stable`). GitHub-published actions (`aws-actions/amazon-ecs-render-task-definition`, `aws-actions/amazon-ecs-deploy-task-definition`) collapse that into 4 declarative steps.

## Decision

Replace `bitbucket-pipelines.yml` with three GitHub Actions workflows under `.github/workflows/`, authenticated via **GitHub OIDC → AWS IAM role assumption** (no long-lived credentials in GitHub).

- `pr-check.yml` — builds the `factfinder` Docker target on PRs that touch `Dockerfile` / `package*.json` (path-filtered to skip the 95% of PRs that don't change build inputs).
- `deploy-qa.yml` — push to `qa` auto-builds + pushes to `insured-fe-nonprod` ECR + deploys to QA ECS. Manual `workflow_dispatch` available as rollback escape hatch.
- `deploy-main.yml` — push to `main` auto-deploys to UAT (ECR `insured-fe-uat`). Production runs only via manual `workflow_dispatch` with `target=Production` (ECR `insured-fe-prod`).

Per-environment AWS resource names (cluster, service, task definition, container, host) are stored as GitHub Actions **repo variables** so workflow files don't need editing when AWS resources are renamed. Single GitHub repo **secret** `AWS_ROLE_ARN` points at the IAM role.

Bootstrap is parameterized: `scripts/setup-github-oidc.sh` creates the IAM OIDC provider, role, trust policy, and ECR/ECS push policies; `scripts/setup-github-vars.sh` writes the 15 per-env repo variables (auto-discovering container names from the live task definitions).

This pattern is the template for future repo migrations off Bitbucket.

## Alternatives considered

- **Stay on Bitbucket, just rotate to short-lived keys.** Bitbucket has its own OIDC support against AWS now, so technically the long-lived-key problem is solvable without changing CI host. **Rejected.** Doesn't address dual-hosting friction, doesn't align with sibling repos, and leaves us maintaining a second CI dialect for no upside.
- **Use GitHub Actions but keep static AWS keys as GitHub secrets.** Faster migration — copy `PROD_RI_AWS_ACCESS_KEY_ID` into GitHub Secrets and call it done. **Rejected.** Reproduces the long-lived-credential blast radius on a new platform; loses the single biggest security win of the migration. The OIDC setup is a one-time ~10-minute script run.
- **Single ECR repo with env-prefixed tags.** Simpler IAM policy (one repo ARN), simpler workflow (one `ECR_REPOSITORY` env var). **Rejected.** AWS account `120058716796` already had `insured-fe-nonprod` and `insured-fe-prod` repos in use; consolidating would have meant deleting/migrating prod images. Created `insured-fe-uat` to complete the per-env split rather than fight the existing layout.
- **Auto-deploy QA only, keep UAT manual.** Mirrors the original Bitbucket flow exactly. **Rejected.** Auto-deploy on push to `main` matches the rest of the org's pattern (Phoenix), provides faster feedback to engineers, and the manual `workflow_dispatch` escape hatch covers rollback / retry without requiring a code change.
- **Mutable ECR tags with `:qa-latest` / `:latest` moving pointers.** Convenient for humans browsing ECR. **Rejected after discovery.** ECR repos were configured `imageTagMutability=IMMUTABLE`; the moving-tag push failed. Dropped the moving tags rather than weakening the immutability guarantee — the deploy step uses the unique `<env>-<run>.<sha>` tag anyway, and `aws ecr describe-images` sorted by `imagePushedAt` covers the "what's the latest" use case.

## Consequences

**Easier:**

- One platform for code review and CI. PR check status and deploy logs are inline on the GitHub PR.
- No long-lived AWS keys in any system. Credential rotation reduces to "rotate the IAM role's trust policy if the GitHub org changes" — almost never.
- Per-repo OIDC trust policy (`StringLike sub: repo:renegade-org/insured-fe:*`) means a leaked role assumption from any other repo is impossible by construction.
- Adding a new environment is a `vars.*` change + ECS resources, not a workflow rewrite.
- Aligned with `phoenix` / `project-phoenix` — same patterns transfer between repos.

**Harder:**

- Initial setup requires AWS account access to create the OIDC provider and IAM role. Mitigated by `scripts/setup-github-oidc.sh` being idempotent and re-runnable.
- Default branch quirk surfaced: `workflow_dispatch` only registers if the workflow file exists on the repo's **default branch**. Insured-fe's default was a stale feature branch — had to be flagged for repo owner to change to `qa` or `main`.
- ECR tag immutability constraint (above) had to be discovered and worked around.
- Bitbucket-style `Merged in X (pull request #N)` commit messages from the previous host now sit alongside conventional `feat: / fix:` style commits — minor inconsistency in `git log`.

**Follow-up work:**

- Delete `bitbucket-pipelines.yml` and disable Bitbucket pipelines once 1–2 successful end-to-end deploys have run on each environment.
- Resolve the repo's GitHub default branch (currently `VRNA/8511-create-tasks-page` — almost certainly stale). Fixing this restores the manual `workflow_dispatch` button in the Actions UI.
- Optional: add a real application health endpoint (`/api/health`) and reintroduce a post-deploy smoke check. Initial implementation probed `/`, which is too weak a signal for a Next.js app — closed in PR #2.
- Apply this pattern to remaining Bitbucket-hosted Renegade repos as they migrate.

**Blast radius if wrong:** medium. Production is gated behind manual `workflow_dispatch` + GitHub `Production` Environment, so an automated mistake can't push bad code to prod. QA / UAT auto-deploy could push a broken image; ECS `wait-for-service-stability` + ALB target-group health checks catch container-startup failures and roll back at the ECS layer. Worst case: reactivate `bitbucket-pipelines.yml` (still on disk during the transition) and push to a Bitbucket-tracked branch to roll back to the old pipeline.

## References

- [[services/insured-fe]] — service note describing the deployed system
- Repo: `renegade-org/insured-fe`
  - `.github/workflows/{pr-check,deploy-qa,deploy-main}.yml`
  - `scripts/setup-github-oidc.sh`, `scripts/setup-github-vars.sh`
- Pattern source:
  - [[services/phoenix]] / [[services/project-phoenix]] — earlier adopters of the same OIDC pattern
- External:
  - [GitHub Actions — Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
  - [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials)
  - [`aws-actions/amazon-ecs-deploy-task-definition`](https://github.com/aws-actions/amazon-ecs-deploy-task-definition)
  - [AWS — IAM roles for GitHub Actions OIDC](https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/)
