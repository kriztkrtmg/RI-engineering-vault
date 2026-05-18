---
title: ADR-011 Glassview analytics service
status: proposed
date: 2026-05-18
deciders: parakram
supersedes:
superseded_by:
tags: [adr, analytics, glassview, go, redis-streams, mixpanel, gdpr, pii]
---

# ADR-011: Glassview analytics service

## 1. Context

AgencyHeight and other Renegade products need a durable, first-party analytics ingestion layer. Calling Mixpanel (or any analytics vendor) directly from application code creates five compounding problems:

1. **Vendor lock-in at the call site.** Swapping or adding a vendor requires touching every service that emits events.
2. **PII leakage.** Raw event properties pass through the application directly to a third-party endpoint with no interception point for redaction.
3. **No schema governance.** Event shapes drift silently across teams and platforms; there is no canonical definition of what a `quote_started` event looks like.
4. **Reliability coupling.** A Mixpanel outage or rate-limit causes synchronous failures or lost events in the calling service.
5. **No GDPR deletion path.** There is no centralised way to propagate a right-to-erasure request to analytics vendors.

This ADR specifies **glassview** — a purpose-built analytics ingestion microservice that decouples producers from vendors, enforces schema contracts, redacts PII, and provides a durable write-ahead queue via Redis Streams.

### Why Go, not Spring Boot

The original draft of this design proposed Spring Boot (Java) consistent with the new-service default in [[services/agencyheight-platform]]. That choice was revisited because the service profile is a poor fit for the JVM:

- **Pure I/O workload.** Glassview does HTTP ingestion, Redis Streams read/write, PostgreSQL schema lookups, and outbound HTTP to Mixpanel. There is almost no in-process computation. The JVM's compilation and object-model overhead does not pay off.
- **Memory cost.** A Spring Boot service at rest consumes 200–400 MB. An equivalent Go binary consumes 30–50 MB. On ECS Fargate (256 vCPU / 512 MB task) this is the difference between fitting two tasks per dollar-unit of compute versus one.
- **Cold-start latency.** JVM cold start is 5–15 seconds. Go cold start is under 1 second. Glassview will scale out under burst load (product launches, marketing campaigns); slow scale-out means dropped events during the ramp window.
- **Deploy artifact size.** A distroless Go image is ~20 MB. A Spring Boot fat JAR image is 200–400 MB.
- **Portfolio convention.** Renegade already operates Go services — [[services/athena]] (Go 1.24, Gin v1.11) and [[services/oracle]] (Go 1.24, Chi v5). Toolchain, CI patterns, and operational knowledge already exist.

The agencyheight-platform-side integration (`RenegadeAnalyticsAdapter`) remains Java. The wire protocol is HTTP + JSON — language-agnostic. The Java code does not change; only the server receiving its calls is now glassview running Go.

## 2. Service responsibilities

| Responsibility | In scope |
|---|---|
| Accept event track calls from authenticated consumers | Yes |
| Accept identify / group calls | Yes |
| Validate incoming events against per-consumer track plans (JSON Schema) | Yes |
| Redact PII fields before they leave the service | Yes |
| Enqueue events to Redis Streams for durability | Yes |
| Drain Redis Streams and forward batches to Mixpanel | Yes |
| Store and serve per-consumer track plan schemas | Yes |
| Honour GDPR deletion requests (propagate to Mixpanel, soft-delete local records) | Yes |
| Store raw event data long-term | No — that is a data-warehouse concern |
| Build dashboards or aggregations | No |
| Replace agencyheight-platform CRM or billing logic | No |
| Replace Mixpanel's query/exploration UI | No |

## 3. Public API

All endpoints are versioned under `/v1`. Authentication is via API key (`X-Consumer-Key` header) for consumer-facing ingestion endpoints and Auth0 JWT bearer for admin endpoints. Detailed request/response shapes are served at `GET /v1/openapi.json`.

### 3.1 Ingestion

```
POST /v1/track
POST /v1/identify
POST /v1/groups
```

`POST /v1/track` accepts a batch of up to 1,000 events. If the consumer has a track plan registered, each event is validated against the plan's JSON Schema for that event name. Unknown event names are allowed by default (configurable per consumer). Validated events are PII-redacted and enqueued to Redis Streams. The endpoint returns 202 Accepted immediately; it never blocks on vendor delivery.

Request shape:

```json
{
  "batch": [
    {
      "event":       "quote_started",
      "distinctId":  "agent-uuid-here",
      "timestamp":   "2026-05-18T14:32:00Z",
      "properties": {
        "lineOfBusiness": "commercial_auto",
        "premiumEstimate": 4200.00,
        "planTier": "PREMIUM"
      }
    }
  ]
}
```

