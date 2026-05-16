# mixpay-observability

Central **contracts and deploy configs** for telemetry across MixPay. No runtime code here — implementations live in language-specific repos.

## architecture (2026)

```
┌─────────────┐     OTLP gRPC/HTTP      ┌──────────────────┐
│  services   │ ───────────────────────►│ otel-collector   │
│  (all langs)│     + /metrics scrape   └────────┬─────────┘
└─────────────┘                                  │
                    ┌────────────────────────────┼────────────────────────────┐
                    ▼                            ▼                            ▼
             ┌─────────────┐            ┌─────────────┐              ┌─────────────┐
             │ Prometheus  │            │  Datadog    │              │   Grafana   │
             │  (metrics)  │            │  (APM/logs) │              │  (dash dev) │
             └─────────────┘            └─────────────┘              └─────────────┘
```

**Principle:** apps depend on **abstractions** (`ITelemetry`, `Meter`, `Tracer` interfaces) in `mixpay-*-telemetry` repos. Exporters configured per environment — never hardcode Datadog in business logic.

## repos

| repo | role |
|------|------|
| mixpay-observability | conventions, collector/prometheus/grafana/dd configs (this repo) |
| mixpay-dotnet-telemetry | C# abstractions + OpenTelemetry + Datadog exporters |
| mixpay-go-telemetry | Go abstractions + otel + prometheus `/metrics` |
| mixpay-python-telemetry | Python abstractions + otel + prometheus client |
| mixpay-connector-sdk-go | Exchange connector **interfaces** (not observability) |

## contracts

- contracts/semantic-conventions.md — span names, metric names, baggage keys
- contracts/required-headers.md — trace context propagation with `X-MixPay-Request-Id`

## deploy

- deploy/otel-collector-config.yaml
- deploy/prometheus.yml
- deploy/grafana-datasources.yml
- deploy/datadog-agent.yaml (reference)

## local stack

From mixpay-common/docker-compose.local.yml:

- otel-collector :4317/:4318
- prometheus :9090
- grafana :3001

## env vars (standard)

| var | purpose |
|-----|---------|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | collector URL |
| `OTEL_SERVICE_NAME` | service.name resource attribute |
| `OTEL_RESOURCE_ATTRIBUTES` | deployment.environment, service.version |
| `DD_API_KEY` | Datadog (prod/staging) |
| `DD_ENV` | datadog env tag |
| `PROMETHEUS_SCRAPE` | `true` enables `/metrics` on go/python |

@kristjan owns. ADR pending (platform folder).
