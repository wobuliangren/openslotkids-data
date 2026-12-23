# OpenSlotKids — Public Data

Public data behind [OpenSlotKids](https://openslotkids.com), a directory of
licensed child care in Texas. An opening appears only when the center itself
confirms it, by age group, with the confirmation date beside it.

## Source

All records come from the Texas Health and Human Services Commission (HHSC)
child care license dataset (data.texas.gov, CC0 1.0). This repository only
mirrors data that is already public on openslotkids.com. It contains no
code, no credentials, no email addresses, and no director names.

- **14,253** licensed Texas providers tracked (snapshot 2026-12-22)
- Pilot area Tyler–Longview: **142** licensed centers
- License capacity tracked in the pilot: 15,977 slots

## Files

| File | What it is |
| --- | --- |
| `meta.json` | API index: endpoints, counts, license, updated date |
| `pilot-centers.json` | The 142 Tyler–Longview pilot centers (name, city, county, ZIP, capacity, ages served, license issuance date, operation ID) |
| `tx-cities.json` | 820 Texas cities with licensed providers |
| `manifest.json` | Snapshot date and SHA-256 of every file in this set |

The same files are served live at
`https://openslotkids.com/api/v1/meta.json`,
`https://openslotkids.com/api/v1/pilot-centers.json`, and
`https://openslotkids.com/api/v1/tx-cities.json`.

## Machine access (MCP)

The same data is queryable through our public, read-only MCP server —
no login, no key:

- Endpoint: `https://openslotkids-mcp.pages.dev/mcp`
- Tools: `search_childcare_centers`, `get_center_openings`,
  `get_about_overview`
- An unconfirmed center always answers `not_yet_confirmed` — an opening
  count is never invented.

## License

Source license records are CC0 1.0 (Texas HHSC, via data.texas.gov).
Compiled files in this repository are public data, free to reuse with
attribution to OpenSlotKids.
