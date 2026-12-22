# @pipeworx/eu-ets-registry

EU Emissions Trading System account holders and installations, with verified emissions, free allocation and allowances surrendered per year, from the European Commission's Union Registry public data.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5766+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `ets_holder_installations(holder?, lei?, installation?, installation_id?, country?, limit?)` - find ETS account holders (with LEI where the registry holds it) and their installations, with country, activity type and first/last emission year. Use it to map a listed company to the legal entities that hold ETS accounts.
- `ets_emissions(holder?, lei?, installation?, installation_id?, country?, from_year?, to_year?, installations_limit?)` - verified emissions (tCO2e), free allocation and allowances surrendered per year, as totals across the matched installations and per installation (largest emitters first), with the registry snapshot date. Also returns `surrendered_minus_verified`, computed here: allowances surrendered minus verified emissions for the year. A name with no entry answers `found:false, reason:"not_found"`.

## Auth

Keyless. Each call reads the published extracts live; nothing is stored.

## Notes

The registry's official compliance status code is not included. `surrendered_minus_verified` is a figure computed from surrendered allowances and verified emissions; it is not the registry's own compliance status. Listed groups hold accounts through subsidiaries, so search the operating company name (for example "Enel Produzione") rather than the parent. Installation ids repeat across national registries, so `installation_id` needs `country`.

## Data sources

European Commission (DG CLIMA), Union Registry public data: account holders and installations, and yearly verified emissions, allocation and surrenders.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "eu-ets-registry": {
      "url": "https://gateway.pipeworx.io/eu-ets-registry/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/eu-ets-registry/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/eu-ets-registry/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/eu-ets-registry/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5766+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/ets_holder_installations \
  -H 'Content-Type: application/json' \
  -d '{"holder":"Enel Produzione"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/ets_holder_installations`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-eu-ets-registry` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/eu-ets-registry/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "eu-ets-registry": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-eu-ets-registry"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Eu Ets Registry data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
