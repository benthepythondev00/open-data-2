# Install Open Data 2 MCP in Cline

Open Data 2 MCP is a hosted remote MCP server with 20 read-only tools for public open data. It returns live JSON rows from MET Norway weather and ocean forecasts, the Minneapolis Institute of Art, MusicBrainz, NASA EONET and POWER, NCBI ClinVar and Gene, NHL scoreboards, NOAA solar flares and tides, the Nobel Prize API, OBIS, Open-Meteo, Open Tree of Life, OpenF1, OpenLigaDB, ORCID and the Paleobiology Database. It runs on our own Apify Actors, so Cline needs no source account, API key or cookie.

- Server page and API key: https://mcpize.com/mcp/open-data-2
- Repository: https://github.com/benthepythondev00/open-data-2
- Endpoint: `https://open-data-2.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans on MCPize: Free 50 calls/month, Pro $9/month for 1,234 calls, Business $29/month for 3,977 calls.

## 1. Get a free MCPize key

Open https://mcpize.com/mcp/open-data-2 and create a free MCPize key. Every tool call counts as one MCPize call. The Free plan includes 50 calls a month and needs no card.

The endpoint requires this key on every request. A request without the Authorization header returns HTTP 401 with message `Bearer token required`.

If the user already gave you a key, use it. Otherwise ask the user for their `MCPIZE_API_KEY` or put the placeholder `YOUR_MCPIZE_API_KEY` in the config and tell the user to replace it before the first tool call.

## 2. Add the server to Cline

Cline reads this file and `README.md`. Use one method. Cline for VS Code, Cursor and Windsurf uses the same MCP settings.

### Option A: Cline CLI

```bash
cline mcp add open-data-2 https://open-data-2.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

Check the saved entry:

```bash
cline config mcp --json
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`).

### Option B: Cline settings JSON

