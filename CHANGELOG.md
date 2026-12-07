# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.eventmatey.mcp/event-discovery MCP server (v1.0.8). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_events_by_keyword`, `search_events_nearby`, `get_event_details` — the full captured surface, 3 of 3 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `eventscout error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
