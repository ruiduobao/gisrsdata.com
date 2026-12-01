---
title: "WAPOR Dekadal Interception 2.0"
date: 2026-11-03 12:00:00
---

# WAPOR Dekadal Interception 2.0

<!-- imgpipe:hero -->
![WAPOR Dekadal Interception 2.0 sample image](/img/datasets/78d6d9a1.jpg)

*Sample image from the Google Earth Engine data catalog (FAO/WAPOR/2/L1_I_D); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WAPOR Dekadal Interception 2.0

## What this dataset is

The interception (I) data component (dekadal, in mm/day) represents the evaporation
of intercepted rainfall from the vegetation canopy. Interception is the process
where rainfall is captured by the leaves. Part of this captured rainfall will
evaporate again. The value of each pixel represents the average daily evaporated
interception for that specific dekad.

## Coverage and time range

- Coverage: WaPOR project coverage area
- Time range: 2009-01-01 to 2023-03-01

## Resolution and specifications

- Spatial resolution: about 248.2 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| L1_I_D | Interception (Dekadal) [mm] | 248.2 |  |

## What you can use it for

- Irrigation water use and water productivity assessment
- Crop water demand and irrigation scheduling
- Drought monitoring and agricultural water management

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('FAO/WAPOR/2/L1_I_D');
```

- Earth Engine ID: `FAO/WAPOR/2/L1_I_D`
- Providers: FAO UN, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/FAO_WAPOR_2_L1_I_D

## License and citation

- License: proprietary
- Keywords: agriculture, fao, wapor, water, water-vapor
- Citation: FAO 2018. WaPOR Database Methodology: Level 1. Remote Sensing for Water Productivity
Technical Report: Methodology Series. Rome, FAO. 72 pages.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [WAPOR Actual Evapotranspiration and Interception 2.0](/pages/f46d014b/)
- [WAPOR Actual Evapotranspiration and Interception 3.0](/pages/aca03f09/)
- [WAPOR Daily Reference Evapotranspiration 2.0](/pages/8bd45090/)
- [WAPOR Daily Reference Evapotranspiration 3.0](/pages/c0820d5a/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
