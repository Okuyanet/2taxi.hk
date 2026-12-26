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
      "url": "https://mcp.2taxi.hk/quote"
    }
  }
}
```
# Available Tools

| Tool | Description |
|------|-------------|
| `get_current_hk_time` | Returns exact current date, day of week, and time in Hong Kong (`Asia/Hong_Kong`, UTC+08:00) before quoting or booking. |
| `get_hk_smart_taxi_guide` | Returns HKSAR smart taxi & transit guidance (6-seater vs BigBee XL luggage capacity, Airport Express vs taxi, cash/payment rules, taxi zones, and Cap. 374 child seat rules). |
| `quote_taxi_ride` | Instant HKD fare quotes using official Hong Kong Transport Department metered rates (or 3+ hour charters), including automatic statutory tunnel tolls, Airport Carpark No. 1 pickup packages, and `smart_taxi_comparison` when higher-capacity vehicles beat multiple standard taxis. |
| `confirm_taxi_booking` | Submits an approved quote to 2taxi Customer Service dispatch (`accepted` automatically for pickups 180+ minutes ahead; `requested` with a default 3-minute coordination window for ASAP rides). Requires an active passenger contact (WhatsApp or Email). |
| `get_booking_status` | Retrieves live booking status, assigned driver licence plate, ETA, or Airport Carpark No. 1 bay details. |
| `extend_asap_request` | Extends or reactivates an ASAP ride request window if the passenger agrees to wait longer. |
| `request_booking_change` | Alerts 2taxi Customer Service when a passenger requests a schedule, pickup, or vehicle modification on an active booking. |
| `cancel_taxi_booking` | Cancels a pending quote or active booking with matching passenger contact verification. |
| `create_user_api_key` | Self-provisions a personal `sk_2taxi_...` Bearer API key linked to a passenger's WhatsApp or Email. |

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

License
MIT License — © Cecee Limited
