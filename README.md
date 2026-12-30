# JEM.HOUSE MCP server

House prices from manufacturers' own calculators, for AI assistants. A public [MCP](https://modelcontextprotocol.io) server run by [JEM.HOUSE](https://jem.house), a real estate and house-building portal for Estonia, Finland and Latvia.

- **Address:** `https://jem.house/api/mcp` (streamable HTTP)
- **Login:** not needed
- **Official MCP registry:** `house.jem/house-prices`
- **How to connect:** [jem.house/en/mcp](https://jem.house/en/mcp)

## Tools

| Tool | What it does |
|---|---|
| `list_vendors` | Manufacturers whose calculator gives a public price in a country |
| `house_options` | Which parts of a house can be priced, and which cannot |
| `calculate_price` | Price of a rectangular house by size, storeys, roof and openings |
| `send_request` | Sends the buyer's request to a manufacturer. It reaches the manufacturer only after the buyer confirms it by e-mail |

Every price comes from the manufacturer's calculator. If nobody calculates something, the server says so and gives no estimate. As of December 2026 prices are available for light-gauge steel frames in Estonia.

## Connect

For clients that take a JSON configuration with remote servers:

```json
{
  "mcpServers": {
    "jem-house": { "type": "http", "url": "https://jem.house/api/mcp" }
  }
}
```

Claude Code:

```
claude mcp add --transport http jem-house https://jem.house/api/mcp
```

## Try asking

- What would the steel frame of an 8 by 12 m single-storey house in Estonia cost?
- Which manufacturers in Estonia calculate a price?
- What is not included in that price?

## Example

`calculate_price` with

```json
{ "market": "EE", "width_m": 8, "length_m": 12, "storeys": 1, "roof_type": "gable" }
```

returns the manufacturer, the price with VAT, what is and is not included, the assumptions, and a link that opens the same house on jem.house.

A result is a preliminary calculation, not a binding offer.

## More from JEM.HOUSE

- [Property for sale](https://jem.house/en/listings)
- [Jem.index: apartment deal prices in Estonia](https://jem.house/en/jem-index)
- [Privacy](https://jem.house/en/privacy) · [Contact](https://jem.house/en/contact)

This repository holds the description only; the server's source code is not published here.
