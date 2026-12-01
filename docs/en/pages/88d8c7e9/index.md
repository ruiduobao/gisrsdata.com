---
title: "GFSAD1000: Cropland Extent 1km Crop Dominance, Global Food-Support Analysis Data [deprecated]"
date: 2026-11-03 12:00:00
---

# GFSAD1000: Cropland Extent 1km Crop Dominance, Global Food-Support Analysis Data [deprecated]

<!-- imgpipe:hero -->
![GFSAD1000: Cropland Extent 1km Crop Dominance, Global Food-Support Analysis Data [deprecated] sample image](/img/datasets/88d8c7e9.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/GFSAD1000_V0); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GFSAD1000: Cropland Extent 1km Crop Dominance, Global Food-Support Analysis Data [deprecated]

## What this dataset is

The GFSAD is a NASA-funded project to provide high-resolution global
cropland data and their water use that contributes towards global food
security in the twenty-first century. The GFSAD products are derived
through multi-sensor remote sensing data (e.g., Landsat, MODIS, AVHRR),
secondary data, and field-plot data and aims at documenting cropland
dynamics.

At a nominal 1km scale, V0.0 provides the spatial distribution of the
five major global cropland types (wheat, rice, corn, barley, and soybeans)
which occupy 60% of all global cropland areas. The map is produced by
overlaying these crops over the remote sensing derived global irrigated and
rainfed cropland area map of the International Water Management Institute.
V0.0 an 8-class product that provides information on global: cropland
extent, crop dominance, irrigated versus rainfed cropping, and cropping
intensity (single, double, triple, and continuous crops). The GFSAD1000
nominal 2010 product was created with data from 2007 to 2012.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2010 (nominal); resolution: 1,000 m.
- Time range: 2010-01-01 to 2011-01-01

## Resolution and specifications

- Spatial resolution: about 1,000 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| landcover | Crop dominance class descriptions | 1000 |  |

## What you can use it for

- Global cropland extent and crop-dominance mapping.
- Assess irrigated versus rainfed agriculture distribution.
- Cropland data for food-security analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/GFSAD1000_V0');
```

- Earth Engine ID: `USGS/GFSAD1000_V0`
- Providers: Global Food Security-support Analysis Data at 30m Project (GFSAD30), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_GFSAD1000_V0

## License and citation

- License: proprietary
- Keywords: agriculture, crop, gfsad, landcover, usgs
- Citation: Thenkabail P.S., Knox J.W., Ozdogan, M., Gumma, M.K., Congalton, R.G., Wu,
Z., Milesi, C., Finkral, A., Marshall, M., Mariotto, I., You, S. Giri, C.
and Nagler, P. 2012. Assessing future risks to agricultural productivity,
water resources and food security: how can remote sensing help?.
Photogrammetric Engineering and Remote Sensing, August 2012 Special Issue
on Global Croplands: Highlight Article. 78(8): 773-782.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2010-01-01 to 2011-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 1000 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Crop Dominance (bands landcover; stretch 0 – 9; palette black, white, green, yellow, brown, orange, forestgreen, darkgreen, darkseagreen, purple). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 0.0; latest-version: USGS_GFSAD1000_V1; successor-version: USGS_GFSAD1000_V1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Global Food Security-support Analysis Data at 30m Project (GFSAD30) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GFSAD1000_V0.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [DESS China Terrace Map v1](/en/pages/3c0d1c61/)
- [Dynamic World V1](/en/pages/a78539ca/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
