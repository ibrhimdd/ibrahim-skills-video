---
name: muse-mcp-connector
description: Configure and troubleshoot the hosted useapi.net Muse MCP server for an MCP-compatible AI agent. Use when connecting Codex, Claude Code, Cursor, or another supported client to Muse.
---

# Muse MCP Connector

## Requirements
- A Muse account configured with the useapi service.
- A useapi.net API token.
- An MCP-compatible client that supports Streamable HTTP.
- Permission to store the token securely.

## Workflow
1. Read the current setup guide: https://useapi.net/docs/api-muse-v1/mcp
2. Confirm the user understands useapi.net is a third-party provider, not Meta.
3. Add the hosted endpoint https://api.useapi.net/v1/muse/mcp to the MCP client.
4. Supply the token as an Authorization: Bearer header using the client's secure configuration or environment-secret facility.
5. Never paste a real token into a committed config file, chat transcript, or repository.
6. Restart or reload the MCP client and check that the server connects.
7. Test with a low-impact request and inspect the returned result.
8. Explain that tool availability, Muse account allowance, and useapi limits still apply.

## Claude Code example
~~~bash
claude mcp add --transport http useapi-muse https://api.useapi.net/v1/muse/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
~~~

Replace the placeholder locally; do not commit a real token.

## References
- https://useapi.net/docs/api-muse-v1/mcp
- https://github.com/useapi/muse-api
