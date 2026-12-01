---
title: "REMA Strips 8m"
date: 2026-11-03 12:00:00
---

# REMA Strips 8m

<!-- imgpipe:hero -->
![REMA Strips 8m sample image](/img/datasets/8f5528a7.jpg)

*Sample image from the Google Earth Engine data catalog (UMN/PGC/REMA/V1/8m); © the data provider.*
<!-- /imgpipe:hero -->

Original name: REMA Strips 8m

## What this dataset is

The Reference Elevation Model of Antarctica (REMA) is a high resolution,
time-stamped Digital Surface Model (DSM) of Antarctica at 2-meter and 8-meter
spatial resolutions.

Strip DEM files correspond to the overlapping area of the input stereoscopic
imagery pair strips as they are collected by DigitalGlobe's constellation
of polar-orbiting satellites. Strip DEM dimensions will vary according to
the satellite sensor that acquired the images and the off-nadir angle of
collection. Most strips are between 13 km and 17 km in width, and 110 km
and 120 km in length.

## Coverage and time range

- Coverage: Spatial: Antarctica; temporal: 2009 to 2018; resolution: 8 m.
- Time range: 2009-01-01 to 2018-01-01

## Resolution and specifications

- Spatial resolution: about 8 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation | 8 |  |
| matchtag | Bitmask raster indicating DEM pixels processing | 8 |  |

## What you can use it for

- Polar terrain analysis and glacier research.
- High-resolution elevation for polar expeditions and mapping.
- Monitor polar surface elevation change.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('UMN/PGC/REMA/V1/8m');
```

- Earth Engine ID: `UMN/PGC/REMA/V1/8m`
- Providers: University of Minnesota Polar Geospatial Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UMN_PGC_REMA_V1_8m

## License and citation

- License: proprietary
- Keywords: dem, elevation-topography, geophysical, pgc, rema, umn
- Citation: Howat, I. M., Porter, C., Smith, B. E., Noh, M.-J., and Morin, P.:
The Reference Elevation Model of Antarctica, The Cryosphere, 13, 665-674, 2019.

- DOI: 10.5194/tc-13-665-2019

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -88.3 to -53.8. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2009-01-01 to 2018-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 8 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Elevation (bands elevation; stretch -50 – 1000; palette 0d13d8, 60e1ff, ffffff). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): National Science Foundation (PGC's primary funding source) policy requires researchers to acknowledge NSF support in all publications, web pages, and media interviews. By using PGC data in Earth Engine, users agree to cite PGC and its sponsorship by the NSF. The original source of any third-party data supplied by PGC must also be properly attributed. For more information see the PGC's [Acknowledgement Policy](https://www.pgc.umn.edu/guides/user-services/acknowledgement-policy/). (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = V1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of Minnesota Polar Geospatial Center (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UMN/UMN_PGC_REMA_V1_8m.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ArcticDEM Mosaic V4.1](/pages/7ffa5c19/)
- [ArcticDEM Strips](/pages/c2e20357/)
- [REMA Mosaic](/pages/74767b42/)
- [REMA Strips 2m](/pages/21b57013/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
