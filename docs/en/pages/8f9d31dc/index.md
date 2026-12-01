---
title: "Landsat Global Land Survey 2005, Landsat 5+7 scenes"
date: 2026-11-03 12:00:00
---

# Landsat Global Land Survey 2005, Landsat 5+7 scenes

<!-- imgpipe:hero -->
![Landsat Global Land Survey 2005, Landsat 5+7 scenes sample image](/img/datasets/8f9d31dc.jpg)

*Sample image from the Google Earth Engine data catalog (LANDSAT/GLS2005); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Landsat Global Land Survey 2005, Landsat 5+7 scenes

## What this dataset is

The GLS2005 data set is a collection of 9500
orthorectified leaf-on medium-resolution satellite images collected between
2004 and 2007 and covering the Earth's land masses. GLS2005 uses mainly Landsat
5 and gap-filled Landsat 7 data with EO-1 ALI and Terra ASTER data filling in
any data holes.

This dataset contains images from just the L5 TM and L7 ETM+ sensors, and only the 6 bands that those two sensors have in common: 10, 20, 30, 40, 50, and 70.

## Coverage and time range

- Coverage: Coverage: global land; time span: 2003 to 2008; resolution: 30 m.
- Time range: 2003-07-29 to 2008-07-29

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| 10 | Blue | 30 | 0.45 - 0.52 &mu;m |
| 20 | Green | 30 | 0.52 - 0.60 &mu;m |
| 30 | Red | 30 | 0.63 - 0.69 &mu;m |
| 40 | Near infrared | 30 | 0.76 - 0.90 &mu;m |
| 50 | Shortwave infrared 1 | 30 | 1.55 - 1.75 &mu;m |
| 70 | Shortwave infrared 2 | 30 | 2.08 - 2.35 &mu;m |

## What you can use it for

- Historical Landsat imagery analysis
- Long-term land-cover change backtracking
- Global Land Survey baseline data

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('LANDSAT/GLS2005');
```

- Earth Engine ID: `LANDSAT/GLS2005`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_GLS2005

## License and citation

- License: PDDL-1.0
- Keywords: gls, landsat, radiance, satellite-imagery, usgs
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)
- [Cloud Score+ S2_HARMONIZED V1](/en/pages/4a61128e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
