# Changelog

## 0.1.0 (2026-12-15)

- First release: a forwarding client for the hosted com.faceabot/youtube MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_youtube_transcript`, `list_channel_videos` — the kept captured surface, 2 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `tubescript error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
