# OpenSlotKids — Public Data

Public data behind [OpenSlotKids](https://openslotkids.com), a directory of
Texas child care providers (Licensed, Registered and Listed on the state
record). An opening appears only when the provider itself
confirms it, by age group, with the confirmation date beside it.

## Source

All records come from the Texas Health and Human Services Commission (HHSC)
child care license dataset (data.texas.gov, CC0 1.0). This repository only
mirrors data that is already public on openslotkids.com. It contains no
code, no credentials, no email addresses, and no director names.

- **14,253** Texas providers on the state record, all credential types
  (Licensed, Registered and Listed; snapshot 2026-12-24)
- Pilot area Tyler–Longview: **142** licensed centers
- Capacity on the state record in the pilot area: 15,977 places
- The live site covers 8,525 providers in Tyler–Longview, San Antonio,
  Houston and Dallas–Fort Worth (directory snapshot 2026-12-18); this
  mirror is the statewide HHSC snapshot below, not the live directory

## Files

| File | What it is |
| --- | --- |
| `meta.json` | API index: endpoints, counts, license, updated date |
| `pilot-centers.json` | The 142 Tyler–Longview Licensed Centers in this snapshot (name, city, county, ZIP, capacity, ages served, credential issuance date, operation ID) |
| `tx-cities.json` | 820 Texas cities with providers on the state record |
| `manifest.json` | Snapshot date and SHA-256 of every file in this set |

Live directory data (four areas, 8,525 providers) is served at
`https://openslotkids.com/api/v1/meta.json`; the files in this mirror are
the dated statewide snapshot described above and can differ from live.

## Machine access (MCP)

The same data is queryable through our public, read-only MCP server —
no login, no key:

- Endpoint: `https://openslotkids-mcp.pages.dev/mcp`
- Tools: `search_childcare_centers`, `get_center_openings`,
  `get_about_overview`
- An unconfirmed provider always answers `not_yet_confirmed` — an opening
  count is never invented.

## License

Source license records are CC0 1.0 (Texas HHSC, via data.texas.gov).
Compiled files in this repository are public data, free to reuse with
attribution to OpenSlotKids.
