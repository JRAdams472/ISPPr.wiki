# Getting Started

## Run the stack

```bash
docker compose up --build    # db + gotenberg + minio + api + web + jaeger + seq
```

The API listens on **:8090**, the portal on **:3100**, Gotenberg on **:3001**, MinIO on **:9100**, Jaeger UI on **:16686**, and Seq on **:5341**.

Set `RUN_SEED=1` (on by default in `docker-compose.yml`) to load the demo tenant at boot:

| Seed object | Value |
|---|---|
| Client | `cli_demo` — "Demo Corp" |
| Customer | `cust_demo` (external ref `demo-cust-1`) |
| API key | `isppr_dev_demo` (dev-only credential) |
| Admin | `admin@isppr.local` / `isppr-admin` |
| Viewer | `viewer@isppr.local` / `isppr-admin` |
| Template | `tmpl_invoice` (v1) with `header`/`promo` toggles |

## Sign in to the portal

Open `http://localhost:3100` and sign in with the admin account. The portal redirects to `/login`; sessions persist until you sign out.

![Sign-in page](images/login.png)

Viewers can browse but not mutate — the New / Revoke / Rotate controls are hidden and writes return `403` with an RFC 7807 problem body.

## Generate your first package

```bash
curl -X POST http://localhost:8090/api/v1/packages/generate \
  -H "X-API-Key: isppr_dev_demo" \
  -H "Content-Type: application/json" \
  -d '{
    "client_id": "cli_demo",
    "customer_id": "cust_demo",
    "package_name": "Q4-Onboarding-Pack",
    "documents": [
      {
        "template_id": "tmpl_invoice",
        "payload": {
          "doc_title": "Invoice INV-2026-0001",
          "due": "November 24, 2026",
          "items": [{"title": "Platform hosting", "price": 499.00}],
          "total": 499.00
        }
      }
    ]
  }'
```

A request that finishes inside the sync budget (`SYNC_BUDGET_MS`, default 8 s) returns `201` with the full response inline — `request_id`, a `metrics` block (parsing / rendering / compression / total ms), and a `results.download_url` presigned for 15 minutes. Longer packages return `202` and a status URL to poll; a webhook fires on completion if the customer has one configured.

Multi-document packages arrive as a single `.zip` (`output_type: ZIP`). Single-document packages can ship as a raw PDF when `SINGLE_DOC_SKIP_ZIP=1`.

## Then what

- Watch the request land in the portal under **Requests** — every row drills into lifecycle, render phases, and delivery.
- Give `cust_demo` a per-customer template override from its workspace (see [Template Variants](Template-Variants)).
- See the trace in Jaeger and the correlated logs in Seq (see [Observability](Observability)).
