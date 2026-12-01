---
title: "WAPOR Dekadal Reference Evapotranspiration 3.0"
date: 2026-11-03 12:00:00
---

# WAPOR Dekadal Reference Evapotranspiration 3.0

<!-- imgpipe:hero -->
![WAPOR Dekadal Reference Evapotranspiration 3.0 sample image](/img/datasets/7fbd6267.jpg)

*Sample image from the Google Earth Engine data catalog (FAO/WAPOR/3/L1_RET_D); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WAPOR Dekadal Reference Evapotranspiration 3.0

## What this dataset is

Reference evapotranspiration (RET) is defined as the evapotranspiration from a
hypothetical reference crop and it simulates the behaviour of a well-watered
grass surface. The value of each pixel represents the average of the daily
reference evapotranspiration for that specific dekad.

## Coverage and time range

- Coverage: WaPOR project coverage area
- Time range: 2018-01-01 to 2026-10-21

## Resolution and specifications

- Spatial resolution: about 18,924 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| L1-RET-D | Reference Evapotranspiration (Dekadal) [mm] | 18924 |  |

## What you can use it for

- Irrigation water use and water productivity assessment
- Crop water demand and irrigation scheduling
- Drought monitoring and agricultural water management

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('FAO/WAPOR/3/L1_RET_D');
```

- Earth Engine ID: `FAO/WAPOR/3/L1_RET_D`
- Providers: FAO UN, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/FAO_WAPOR_3_L1_RET_D

## License and citation

- License: proprietary
- Keywords: agriculture, fao, wapor, water, water-vapor
- Citation: FAO 2018. WaPOR Database Methodology: Level 1. Remote Sensing for Water  
Productivity Technical Report: Methodology Series. Rome, FAO. 72 pages.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [WAPOR Actual Evapotranspiration and Interception 2.0](/pages/f46d014b/)
- [WAPOR Actual Evapotranspiration and Interception 3.0](/pages/aca03f09/)
- [WAPOR Daily Reference Evapotranspiration 2.0](/pages/8bd45090/)
- [WAPOR Daily Reference Evapotranspiration 3.0](/pages/c0820d5a/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
