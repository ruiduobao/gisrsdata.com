---
title: "NLCD 2019: USGS National Land Cover Database, 2019 release"
date: 2026-11-03 12:00:00
---

# NLCD 2019: USGS National Land Cover Database, 2019 release

<!-- imgpipe:hero -->
![NLCD 2019: USGS National Land Cover Database, 2019 release sample image](/img/datasets/c162d55c.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2019_REL/NLCD); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NLCD 2019: USGS National Land Cover Database, 2019 release

## What this dataset is

NLCD (the National Land Cover Database) is a 30-m Landsat-based land cover
database spanning 8 epochs (2001, 2004, 2006, 2008, 2011, 2013, 2016, and
2019). A ninth epoch for 2021 is also available
[here](USGS_NLCD_RELEASES_2021_REL_NLCD). The images rely on the
imperviousness data layer for the urban classes and on a decision-tree
classification for the rest.

This dataset has one image for the continental US for each epoch.
Alaska, Hawaii, and Puerto Rico data can be found in the previous
[2016 NLCD release](USGS_NLCD_RELEASES_2016_REL).

NLCD products are created by the Multi-Resolution Land Characteristics
(MRLC) Consortium, a partnership of federal agencies led by the
U.S. Geological Survey.

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 2001 to 2019 (eight epochs); resolution: 30 m.
- Time range: 2001-01-01 to 2019-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| landcover | All images include the landcover classification scheme described in the [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description). The legends are also available as metadata on each image. The classes in the product legend are given below. | 30 |  |
| impervious | Percent of the pixel covered by developed impervious surface. | 30 |  |
| impervious_descriptor | Defines which impervious layer pixels are roads and provides the best fit description for impervious pixels that are not roads. | 30 |  |

## What you can use it for

- US land-cover change analysis.
- Land-cover data for urban planning and ecological assessment.
- Analyse impervious-surface and tree-canopy change.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2019_REL/NLCD');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2019_REL/NLCD`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2019_REL_NLCD

## License and citation

- License: CC0-1.0
- Keywords: blm, landcover, landuse-landcover, mrlc, nlcd, usgs
- Citation: Dewitz, J., and U.S. Geological Survey, 2021, National Land Cover Database (NLCD)
2019 Products (ver. 2.0, June 2021): U.S. Geological Survey data release,
[doi:10.5066/P9KZCM54](https://doi.org/10.5066/P9KZCM54)

- DOI: 10.5066/P9KZCM54

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: impervious = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -130.24 to -63.66, latitude 21.75 to 50. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2001-01-01 to 2019-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Landcover (bands landcover; stretch 0 – 95; palette 20 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information is federally created data and therefore reside in the public domain and may be used, transferred, or reproduced without copyright restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/centers/eros/data-citation) is available. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 2019_REL; latest-version: USGS_NLCD_RELEASES_2019_REL_NLCD; predecessor-version: USGS_NLCD_RELEASES_2016_REL. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2019_REL_NLCD.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
