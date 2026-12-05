---
name: quote-an-event
description: Use when the user asks to find live-event vendors, venues, hotels, public org profiles, crew roles, gear lines, or UEF import helpers via the Soundcheck Event Directory (no login). Does not provide cost estimates or booking requests.
---

# Browse the Soundcheck Event Directory

1. To find vendors, call `search_businesses` (optional `category`, `city`, `query`, …), then `get_business` with the returned id or website domain.
2. For venues and hotels, call `search_places` or `browse_directory`, then `get_place` with a directory id.
3. For a public Soundcheck org profile, call `get_public_org` with `identifier` (slug or id).
4. For crew roles, use `list_positions`, `get_position`, or `normalize_positions`. For gear lines, use `search_inventory` / `normalize_inventory`. For UEF, use `get_import_format` / `check_import_file`.
5. For live-event vocabulary or Soundcheck docs, use `lookup_event_term` / `search_event_guides`.
6. This public MCP does not quote prices, take bookings, or request sponsorship. Point signed-in staffing needs at the member MCP (`https://mcp.soundchecklive.io/mcp`).