Response (202):

```json
{
  "accepted": 1,
  "rejected": 0,
  "errors":   []
}
```

Partial batch validation failures return 207 Multi-Status with per-event error detail.

### 3.2 Schema / track plan

```
GET    /v1/track-plan/{consumerKey}
PUT    /v1/track-plan/{consumerKey}          (admin JWT)
DELETE /v1/track-plan/{consumerKey}/event/{eventName}   (admin JWT)
```

`GET /v1/track-plan/{consumerKey}` is publicly readable so JS, Apex, and mobile SDKs can codegen types from it regardless of server language.

### 3.3 Consumer management

```
POST   /v1/consumers              (admin JWT)
GET    /v1/consumers              (admin JWT)
DELETE /v1/consumers/{key}        (admin JWT)
```

### 3.4 GDPR deletion

```
DELETE /v1/users/{distinctId}
```

Soft-deletes local identity records and propagates a deletion request to Mixpanel's People Deletion API. Idempotent — repeated calls for the same `distinctId` are safe and return the original deletion ID.

### 3.5 Health

```
GET /v1/health
```

Returns 200 with component status for Postgres, Redis, and the Mixpanel reachability cache. Used as the ECS ALB target group health check.

### 3.6 Error shape

All errors use a consistent envelope regardless of status code:

```json
{
  "error": {
    "code":    "SCHEMA_VALIDATION_FAILED",
    "message": "Event 'quote_started' failed schema validation",
    "detail":  [
      { "field": "properties.premiumEstimate", "issue": "expected number, got string" }
    ]
  }
}
```

### 3.7 Rate limiting

Per-consumer rate limits are enforced at the `POST /v1/track` and `POST /v1/identify` layer. Default: 1,000 events/minute per consumer API key. Exceeding the limit returns 429 with a `Retry-After` header.

## 4. Internal architecture

### 4.1 Go module and package layout

Module path: `github.com/renegade-org/glassview`

```
glassview/
  cmd/
    server/main.go         -- HTTP service entry point
    drainworker/main.go    -- Redis Streams drain process entry point
  internal/
    ingest/                -- HTTP handlers, validation, rate limiting
    schema/                -- track plan storage + JSON Schema validation
    redaction/             -- PiiRedactor
    vendor/
      vendor.go            -- Client interface
      mixpanel/            -- Mixpanel HTTP client
    consumer/              -- consumer registry, api key auth
    identity/              -- /v1/identify, /v1/groups handlers
    deletion/              -- /v1/users/{id} GDPR delete
    queue/
      queue.go             -- Producer/Consumer interfaces
      redis/               -- Redis Streams adapter (XADD ingest, XREADGROUP drain)
      stub/                -- in-memory queue for local/test
    httpserver/            -- middleware, router wiring
    config/                -- env-var driven config loader
    observability/         -- slog setup, Prometheus metrics
  pkg/
    analyticsapi/          -- exported DTOs (for client codegen)
  migrations/              -- goose-managed SQL migrations
  Dockerfile
  Makefile
  docker-compose.yml
  go.mod
  README.md
```

### 4.2 Library choices

Every library is chosen for minimal surface area and long-term maintenance stability. No DI container, no ORM, no framework magic.

| Library | Import path | Replaces (Java analog) | Rationale |
|---|---|---|---|
| chi | `github.com/go-chi/chi/v5` | Spring MVC | Idiomatic net/http-compatible router, ~1500 LOC. Matches [[services/oracle]] |
| pgx | `github.com/jackc/pgx/v5` + `pgxpool` | Spring Data JPA / HikariCP | Native Postgres driver, connection pooling |
| go-redis | `github.com/redis/go-redis/v9` | Spring Data Redis | Official client with native Streams (XADD, XREADGROUP, XACK) |
| goose | `github.com/pressly/goose/v3` | Flyway | SQL-only migrations |
| jwt | `github.com/golang-jwt/jwt/v5` | spring-security-oauth2 | JWT parsing for admin auth |
| jwx | `github.com/lestrrat-go/jwx/v2/jwk` | spring-security-oauth2 JWKS | JWKS fetch + cache for Auth0 |
| jsonschema | `github.com/santhosh-tekuri/jsonschema/v5` | (no Java equiv) | Draft 2020-12 compliant, used for track plan validation |
| prometheus | `github.com/prometheus/client_golang/prometheus` | Micrometer | Prometheus metrics on port 9090 |
| uuid | `github.com/google/uuid` | java.util.UUID | RFC 4122 UUID generation |
| slog | `log/slog` (stdlib, Go 1.21+) | logback | Structured JSON logging |
| env | `github.com/caarlos0/env/v10` | @ConfigurationProperties | Env-var binding to config struct |
| testify | `github.com/stretchr/testify` | AssertJ + Mockito | Assertions and mock helpers |
| testcontainers-go | `github.com/testcontainers/testcontainers-go` | Testcontainers (Java) | Postgres + Redis containers for integration tests |
| gock | `github.com/h2non/gock` | WireMock | HTTP mocking for Mixpanel adapter tests |

