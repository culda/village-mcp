# Village MCP server

Free, read-only MCP server for pregnancy and postnatal classes in London, New
York and Paris, with published prices, plus UK employer maternity pay. No
account, no key.

- MCP (Streamable HTTP): `https://getvillageapp.com/village/mcp`
- OpenAPI 3.1: `https://getvillageapp.com/api/public/openapi.json`
- Docs and setup for each assistant: https://getvillageapp.com/village/connect

## Tools

| Tool | What it does |
|---|---|
| `find_pregnancy_classes` | Classes, courses and physios by city, category, area, stage, format, price |
| `list_coverage` | Cities, boroughs and arrondissements, categories, counts |
| `get_pregnancy_class_prices` | Median prices and price transparency per city and category |
| `lookup_uk_employer_maternity_pay` | Enhanced maternity pay at large UK employers, on any salary |
| `list_guides` / `get_guide` | Sourced guides: best classes by city, costs, trimester guide |

Every listing carries the provider's published price (or none), the source page
and the date checked. General information, not medical, legal or financial advice.

## Install

Claude Code:

```sh
claude mcp add --transport http village https://getvillageapp.com/village/mcp
```

Any MCP client:

```json
{ "mcpServers": { "village": { "url": "https://getvillageapp.com/village/mcp" } } }
```

Gemini CLI: `gemini extensions install https://github.com/culda/village-mcp`

## Files

- `server.json`: official MCP Registry entry
- `gemini-extension.json`: Gemini CLI extension
- `.cursor-plugin/plugin.json` + `mcp.json`: Cursor Marketplace (also Grok Bot)

Privacy: https://getvillageapp.com/app/privacy · Terms: https://getvillageapp.com/app/terms ·
Contact: hello@getvillageapp.com
