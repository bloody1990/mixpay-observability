# Semantic conventions (MixPay)

**version:** 1.0 · **compatible with:** OpenTelemetry semantic conventions v1.27+ (partial)

## Resource attributes (all services)

| attribute | example | required |
|-----------|---------|----------|
| `service.name` | mixpay-payments-api | yes |
| `service.version` | 2.4.1 | yes |
| `deployment.environment` | staging | yes |
| `mixpay.team` | payments-core | recommended |

## Trace span names

| span | service | attributes |
|------|---------|------------|
| `HTTP {method} {route}` | all | http.method, http.route, http.status_code |
| `transfer.route` | payments-api | mixpay.client_id, mixpay.provider |
| `conversion.quote` | payments-api | mixpay.from_asset, mixpay.to_asset |
| `exchange.withdraw` | exchange-* | mixpay.exchange, mixpay.external_ref |
| `exchange.convert` | exchange-* | mixpay.quote_id |
| `custody.submit` | custody-* | mixpay.custody_provider |
| `ledger.post_entry` | ledger-service | mixpay.transfer_id |
| `webhook.dispatch` | notifications | mixpay.merchant_id |

## Baggage / correlation

Propagate on all internal HTTP:

- `X-MixPay-Request-Id` — idempotency + log correlation (existing)
- `traceparent` / `tracestate` — W3C (OTel inject)

## Prometheus metrics (naming)

Prefix: `mixpay_`

| metric | type | labels |
|--------|------|--------|
| `mixpay_http_requests_total` | counter | service, method, route, status |
| `mixpay_http_request_duration_seconds` | histogram | service, method, route |
| `mixpay_transfer_total` | counter | provider, status |
| `mixpay_transfer_duration_seconds` | histogram | provider |
| `mixpay_conversion_quotes_total` | counter | status |
| `mixpay_connector_upstream_errors_total` | counter | provider, upstream_code |
| `mixpay_redis_cache_hits_total` | counter | cache_key_prefix |

Datadog receives same via OTLP metrics pipeline — do not duplicate custom DD-only names in app code.

## Log structure (JSON)

```json
{
  "timestamp": "2026-04-14T12:00:00Z",
  "level": "Information",
  "message": "Transfer routed",
  "service": "mixpay-payments-api",
  "trace_id": "...",
  "span_id": "...",
  "mixpay.request_id": "...",
  "mixpay.client_id": "..."
}
```

Serilog + OpenTelemetry log bridge (.NET). structlog + otel (python). slog + otel (go).

## dashboards

- Grafana: `deploy/grafana/dashboards/mixpay-overview.json` (stub)
- Datadog: monitor templates in notion (not exported)

_prod: 15d metrics retention prometheus remote_write → absent in dev_
