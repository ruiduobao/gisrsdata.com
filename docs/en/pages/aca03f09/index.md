---
title: "WAPOR Actual Evapotranspiration and Interception 3.0"
date: 2026-11-03 12:00:00
---

# WAPOR Actual Evapotranspiration and Interception 3.0

<!-- imgpipe:hero -->
![WAPOR Actual Evapotranspiration and Interception 3.0 sample image](/img/datasets/aca03f09.jpg)

*Sample image from the Google Earth Engine data catalog (FAO/WAPOR/3/L1_AETI_D); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WAPOR Actual Evapotranspiration and Interception 3.0

## What this dataset is

The actual evapotranspiration and interception (ETIa) (dekadal, in mm/day)
is the sum of the soil evaporation (E), canopy transpiration (T), and
evaporation from rainfall intercepted by leaves (I). The value of each pixel
represents the average daily ETIa in a given dekad.

## Coverage and time range

- Coverage: WaPOR project coverage area
- Time range: 2018-01-01 to 2026-10-11

## Resolution and specifications

- Spatial resolution: about 326.13 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| L1-AETI-D | Actual Evapotranspiration and Interception (Dekadal) [mm] | 326.13 |  |

## What you can use it for

- Irrigation water use and water productivity assessment
- Crop water demand and irrigation scheduling
- Drought monitoring and agricultural water management

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('FAO/WAPOR/3/L1_AETI_D');
```

- Earth Engine ID: `FAO/WAPOR/3/L1_AETI_D`
- Providers: FAO UN, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/FAO_WAPOR_3_L1_AETI_D

## License and citation

- License: proprietary
- Keywords: agriculture, fao, wapor, water, water-vapor
- Citation: FAO 2018. WaPOR Database Methodology: Level 1. Remote Sensing for Water
Productivity Technical Report: Methodology Series. Rome, FAO. 72 pages.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [WAPOR Actual Evapotranspiration and Interception 2.0](/pages/f46d014b/)
- [WAPOR Daily Reference Evapotranspiration 2.0](/pages/8bd45090/)
- [WAPOR Daily Reference Evapotranspiration 3.0](/pages/c0820d5a/)
- [WAPOR Dekadal Evaporation 2.0](/pages/35b35c74/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
