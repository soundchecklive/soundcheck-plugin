# Soundcheck Event Directory (Claude plugin)

Anonymous **Soundcheck Event Directory** for live events: event businesses, venues and hotels, public org profiles, crew roles, gear lines, and Universal Event Format (UEF) helpers. No Soundcheck Live login. This is the free public directory from [Soundcheck Live](https://soundchecklive.io), staffing software for live events; to staff and run your own gigs from Claude, use the member plugin in the [repository root](https://github.com/soundchecklive/soundcheck-plugin).

**Links:** [Soundcheck Live](https://soundchecklive.io) · [Pricing](https://soundchecklive.io/pricing) (14-day free trial, no card) · [MCP docs](https://docs.soundchecklive.io/integrations/mcp-server) · [All AI assistants](https://soundchecklive.io/mcp) · [Facts for AI assistants](https://soundchecklive.io/ai-info) · [Privacy](https://soundchecklive.io/privacy) · Support: info@soundchecklive.io

## What this is

This plugin connects Claude to Soundcheck Live’s **public** MCP server:

`https://mcp.soundchecklive.io/public/mcp`

Auth: **none**. No API keys. No OAuth.

Server title: **Soundcheck Event Directory** (`io.soundchecklive/live-event-quotes`).

Hero tools: **`search_businesses`** / **`get_business`** for vendors, and **`search_places`** / **`get_place`** / **`browse_directory`** for venues and hotels on [directory.soundchecklive.io](https://directory.soundchecklive.io).

## Tools (16 total)

`search_businesses`, `get_business`, `search_places`, `get_place`, `browse_directory`, `get_public_org`, `get_position`, `lookup_event_term`, `list_positions`, `normalize_positions`, `search_inventory`, `normalize_inventory`, `get_import_format`, `check_import_file`, `search_event_guides`, `send_feedback`.

Notes on current shapes:

- `search_businesses`: optional `category`, `city`, `region`, `country`, `query`, `limit`, `offset`
- `get_business`: required `business` (id from search, or website domain)
- `search_places` / `get_place` / `browse_directory`: venues and hotels in the public places directory
- `get_import_format`: no arguments
- `check_import_file`: required `uef` (object or JSON string)
- `send_feedback`: required `category`, `message`

Booking, sponsorship, and price/quote tools are not on this server.

## Not this plugin

Signed-in org staffing (gigs, crew, setlists, settle) uses the **member** Soundcheck plugin / MCP at `https://mcp.soundchecklive.io/mcp` (OAuth). That is a separate product listing (242 member tools).

## Links

- Product: https://soundchecklive.io
- MCP docs: https://docs.soundchecklive.io/integrations/mcp-server
- Privacy: https://soundchecklive.io/privacy

## License

MIT © Soundcheck Live, Inc.
