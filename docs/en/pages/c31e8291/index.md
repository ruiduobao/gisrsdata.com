---
title: "USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]"
date: 2026-11-03 12:00:00
---

# USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]

<!-- imgpipe:hero -->
![USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated] sample image](/img/datasets/c31e8291.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/3DEP/10m); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]

## What this dataset is

This is the seamless 3DEP DEM dataset for the U.S.
with full coverage of the 48 conterminous states, Hawaii, and
U.S. territories. Alaska coverage is partially available now and is being
expanded to statewide coverage as part of the Alaska Mapping Initiative.
Ground spacing is approximately 10 meters north/south, but variable
east/west due to convergence of meridians with latitude.

Spatial metadata dataset is ingested as a separate asset
[USGS_3DEP_10m_metadata](USGS_3DEP_10m_metadata).

The 1m dataset is ingested
as [USGS_3DEP_1m](USGS_3DEP_1m).

Dataset uploaded by [Farmers Business Network](https://fbn.com).

## Coverage and time range

- Coverage: Spatial: United States; temporal: 1998 to 2020; resolution: about 10 m (1/3 arc-second).
- Time range: 1998-08-16 to 2020-05-06

## Resolution and specifications

- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation | 10.2 |  |

## What you can use it for

- US terrain analysis and hydrological modelling.
- Standard DEMs for mapping and engineering applications.
- Query lidar data availability and project metadata.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/3DEP/10m');
```

- Earth Engine ID: `USGS/3DEP/10m`
- Providers: United States Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m

## License and citation

- License: proprietary
- Keywords: 3dep, dem, elevation, elevation-topography, geophysical, topography, usgs
- Citation: U.S. Geological Survey, 3D Elevation Program 10-Meter Resolution Digital Elevation Model.

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -171 to 164, latitude -16.6 to 76.9. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1998-08-16 to 2020-05-06. [Source: STAC extent.temporal.interval]
- Official visualization parameters: Elevation (bands elevation; stretch 0 – 4000; gamma [1.6]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 1.0; latest-version: USGS_3DEP_10m_collection; predecessor-version: USGS_NED; successor-version: USGS_3DEP_10m_collection. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_3DEP_10m.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second)](/pages/c6a15fd9/)
- [USGS 3DEP 1m National Map](/pages/794cb1ab/)
- [USGS 3DEP National Map Spatial Metadata 1/3 Arc-Second (10m)](/pages/6e165cb1/)
- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
