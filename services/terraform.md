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

> **Stub** — owning team needs to fill this in. See [[00-rollout/team-todos]].

Centralized Terraform modules and per-service environment configurations for all Renegade microservices on AWS ECS Fargate. Reusable modules: `ecs-fargate`, `alb-target`, `ecr`, `security-groups`. Per-service configs under `services/<name>/`.

(Full conventions in `~/projects/github/terraform/CLAUDE.md`.)

## Open questions

- Owner / primary maintainer
- State backend (S3 + DynamoDB lock?)
- Multi-account / multi-env layout
- Apply pipeline (CI? manual? approvals?)
- Secrets-management approach

## Related

Deploys these services (partial list — extend as services are onboarded):

- [[services/athena]]
- [[services/oracle]]
- [[services/cosmos]]
- [[services/agencyheight-platform]]
- [[services/precis]]
- [[services/sage-precis]]
- [[services/prism]]
- [[services/prism-next]]
- [[services/aria]]
- [[services/kaleidoscope]]
- [[services/renegade-synergy]]
