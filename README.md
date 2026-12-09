<img width="200" height="2268" alt="image" src="https://github.com/user-attachments/assets/f90e511f-4485-4189-a94a-81f822458785" /># 2taxi.hk  — MCP Server 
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

# Available Tools

| Tool | Description |
|------|-------------|
| `quote_taxi_ride` | Instant HKD fare quotes using official Hong Kong Transport Department metered rates (or 3+ hour charters), including automatic statutory tunnel tolls (Cross-Harbour, Tai Lam, Tate's Cairn, Lion Rock, Aberdeen, Shing Mun, Tsing Sha, Central Kowloon Bypass) and Airport Carpark No. 1 pickup packages. |
| `confirm_taxi_booking` | Submits an approved quote to 2taxi Customer Service dispatch (`accepted` automatically for pickups 180+ minutes ahead; `requested` with a default 3-minute coordination window for ASAP rides). Requires an active passenger contact (WhatsApp, WeChat, or Email). |
| `get_booking_status` | Retrieves live booking status, assigned driver licence plate, ETA, or Airport Carpark No. 1 bay details. |
| `extend_asap_request` | Extends or reactivates an ASAP ride request window if the passenger agrees to wait longer. |
| `request_booking_change` | Alerts 2taxi Customer Service when a passenger requests a schedule, pickup, or vehicle modification on an active booking. |
| `cancel_taxi_booking` | Cancels a pending quote or active booking with matching passenger contact verification. |
| `create_user_api_key` | Self-provisions a personal `sk_2taxi_...` Bearer API key linked to a passenger's WhatsApp, WeChat, or Email. |

---

## Vehicle Selection Guidance

| Vehicle | Best For |
|----------|----------|
| `classic` | Everyday city trips |
| `hybrid` | Airport trips with extra luggage |
| `ev4` | Passengers specifically requesting an electric vehicle |
| `wheelchair` | Wheelchair-accessible transport |
| `ev6` | Families and small groups |
| `bigbee` | Large luggage loads, airport transfers, and group travel |
