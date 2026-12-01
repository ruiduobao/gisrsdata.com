---
title: "KBDI: Keetch-Byram Drought Index"
date: 2026-11-03 12:00:00
---

# KBDI: Keetch-Byram Drought Index

<!-- imgpipe:hero -->
![KBDI: Keetch-Byram Drought Index sample image](/img/datasets/ba005b82.jpg)

*Sample image from the Google Earth Engine data catalog (UTOKYO/WTLAB/KBDI/v1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: KBDI: Keetch-Byram Drought Index

## What this dataset is

Keetch-Byram Drought Index (KBDI) is a continuous reference scale for estimating the dryness of
the soil and duff layers. The index increases for each day without rain (the amount of increase
depends on the daily high temperature) and decreases when it rains. This system is based
primarily on recent rainfall patterns. It is a measure of meteorological drought; it reflects
water gain or loss within the soil.

The scale ranges from 0 (no moisture deficit) to 800 (extreme drought). The range of the index
is determined by assuming that there is 20 cm of moisture in a saturated soil that is readily
available to the vegetation (Keetch and Byram, 1968). KBDI is world widely used for drought
monitoring for national weather forecast, wildfire prevention and usefully especially in regions
with rain-fed crops.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2007 to 2026; resolution: 4,000 m.
- Time range: 2007-01-01 to 2026-11-01

## Resolution and specifications

- Spatial resolution: about 4,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| KBDI | Keetch-Byram Drought Index | 4000 |  |

## What you can use it for

- Meteorological drought monitoring and early warning.
- Drought index for wildfire prevention.
- Drought-risk assessment for rain-fed croplands.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('UTOKYO/WTLAB/KBDI/v1');
```

- Earth Engine ID: `UTOKYO/WTLAB/KBDI/v1`
- Providers: Institute of Industrial Science, The University of Tokyo, Japan, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UTOKYO_WTLAB_KBDI_v1

## License and citation

- License: CC-BY-4.0
- Keywords: drought, fire, kbdi, lst-derived, rainfall, utokyo, wtlab
- Citation: Wataru Takeuchi, Soni Darmawan, Rizatus Shofiyati, Mai Van Khiem, Kyaw San Oo, Uday Pimple
and Suthy Heng, 2015. Near-real time meteorological drought monitoring and early warning
system for croplands in Asia.
36th Asian conference on remote sensing (ACRS): Manila, Philippines, Oct. 20, 2015.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude 60 to 180, latitude -60 to 60. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2007-01-01 to 2026-11-17. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 4000 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: KBDI (bands KBDI; stretch 0 – 800; palette 0000ff, 33ccff, 339933, ffff00, cc9900, cc6600, ff0000). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Institute of Industrial Science, The University of Tokyo, Japan (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UTOKYO/UTOKYO_WTLAB_KBDI_v1.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [FIRMS: Fire Information for Resource Management System](/en/pages/4ae50fa9/)
- [FireCCI51: MODIS Fire_cci Burned Area Pixel Product, Version 5.1](/en/pages/2a6e2416/)
- [GOES-16 FDCC Series ABI Level 2 Fire/Hot Spot Characterization CONUS](/en/pages/fdfe82fc/)
- [GOES-16 FDCF Series ABI Level 2 Fire/Hot Spot Characterization Full Disk](/en/pages/a85f942c/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