### 4.3 Key interfaces

Small, focused interfaces. Callers accept interfaces; constructors return concrete structs.

```go
// internal/vendor/vendor.go
type Client interface {
    SendBatch(ctx context.Context, events []Event, projectToken string) error
    Identify(ctx context.Context, req IdentifyRequest, projectToken string) error
    QueueDeletion(ctx context.Context, userID, projectToken string) (deletionID string, err error)
}
```

```go
// internal/queue/queue.go
type Producer interface {
    Enqueue(ctx context.Context, env Envelope) error
}
type Consumer interface {
    Read(ctx context.Context, batchSize int) ([]Envelope, error)
    Ack(ctx context.Context, ids []string) error
    DeadLetter(ctx context.Context, env Envelope, reason string) error
}
```

```go
// internal/redaction/redactor.go
type Redactor struct {
    blockedKeys map[string]struct{}
}
func (r *Redactor) Redact(props map[string]any) map[string]any { /* ... */ }
```

### 4.4 Concurrency model

- **HTTP server (`cmd/server`).** chi mounts handlers on Go's `net/http`, which spawns one goroutine per request. There are no thread pools to configure. Every database and Redis call uses `pgxpool` and `go-redis`, both async-safe and non-blocking when pools are exhausted. Rate limiting is enforced via a Redis-backed token bucket before any downstream I/O.
- **Drain worker (`cmd/drainworker`).** A separate binary, not a goroutine inside the HTTP server. Runs `XREADGROUP` in a loop: read a batch of up to 500 envelopes, call `vendor.Client.SendBatch`, ACK on success, dead-letter after three consecutive failures. The loop restarts on error with exponential backoff (capped at 30s).
- **Deployment at MVP.** Both binaries live in the same ECS task definition as sidecar containers. Split into separate ECS services only when drain throughput needs independent scaling.
- **Graceful shutdown.** Both binaries install a `signal.NotifyContext` on SIGTERM. The HTTP server calls `http.Server.Shutdown(ctx)` with a 15-second deadline. The drain worker finishes the current batch ACK before exiting.

### 4.5 Configuration

Config is loaded once at startup from environment variables using `caarlos0/env/v10`. Secrets (DatabaseURL, RedisURL, API tokens) are injected by ECS as SSM Parameter Store references — never hardcoded and never in the image.

```go
// internal/config/config.go
type Config struct {
    Port         int    `env:"PORT" envDefault:"8080"`
    MetricsPort  int    `env:"METRICS_PORT" envDefault:"9090"`
    DatabaseURL  string `env:"DATABASE_URL,required"`
    RedisURL     string `env:"REDIS_URL,required"`
    Auth0JWKSURI string `env:"AUTH0_JWKS_URI"`
    Env          string `env:"APP_ENV" envDefault:"local"`
    Mixpanel     MixpanelConfig
    Ingest       IngestConfig
    Queue        QueueConfig
}
```

### 4.6 Database schema (PostgreSQL 16, goose-managed)

Four tables in the `analytics` schema:

- `consumers` — API keys (bcrypt hashed), consumer metadata, per-consumer Mixpanel project token, rate-limit overrides.
- `track_plans` — JSON Schema documents keyed by (`consumer_id`, `event_name`). `schema_json` is `jsonb`. Updated via admin API.
- `identity_records` — Maps `distinct_id` to `consumer_id`; used for GDPR deletion. Soft-deleted with `deleted_at`.
- `deletion_requests` — GDPR deletion log: `distinct_id`, `consumer_id`, `vendor_deletion_id`, `status` (PENDING / COMPLETE / FAILED).

All queries use `pgxpool` directly (no ORM). Queries enforce `deleted_at IS NULL` on soft-deleted tables.

## 5. Deployment and operations

### 5.1 ECS Fargate task sizing

| Resource | Glassview (Go) | Java equivalent | Saving |
|---|---|---|---|
| vCPU | 256 | 512 | 50% |
| Memory | 512 MB | 1024 MB | 50% |
| Approx Fargate cost/task/month | ~$9 | ~$18 | ~$9/task |

