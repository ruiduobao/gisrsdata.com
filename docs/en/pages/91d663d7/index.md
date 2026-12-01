---
title: "Global ALOS CHILI (Continuous Heat-Insolation Load Index)"
date: 2026-11-03 12:00:00
---

# Global ALOS CHILI (Continuous Heat-Insolation Load Index)

<!-- imgpipe:hero -->
![Global ALOS CHILI (Continuous Heat-Insolation Load Index) sample image](/img/datasets/91d663d7.jpg)

*Sample image from the Google Earth Engine data catalog (CSP/ERGo/1_0/Global/ALOS_CHILI); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global ALOS CHILI (Continuous Heat-Insolation Load Index)

## What this dataset is

CHILI is a surrogate for effects of insolation and topographic shading on evapotranspiration represented by calculating insolation at early afternoon, sun altitude equivalent to equinox. It is based on the 30m "AVE" band of JAXA's ALOS DEM (available in EE as JAXA/ALOS/AW3D30_V1_1).

The Conservation Science Partners (CSP) Ecologically Relevant Geomorphology (ERGo) Datasets, Landforms and Physiography contain detailed, multi-scale data on landforms and physiographic (aka land facet) patterns. Although there are many potential uses of these data, the original purpose for these data was to develop an ecologically relevant classification and map of landforms and physiographic classes that are suitable for climate adaptation planning. Because there is large uncertainty associated with future climate conditions and even more uncertainty around ecological responses, providing information about what is unlikely to change offers a strong foundation for managers to build robust climate adaptation plans. The quantification of these features of the landscape is sensitive to the resolution, so we provide the highest resolution possible given the extent and characteristics of a given index.

## Coverage and time range

- Coverage: Global
- Time range: 2006-01-24 to 2011-05-13

## Resolution and specifications

- Spatial resolution: about 90 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| constant | ALOS-derived CHILI index ranging from 0 (very cool) to 255 (very warm). This was rescaled from the [0,1] range in the publication. | 90 |  |

## What you can use it for

- Landform context for climate adaptation planning
- Terrain factors for species distribution and habitat modelling
- Surrogate variables for evapotranspiration and local microclimate

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('CSP/ERGo/1_0/Global/ALOS_CHILI');
```

- Earth Engine ID: `CSP/ERGo/1_0/Global/ALOS_CHILI`
- Providers: Conservation Science Partners, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/CSP_ERGo_1_0_Global_ALOS_CHILI

## License and citation

- License: CC-BY-NC-SA-4.0
- Keywords: aspect, csp, elevation, elevation-topography, ergo, geophysical, global, landforms, slope, topography
- Citation: Theobald, D. M., Harrison-Atlas, D., Monahan, W. B., & Albano, C. M.
(2015). Ecologically-relevant maps of landforms and physiographic diversity
for climate adaptation planning. PloS one, 10(12),
[e0143619](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0143619)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Global ALOS Topographic Diversity](/en/pages/14e817f0/)
- [Global ALOS Landforms](/en/pages/960bfb36/)
- [Global ALOS mTPI (Multi-Scale Topographic Position Index)](/en/pages/e565b408/)
- [Global SRTM Topographic Diversity](/en/pages/dd16aaff/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
