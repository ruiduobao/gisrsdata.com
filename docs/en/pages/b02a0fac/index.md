---
title: "MODIS Terra Daily BAI [deprecated]"
date: 2026-11-03 12:00:00
---

# MODIS Terra Daily BAI [deprecated]

<!-- imgpipe:hero -->
![MODIS Terra Daily BAI [deprecated] sample image](/img/datasets/b02a0fac.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/MOD09GA_BAI); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MODIS Terra Daily BAI [deprecated]

## What this dataset is

The Burn Area Index (BAI) is generated from the Red and
Near-IR bands, and measures the spectral distance of each pixel from a
reference spectral point (the measured reflectance of charcoal).  This
index is intended to emphasize the charcoal signal in post-fire
images. See
[Chuvieco et al. (2002)](https://www.tandfonline.com/doi/abs/10.1080/01431160210153129)
for details. This product is generated from the MODIS/MOD09GA surface reflectance composites.

## Coverage and time range

- Coverage: Coverage: global; time span: 2000 to 2017; resolution: about 463.3 m.
- Time range: 2000-02-24 to 2017-03-30

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| BAI | Burn Area Index | 463.312716528 |  |

## What you can use it for

- Vegetation and surface index analysis
- Fire and snow thematic applications
- Long time-series monitoring

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/MOD09GA_BAI');
```

- Earth Engine ID: `MODIS/MOD09GA_BAI`
- Providers: Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_MOD09GA_BAI

## License and citation

- License: proprietary
- Keywords: bai, daily, global, mod09ga, modis, surface-reflectance, terra, usgs, vegetation-indices
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ESA CCI Above-Ground Biomass for 2007, 2010, 2015-2022 (v6.0)](/en/pages/e9028b43/)
- [GCOM-C/SGLI L3 Leaf Area Index (V1)](/en/pages/099c4e7b/)
- [GCOM-C/SGLI L3 Leaf Area Index (V2)](/en/pages/9acc1a9f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
