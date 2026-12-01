---
title: "MODIS Aqua Daily NDVI [deprecated]"
date: 2026-11-03 12:00:00
---

# MODIS Aqua Daily NDVI [deprecated]

<!-- imgpipe:hero -->
![MODIS Aqua Daily NDVI [deprecated] sample image](/img/datasets/3c0a518e.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/MYD09GA_NDVI); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MODIS Aqua Daily NDVI [deprecated]

## What this dataset is

The Normalized Difference Vegetation Index is
generated from the Near-IR and Red bands of each scene as (NIR - Red) /
(NIR + Red), and ranges in value from -1.0 to 1.0. This product is generated from the MODIS/MYD09GA surface reflectance composites.

## Coverage and time range

- Coverage: Coverage: global; time span: 2002 to 2017; resolution: about 463.3 m.
- Time range: 2002-07-04 to 2017-03-30

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| NDVI | Normalized Difference Vegetation Index | 463.312716528 |  |

## What you can use it for

- Vegetation and surface index analysis
- Fire and snow thematic applications
- Long time-series monitoring

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/MYD09GA_NDVI');
```

- Earth Engine ID: `MODIS/MYD09GA_NDVI`
- Providers: Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_MYD09GA_NDVI

## License and citation

- License: proprietary
- Keywords: aqua, daily, global, modis, myd09ga, ndvi, surface-reflectance, usgs, vegetation-indices
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ESA CCI Above-Ground Biomass for 2007, 2010, 2015-2022 (v6.0)](/en/pages/e9028b43/)
- [GCOM-C/SGLI L3 Leaf Area Index (V1)](/en/pages/099c4e7b/)
- [GCOM-C/SGLI L3 Leaf Area Index (V2)](/en/pages/9acc1a9f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
