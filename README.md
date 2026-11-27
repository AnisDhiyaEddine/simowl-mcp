# SimOwl travel eSIM: MCP server

<img src="logo.svg" width="64" alt="SimOwl logo" align="right">

**Remote MCP server:** `https://simowl.com/mcp` (Streamable HTTP, no authentication)

Find prepaid travel eSIM plans for 148 countries and 10 regions by destination and trip length, check if a phone supports eSIM, and estimate how much data a trip needs. Works in Claude, ChatGPT, Cursor, VS Code and any MCP client.

Also listed in [Claude's connector directory](https://claude.ai/directory/connectors/simowl).

> This is a hosted server: there is nothing to install. This repository holds its documentation and its [`server.json`](server.json) for the official MCP Registry (`com.simowl/esim`).

## Tools

All tools are read-only and need no account.

| Tool | What it does |
|---|---|
| `find_esim_plans` | eSIM plans for a country or multi-country region, filtered by trip length, data amount or unlimited, cheapest first, priced in the traveller's currency (taxes included). Renders plan cards in Claude (MCP Apps). |
| `list_esim_destinations` | Every country and region covered, with the lowest price of each. |
| `check_phone_esim_support` | Whether a phone model supports eSIM ("iPhone 13", "Galaxy S23", "Pixel 7a", or a model code such as "SM-S911B"). |
| `estimate_trip_data` | How much mobile data a trip needs for light, typical or heavy use, and the plan size to pick. |

The assistant never buys anything: each plan comes with a link that opens it on [simowl.com](https://simowl.com), where the traveller pays (card, Apple Pay, Google Pay, PayPal or a local method such as Pix). The eSIM QR code arrives by email within minutes.

## Setup

**Claude** (web, desktop, mobile): connect SimOwl from the [connector directory](https://claude.ai/directory/connectors/simowl), or Settings → Connectors → Add custom connector → `https://simowl.com/mcp`.

**Claude Code**
```bash
claude mcp add --transport http simowl https://simowl.com/mcp
```

**Cursor** (`~/.cursor/mcp.json`) / **Windsurf** and other clients with remote support
```json
{ "mcpServers": { "simowl": { "url": "https://simowl.com/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)
```json
{ "servers": { "simowl": { "type": "http", "url": "https://simowl.com/mcp" } } }
```

**Clients without remote support** (via [mcp-remote](https://www.npmjs.com/package/mcp-remote))
```json
{ "mcpServers": { "simowl": { "command": "npx", "args": ["-y", "mcp-remote", "https://simowl.com/mcp"] } } }
```

**ChatGPT**: add a remote MCP server / connector with the same URL.

## Example prompts

- "I'm going to Japan for 12 days. Which eSIM should I get?"
- "Does my iPhone 12 support eSIM?"
- "Cheapest unlimited eSIM for a week in Thailand, in USD"
- "Which regions do you cover, and from what price?"

## Privacy and limits

The server receives only the tool arguments (destination, trip length, data amount, phone model, currency), never the conversation, and does not store requests. Rate limit: 120 requests a minute per IP. Details: [privacy policy](https://simowl.com/privacy) · [docs](https://simowl.com/ai-assistants).

## Support

support@simowl.com · [simowl.com](https://simowl.com)

## License

Documentation in this repository: MIT. The hosted service is subject to SimOwl's [terms](https://simowl.com/terms).
