# Operations

Configuration, limits, lifecycle, and the release machinery.

## Configuration

Every setting is env-driven; `.env.example` documents the lot. The groupings:

| Group | Vars |
|---|---|
| Core | `DATABASE_URL`, `PORT` (8090), `GOTENBERG_URL` / `GOTENBERG_ENDPOINTS`, `CORS_ORIGIN`, `NEXT_PUBLIC_API_URL` |
| Rendering | `RENDER_TIMEOUT_SECONDS` (30) |
| Print post-processing | `PRINT_GS_PATH` (gs), `PRINT_ICC_PROFILE`, `PRINT_PDFX` (true), `PRINT_TIMEOUT_MS` (20000) — see below |
| Storage | `STORAGE_BACKEND` (`s3`/`local`), `STORAGE_LOCAL_DIR`, `S3_ENDPOINT`, `S3_PUBLIC_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_URL_TTL_MINUTES` (15), `SINGLE_DOC_SKIP_ZIP` |
| Webhooks | `WEBHOOK_SECRET`, `WEBHOOK_MAX_ATTEMPTS` (5) |
| Limits | `MAX_DOCS_PER_PACKAGE` (25→API; hard cap 50), `MAX_BODY_BYTES` (4 MiB), `RATE_LIMIT_RPS` (20/s, burst 2×), `JOB_TIMEOUT_SECONDS` (120) |
| Tuning | `WORKER_COUNT` (4), `SYNC_BUDGET_MS` (8000), `RUN_SEED` (demo tenant) |
| Telemetry | `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_LOGS_ENDPOINT` — see [Observability](Observability) |

Non-positive rate-limit/job-timeout values disable the guard (tests rely on zero-config).

### Print-ready post-processing (Ghostscript)

Documents whose resolved `defaults.print.enabled` — or per-document
`print_ready` override — is true are piped through `gs` after Gotenberg:
RGB→CMYK under an output ICC profile, forced font embedding, and a
PDF/X-style `/OutputIntent` for gang/rip workflows. RGB documents pay
nothing; preview always renders RGB.

- `PRINT_GS_PATH` — gs binary; ships in the api image (empty disables post-processing entirely)
- `PRINT_ICC_PROFILE` — output profile; a bare name resolves under gs's
  iccprofiles dirs (`default_cmyk.icc` is bundled), or an absolute path
  to a dropped-in SWOP/GRACoL `.icc` (`icc/` in the repo)
- `PRINT_PDFX` — stamp the OutputIntent when a profile resolves (default true)
- `PRINT_TIMEOUT_MS` — per-document gs deadline (default 20000)

gs failures are permanent generation failures — the request surfaces the
gs error rather than shipping an unprocessed PDF.

## Limits & error contract

- `POST /generate` body cap → `413 application/problem+json`
- Per-client token bucket (keyed on the authenticated client) → `429 problem+json`
- Global job timeout → job fails as transient and requeues
- All errors are RFC 7807 — `type`, `title`, `status`, `detail`, `instance`

## Graceful shutdown

`SIGINT`/`SIGTERM` trigger a staged drain:

1. HTTP stops accepting new traffic; in-flight handlers finish on the HTTP deadline
2. Workers stop claiming; in-flight jobs get a detached context to finish or mark transient
3. Anything still running after the worker deadline is swept back to `QUEUED` — **no `CLAIMED` rows are left stranded**
4. The process exits `0`

Verified live: `docker stop` mid-render with four 25-doc jobs → all requeued to `QUEUED`, clients saw clean `202`s rather than cut connections.

## Database

Migrations are append-only (`migrations/NNNN_name.up.sql`) and apply at API boot (embedded via `golang-migrate`). Set `RUN_SEED=1` on the API container to load the demo tenant (`seed/001_demo.sql`) — never set it in production.

## CI / CD

`.github/workflows/ci.yml` runs four jobs on every PR + push to `main`:

| Job | What it does |
|---|---|
| **Go** | `go.mod` tidy check, `gofmt`, `vet`, build, `govulncheck`, tests with coverage, the Go pipeline e2e against a live seeded stack, 80%/area coverage floor |
| **Web** | `npm ci`, eslint, `tsc --noEmit`, vitest + coverage floor, `next build` |
| **e2e** | Playwright portal + API suite — postgres service, MinIO, Gotenberg, seeded api, `next build`/`start`, chromium; report + JUnit uploaded |
| **SonarQube** | `sonarqube:community` service, downloads both coverage artifacts, scans, enforces the quality gate (ERROR fails; first-analysis `NONE` is the baseline) |

Coverage artifacts (`go-coverage`, `web-coverage`) flow from Go/Web into the Sonar job — the dashboard sees `coverage.out` and `clients/web/coverage/lcov.info` on every run.

## Verify a change locally

```bash
gofmt -l cmd internal && go vet ./cmd/... ./internal/... && \
  go test ./cmd/... ./internal/...
cd clients/web && npm run lint && npm run typecheck && npm test && npm run build
cd clients/web && npm run test:e2e   # needs the live stack
```

The coverage floor: `go test -coverprofile=coverage.out ./cmd/... ./internal/... && node tools/covercheck.mjs coverage.out` (and the same for the web lcov).
