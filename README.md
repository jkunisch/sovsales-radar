# SovSales Radar — Remote MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-de.sovereignsalesswarm%2Fsovsales--radar%20v1.1.0-0f4c81)](https://registry.modelcontextprotocol.io/v0.1/servers/de.sovereignsalesswarm%2Fsovsales-radar/versions/latest)
[![Glama MCP Directory](https://img.shields.io/badge/Glama-Listed-10b981)](https://glama.ai/mcp/connectors/de.sovereignsalesswarm/sovsales-radar)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-2563eb)](https://api.sovereignsalesswarm.de/mcp/public)

> German public tender radar: free zero-auth check (`/mcp/public`) and OAuth 2.1 company radar (`/mcp`).

**SovSales Radar** provides a vendor-official, hosted **read-only Streamable HTTP MCP server** for German public procurement notices sourced from connected German procurement portals and the EU Tenders Electronic Daily (TED) journal.

- **Anonymous Demo Endpoint (no sign-in):** `https://api.sovereignsalesswarm.de/mcp/public` (`search_public_tenders`, up to 3 open tenders with verified deadline >= 48h & official source URL)
- **Authenticated Remote MCP Endpoint:** `https://api.sovereignsalesswarm.de/mcp` (OAuth 2.1 PKCE `S256` + DCR)
- **MCP Server Card:** [`/.well-known/mcp/server-card.json`](https://sovereignsalesswarm.de/.well-known/mcp/server-card.json) · [`/.well-known/mcp.json`](https://sovereignsalesswarm.de/.well-known/mcp.json)
- **Official MCP Registry:** `de.sovereignsalesswarm/sovsales-radar` (`v1.1.0`, `active`)
- **OpenAPI 3.1 (ChatGPT Custom GPT Action):** [`openapi-chatgpt-action.json`](./openapi-chatgpt-action.json)
- **Claude Plugin Manifest:** [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) · [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json)
- **Transport:** Streamable HTTP (zero local runtime or install required)
- **Permissions:** Strictly **read-only** (no bid submission, delete, messaging, or billing actions)
- **Setup & Docs (DE):** [sovereignsalesswarm.de/verbinden/](https://sovereignsalesswarm.de/verbinden/) · [Connector-Hilfe](https://sovereignsalesswarm.de/connector-hilfe)
- **Pricing:** 3 public tender matches free without sign-in; full Radar **EUR 29.99/month** (cancel anytime); optional full lot review **EUR 99** per lot ([sovereignsalesswarm.de/#registrierung](https://sovereignsalesswarm.de/#registrierung)).

---

## 1-Click Install Links

| Platform | Instant Demo (no sign-in) | Full Company Radar (OAuth 2.1) |
| :--- | :--- | :--- |
| **Claude (Web & Desktop)** | [Add Demo Connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SovSales%20Radar%20Demo&connectorUrl=https%3A%2F%2Fapi.sovereignsalesswarm.de%2Fmcp%2Fpublic) | [Connect Company Radar](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SovSales%20Radar&connectorUrl=https%3A%2F%2Fapi.sovereignsalesswarm.de%2Fmcp) |
| **Claude Team / Enterprise Admin** | — | [Deploy for Organization](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=SovSales%20Radar&connectorUrl=https%3A%2F%2Fapi.sovereignsalesswarm.de%2Fmcp) |
| **VS Code / GitHub Copilot** | [Install Demo in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522sovsales-radar-demo%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.sovereignsalesswarm.de%252Fmcp%252Fpublic%2522%257D) | [Install Full Radar in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522sovsales-radar%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.sovereignsalesswarm.de%252Fmcp%2522%257D) |
| **Cursor IDE** | [Install Demo in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sovsales-radar-demo&config=eyJ1cmwiOiJodHRwczovL2FwaS5zb3ZlcmVpZ25zYWxlc3N3YXJtLmRlL21jcC9wdWJsaWMifQ%3D%3D) | [Install Full Radar in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sovsales-radar&config=eyJ1cmwiOiJodHRwczovL2FwaS5zb3ZlcmVpZ25zYWxlc3N3YXJtLmRlL21jcCJ9) |

---

## Quick Setup by Client

### Claude (Web & Desktop)
Use the 1-click links above, or open **Settings -> Connectors -> Add custom connector** and enter:
- Demo (no account required): `https://api.sovereignsalesswarm.de/mcp/public`
- Full company radar (OAuth 2.1): `https://api.sovereignsalesswarm.de/mcp`

### Claude Code (Plugin Marketplace)
```text
/plugin marketplace add jkunisch/sovsales-radar
/plugin install sovsales-radar@sovsales-radar-marketplace
```

### ChatGPT & Codex
1. Add a remote MCP connector pointing to `https://api.sovereignsalesswarm.de/mcp` (or `https://api.sovereignsalesswarm.de/mcp/public` for public searches).
2. For a Custom GPT Action using the zero-auth endpoint, import [`openapi-chatgpt-action.json`](./openapi-chatgpt-action.json) directly into the GPT Editor.

### Microsoft Copilot Studio
1. Open **Tools -> Add a tool -> New tool -> Model Context Protocol**.
2. Set **Server URL** to `https://api.sovereignsalesswarm.de/mcp/public` (Authentication: **None**) for instant public tender search, or `https://api.sovereignsalesswarm.de/mcp` for OAuth 2.0 company radar access.

### Gemini CLI
```bash
gemini extensions install https://github.com/jkunisch/sovsales-radar
```

### Generic MCP JSON (Cursor / VS Code / Cline)
```json
{
  "mcpServers": {
    "sovsales-radar-demo": {
      "url": "https://api.sovereignsalesswarm.de/mcp/public"
    },
    "sovsales-radar": {
      "url": "https://api.sovereignsalesswarm.de/mcp"
    }
  }
}
```

---

## Public Tool Reference (`search_public_tenders`)

Available anonymously at `POST https://api.sovereignsalesswarm.de/mcp/public` (JSON-RPC 2.0, `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true`):

- `industry` (string): Trade, industry, or category (e.g. `Elektro`, `Gebäudereinigung`, `Dach`, `Tiefbau`, `IT-Sicherheit`)
- `location`, `bundesland`, `stadt`, `plz`, `region` (string): Strict regional filters
- `keyword`, `q` (string): Specific subject or free-text query
- `deadline_within_days` (integer, 1–365): Only tenders with verified deadline within N days
- `country` (`DE` | `ALL`, default `DE`)
- `limit` (integer, 1–3, default `3`)

---

## Scope, Boundaries & License

- **What it returns:** Open public tenders from connected German procurement portals and EU TED, including contracting authority, verified submission deadline (>= 48h remaining on `/mcp/public`), location, available evidence fields, and direct links to official procurement documents.
- **Explicit boundaries:** Strictly read-only. Does not submit bids, does not provide legal advice, and does not claim completeness across every municipal portal. Always verify the linked official tender documents before bidding.
- **License note:** The documentation and manifest files in this repository are MIT-licensed. The hosted SovSales Radar backend at `https://api.sovereignsalesswarm.de` is a proprietary SaaS service.

---

## Kurzfassung (Deutsch)

**SovSales Radar** bündelt öffentliche Ausschreibungen aus angebundenen deutschen Vergabeportalen und dem EU-Amtsblatt (TED) — inklusive Auftraggeber, geprüfter Angebotsfrist, Ort und direktem Link zu den Originalunterlagen. Über `/mcp/public` (`search_public_tenders`) lassen sich bis zu 3 aktuelle offene Ausschreibungen **ohne Anmeldung** direkt in Claude, ChatGPT, VS Code, Cursor, Gemini CLI oder Microsoft Copilot Studio abfragen; über `/mcp` (OAuth 2.1 PKCE) bindet ein Betrieb sein eigenes Radar-Profil an. 3 öffentliche Treffer gratis; voller Radar **29,99 € im Monat** (monatlich kündbar); optionale Vollprüfung **99 € je Los**.
