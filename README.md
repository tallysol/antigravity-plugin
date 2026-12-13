# TallySol Plugin for Google Antigravity

Connect your TallySol POS, inventory, purchasing, customer receivables, and IVA reporting workspace to **Google Antigravity**, **Claude / Cowork**, **Dot**, **Cursor**, **VS Code**, and scheduled agent workflows over hosted **Streamable HTTP MCP** with one-click **OAuth 2.1**.

---

## Hosted MCP Endpoints

Both domains serve the exact same OAuth 2.1 + Streamable HTTP MCP server and are 100% interchangeable:

- **Global / Marketplace canonical:** `https://mcp.tallysol.com/mcp`
- **Argentina (`es-AR`):** `https://mcp.tallysol.com.ar/mcp` (also `https://mcp.tallysol.ar/mcp`)

## What This Plugin Includes

- **Remote MCP Server (`mcp_config.json`)**: Connects directly to `https://mcp.tallysol.com/mcp` using OAuth 2.1 (PKCE `S256`, RFC 9728 / RFC 8414 discovery, RFC 7591 Dynamic Client Registration, and CIMD). On first use, Antigravity opens your browser to sign in with your TallySol account (or Google), select one or more business workspaces to connect in a single sign-in, and choose your access level (`mcp:read` or `mcp:read + mcp:propose`).
- **Agent Rules (`rules/AGENTS.md`)**: Enforces grounded figures from live tool results, exact minor-unit money formatting, batch grouping for scheduled tasks, and strict human confirmation on all proposals.
- **4 Operational Skills (`skills/`)**:
  - `morning-ops-briefing` — Daily start-of-day sales, cash, low/negative stock, expirations, and pending proposals digest.
  - `weekly-restock-planner` — Reconciles out-of-stock/low-stock SKUs against open purchase orders (`pending_pos`) and drafts supplier-grouped PO proposals.
  - `margin-and-price-audit` — Audits gross margin, discount leakage, and slow movers across Tier-1 and Tier-2 reports.
  - `supplier-price-update` — Compares incoming supplier CSV/PDF price lists against live catalog costs and drafts batched cost/price update proposals.

## Security & Plan Guardrails

- **Live RBAC & Location Scope:** Every MCP call runs as the authenticated TallySol user with live role and branch permissions.
- **Zero Autonomous Mutations:** Every `propose_*` tool creates a pending human-confirmed proposal (`24h–72h` TTL) in your TallySol **Pending AI Proposals Inbox** (`Settings → AI → Pending Proposals`). Nothing changes in inventory, pricing, or orders until a human confirms it inside TallySol.
- **Strict Fiscal Firewall:** ARCA invoice emission, fiscal certificates, till closing, user role changes, and API key management are never exposed to external MCP agents.
- **Zero AI Credit Cost:** All `mcp:read` calls on active paid plans (`Inicial`, `Comercio`, `Omnicanal`) consume **0 TallySol AI credits** — you use your own AI subscription. `mcp:propose` and elevated burst limits are included on `Comercio` and `Omnicanal`.
- **Instant Revocation:** Revoke any connected agent per business at any time from **TallySol → Settings → AI → MCP Connections**.

## Conectar desde Argentina (`mcp.tallysol.com.ar`)

Si preferís usar el dominio argentino en clientes manuales (Cursor, VS Code, Claude Desktop, Cowork o scripts programados), podés apuntar a `https://mcp.tallysol.com.ar/mcp`. Al conectarte por primera vez, vas a iniciar sesión con tu cuenta de TallySol (o Google), elegir uno o más comercios y aprobar los permisos solicitados. Ninguna propuesta de compra, precio o stock se ejecuta sin tu confirmación en TallySol.

---

## Publishing & Validation Checklist (Maintainers)

1. Validate locally before tagging a release:
   ```bash
   agy plugin validate --strict ./packaging/antigravity-plugin
   ```
2. Mirror `packaging/antigravity-plugin/` to the public repository `https://github.com/tallysol/antigravity-plugin`.
3. Submit the repository URL to the Google Antigravity Partner Marketplace via `https://antigravity.google/docs/build-plugins/`.
4. Publish `packaging/mcp-registry/server.json` to the Official MCP Registry (`https://registry.modelcontextprotocol.io`).
