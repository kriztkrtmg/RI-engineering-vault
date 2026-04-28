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
status: active
last_reviewed: 2026-04-28
tags: [service, "service/terraform", "status/active"]
---

# terraform

## What it does

Centralized Terraform modules and per-service environment configurations for all Renegade Insurance microservices on AWS ECS Fargate. Reusable, service-agnostic modules live in `modules/`; each service has staging + production folders under `services/<name>/` referencing those modules.

## Stack

- **Terraform**: >= 1.5
- **AWS provider**: hashicorp/aws ~> 5.0 (locked at 5.100.0 in all `.terraform.lock.hcl` files)
- **State backend**: S3 (versioned, KMS-encrypted) with native `use_lockfile = true` — no DynamoDB lock table
- **Region**: us-east-1 / account `108362741642`

## Architecture

- **Layout**:
  - `modules/` — `ecs-fargate` (task + service + autoscaling), `alb-target` (target group + listener rule), `ecr` (repo + lifecycle policy), `security-groups` (ECS task SG)
  - `services/<name>/{staging,production}/` — each with `main.tf` + `terraform.tfvars`. Checked in: `athena`, `oracle`
  - `bootstrap/` — one-time per AWS account: S3 state bucket, GitHub Actions OIDC IAM role, IAM policies for ECR push / ECS deploy / ELB describe
  - `scripts/` — `tf.sh`, `discover-aws.sh`, `setup-github-oidc.sh`, `setup-ssm-secrets.sh`, `diagnose-alb.sh` (see flags below)
- **Shared infra** (referenced by tfvars, not managed here): VPC + subnets, ECS cluster (`staging-api-hn`), ALB + listener, ElastiCache Redis, DocumentDB/MongoDB, Auth0 tenant
- **ALB listener priorities** (must be unique per listener): Analytics 4, Petal 5, CRM 6, Athena 8, Oracle 8
- **Subnet/AZ alignment**: ECS tasks must land in subnets whose AZ matches the ALB; copy the `data "aws_lb"` + `data "aws_subnet"` + `locals { ecs_subnet_ids }` block from `services/athena/staging/main.tf`
- **SSM convention**: `/<service>-<env>/<param>` — task execution role auto-grants `ssm:GetParameter` scoped to that prefix

## Dependencies

- **Upstream**: AWS account `108362741642`, GitHub Actions OIDC, AWS SSO for local apply
- **Downstream**: every Renegade service deployed via Fargate (see Related)
- **Datastores**: S3 state buckets (see Naming flag below)
- **External**: AWS, GitHub Actions, ACM (HTTPS certs)

## Operational

```bash
cd services/<service>/<env>
../../../scripts/tf.sh init
../../../scripts/tf.sh plan
../../../scripts/tf.sh apply
```

`tf.sh` injects temp credentials from `aws configure export-credentials` and gates `destroy`/`rollback` with confirmation prompts (extra gate for production).

Force a new ECS deployment after image push:
```bash
aws ecs update-service --cluster staging-api-hn --service <svc>-staging-service --force-new-deployment
```

## Security

- **Auth model**: GitHub Actions OIDC role (no long-lived AWS keys in CI); local apply via `aws sso login`
- **State**: S3 backend, KMS-encrypted, versioned, `use_lockfile = true`. Never commit `.tfstate` or secret-containing `.tfvars`
- **Secrets**: SSM Parameter Store SecureString (KMS); wired via `ssm_secrets` list in tfvars

## Local development

```bash
aws sso login
cd bootstrap && terraform init && terraform apply \
  -var="aws_account_id=108362741642" \
  -var='github_repo_list=[{"org":"renegade-org","repo":"athena"},{"org":"renegade-org","repo":"terraform"}]'

# Add a new service
mkdir -p services/<service>/{staging,production}
# Copy main.tf + tfvars from athena; change name_prefix, ECR repo, ALB priority, env vars
./scripts/setup-ssm-secrets.sh --env staging --from-env .env
cd services/<service>/staging && ../../../scripts/tf.sh init && ../../../scripts/tf.sh plan && ../../../scripts/tf.sh apply
```

## Velocity

~4 commits in the past 6 months. Low, but expected for an IaC repo that changes only when new services onboard or shared infra changes.

## Open questions / flags

- **ALB priority collision**: both `athena` and `oracle` are configured at priority 8 — one of these is likely a documentation error. Verify with `aws elbv2 describe-rules --listener-arn <arn>` before any new service onboards.
- **State bucket naming inconsistency**: `bootstrap/` creates `renegade-tfstate-<account-id>`, but service backends use `<service>-tfstate-<account-id>` (e.g., `athena-tfstate-108362741642`). Needs a documented convention; onboarding docs currently say to copy from athena.
- **`scripts/diagnose-alb.sh`**: present in the repo, not documented anywhere — needs a README entry or removal.
- **`copy` variants in `scripts/`**: `tf copy.sh`, `discover-aws copy.sh`, `setup-ssm-secrets copy.sh`, `README copy.md` are stale duplicates — should be deleted.
- Owner / primary maintainer not identified
- CI apply pipeline not confirmed (README documents local `tf.sh` only)
- Approval gates for production applies not defined

## Related

Repo currently houses Terraform configs for (everything else is targeted but not yet checked in):

- [[services/athena]] (checked in)
- [[services/oracle]] (checked in)
- [[services/agency-next]]
- [[services/prism-next]]
- [[services/agencyheight-platform]]
- [[services/cosmos]]
- [[services/precis]]
- [[services/sage-precis]]
- [[services/prism]]
- [[services/aria]]
- [[services/kaleidoscope]]
- [[services/renegade-synergy]]
