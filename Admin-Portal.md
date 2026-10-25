# Admin Portal

The portal (`clients/web`, Next.js) is the operations surface for the engine — client onboarding, API keys, customers, template overrides, and request monitoring. It's served on port **3100** in compose.

## Sign-in & roles

`admin@isppr.local` / `isppr-admin` (seeded admin) or `viewer@isppr.local` (read-only). Sessions last 12 h. The viewer role sees every page but all mutating controls are hidden and the API enforces `requireWrite` server-side — a viewer calling a write endpoint gets `403`.

![Portal dashboard](images/dashboard.png)

## Clients

**Clients** lists every tenant with status, customer count, active API keys, and creation date. A row opens the client workspace.

![Clients list](images/clients.png)

The workspace splits into four cards:

- **API keys** — the tenant's credentials with label, scopes, created/last-used, and state. *New key* mints a key and shows the plaintext **once** (the dialog makes that explicit — the server stores only the SHA-256 hash). *Rotate* replaces a key and returns the new plaintext once. *Revoke* disables it.
- **Customers** — the client's customers with external ref and webhook status; rows drill into the customer's template workspace.
- **Requests, last 30 days** — per-client volume sparkline with P50/P95 latency and sample count.
- **Failed requests** — recent failures for the client with a direct link into the request detail.

![Client workspace — Demo Corp](images/client-detail.png)

*Disable client* suspends the tenant — all its API keys stop authenticating immediately.

## Template overrides

Each customer's workspace lists its saved overrides; *New override* picks a template master and opens the [variant editor](Template-Variants#the-editor).

![Customer workspace — saved overrides](images/customer-workspace.png)

## Requests

**Requests** is the monitor: every generation request end-to-end — lifecycle, render metrics, delivery. Filter by status and client; each row opens the detail view.

![Requests list](images/requests.png)

The detail page carries:

- **Identity** — client, customer, creation timestamp, output filename + type
- **Download output** — a live presigned URL minted on read (or the local-backend download route)
- **Render phases** — a proportional waterfall of parsing / rendering / compression / queue-other against total, with the document count
- **Webhook delivery** — every attempt with status, response code, and timing (empty when the customer has no webhook)

![Request detail — render phases + delivery](images/request-detail.png)

Failed requests show the error inline in place of the waterfall (no `NaN` placeholders — a hard-won fix from the MPE-43 build).

## What's *not* in the portal

- **Templates** and **Usage** nav items are placeholder pages today — template masters are managed through the [admin API](https://github.com/JRAdams472/ISPPr/blob/main/docs/management-api.md) and the per-customer editor; aggregate usage lands on each client's workspace card. The placeholder copy marks them as coming.
