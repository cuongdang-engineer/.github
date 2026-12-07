# cuongdang-engineer

System designs for traffic spikes, each built as runnable Spring Boot 4 services (Java 25).

Every design runs its own **dedicated services**. What all designs need (gateway, identity, API contracts, shared code) lives in **common repositories**, used the same way by every design.

## Common repositories

| # | Repository | What it gives every design | Per design |
|---|------------|----------------------------|------------|
| R1 | [spring-api-gateway](https://github.com/cuongdang-engineer/spring-api-gateway) | Routing, token check, rate limits, `X-User-Id`, `X-Correlation-Id` | One Spring profile, e.g. `flashsale` |
| R2 | [keycloak-identity-server](https://github.com/cuongdang-engineer/keycloak-identity-server) | Login and tokens for test users | One realm, e.g. `flashsale` |
| R3 | [api-contract](https://github.com/cuongdang-engineer/api-contract) | OpenAPI specs in one Swagger UI | One folder, e.g. `flashsale/` |
| R4 | [common-lib](https://github.com/cuongdang-engineer/common-lib) | Request context, response envelope, errors, log pattern | Included from source with `includeBuild` |
| R5 | [observability-stack](https://github.com/cuongdang-engineer/observability-stack) | OTel Collector, Tempo, Prometheus, Loki, Grafana for traces/metrics/logs | Services export to it over OTLP |
| R6 | [k6-load-test](https://github.com/cuongdang-engineer/k6-load-test) | k6 load test scenarios run through the gateway | One scenario folder, e.g. `flashsale/` |

## System designs

| # | Repository | Problem | Dedicated services |
|---|------------|---------|--------------------|
| D1 | [flash-sale-system-design](https://github.com/cuongdang-engineer/flash-sale-system-design) | Sell 1,000 iPhones to ~1,000,000 users at 20:00:00 without overselling | `buy-api`, `status-api`, `payment-api`, `order-worker`, `web-ui` |
| D2 | [lucky-draw-system-design](https://github.com/cuongdang-engineer/lucky-draw-system-design) | 500,000 spins/s at one moment without over-awarding prizes | Design only, no services yet |

## How a design fits together

```text
web-ui ──► spring-api-gateway ──► dedicated services of the design ──► Redis / PostgreSQL / queue
                 │                          │
      keycloak-identity-server         common-lib
api-contract: one OpenAPI spec per design, "Try it out" goes through the gateway
```

| # | Rule | Flash sale example |
|---|------|--------------------|
| A1 | Clients reach services only through the gateway | `POST /api/v1/sales/{saleId}/reservations` → gateway → `buy-api` |
| A2 | Services trust `X-User-Id` from the gateway and never check tokens themselves | `buy-api` reads `RequestContext.requireUserId()` |
| A3 | Every response uses the `{success, data \| error, correlationId, timestamp}` envelope | `{"success": false, "error": {"code": "SOLD_OUT"}}` |
| A4 | Each service does one job and scales on its own | `status-api` takes polling load away from `buy-api` |
| A5 | Each design owns its data; designs share no database | Flash sale stock lives only in its own Redis |

## Add a design

| # | Step | Where |
|---|------|-------|
| S1 | Write the specification: problem, requirements, constraints | `<design>-system-design/README.md` |
| S2 | Add a realm | `keycloak-identity-server/realms/<design>-realm.json` |
| S3 | Add a gateway profile | `spring-api-gateway/src/main/resources/application-<design>.yml` |
| S4 | Add the API contract | `api-contract/<design>/openapi.yaml` |
| S5 | Build the dedicated services on `common-lib` | `<design>-system-design/<service>/` |

## Conventions

| # | Convention | Example |
|---|------------|---------|
| K1 | Conventional Commits, lower case, imperative | `feat: add order worker` |
| K2 | Default branch is `main` | `git init -b main` |
| K3 | Repositories sit side by side in one folder, linked by relative paths | `../common-lib`, `../api-contract` |
