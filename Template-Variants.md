# Template Variants

Templates resolve in three layers — full semantics in [`docs/template-resolution.md`](https://github.com/JRAdams472/ISPPr/blob/main/docs/template-resolution.md) and the rendering surface in [`docs/rendering.md`](https://github.com/JRAdams472/ISPPr/blob/main/docs/rendering.md).

## The three layers

```
customer variant ──overlays──▶ client master ──falls back to──▶ embedded base
```

| Layer | Scope | Provides |
|---|---|---|
| **Base** | global | `templates/base/` fallback skeleton + base CSS (embedded in the binary) |
| **Master** | per-client | `template_masters` — `html`, `css`, `defaults` (`toggles`, `branding`), versioned |
| **Variant** | per-customer | `template_variants` — an `overlay`: `css_patch`, `toggles`, `branding` |

Key semantics:

- **Resolution is name-keyed.** `template_id` in a generate request is the master *name* (e.g. `invoice`), not the row ID.
- **Latest version wins.** `GetLatestMaster(client_id, name)` picks the highest `version`; a variant attached to *any* version of that name re-bases onto the newest — so re-publishing a master doesn't strand existing customer overrides.
- **CSS concatenates.** `base.css → master.css → overlay.css_patch`, newline-joined — later rules win the cascade. A variant patches styling without forking the master.
- **Toggles & branding merge per-key.** The master's `defaults.toggles`/`defaults.branding` seed the variant; each key the variant sets overrides that one key.
- **Caller data wins.** Resolved `blocks`/`branding` go under the caller's payload — a top-level payload key named `blocks` takes precedence over the resolved one.
- **No master? Use the base.** If the client has no master for the name, the embedded base template renders; variants aren't consulted.

## The editor

From a customer's workspace (**Clients → client → customer**), *New override* (or clicking an existing row) opens the variant editor:

![Variant editor — blocks, branding, CSS patch, live preview](images/variant-editor.png)

- **Blocks** — checkbox per toggleable block (`header`, `promo` on the demo master). Checked state overrides the master's default; *reset* returns the key to inherited.
- **Branding paths** — per-key values layered over `defaults.branding` (`logo`, etc.).
- **CSS patch** — a CodeMirror editor for `overlay.css_patch`, appended after the master CSS.
- **Preview** — paste sample JSON matching the template's payload contract, hit **Render preview**, and a real PDF appears in the iframe. Preview goes through the same resolve→bind→Gotenberg path as production, in-memory and never persisted.
- **Create/Save** — upserts the variant row. Saved overrides list on the customer workspace with an "overlay summary" (`css · N toggle(s)`) and updated stamp.

## The master editor

Masters themselves get a paged WYSIWYG designer under **Templates** (see
[Admin-Portal → Templates](Admin-Portal#templates--the-visual-editor)):
merge-field chips, conditional regions (`{{#if}}`), data-bound tables
(`{{#each}}` + `<thead>` repeat headers), page/sheet breaks, branding
slots, and a page-setup panel (size/orientation/margins + header/footer
HTML with page-number tokens) — all saving through `defaults` + `html` on
the master row. Page blocks on variants override the master's `page`
field-wise.

## Binding surface

Templates are Handlebars-compatible (raymond). The frozen helper set includes `currency`, `title`, `desc`, conditionals, and `{{#each}}`/`{{#if}}` — see `docs/rendering.md` for the full list. Helpers registered on the engine shadow payload fields of the same name — avoid payload keys like `title` that collide with the helper names (the demo template uses `doc_title` for exactly this reason).

## API side

The admin API exposes the same surface the portal uses:

```
GET  /api/v1/admin/clients/{id}/template-masters
POST /api/v1/admin/clients/{id}/template-masters
POST /api/v1/admin/clients/{id}/template-masters/{name}/versions
PUT  /api/v1/admin/template-variants        # upsert
POST /api/v1/admin/template-variants/preview # draft → real PDF, never persisted
GET  /api/v1/admin/customers/{id}/variants
```
