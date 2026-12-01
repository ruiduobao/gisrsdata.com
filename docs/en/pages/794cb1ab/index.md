---
title: "USGS 3DEP 1m National Map"
date: 2026-11-03 12:00:00
---

# USGS 3DEP 1m National Map

<!-- imgpipe:hero -->
![USGS 3DEP 1m National Map sample image](/img/datasets/794cb1ab.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/3DEP/1m); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS 3DEP 1m National Map

## What this dataset is

This is a tiled collection of images with 1m pixel size from the 3D
Elevation Program (3DEP). The 3DEP data holdings serve as the elevation
layer of The National Map and provide foundational elevation information for
earth science studies and mapping applications in the United States.

The elevations in this DEM represent the topographic bare-earth surface.
USGS standard 1m pixel size DEMs are produced exclusively from high
resolution light detection and ranging (lidar) source data of images with 1m
pixel size or higher resolution. 1m pixel size DEM surfaces are seamless
within collection projects but not necessarily seamless across projects.
The spatial reference used for tiles of the 1m pixel size DEM within the
conterminous United States (CONUS) is Universal Transverse Mercator (UTM) in
units of meters and in conformance with the North American Datum of 1983
(NAD83). All bare earth elevation values are in meters and are referenced to
the North American Vertical Datum of 1988 (NAVD88). Each tile is distributed
in the UTM Zone in which it lies. If a tile crosses two UTM zones, it is
delivered in both zones.
In this and other cases of image overlaps, elevation values might be
slightly different in different images covering the same area.

The 1m pixel size DEM is the highest resolution standard DEM offered in the
3DEP product suite. The 10m 3DEP dataset is available at
[USGS_3DEP_10m_collection](USGS_3DEP_10m_collection).

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2003 to 2025; resolution: 1 m.
- Time range: 2003-07-23 to 2025-04-08

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation (NAVD88) | 1 |  |

## What you can use it for

- US terrain analysis and hydrological modelling.
- Standard DEMs for mapping and engineering applications.
- Query lidar data availability and project metadata.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/3DEP/1m');
```

- Earth Engine ID: `USGS/3DEP/1m`
- Providers: United States Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_1m

## License and citation

- License: proprietary
- Keywords: 3dep, dem, elevation, elevation-topography, geophysical, topography, usgs
- Citation: U.S. Geological Survey, 3D Elevation Program 1-Meter Resolution Digital
Elevation Model.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -171 to 164, latitude -16.6 to 76.9. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2003-07-23 to 2025-04-08. [Source: STAC extent.temporal.interval]
- Official visualization parameters: Elevation (bands elevation; stretch 0 – 3000; palette 21 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_3DEP_1m.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second)](/pages/c6a15fd9/)
- [USGS 3DEP National Map Spatial Metadata 1/3 Arc-Second (10m)](/pages/6e165cb1/)
- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]](/pages/c31e8291/)
- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