Scale policy: minimum 1, maximum 4 tasks. Scale out on CPU > 60% sustained 2min. Scale in on CPU < 20% sustained 10min.

### 5.2 Two binaries, one task (MVP)

The ECS task definition runs two containers:

- **glassview-api**: runs `/server`. Handles all HTTP ingestion. Exposed via ALB on port 8080.
- **glassview-drain**: runs `/drainworker`. Sidecar in the same task. Drains Redis Streams to Mixpanel. Not ALB-connected.

Both share the same Docker image; the `drainworker` container overrides `ENTRYPOINT`.

**Split criterion.** Drain into its own ECS service when stream length consistently > 60s at peak load while HTTP tasks are healthy, OR when Mixpanel rate limits require 3+ drain workers concurrently. Not expected at MVP scale.

### 5.3 Dockerfile

Multi-stage build targeting `gcr.io/distroless/static-debian12:nonroot`. Both binaries in one image. Final size ~20 MB.

```dockerfile
FROM golang:1.23-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/server ./cmd/server
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/drainworker ./cmd/drainworker

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/server     /server
COPY --from=build /out/drainworker /drainworker
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

### 5.4 Migrations

Goose replaces Flyway. Pre-deploy ECS task runs `goose -dir ./migrations postgres "$DATABASE_URL" up`.

### 5.5 Observability

- **Logging.** `log/slog` with JSON handler. Default INFO; `LOG_LEVEL=debug` enables DEBUG. Every line carries `request_id`, masked `consumer_key`, `env`. No PII logged — `distinct_id` and event property values never logged at INFO+.
- **Metrics.** Prometheus on port 9090 at `/metrics`. ALB does not expose this port.

| Metric | Type | Labels |
|---|---|---|
| `glassview_events_accepted_total` | Counter | consumer, event_name |
| `glassview_events_rejected_total` | Counter | consumer, reason |
| `glassview_drain_batch_duration_seconds` | Histogram | — |
| `glassview_drain_vendor_errors_total` | Counter | vendor, error_type |
| `glassview_queue_depth` | Gauge | stream |
| `glassview_schema_validation_failures_total` | Counter | consumer, event_name |

- **Health.** `GET /v1/health` probes Postgres, Redis, Mixpanel (cached 30s). Returns 503 if any component is degraded. ALB target group health check.

### 5.6 Security

- TLS terminated at ALB; internal traffic plain HTTP.
- Consumer API keys stored as bcrypt hashes. Raw key shown once on creation.
- Admin endpoints require Auth0 JWT with `analytics:admin` scope. JWKS cached via `jwx/v2/jwk`.
- ECS task role has least-privilege SSM access (no wildcards).
- Outbound HTTPS only to Mixpanel.

## 6. Client SDKs

### 6.1 Java SDK — agencyheight-platform (unchanged)

The `RenegadeAnalyticsAdapter` in agencyheight-platform is Java using Spring's `RestClient`. **It does not change.** The wire format consumed by glassview is the same HTTP + JSON contract. The fact that glassview is a Go binary is transparent to the caller.

Phase 1 in agencyheight-platform remains:

```java
public interface AnalyticsPort {
    void track(String consumerKey, List<AnalyticsEvent> events);
    void identify(String consumerKey, IdentifyRequest request);
}

