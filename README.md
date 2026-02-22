# mcp-norwegian-weather 🇳🇴🌤️

MCP server for Norwegian weather data using **MET Norway Locationforecast 2.0** (the API behind yr.no).

## Tools

- **current_weather** — Current conditions for any Norwegian location
- **weather_forecast** — Hourly forecast up to 72 hours ahead

## Features

- 30+ built-in Norwegian cities (Oslo, Bergen, Tromsø, Lofoten, Svalbard...)
- Geocoding fallback for any Norwegian location
- Coordinate input support (lat,lon)
- MET Norway's symbol codes mapped to readable descriptions

## Usage

```json
{
  "mcpServers": {
    "norwegian-weather": {
      "command": "node",
      "args": ["/path/to/mcp-norwegian-weather/src/index.js"]
    }
  }
}
```

## Data Source

[MET Norway Locationforecast 2.0](https://api.met.no/weatherapi/locationforecast/2.0/documentation) — free, requires User-Agent identification (included). Powers yr.no, one of the world's most accurate weather services.

## Part of the Nordic MCP Suite

This is one of several Nordic MCP servers. See [mcp-nordic](https://github.com/robobobby/mcp-nordic) for the unified meta-server.

## License

MIT
