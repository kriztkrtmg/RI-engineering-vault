---
name: <service-name>
owner: <team>
tier: 2  # 1 = critical, 2 = important, 3 = best-effort
repo: https://github.com/renegade-org/<repo>
oncall: <pagerduty-rotation>
slack_channel: "#<channel>"
dashboards: []  # e.g., ["https://grafana.../d/abc"]
runbooks: []    # e.g., ["[[runbooks/your-runbook]]"]
language: <java|go|python|typescript|apex>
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
