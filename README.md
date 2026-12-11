# App Store App Details MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-app-store-app-details/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-app-store-app-details) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-app-store-app-details%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-app-store-app-details&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-app-store-app-details)](https://www.npmjs.com/package/@mambalabsdev/mcp-app-store-app-details) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-app-store-app-details)](https://www.npmjs.com/package/@mambalabsdev/mcp-app-store-app-details) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-app-store-app-details)](https://github.com/mambalabsdev/mcp-app-store-app-details/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-app-store-app-details) <a href="https://serverdex.io/server/com-mambabuilt-mcp-app-store-app-details?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="App Store App Details: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs App Store App Details actor on Apify. iOS App Store apps as rows.

![App Store App Details output sample](docs/screenshots/app-store-app-details.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes App Store IDs, URLs, bundle IDs, developer IDs, or search terms and returns one row per iOS app with its App Store details: rating, ratings count, price, category, version, update date, and developer website.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-app-store-app-details": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-app-store-app-details"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `get_app_store_app_details` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Get the App Store rating, ratings count, and last update date for Spotify (324684580) and Instagram (com.burbn.instagram)."
- "Search the US App Store for meditation apps and list the top 20 with rating and price."

## Tool

`get_app_store_app_details`. One tool. Example arguments:

```json
{
  "apps": [
    "324684580"
  ]
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `apps` | array | no | App Store IDs (324684580), App Store URLs (https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580), or bundle IDs (com.spotify.client). |
| `developers` | array | no | Optional. Developer IDs (324684583) or App Store developer page URLs (https://apps.apple.com/us/developer/spotify/id324684583). Names are not accepted; the ID is the number after id in the developer page URL, or developer_id on any app row. |
| `search_terms` | array | no | Optional. Keywords to search the App Store with, for example meditation or budget tracker. One term per item; a term may hold commas. Apps come back in Apple's search order. |
| `country` | string | no | 2 letter country code for the App Store, for example US, GB, DE. Prices, currency, ratings count, and availability follow it. Default US. |
| `max_apps_per_developer` | number | no | Apps to return for each developer. Default 20, maximum 200. |
| `max_results_per_search` | number | no | Apps to return for each search term, in Apple's order. Default 20, maximum 200. |
| `include_description` | boolean | no | true (default) or false. false leaves the long description empty to keep rows small. The price is the same. |
| `track_changes` | boolean | no | true or false (default). true keeps each app's last score, ratings count, and version in a key-value store in your own Apify account, so the next run with the same state_key fills previous_version, score_change, ratings_count_change, and first_seen_at. Schedule the run to watch apps. |
| `state_key` | string | no | Optional. Name of the history, so separate schedules keep separate histories. Letters, digits, and dashes. Default default. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `app-row`, one app with its details | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `query`, one answered call to Apple (a developer, a search term, or up to 100 app IDs) | $0.003 | $0.00285 | $0.0027 | $0.00255 |
| `apify-actor-start`, per run start | $0.004 | $0.004 | $0.004 | $0.004 |

Missing apps, refused calls, and refused input are free. Each answered call to Apple is one query event on its summary row. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/app-store-app-details](https://apify.com/mambalabs/app-store-app-details)

## License

MIT. See [LICENSE](LICENSE).
