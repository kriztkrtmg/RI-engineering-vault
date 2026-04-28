---
name: <service-name>
owner: renegade-system  # team or service-account that owns this service
tier: 2                  # 1 = critical, 2 = important, 3 = best-effort
repo: https://github.com/renegade-org/<repo>
oncall: ""               # PagerDuty rotation name once SRE practice forms; "" if none
teams_channel: ""        # Microsoft Teams channel for the service (e.g., "Eng - Athena")
dashboards: []           # URLs to Grafana / CloudWatch / Datadog dashboards
runbooks: []             # e.g., ["[[runbooks/your-runbook]]"]
language: <java|go|python|typescript|apex|hcl>
status: active           # active | stub | deprecated | greenfield
last_reviewed: <% tp.date.now("YYYY-MM-DD") %>
tags: [service, "service/<name>"]
---

# <service-name>

## What it does

One paragraph. Plain English. What would you tell a new hire?

## Architecture

Inputs → core responsibilities → outputs. Link diagrams in `excalidraw/`.

## Dependencies

- **Upstream** (we call these): services/upstream-name (replace with `[[services/upstream-name]]` once filled in)
- **Downstream** (these call us): services/downstream-name
- **Datastores**: Postgres `<db>`, Mongo `<db>`, Redis, etc.
- **External**: third-party APIs, vendor services

## Operational

- **Deploy**: how, by whom, frequency
- **Scaling**: autoscale rules, known bottlenecks
- **SLOs**: availability, latency targets
- **Known issues**: open Linear tickets, recurring pain

## Security

- Auth model
- PII / sensitive data handled
- Threat-model link

## Recent incidents

(none yet — link `[[incidents/YYYY-MM-DD-short-title]]` here as they occur)
