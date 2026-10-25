# Observability

The compose stack ships with **Jaeger** (traces) and **Seq** (structured logs) alongside the API. Exporters activate only when the `OTEL_*` env vars are set — with them unset the process is fully exporter-free (noop tracer, default slog to stderr).

## Env vars

| Var | Purpose |
|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP/gRPC trace collector (`jaeger:4317` in compose → UI :16686) |
| `OTEL_LOGS_ENDPOINT` | OTLP/HTTP logs base (`http://seq:5341/ingest/otlp` in compose → UI :5341) |
| `OTEL_SERVICE_NAME` | Resource `service.name` (default `isppr`) |

## Trace shape

A generate request produces two correlated trace trees:

**Ingress** (under the request's HTTP span):
```
POST /packages/generate
└── queue.enqueue          # job row written
```

**Worker** (a detached root — the job runs async from the DB queue, so the worker span starts a fresh trace rather than inheriting the HTTP context):
```
job.execute                # carries metrics.* attributes
├── doc.bind               # payload → Handlebars context
├── render.batch           # fan-out to the render pool
│   └── gotenberg.convert  # per-document /convert/html call (endpoint + http.status_code)
├── zip.compress           # multi-doc → archive
└── storage.put            # artifact → S3/local
```

The spec's metrics block is stamped as `metrics.*` span attributes on `job.execute` — `metrics.total_documents`, `metrics.parsing_duration_ms`, `metrics.rendering_duration_ms`, `metrics.compression_duration_ms`, `metrics.total_duration_ms`.

Webhook delivery runs as a separate `webhook.deliver` trace, linked back to the job via `trace.Link` (it uses its own detached context so a cancelled parent can't kill the delivery).

## Logs

`slog` fans out to two handlers: JSON on stderr (so `docker logs` keeps working) and OTLP/HTTP into Seq. Every record carries the active `TraceId`/`SpanId` when inside a span, so a Jaeger trace ID searches Seq for the correlated logs and vice-versa.

## Querying them

Seq (`http://localhost:5341`):
```bash
curl -s 'http://localhost:5341/api/events?count=50'
curl -s "http://localhost:5341/api/events?filter=TraceId%20%3D%20%27<trace-id>%27"
```

Jaeger (`http://localhost:16686`) — the v2 API lives under `/api/v3/` and needs RFC3339 time bounds:
```bash
curl -s 'http://localhost:16686/api/v3/services'
curl -sG 'http://localhost:16686/api/v3/traces' \
  --data-urlencode 'query.service_name=isppr' \
  --data-urlencode 'query.limit=10' \
  --data-urlencode 'query.start_time_min=2026-01-01T00:00:00Z' \
  --data-urlencode 'query.start_time_max=2030-01-01T00:00:00Z'
```

Raw fallback: `docker logs isppr-api-1 --since 30m`.
