# OpenSlotKids MCP Server

**OpenSlotKids is a public, read-only Model Context Protocol (MCP) server**
for finding licensed Texas child care providers and checking openings that
providers themselves have confirmed, by age group, with the confirmation
date beside each opening. It is listed in the official MCP Registry as
`io.github.wobuliangren/openslotkids`.

- **MCP endpoint (Streamable HTTP):** `https://openslotkids-mcp.pages.dev/mcp`
- **Authentication:** none — no login, no API key
- **Website:** [OpenSlotKids](https://openslotkids.com)
- This repository is the public data mirror behind the server; the MCP
  server itself is hosted remotely at the endpoint above, so there is
  nothing to install or run locally.

## Set up the MCP server

Claude Code:

```bash
claude mcp add --transport http openslotkids https://openslotkids-mcp.pages.dev/mcp
```

Cursor, Claude Desktop, or any MCP client that reads an `mcpServers` JSON
config:

```json
{
  "mcpServers": {
    "openslotkids": {
      "url": "https://openslotkids-mcp.pages.dev/mcp"
    }
  }
}
```

VS Code:

```bash
code --add-mcp '{"name":"openslotkids","type":"http","url":"https://openslotkids-mcp.pages.dev/mcp"}'
```

Then ask your assistant, for example: “Find licensed child care centers in
Tyler, Texas that take infants” or “Does this provider have confirmed
openings for toddlers?”

## MCP tools

| Tool | What it does |
| --- | --- |
| `search_childcare_centers` | Find licensed Texas child care providers by area, city, provider type, name, age group, schedule, or subsidy acceptance |
| `get_center_openings` | Check one provider's confirmed openings by age group; an unconfirmed provider answers `not_yet_confirmed` — an opening count is never invented |
| `get_area_overview` | Count licensed child care operations in a Texas city, or across the listed cities and live areas |
| `estimate_child_care_cost` | Convert a weekly rate a provider quoted you into monthly-average and yearly totals, or range the starting monthly tuition providers themselves listed for a city and age group — an estimate, never a quote, and no made-up averages |

All four tools are read-only. Licensed capacity is never reported as a
confirmed opening.

## Public data

Public data behind [OpenSlotKids](https://openslotkids.com), a directory of
Texas child care providers (Licensed, Registered and Listed on the state
record). An opening appears only when the provider itself
confirms it, by age group, with the confirmation date beside it.

## Source

All records come from the Texas Health and Human Services Commission (HHSC)
child care license dataset (data.texas.gov, CC0 1.0). This repository only
mirrors data that is already public on openslotkids.com. It contains no
code, no credentials, no email addresses, and no director names.

- **14,249** Texas providers on the state record, all credential types
  (Licensed, Registered and Listed; snapshot 2027-01-01)
- Pilot area Tyler–Longview: **142** licensed centers
- Capacity on the state record in the pilot area: 15,977 places
- The live site covers 8,522 providers in Tyler–Longview, San Antonio,
  Houston and Dallas–Fort Worth (directory snapshot 2026-12-31); this
  mirror is the statewide HHSC snapshot below, not the live directory

## Files

| File | What it is |
| --- | --- |
| `meta.json` | API index: endpoints, counts, license, updated date |
| `pilot-centers.json` | The 142 Tyler–Longview Licensed Centers in this snapshot (name, city, county, ZIP, capacity, ages served, credential issuance date, operation ID) |
| `tx-cities.json` | 819 Texas cities with providers on the state record |
| `manifest.json` | Snapshot date and SHA-256 of every file in this set |

Live directory data (four areas, 8,522 providers) is served at
`https://openslotkids.com/api/v1/meta.json`; the files in this mirror are
the dated statewide snapshot described above and can differ from live.

## License

Source license records are CC0 1.0 (Texas HHSC, via data.texas.gov).
Compiled files in this repository are public data, free to reuse with
attribution to OpenSlotKids.