@Component
@Profile("!local")
public class RenegadeAnalyticsAdapter implements AnalyticsPort { /* RestClient calls POST /v1/track */ }
```

### 6.2 Other clients

Because glassview serves the track plan schema at `GET /v1/track-plan/{consumerKey}`, all other clients (browser JS, Apex, React Native) codegen their event types from this endpoint regardless of server language. A CI job in each client repo can curl this endpoint and regenerate.

### 6.3 API spec

`pkg/analyticsapi/types.go` exports the canonical Go types matching the REST contract. The OpenAPI spec at `GET /v1/openapi.json` is generated from these types (using `swaggo/swag` or hand-authored YAML — TBD).

## 7. Schema governance

1. **New event names** are submitted as a PR to the `glassview` repo updating `migrations/` with the new schema. Admin deploys the migration; track plan store is updated via `PUT /v1/track-plan/{consumerKey}`.
2. **Schema changes are additive by default.** Removing a required field or changing a field type is a breaking change and requires a versioned event name (e.g., `quote_started_v2`).
3. **Unknown events** accepted with WARN log + metric increment unless the consumer has `strict_mode: true`, in which case unknown events return 422 in the batch error array.
4. **PII blocklist** is service-level config, not per-consumer. Adding a key takes effect on next deploy.

## 8. Migration plan

### Phase 0 — Current state
agencyheight-platform calls Mixpanel `/import` directly. Baseline metrics captured.

### Phase 1 — Glassview MVP
- `github.com/renegade-org/glassview` repo scaffolded.
- `cmd/server`: `POST /v1/track`, `POST /v1/identify`, `GET /v1/health`, `GET /v1/track-plan/{consumerKey}`, consumer API key auth middleware.
- `cmd/drainworker`: Redis Streams `XREADGROUP` loop, Mixpanel `SendBatch`, ACK + dead-letter.
- Distroless Docker image (~20 MB), ECS task definition, goose migrations.
- `RenegadeAnalyticsAdapter` + `LocalAnalyticsAdapter` wired into agencyheight-platform. Direct Mixpanel calls from agencyheight-platform removed.
- Integration tests with testcontainers-go. Mixpanel adapter tested with gock.

### Phase 2 — Track plan enforcement
Per-consumer JSON Schema validation enabled. `PUT /v1/track-plan` admin API. SDK codegen from `GET /v1/track-plan/{consumerKey}`.

### Phase 3 — GDPR deletion
`DELETE /v1/users/{distinctId}` live. `deletion_requests` table populated. Mixpanel People Deletion API wired.

### Phase 4 — Additional consumers
[[services/cosmos]], [[services/athena]], salesforce, customer-portal onboarded. Each gets its own consumer API key and optionally a track plan.

## 9. Open decisions

| # | Question | Owner | Deadline |
|---|---|---|---|
| 1 | Split drain worker into its own ECS service at MVP or wait for load signal? | Platform | Before Phase 1 deploy |
| 2 | OpenAPI spec: `swaggo/swag` codegen vs hand-authored YAML? | glassview team | Phase 1 |
| 3 | Mixpanel project token: one global vs per-consumer? Confirms Mixpanel plan tier supports. | Analytics / Mixpanel AM | Phase 1 |
| 4 | JWKS caching TTL for Auth0 key rotation: 1h default acceptable? | Security | Phase 1 |
| 5 | Rate-limit storage: Redis-backed token bucket (current design) vs in-process. | glassview team | Phase 1 |
| 6 | Strict mode per consumer: default off. Product sign-off needed. | Product | Phase 2 |
| 7 | Dead-letter alerting: PagerDuty threshold for dead-letter stream depth? | Platform / On-call | Phase 1 deploy |
| 8 | Build vs Segment/RudderStack: confirmed build per Section 1 rationale. Revisit if event volume > 50K MTU/month. | Product / Eng leads | Decided |

## 10. Effort estimate

Target: 2.5 person-weeks for Phase 1 MVP. Go velocity at Renegade is currently lower than Java velocity (fewer engineers with idiomatic Go fluency); compensated by faster iteration (sub-1s test runs, no framework cold-start). [[services/athena]] and [[services/oracle]] provide reference patterns.

| Task | Estimate |
|---|---|
| Repo scaffold: go.mod, Dockerfile, docker-compose, Makefile, CI skeleton | 0.5 days |
| `internal/config` — Config struct, Load(), env var documentation | 0.5 days |
| `internal/queue/redis` — XADD producer, XREADGROUP consumer, dead-letter | 1.5 days |
| `internal/queue/stub` — in-memory queue for tests | 0.5 days |
| `internal/redaction` — Redactor + unit tests | 0.5 days |
| `internal/consumer` — API key hashing, ConsumerStore (pgx), auth middleware | 1 day |
| `internal/ingest` — POST /v1/track handler, batch validation, rate limit middleware | 1.5 days |
| `internal/identity` — POST /v1/identify, /v1/groups | 0.5 days |
| `internal/vendor/mixpanel` — Client impl, gock-based tests | 1 day |
| `cmd/drainworker` — XREADGROUP loop, retry, backoff, graceful shutdown | 1 day |
| `cmd/server` — router wiring, health check, graceful shutdown | 0.5 days |
| `migrations/` — goose SQL files, goose pre-deploy ECS task | 0.5 days |
| `internal/observability` — slog setup, Prometheus metrics wiring | 0.5 days |
| agencyheight-platform: RenegadeAnalyticsAdapter + LocalAnalyticsAdapter | 1 day |
| Integration tests (testcontainers-go: Postgres + Redis) | 1 day |
| ECS task definition, ALB target group, SSM params, Terraform | 1 day |
| **Total** | **~12.5 days / 2.5 weeks** |
