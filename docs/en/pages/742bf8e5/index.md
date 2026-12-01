---
title: "LSIB 2017: Large Scale International Boundary Polygons, Detailed"
date: 2026-11-03 12:00:00
---

# LSIB 2017: Large Scale International Boundary Polygons, Detailed

<!-- imgpipe:hero -->
![LSIB 2017: Large Scale International Boundary Polygons, Detailed sample image](/img/datasets/742bf8e5.jpg)

*Sample image from the Google Earth Engine data catalog (USDOS/LSIB/2017); © the data provider.*
<!-- /imgpipe:hero -->

Original name: LSIB 2017: Large Scale International Boundary Polygons, Detailed

## What this dataset is

The United States Office of the Geographer provides
the Large Scale International Boundary (LSIB) dataset. It is derived
from two other datasets: a LSIB line vector file and the World
Vector Shorelines (WVS) from the National Geospatial-Intelligence
Agency (NGA). The interior boundaries reflect U.S. government policies
on boundaries, boundary disputes, and sovereignty. The exterior
boundaries are derived from the WVS; however, the WVS coastline
data is outdated and generally shifted from between several hundred
meters to over a kilometer. Each feature is the polygonal area
enclosed by interior boundaries and exterior coastlines where applicable,
and many countries consist of multiple features, one per disjoint
region. Each of the 180,741 features is a part of the geometry
of one of the 284 countries described in this dataset.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2017; type: vector/table.
- Time range: 2017-12-29 to 2017-12-29

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| OBJECTID | STRING | Object ID |
| COUNTRY_NA | STRING | US-recognized country name |

## What you can use it for

- International boundary mapping and geopolitical analysis.
- Country polygons following US official policy.
- Country boundary base for global statistics.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('USDOS/LSIB/2017');
```

- Earth Engine ID: `USDOS/LSIB/2017`
- Providers: United States Department of State, Office of the Geographer, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2017

## License and citation

- License: proprietary
- Keywords: borders, countries, dos, infrastructure-boundaries, political, table, usdos
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2017-12-29 to 2017-12-29. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): There are no restrictions on use of this US public domain data. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 2017; latest-version: USDOS_LSIB_2017; predecessor-version: USDOS_LSIB_2013. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Department of State, Office of the Geographer (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USDOS/USDOS_LSIB_2017.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [LSIB 2013: Large Scale International Boundary Polygons, Detailed [deprecated]](/pages/2a74780c/)
- [ESA WorldCereal AEZ v100](/en/pages/1c72ec66/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Country Boundaries](/en/pages/6acf3380/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, First-Level Administrative Units](/en/pages/b2ab3105/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
