---
name: terraform
owner: renegade-system
tier: 1
repo: https://github.com/renegade-org/terraform
oncall: ""
teams_channel: ""
dashboards: []
runbooks: []
language: hcl
status: stub
last_reviewed: 2026-04-28
tags: [service, "service/terraform", "status/stub"]
---

# terraform

## What it does

Centralized Terraform modules and per-service environment configurations for all Renegade microservices on AWS ECS Fargate. Reusable, service-agnostic modules live in `modules/`; each service has staging + production folders under `services/<name>/` referencing those modules.

## Architecture

- **Layout**:
  - `modules/` — `ecs-fargate` (task + service + autoscaling), `alb-target` (target group + listener rule), `ecr` (repo + lifecycle policy), `security-groups` (ECS task SG)
  - `services/<name>/{staging,production}/` — each with `main.tf` + `terraform.tfvars`. Currently checked in: `athena`, `oracle`
  - `bootstrap/` — one-time per AWS account: S3 state bucket (versioned, KMS-encrypted), GitHub Actions OIDC IAM role (shared across listed repos), IAM policies for ECR push / ECS deploy / ELB describe
  - `scripts/` — `tf.sh` (credential injection wrapper, safe `destroy`/`rollback`), `discover-aws.sh` (auto-generates tfvars from real AWS resources), `setup-github-oidc.sh`, `setup-ssm-secrets.sh`
- **Shared infra** (managed outside this repo, referenced by tfvars): VPC + subnets, ECS cluster (`staging-api-hn`), ALB + listener, ElastiCache Redis, DocumentDB/MongoDB, Auth0 tenant
- **ALB listener priorities** (must be unique per service): Analytics 4, Petal 5, CRM 6, Athena 8, Oracle 8 (verify before adding new services with `aws elbv2 describe-rules`)
- **Subnet/AZ alignment**: ECS tasks must be placed in subnets whose AZ is enabled on the ALB — service configs filter subnets via `data "aws_lb"` + `data "aws_subnet"` blocks (copy from athena's `main.tf`)
- **SSM convention**: `/<service-name>-<environment>/<parameter-name>` — task execution role auto-grants `ssm:GetParameter` scoped to `/<service>-<env>/*`

## Dependencies

- **Upstream**: AWS account `108362741642` (us-east-1), GitHub Actions OIDC, AWS SSO sessions for local apply
- **Downstream**: every Renegade service deployed via Fargate (see Related)
- **Datastores**: S3 (`bootstrap/`-managed bucket for `.tfstate`); state locking via S3+DynamoDB (verify lock table)
- **External**: AWS, GitHub Actions, ACM (for HTTPS listener certs)

## Operational

- **Deploy a service**:
  ```bash
  cd services/<service>/<env>
  ../../../scripts/tf.sh init
  ../../../scripts/tf.sh plan
  ../../../scripts/tf.sh apply
  ```
  `tf.sh` exports temp credentials from `aws configure export-credentials` and gates `destroy`/`rollback` with confirmation prompts (extra gate for production).
- **Force a new ECS deployment** after image push: `aws ecs update-service --cluster staging-api-hn --service <svc>-staging-service --force-new-deployment`
- **Provider versions**: pinned via `.terraform.lock.hcl` (committed)
- **Scaling/SLOs**: N/A (infra repo)
- **Known issues**: TBD

## Security

- **Auth model**: GitHub Actions OIDC role (no long-lived AWS keys in CI); local apply via AWS SSO (`aws sso login`)
- **State**: S3 backend, KMS-encrypted, versioned. Never commit `.tfstate` or `.tfvars` containing secrets
- **Secrets approach**: SSM Parameter Store SecureString (KMS-encrypted) — never embedded in code, Docker images, or Terraform state. Wired via `ssm_secrets` list in tfvars; `setup-ssm-secrets.sh` bootstraps from `.env` files

## Local development

```bash
# First time setup
aws sso login
cd bootstrap && terraform init && terraform apply \
  -var="aws_account_id=108362741642" \
  -var="github_org=renegade-org" \
  -var="github_repos=[\"athena\",\"terraform\",\"<your-repo>\"]"

# Add a new service (per README, condensed)
mkdir -p services/<service>/staging services/<service>/production
# Copy main.tf + tfvars from athena, change name_prefix, ECR repo, ALB priority, env vars, etc.
# Set up SSM secrets:
./scripts/setup-ssm-secrets.sh --env staging --from-env .env
# Deploy:
cd services/<service>/staging
../../../scripts/tf.sh init && ../../../scripts/tf.sh plan && ../../../scripts/tf.sh apply

# Auto-discover AWS infra and generate tfvars
./scripts/discover-aws.sh --profile <profile> --region us-east-1
```

## Recent incidents

(none recorded — link [[incidents/YYYY-MM-DD-short]] here as they occur)

## Open questions

- Owner / primary maintainer
- State-lock backend — S3 versioning is in place; confirm DynamoDB lock table
- Multi-account / multi-env strategy beyond `staging-api-hn` cluster
- CI apply pipeline (currently README documents local `tf.sh` workflow + GitHub OIDC role — confirm whether `terraform apply` also runs from CI on merge)
- Approval gates for production applies
- Onboarded service list — repo currently has only `athena/` and `oracle/` checked in; everything else listed in Related still needs a config

## Related

Repo currently houses Terraform configs for these services (everything else in this list is targeted but not yet onboarded — confirm and add):

- [[services/athena]] (checked in)
- [[services/oracle]] (checked in)
- [[services/agencyheight-platform]]
- [[services/cosmos]]
- [[services/precis]]
- [[services/sage-precis]]
- [[services/prism]]
- [[services/prism-next]]
- [[services/aria]]
- [[services/kaleidoscope]]
- [[services/renegade-synergy]]
