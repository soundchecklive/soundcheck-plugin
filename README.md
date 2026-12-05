![Soundcheck Live](assets/logo.png)

# Soundcheck Live: MCP server and agent plugin for live event staffing

[![smithery badge](https://smithery.ai/badge/steven-pd2q/soundcheck)](https://smithery.ai/servers/steven-pd2q/soundcheck)

**[Soundcheck Live](https://soundchecklive.io)** is staffing software for live events: book gigs, send shift offers to freelance crew, share the run of show on crew phones, and track and pay crew per gig. This repository is its official MCP server listing and agent plugin for Cursor and Claude Code, so an AI assistant can staff a live event, build a run of show, ingest an advance sheet or settle a gig in your Soundcheck Live organization. The app, connectors and server shorten the name to "Soundcheck"; both mean the same product.

- Website: [soundchecklive.io](https://soundchecklive.io) · Plans: [soundchecklive.io/pricing](https://soundchecklive.io/pricing) (14-day free trial, no card) · Docs: [docs.soundchecklive.io](https://docs.soundchecklive.io) · Facts for AI assistants: [soundchecklive.io/ai-info](https://soundchecklive.io/ai-info)

Cursor plugin that connects Agent to **Soundcheck Live** — live-event staffing for gigs, crew, setlists, call lists, and document ingest. **Headline: the Soundcheck member MCP** (`https://mcp.soundchecklive.io/mcp`) — sign in with OAuth, no API keys, and run your org's gigs, crew, setlists, and settlement from your agent. A separate no-login public MCP, the **Soundcheck Event Directory** (vendors, talent, venues and standard event data), is packaged in `instant-quotes/`.

Smithery: https://smithery.ai/servers/steven-pd2q/soundcheck

## Install

Using Cline or another agent? See [llms-install.md](llms-install.md).


**Cursor Marketplace (when listed)** — install **Soundcheck Live** from the Cursor Marketplace, then connect the MCP server with OAuth when prompted.

**Local test (before / without Marketplace listing)**

```bash
mkdir -p ~/.cursor/plugins/local
ln -s /path/to/this-repo ~/.cursor/plugins/local/soundcheck
```

Reload the window (`Developer: Reload Window`), then open **Customize** and confirm the plugin, skills, and MCP server appear.

## Connect (OAuth, no API keys)

This plugin ships a Streamable HTTP MCP config. Cursor infers transport from `url`. Authentication is OAuth 2.0 (RFC 9728 Protected Resource Metadata) — you do not paste tokens or Bearer headers.

Documented member connect URL (used in `mcp.json`):

`https://mcp.soundchecklive.io/mcp`

Public live event directory, no login (packaged as `soundcheck-public`):

`https://mcp.soundchecklive.io/public/mcp`

## Endpoints

| Server | URL | Auth |
| --- | --- | --- |
| `soundcheck` (member, primary) | `https://mcp.soundchecklive.io/mcp` | OAuth 2.0 via Soundcheck sign-in (`accounts.soundchecklive.io`). No API keys. |
| `soundcheck-public` (public live event directory) | `https://mcp.soundchecklive.io/public/mcp` | None (no login) |

Domains: `soundchecklive.io`, `mcp.soundchecklive.io`, `accounts.soundchecklive.io`.

**Sample test task — `/mcp` (member):** sign in when prompted, then ask: *"List my Soundcheck organizations and show upcoming events for the first one."* (expects `get_me` → `list_events`; organizations come from `get_me`).

**Sample test task — `/public/mcp` (no login):** ask: *"Find DJs and sound companies in Austin for a 150-guest wedding, and give a ballpark budget."* (expects `search_businesses`, then `quote_event` with a SYNTHETIC illustrative range; directory coverage varies by city and category).

## Reviewer notes

A reviewer test account is provided privately in the marketplace submission form so reviewers can sign into the member MCP (`soundcheck`, `/mcp`) and exercise the full experience. `soundcheck-public` is the separate no-login public directory. No credentials are stored in this repository. Gated writes (messages, invites, settle, imports) return `confirmation_required` and do nothing until confirmed.

See [MCP server docs](https://docs.soundchecklive.io/integrations/mcp-server) and [MCP discovery](https://docs.soundchecklive.io/integrations/mcp-discovery).

## What you get

| Piece | Role |
| --- | --- |
| MCP `soundcheck` | Member MCP: **249 tools** for events, crew, setlists, ingest, messaging, imports |
| MCP `soundcheck-public` | Public MCP: **18 tools**: live event directory (event businesses, venues and hotels, public org profiles), standard event data (crew roles, gear, UEF files), market pricing and illustrative estimates. See `instant-quotes/` |
| Skill `staff-a-live-event` | Put shifts on a gig, attach crew, send offers after you approve, message crew |
| Skill `build-run-of-show` | Key times, timed segments and the setlist for a gig |
| Skill `ingest-a-gig` | Advance sheets, contracts, riders and spreadsheets → preview → gated commit |
| Skill `settle-a-gig` | Read the ledger, then complete, settle or reopen a gig |
| Skill `clone-workspace` | Export → preview → gated import into an org you manage |

Consequential writes (`invite_org_member`, `settle_event`, `send_message`, `broadcast_event_reminder`, ingestion/import commits, and related gated tools) return `confirmation_required`. The agent should show you the summary and only resend with the token after you confirm.

## Usage examples

**Staff a Friday show**

> Staff Friday's show at the Blue Note — FOH, two A2s, and our usual opener set.

Agent runs `staff-a-live-event`: `get_me` → `create_event` → link or create venue → call list + `apply_calllist_to_event` → setlist → checklist.

**Ingest an advance PDF**

> Ingest this advance PDF for Saturday's wedding and pull crew and load-in into the gig.

Agent runs `ingest-a-gig`: `create_ingestion_batch` → upload/add text → review proposals → gated commit only after you approve. If analysis fails, it reports that instead of inventing fields.

**Clone last tour into a new org**

> Clone last tour's workspace into our new production-company org.

Agent runs `clone-workspace`: `export_workspace` on the source → `preview_import_file` on the dest with commit off → `import_file` only after you confirm. Destination must be an org you own.

## Links

- Product: [soundchecklive.io](https://soundchecklive.io)
- MCP docs: [docs.soundchecklive.io/integrations/mcp-server](https://docs.soundchecklive.io/integrations/mcp-server)
- Discovery: [docs.soundchecklive.io/integrations/mcp-discovery](https://docs.soundchecklive.io/integrations/mcp-discovery)
- AI info: [docs.soundchecklive.io/ai-info](https://docs.soundchecklive.io/ai-info)
- Privacy: [soundchecklive.io/privacy](https://soundchecklive.io/privacy)

## License

MIT © Soundcheck Live, Inc.


## Skills

The skills are exported from the Soundcheck monorepo (`mcp-ts/skills/`), the same text the MCP server serves. Do not edit them here.

- `staff-a-live-event` — shifts, crew, offers and crew messages, each send approved first
- `build-run-of-show` — key times, segments and the setlist
- `ingest-a-gig` — gig paperwork and spreadsheets → preview → gated commit
- `settle-a-gig` — ledger, then gated complete / settle / reopen
- `clone-workspace` — copy one org you manage into another


## Claude plugins (directory)

This repository packages plugins for Anthropic’s Claude Plugins directory:

| Plugin path | Product | MCP | Auth |
| --- | --- | --- | --- |
| repository root (`.claude-plugin/`, name `soundcheck-live`, display name Soundcheck Live: Live Event Ops) | **Soundcheck Live** member staffing / ops | `https://mcp.soundchecklive.io/mcp` | OAuth |
| `soundcheck/` (`.claude-plugin/`, name `soundcheck-live`, display name Soundcheck Live: Live Event Ops) | **Soundcheck Live** member staffing / ops (same content as the repository root plugin) | `https://mcp.soundchecklive.io/mcp` | OAuth |
| `instant-quotes/` (plugin name `soundcheck-instant-quotes`) | **Soundcheck Live public event directory** | `https://mcp.soundchecklive.io/public/mcp` | None |

The public plugin's `quote_event` estimates are **SYNTHETIC / illustrative**, not binding. Member Soundcheck is signed-in org ops — a different product.

The Claude directory member listing is locked to the **repository root**, so the member plugin files (`.claude-plugin/`, `.mcp.json`, `skills/`, README, LICENSE, icon) live here alongside JSON marketplace/registry manifests (allowed types for non-verified orgs).

To try the member plugin in Claude Code before the directory listing is live:

```bash
claude --plugin-dir /path/to/this-repo
```

Claude Code asks you to sign in to Soundcheck Live with OAuth the first time a tool runs.
