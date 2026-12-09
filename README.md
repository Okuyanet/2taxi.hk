# 2taxi.hk  — MCP Server 
Designed for AI agents to quote, book, coordinate and track Hong Kong taxi journeys on behalf of users. Get instant fare quotes and arrange bookings with licensed taxis through a driver-based dispatch network, backed by live customer-service coordination and booking status updates.

## Remote Endpoint

- **Streamable HTTP URL:** `https://mcp.2taxi.hk/quote`
- **A2A Agent Card:** `https://mcp.2taxi.hk/.well-known/agent.json`
- **Authentication:** None required for standard quoting and booking (`Bearer` API key optional via `create_user_api_key` for higher personal rate limits).

## Quick Connect (MCP Client Config)

```json
{
  "mcpServers": {
    "2taxi-hk": {
      "type": "streamable-http",
      "url": "[https://mcp.2taxi.hk/quote](https://mcp.2taxi.hk/quote)"
    }
  }
}

