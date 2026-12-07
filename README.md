# acqflo-mcp

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Model Context Protocol server for AcqFlo. Connects Claude — Claude.ai (web), Claude Desktop, and Claude Code — to your AcqFlo deal pipeline.

## Connect (recommended)

AcqFlo hosts the MCP server with OAuth, so you add it as a **custom connector by URL** — no download, no API key, and the same URL works in every Claude client.

Connector URL:

```
https://acqflo.com/api/mcp-rpc
```

- **Claude.ai (web):** Settings → Connectors → **Add custom connector** → paste the URL (leave the OAuth Client ID/Secret fields blank) → sign in.
- **Claude Desktop:** Settings → Connectors → **Add custom connector** → paste the URL → sign in.
- **Claude Code (CLI):** `claude mcp add --transport http acqflo https://acqflo.com/api/mcp-rpc --scope user`

Sign in through AcqFlo's OAuth (Microsoft OAuth if your tenant uses Azure AD) and click **Approve**. The connector binds to the AcqFlo organization selected at approval time. You can also start this from **AcqFlo → Claude → Connect Claude**.

> The old `.mcpb` desktop bundle is retired — the hosted connector above replaces it and works in the browser too. The stdio server in this repo remains only for local development (see below).

## Tools exposed

**46 tools**, of which 28 can write. Several are action-dispatch tools that take
an `action` argument (`organizations`, `deal_files`, `transactions`,
`field_definitions`, and others), so the number of distinct *operations* is
higher than 46 — but the tool count is 46. `tools/list` is the authority.

**Pipeline** — `list_deals`, `get_deal`, `find_deal_by_name`, `create_deal`,
`update_deal`, `delete_deal`, `delete_deal_attributes`, `change_stage`,
`add_note_to_deal`, `get_deal_history`, `geocode_deals`, `import_deals_inline`

**Documents and search** — `deal_files`, `search_documents`

**Enrichment and scoring** — `enrich_deal`, `get_enrichment_status`,
`score_deal`, `scoring_criteria`, `get_fred_rates`, `deal_underwriting`,
`generate_underwriting_brief`, `brief_templates`

**Contracts (LOI → PSA)** — `transactions` (LOI revisions, PSA records, and the
self-recomputing critical-date DAG)

**Brokers** — `list_brokers`, `create_broker`, `brokerages`,
`link_broker_to_deal`, `list_deal_brokers`

**Analytics and dashboards** — `get_analytics_catalog`, `preview_widget`,
`create_dashboard_widget`, `update_dashboard_widget`, `list_dashboard_widgets`,
`delete_dashboard_widget`

**Schema and configuration** — `field_definitions`, `asset_classes`,
`kill_reason_categories`, `custom_skills`, `user_settings`, `list_saved_views`

**Organization** — `organizations`, `organization_members`,
`organization_invites`, `list_email_ingestion_log`

**Sourcing** — `list_explore_properties`

**Platform admin only** — `sentry_issues`

Destructive operations (`delete_deal`, and `change_stage` when moving a deal to
`dead`) require `confirm: true`. `delete_deal` is a **soft delete**: the deal
disappears from every read tool immediately and is permanently erased later by a
scheduled job. There is no undelete over MCP.

Tools are additionally gated by the caller's role and their organization's
`employee_permissions`, so a key does not grant more than its holder has in the
web app.

## Building from source (developers only)

```bash
npm install
npm run build
npm run pack:mcpb   # produces acqflo-mcp.mcpb
```

## Env vars (advanced)

| Variable | Default | Purpose |
|---|---|---|
| `ACQFLO_API_KEY` | _(required)_ | Bearer token (`mcp_…`) sent to AcqFlo API |
| `ACQFLO_API_BASE` | `https://acqflo.com/api` | Override for local dev (e.g. `http://localhost:4545/api`) |

## Local dev

```bash
ACQFLO_API_KEY=mcp_test_xxx \
ACQFLO_API_BASE=http://localhost:4545/api \
npm run start
```

The server speaks JSON-RPC over stdio, so it isn't terminal-testable — point Claude Desktop at the local `build/index.js` to exercise it end-to-end.

## Security

Report vulnerabilities via [SECURITY.md](SECURITY.md) — please don't file public GitHub issues for security reports.

## License

MIT — see [LICENSE](LICENSE).
