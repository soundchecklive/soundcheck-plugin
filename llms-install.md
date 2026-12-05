# Installing the Soundcheck MCP servers

Soundcheck Live runs two hosted remote MCP servers over Streamable HTTP. There is nothing to clone, build, or install, and no API keys.

## 1. Soundcheck Event Directory (public, no sign-in)

- URL: `https://mcp.soundchecklive.io/public/mcp`
- Transport: Streamable HTTP
- Auth: none

Searches venues, crew hotels and event businesses by city and category, plus crew-role, gear and import-format references and live-event guides.

## 2. Soundcheck: Live Event Ops (signed-in users)

- URL: `https://mcp.soundchecklive.io/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.0 (dynamic client registration, PKCE). Do not add an Authorization header or ask the user for a token.

The first time the client connects, it opens a browser window to sign in at `accounts.soundchecklive.io`. Tools that change data or message people ask for confirmation first.

## Cline

Add this to `cline_mcp_settings.json` (merge into any existing `mcpServers` object):

```json
{
  "mcpServers": {
    "soundcheck-public": {
      "type": "streamableHttp",
      "url": "https://mcp.soundchecklive.io/public/mcp"
    },
    "soundcheck": {
      "type": "streamableHttp",
      "url": "https://mcp.soundchecklive.io/mcp"
    }
  }
}
```

If you only need the public directory, add just `soundcheck-public`. For `soundcheck`, Cline shows an Authenticate button for the server; click it and sign in with your Soundcheck account.

## Other MCP clients

Any client that supports remote Streamable HTTP servers can use the same two URLs. Clients that only support stdio can bridge with `npx -y mcp-remote https://mcp.soundchecklive.io/public/mcp`.

## Verify

- Public: list tools on `soundcheck-public`; you should see directory and reference tools without signing in.
- Member: after sign-in, list tools on `soundcheck`; you should see gig, crew and call-list tools.

Docs: https://docs.soundchecklive.io/integrations/mcp-server
