---
title: "Overture Maps - Places: Place"
date: 2026-11-03 12:00:00
---

# Overture Maps - Places: Place

<!-- imgpipe:hero -->
![Overture Maps - Places: Place sample image](/img/datasets/fe31a17a.jpg)

*Sample image from the Google Earth Engine data catalog (overture-maps/places_place); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Overture Maps - Places: Place

## What this dataset is

The Overture Maps Places theme contains more than 64 million point
representations of real-world entities: businesses, schools, hospitals,
religious organizations, landmarks, mountain peaks, and much more.

Each place record includes location coordinates, names, categories,
contact information (websites, social media, emails, phones), brand
information, addresses, and operating status. A confidence score
indicates the certainty of each place's existence.

This dataset is part of the Overture Maps Foundation's collaborative
effort to develop interoperable open map data. The data is released
monthly and always reflects the most recent release.

Data source: [Overture Maps Foundation](https://overturemaps.org/)

Documentation: [Places Theme Guide](https://docs.overturemaps.org/guides/places/)

BigQuery table: `bigquery-public-data.overture_maps.place`

## Coverage and time range

- Coverage: Spatial: global; temporal: Jul 2023 to present (monthly releases); format: point vectors (BigQuery table).
- Time range: 2023-07-01 to present

## Resolution and specifications

- Data type: bigquery_table, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| addresses | RECORD_LIST | The addresses of the place. Array of address records, each containing: freeform (street address text), locality (city/town name), postcode, region (administrative region code, e.g., "US-NY"), and country (ISO country code, e.g., "US"). |
| bbox | RECORD | Bounding box of the feature geometry. Record with fields: xmin (minimum longitude), xmax (maximum longitude), ymin (minimum latitude), ymax (maximum latitude). |
| brand | RECORD | The brand of the place. Record containing: names (brand name container with primary and common names) and wikidata (Wikidata identifier for the brand). Places with multiple brands are represented as separate place entries. |
| categories | RECORD | The categories of the place. Record containing: primary (the main category of the place) and alternate (array of additional applicable categories). Complete list available on [GitHub](https://github.com/OvertureMaps/schema/blob/main/docs/schema/concepts/by-theme/places/overture_categories.csv). |
| confidence | DOUBLE | The confidence of the existence of the place. A number between 0 and 1, where higher values indicate greater certainty. |
| emails | RECORD_LIST | The email addresses associated with the place. Array of records containing email address strings. |
| geometry | GEOMETRY | Point geometry in WGS84 (EPSG:4326). |
| id | STRING | A feature ID. This may be an ID associated with the Global Entity Reference System (GERS). |
| names | RECORD | The names of the place. Record containing: primary (main name), common (translations by language code, e.g., "es" for Spanish), and rules (array of naming variants such as short forms or abbreviations). |
| operating_status | STRING | Indicates operating status of a place. Possible values: 'open', 'permanently_closed', or 'temporarily_closed'. |
| phones | RECORD_LIST | The phone numbers associated with the place. Array of records containing phone number strings. |
| socials | RECORD_LIST | The social media profiles of the place. Array of records containing URLs to social media pages. |
| sources | RECORD_LIST | Source attribution for the feature properties. Array of records, each containing: property (property name in JSON Pointer notation), dataset (source dataset name), and record_id (identifier in the source dataset). |
| version | INT | Version number of the feature, incremented in each Overture release where geometry or attributes changed. |
| websites | RECORD_LIST | The websites associated with the place. Array of records containing URLs to the place's websites. |

## What you can use it for

- Global place (POI) data applications.
- Open place data for maps and location services.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('overture-maps/places_place');
```

- Earth Engine ID: `overture-maps/places_place`
- Providers: Overture Maps Foundation, CARTO, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/overture-maps_places_place

## License and citation

- License: ODbL-1.0
- Keywords: global, infrastructure-boundaries, map, population, urban
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): from 2023-07-01, ongoing (no end date in STAC). [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): [ODbL-1.0](https://spdx.org/licenses/ODbL-1.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = latest. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Overture Maps Foundation (licensor, producer); CARTO (processor); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/overture-maps/overture-maps_places_place.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)
- [LandScan High Definition Data for Ukraine, January 2022](/en/pages/c7a57ce4/)
- [TIGER: 2020 Tabulation (Census) Block ](/en/pages/17e8e957/)
- [TIGER: US Census 5-digit ZIP Code Tabulation Areas 2020](/en/pages/c4396997/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
