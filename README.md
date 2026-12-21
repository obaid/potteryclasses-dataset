# Pottery Studios, Ceramics Classes & Paint-Your-Own-Pottery in the US and Canada — open dataset

**920 pottery studios, ceramics shops and paint-your-own-pottery places** across 61 US states, Canadian provinces and territories (DC included), exported from the live directory **[PotteryClasses.fyi](https://potteryclasses.fyi)**. Free to download as CSV and GeoJSON under the [ODbL 1.0](LICENSE). Data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

- 🌐 Browse it on the site: **[potteryclasses.fyi](https://potteryclasses.fyi)**, with a page for every listing and a city page for every city with 3+ listings
- 📄 [`potteryclasses.csv`](potteryclasses.csv): one row per place (920 rows)
- 🗺️ [`potteryclasses.geojson`](potteryclasses.geojson): the same rows as GeoJSON points (WGS84)
- 🔄 Snapshot date: 2026-12-21

## What's in it

This dataset lists pottery and ceramics studios, pottery shops and paint-your-own-pottery studios in the United States (772 rows) and Canada (148 rows). Every row links to its page on [PotteryClasses.fyi](https://potteryclasses.fyi) (`listing_url`), its city page where one exists (`city_url`), and its source element on OpenStreetMap (`osm_url`).

### Categories

| category | meaning | rows |
|---|---|---|
| `studio` | pottery / ceramics studio | 508 |
| `shop` | pottery or ceramics shop | 336 |
| `paint-your-own` | paint-your-own-pottery studio | 76 |

### Columns

| column | description | non-empty rows |
|---|---|---|
| `id` | Stable identifier: the OpenStreetMap element (`node/123`, `way/123`, `relation/123`) | 920 |
| `name` | Place name as tagged in OpenStreetMap | 920 |
| `category` | Type of place (see categories below) | 920 |
| `address` | Formatted street address, when tagged | 627 |
| `street` | Street and house number, when tagged | 619 |
| `postcode` | ZIP or postal code, when tagged | 465 |
| `city` | City or town the listing is filed under on the site | 920 |
| `state` | US state or Canadian province/territory | 920 |
| `state_code` | Two-letter state/province code | 920 |
| `country` | `US` or `CA` | 920 |
| `lat` | Latitude (WGS84) | 920 |
| `lon` | Longitude (WGS84) | 920 |
| `website` | Website, when tagged | 382 |
| `phone` | Phone number, when tagged | 281 |
| `opening_hours` | Opening hours in OSM `opening_hours` syntax, when tagged | 227 |
| `osm_type` | OSM element type | 920 |
| `osm_id` | OSM element id | 920 |
| `osm_url` | Link to the element on openstreetmap.org | 920 |
| `listing_url` | The listing's page on the directory site | 920 |
| `city_url` | The city page on the directory site (cities with 3+ listings have their own page) | 296 |

Empty cells mean the tag isn't present in OpenStreetMap yet. Multi-value fields are semicolon-separated in the CSV and plain values in the GeoJSON.

## Top cities

- [New York, New York](https://potteryclasses.fyi/new-york/new-york/) (24 listings)
- [Toronto, Ontario](https://potteryclasses.fyi/ontario/toronto/) (21 listings)
- [San Francisco, California](https://potteryclasses.fyi/california/san-francisco/) (18 listings)
- [Seattle, Washington](https://potteryclasses.fyi/washington/seattle/) (17 listings)
- [Vancouver, British Columbia](https://potteryclasses.fyi/british-columbia/vancouver/) (11 listings)
- [Ottawa, Ontario](https://potteryclasses.fyi/ontario/ottawa/) (8 listings)
- [Montreal, Quebec](https://potteryclasses.fyi/quebec/montreal/) (6 listings)
- [San Diego, California](https://potteryclasses.fyi/california/san-diego/) (6 listings)
- [Chicago, Illinois](https://potteryclasses.fyi/illinois/chicago/) (6 listings)
- [Calgary, Alberta](https://potteryclasses.fyi/alberta/calgary/) (5 listings)

See every state and province at [potteryclasses.fyi/states/](https://potteryclasses.fyi/states/).

## Source and method

1. **Source:** [OpenStreetMap](https://www.openstreetmap.org/), queried through the Overpass API or, when it is unavailable, the QLever or Sophox OSM SPARQL endpoints.
2. **Selection:** places tagged `craft=pottery`, `shop=pottery` or `craft=ceramics`, plus places whose names identify them as a pottery, ceramics or clay studio, class, school or workshop (non-pottery businesses such as hotels, offices and dental labs are filtered out).
3. **Cleaning:** names, addresses and contact fields are normalized from OSM tags. Each place is assigned to a US state or Canadian province using accurate boundary polygons (with an `addr:state` tie-break near borders) and to a city from its address or official place boundaries. Places outside the US and Canada are dropped.
4. **Privacy:** only places are included. Email addresses and raw OSM tags are left out of this export.
5. **Export:** the same snapshot that powers [PotteryClasses.fyi](https://potteryclasses.fyi) is written to CSV and GeoJSON.

## Update cadence

PotteryClasses.fyi refreshes its OpenStreetMap snapshot weekly. This repository is re-exported from the site's snapshot periodically, and each commit records the snapshot date. For the most current view of any place, use its `listing_url` or the [live directory](https://potteryclasses.fyi).

## Corrections

The data comes from OpenStreetMap, so the best fix is to edit the place directly on [openstreetmap.org](https://www.openstreetmap.org/) (follow the row's `osm_url`). You can also report a problem or add a place through [potteryclasses.fyi/add-a-listing/](https://potteryclasses.fyi/add-a-listing/) or [potteryclasses.fyi/contact/](https://potteryclasses.fyi/contact/).

## License and attribution

This dataset is made available under the **[Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/)**; see [LICENSE](LICENSE). It is derived from OpenStreetMap data, **© OpenStreetMap contributors**, <https://www.openstreetmap.org/copyright>.

If you use or redistribute it, you must:
- credit "© OpenStreetMap contributors" with a link to <https://www.openstreetmap.org/copyright>,
- keep any adapted database you share under the ODbL (share-alike),
- keep it open (you may not apply technical restrictions that limit the rights above).

We'd also appreciate a link to [PotteryClasses.fyi](https://potteryclasses.fyi).

## Citation

> PotteryClasses.fyi (2026). *Pottery Studios, Ceramics Classes & Paint-Your-Own-Pottery in the US and Canada* [Data set]. Snapshot 2026-12-21. https://potteryclasses.fyi — https://github.com/obaid/potteryclasses-dataset. Data © OpenStreetMap contributors, ODbL 1.0.

```bibtex
@misc{potteryclasses_dataset_2026,
  title        = {Pottery Studios, Ceramics Classes & Paint-Your-Own-Pottery in the US and Canada},
  author       = {PotteryClasses.fyi},
  year         = {2026},
  howpublished = {\url{https://github.com/obaid/potteryclasses-dataset}},
  note         = {Snapshot 2026-12-21. Derived from OpenStreetMap, © OpenStreetMap contributors, ODbL 1.0. https://potteryclasses.fyi}
}
```
