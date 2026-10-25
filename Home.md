# Welcome to ISPPr

**ISPPr** is a Document Generation Engine (DGE): a stateless, multi-tenant service that takes a package of `{template_id, payload}` documents, binds each payload into a Handlebars-compatible HTML/CSS template, renders PDFs through a Gotenberg pool, zips the result, and returns a metadata JSON response with a short-lived presigned download URL.

This wiki documents the platform for the people who **integrate with it** (the tenant API) and the people who **operate it** (the admin portal, deployment, and observability). The authoritative spec lives in [`projectplan.md`](https://github.com/JRAdams472/ISPPr/blob/main/projectplan.md) in the repo.

## Two surfaces, one engine

| | **Tenant API** | **Admin portal** |
|---|---|---|
| For | Client applications generating documents | Admins and template developers |
| Entry point | `POST /api/v1/packages/generate` | `http://localhost:3100` |
| Auth | `X-API-Key` header per client tenant | Session login (admin / viewer roles) |
| Highlights | Idempotent generation, metrics block, webhooks | Client & key management, customer overrides, request monitoring |

![The admin portal dashboard](images/dashboard.png)

## What's inside

- **[Getting Started](Getting-Started)** — run the stack, sign in, generate your first package
- **[Architecture](Architecture)** — the pipeline from POST to PDF, and the data model
- **[Tenant API](Tenant-API)** — the client-facing contract: generate, status, download, errors, webhooks
- **[Admin Portal](Admin-Portal)** — clients, API keys, customers, request monitoring
- **[Template Variants](Template-Variants)** — masters, per-customer overrides, the live editor
- **[Observability](Observability)** — OpenTelemetry traces in Jaeger, structured logs in Seq
- **[Operations](Operations)** — configuration, limits, graceful shutdown, CI/CD

## A typical integration

1. **Create a client** in the portal and mint an API key.
2. **Add a customer** under that client and (optionally) a webhook URL.
3. **Publish a template master** and let the customer override styles via a variant.
4. **`POST /api/v1/packages/generate`** with the package payload — get back a `request_id`, metrics, and a presigned download URL (or a `202` + status polling for large packages).
5. **Monitor** every request end-to-end in the portal's Requests view.
