---
title: "USGS National Elevation Dataset 1/3 Arc-Second [deprecated]"
date: 2026-11-03 12:00:00
---

# USGS National Elevation Dataset 1/3 Arc-Second [deprecated]

<!-- imgpipe:hero -->
![USGS National Elevation Dataset 1/3 Arc-Second [deprecated] sample image](/img/datasets/74957af4.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NED); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS National Elevation Dataset 1/3 Arc-Second [deprecated]

## What this dataset is

The National Elevation Dataset (NED) used to be* the
primary elevation data product of the USGS. The NED is a seamless
dataset with the best available raster elevation data of the
conterminous United States, parts of Alaska, Hawaii, and some
territorial islands. The NED is derived from diverse source data
that are processed to a common coordinate system and unit of
vertical measure. NED data are distributed in conformance with
the North American Datum of 1983 (NAD 83). All elevation values
are in meters and, over the conterminous United States, are referenced
to the North American Vertical Datum of 1988 (NAVD 88). The vertical
reference will vary in other areas.

*For over 15 years, the NED was the primary elevation data product
of the USGS' National Map. However, it has been renamed and now
considered just one component of elevation in The National
Map after the 3D Elevation Program became operational.

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2012; resolution: about 10 m (1/3 arc-second).
- Time range: 2012-02-07 to 2012-02-07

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
var dataset = ee.Image('USGS/NED');
```

- Earth Engine ID: `USGS/NED`
- Providers: United States Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NED

## License and citation

- License: proprietary
- Keywords: dem, elevation, elevation-topography, geophysical, ned, topography, usgs
- Citation: USGS National Elevation Dataset courtesy of the U.S. Geological Survey

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -171 to 164, latitude -15 to 70. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2012-02-07 to 2012-02-07. [Source: STAC extent.temporal.interval]
- Official visualization parameters: Elevation (bands elevation; stretch 0 – 4000; gamma [1.6]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = Unknown; latest-version: USGS_3DEP_10m_collection; successor-version: USGS_3DEP_10m. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NED.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)
- [How to Download the ASTER Global DEM](/en/pages/da7fa1/)
- [CryoSat-2 Antarctica 1 km DEM](/en/pages/a0390601/)
- [GHSL: Global building volume 1975-2030 (P2023A)](/en/pages/a37f30e2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
