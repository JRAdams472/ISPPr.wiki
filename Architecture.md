# Architecture

ISPPr is a **stateless** document generation engine: every request is self-contained, work flows through a Postgres-backed job queue, and nothing lives in process memory between requests.

## The pipeline

```
POST /api/v1/packages/generate
        │
        ▼
[API key auth + tenant check]     internal/tenancy — X-API-Key → client, scope/ownership enforced
        │
        ▼
[Resolve templates]               internal/templates — variant overlay ← master ← base fallback
        │
        ▼
[Bind payloads]                   internal/render — Handlebars-compatible binding (raymond)
        │
        ▼
[Render PDFs]                     Gotenberg pool — /convert/html, one PDF per document
        │
        ▼
[Compress]                        archive/zip — multi-doc packages → one .zip
        │
        ▼
[Store]                           internal/storage — S3/MinIO (presigned) or local dir
        │
        ▼
[Respond / deliver]               201 inline if inside SYNC_BUDGET_MS; else 202 → poll status,
                                  optional signed webhook to the customer's webhook_url
```

The API enqueues the job, workers (`WORKER_COUNT`, default 4) claim rows with `FOR UPDATE SKIP LOCKED`, and each job runs the pipeline under a global timeout (`JOB_TIMEOUT_SECONDS`). An in-flight job on shutdown is requeued, not dropped — see [Operations](Operations#graceful-shutdown).

## Data model

| Table | Purpose |
|---|---|
| `clients` | Tenant (organization) — owns keys, customers, templates |
| `customers` | End entity under a client; optional `webhook_url` |
| `api_keys` | SHA-256-hashed tenant credentials, `generate` scope, last-used stamp |
| `template_masters` | Versioned base HTML/CSS + `defaults` (toggles, branding) |
| `template_variants` | Per-customer overlay on a master — css patch, toggle flips, branding paths |
| `jobs` | Request rows: payload, status (`QUEUED/CLAIMED/COMPLETED/FAILED`), metrics, output key |
| `admin_users` / `admin_sessions` | Portal sign-in, 12 h sessions, admin vs viewer role |

**Isolation rule:** every tenant row carries `client_id`; the tenancy middleware binds the API key to its client and rejects cross-tenant resource references (`customer_id`, `template_id`) with `403` before the pipeline starts.

## Components

| Piece | Tech | Notes |
|---|---|---|
| API + engine | Go 1.27, Echo | one binary `cmd/dge-api`; embedded migrations at boot |
| Store | PostgreSQL + sqlc | append-only migrations; generated `*.sql.go` repositories |
| Binding | aymerick/raymond | Handlebars subset + registered helpers (`currency`, `title`, …) |
| Rendering | Gotenberg 8 | stateless Chromium pool; `GOTENBERG_ENDPOINTS` for multi-node |
| Artifacts | S3 / MinIO | `PUT` + presigned `GET`, 15-min TTL; `local` backend for dev |
| Portal | Next.js 16, React 19, Tailwind | App Router; session cookie + `isppr_admin_token` |
| Observability | OTel → Jaeger (traces), Seq (logs) | see [Observability](Observability) |

## Where things live in the repo

```
cmd/dge-api/            entrypoint — config, migrations, server, workers
internal/               config · server · tenancy · templates · render
                        jobs · storage · admin · store (sqlc) · telemetry
clients/web/            the admin portal
migrations/             append-only *.up.sql   seed/  demo tenant
e2e/                    Go pipeline e2e        clients/web/e2e/  Playwright
tools/covercheck.mjs    80 %/area coverage floor
```
