# Tenant API

The client-facing surface — everything under `/api/v1/packages` behind an `X-API-Key` tenant credential. Full contract detail lives in [`docs/tenant-api.md`](https://github.com/JRAdams472/ISPPr/blob/main/docs/tenant-api.md); this page is the integrator's tour.

## Endpoints

```http
POST /api/v1/packages/generate          # enqueue a package
GET  /api/v1/packages/{request_id}      # status + metrics + results
GET  /api/v1/packages/{request_id}/download
```

## Generate

```jsonc
POST /api/v1/packages/generate
X-API-Key: <tenant key>
Idempotency-Key: <optional, see below>

{
  "customer_id":   "cust_demo",          // required — must belong to your client
  "package_name":  "Q1_Invoices",        // required, ≤ 120 chars
  "documents": [                         // required, non-empty, ≤ 50
    {
      "template_id": "invoice",          // template NAME — resolution is name-keyed
      "payload":     { "doc_title": "…", "items": [ … ] }
    }
  ]
}
```

Every `template_id` must be a master **or** a variant that resolves for `customer_id` — the tenant-check rejects anything outside your client before work starts (`403`).

### Responses

| Code | Meaning |
|---|---|
| `201` | Completed inside the sync budget (`SYNC_BUDGET_MS`, default 8 s) — full response inline |
| `202` | Still running — poll `GET /{request_id}`; webhook fires if the customer has one |
| `400` | Validation (`application/problem+json`) |
| `401` | Missing/invalid API key |
| `403` | Key valid, but `customer_id` or a `template_id` isn't yours |
| `413` | Body over `MAX_BODY_BYTES` (default 4 MiB) |
| `429` | Over the per-client rate limit (`RATE_LIMIT_RPS`, default 20/s, burst 2×) |

### The `201` body

```jsonc
{
  "request_id": "req_…",
  "status": "COMPLETED",
  "created_at": "2026-10-25T22:29:22Z",
  "metrics": {
    "total_documents": 2,
    "parsing_duration_ms":    2,
    "rendering_duration_ms":  1663,
    "compression_duration_ms": 338,
    "total_duration_ms":      2007
  },
  "results": {
    "output_type": "ZIP",
    "filename":    "Q1_Invoices_req_….zip",
    "download_url": "https://…presigned…"   // 15-min TTL
  }
}
```

`results` appears once the job is `COMPLETED`. `output_type` is `ZIP` for multi-document packages (or `PDF` for a single doc with `SINGLE_DOC_SKIP_ZIP=1`). **The binary is never in the JSON stream** — fetch it from `download_url` (a fresh presigned URL, or the same-origin `/download` route when the backend is `local`).

## Status polling

```http
GET /api/v1/packages/{request_id}
```

Returns `status` (`QUEUED` / `CLAIMED` / `COMPLETED` / `FAILED`), `metrics` once finished, `results` once stored, and `error` on failure. Poll at a sane interval; most packages land in `COMPLETED` well inside a few seconds.

## Idempotency

Send `Idempotency-Key: <key>` on the POST. `(client_id, idempotency_key)` is unique — a retry returns the **original** request's current state without re-running the pipeline (same `request_id`). Safe to retry on timeouts and flaky networks.

## Webhooks

If the customer row has `webhook_url` (set via the admin API), completion/failure POSTs there with `X-ISPPr-Signature: sha256=<hmac>` — HMAC over the body with `WEBHOOK_SECRET`. Bounded retries with exponential backoff; every attempt is logged on the request row (visible in the portal's webhook-delivery log).

## Rate limits & failure contract

Every non-2xx response is RFC 7807 `application/problem+json` with `type`, `title`, `status`, `detail`, and `instance`. Failed jobs retry transient errors internally; a job that exhausts attempts lands `FAILED` with the error on the status response and the webhook (if configured).