Open the Cline panel, click the MCP Servers icon, open Configure, and click Configure MCP Servers. Add this entry under `mcpServers` in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "open-data-2": {
      "type": "streamableHttp",
      "url": "https://open-data-2.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Cline runs in, or replace `${env:MCPIZE_API_KEY}` with your MCPize key. Cline expects `"type": "streamableHttp"` for a remote Streamable HTTP server. A generic `"type": "http"` value is not valid in `cline_mcp_settings.json`, and omitting `type` defaults to legacy SSE.

### Option C: Cline Remote Servers tab

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `open-data-2`
3. Server URL: `https://open-data-2.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

## 3. Verify the connection

Ask Cline:

"List the tools from open-data-2."

Cline should show 20 read-only tools. Then ask:

"Run get_met_no_weather_forecast with limit 1."

The result should include one Oslo row with `time`, `air_temperature`, `relative_humidity`, `wind_speed`, `air_pressure_at_sea_level`, `longitude`, `latitude`, `units`, `source` and `scraped_at`. A real call on 2026-12-23 returned `time` `2026-12-23T20:00:00Z`, `air_temperature` 5, `relative_humidity` 96.2 and `wind_speed` 3.6.

Another quick check is:

"Run search_mia_artworks with query Monet and limit 2."

The result should include two Minneapolis Institute of Art rows with `object_id`, `title`, `artist`, `date`, `medium`, `classification`, `object_name`, `dimensions`, `department`, `accession_number`, `rights_type`, `object_url`, `source` and `scraped_at`.

A third check is:

"Run get_noaa_solar_flares with limit 1."

The result should include one NOAA GOES solar flare row with `begin_time`, `max_time`, `end_time`, `begin_class`, `max_class`, `current_class`, `satellite`, `source` and `scraped_at`.

A request without an Authorization header returns HTTP 401 `Bearer token required`. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

## Tools

Weather, ocean and climate:

- `get_met_no_weather_forecast`: MET Norway hourly location forecast for Oslo with temperature, humidity, wind speed, wind direction, pressure, units, source and scrape time.
- `get_met_no_ocean_forecast`: MET Norway ocean forecast for the Oslo coast with water temperature, wave height, wave direction, water speed, coordinates, units and source.
- `get_nasa_power_climate`: NASA POWER daily climate for a latitude, longitude and date range with measurements, units, community and source.
- `get_open_meteo_forecast`: Open-Meteo hourly temperature forecast for Berlin with time, temperature, unit, latitude, longitude, timezone and source.

Space, earth and water observations:

- `get_nasa_natural_events`: NASA EONET natural events such as storms, wildfires, volcanoes and icebergs with event id, title, description, categories, geometry date and type, coordinates, sources and event URL.
- `get_noaa_solar_flares`: Latest NOAA GOES solar X-ray flares with begin, max and end times, classes, satellite, X-ray long values, source and scrape time.
- `get_noaa_tides`: NOAA CO-OPS water level observations or predictions for a station with station name, coordinates, observed time, value, sigma, quality flags, datum, units and station URL.

Arts, music and humanities:

- `search_mia_artworks`: Minneapolis Institute of Art artwork search with object id, title, artist, date, medium, classification, object name, dimensions, department, accession number, rights type and object URL.
- `search_musicbrainz_artists`: MusicBrainz artist search with artist id, name, sort name, type, country, area, disambiguation, score, begin and end dates, ended flag and artist URL.
- `search_nobel_laureates`: Nobel Prize laureates since 1901 with name, birth and death places, prize records, motivations and laureate URL.

Life sciences, research and paleontology:

- `search_ncbi_clinvar_variants`: NCBI ClinVar variant search with ClinVar variation id, query, record URL, source and scrape time.
- `search_ncbi_genes`: NCBI Gene search with gene id, query, record URL, source and scrape time.
- `search_obis_marine_species`: OBIS marine occurrences with scientific and accepted names, taxonomy, coordinates, depth, event date, dataset name, id, DOI, license and dataset URL.
- `search_open_tree_of_life`: Open Tree of Life name matches for five reference species with OTT id, taxonomy sources, synonym flag, score, flags and rank.
- `search_orcid_researchers`: ORCID public registry researcher search with ORCID iD, profile URI, host, search query, source and scrape time.
- `search_paleobiology_occurrences`: Paleobiology Database fossil occurrences with occurrence and collection id, accepted and identified names, taxonomic rank and label, ages, country, coordinates, reference details and record URL.

Sports:

- `get_nhl_scoreboard_now`: Today's NHL scoreboard rows with teams, scores, status, start time and venue.
- `get_nhl_scoreboard`: NHL schedule rows with game ids, team ids, season, game date and type, game state, start time and game center link.
- `get_openf1_drivers`: OpenF1 Formula 1 drivers for a session or the latest session with driver number, full name, acronym, team name and colour, country code and headshot URL.
- `get_openligadb_matches`: OpenLigaDB football matches with league, season, matchday, kickoff time, team names, results, goals, location and source.

## Limits

- Every call returns at most 20 rows.
- Some sources are narrow by design: MET Norway location and ocean forecasts are for Oslo, Open-Meteo is for Berlin and one forecast day, NASA POWER defaults to Sofia, Open Tree of Life resolves five reference species, OpenF1 defaults to the latest session and NOAA tides read one station at a time.
- One tool call counts as 1 MCPize subscription call, regardless of row count within the cap.
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls.
- Values use the source's own formats. Fields a source does not publish can be null. Upstream failures and sources with no live rows return a tool error with the HTTP status or a message.
- No result is cached or reused across subscribers.
- Calls usually finish in 2 to 30 seconds. NASA POWER can take up to 60 seconds, so set the Cline timeout to at least 180 seconds.

## Example prompts for Cline

- "Get the MET Norway weather forecast for Oslo with temperature and wind speed for the next few hours."
- "Show the MET Norway ocean forecast wave height and sea water temperature for the Oslo coast."
- "Find Monet artworks in the Minneapolis Institute of Art with medium and object URLs."
- "Search MusicBrainz for Radiohead and return the artist id, country and begin date."
- "List open NASA EONET natural events with coordinates and source links."
- "Get NASA POWER daily temperature and precipitation for Sofia from 20260701 to 20260703."
- "Find ClinVar variations for BRCA1[gene] and NCBI Gene ids for BRCA1."
- "Show today's NHL scores and the full NHL schedule game state."
- "Get the latest NOAA solar flare classes and San Francisco tide water levels."
- "Find Nobel laureates named Einstein with their prize motivation and birth country."
- "Search OBIS marine occurrences for Delphinus and the Open-Meteo Berlin temperature forecast."
- "Match Homo sapiens in the Open Tree of Life and get Formula 1 drivers for the latest session."
- "Get Bundesliga 2025 match results from OpenLigaDB and ORCID researchers named John Smith."
- "Search Paleobiology Database Dinosauria occurrences from the Cretaceous."

## Help and disclosure

Server page and billing: https://mcpize.com/mcp/open-data-2

Privacy policy: https://mcpize.com/privacy

Support: open an issue at https://github.com/benthepythondev00/open-data-2/issues or email benthepythondev0@gmail.com.

Independent server by benthepythondev. Not affiliated with or endorsed by MET Norway, Minneapolis Institute of Art, MusicBrainz, NASA, NCBI, NHL, NOAA, Nobel Prize, OBIS, Open-Meteo, Open Tree of Life, OpenF1, OpenLigaDB, ORCID or the Paleobiology Database. The same data is available through Apify Actors: https://apify.com/benthepythondev
