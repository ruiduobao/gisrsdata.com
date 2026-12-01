---
title: "Global ALOS Topographic Diversity"
date: 2026-11-03 12:00:00
---

# Global ALOS Topographic Diversity

<!-- imgpipe:hero -->
![Global ALOS Topographic Diversity sample image](/img/datasets/14e817f0.jpg)

*Sample image from the Google Earth Engine data catalog (CSP/ERGo/1_0/Global/ALOS_topoDiversity); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global ALOS Topographic Diversity

## What this dataset is

Topographic diversity (D) is a surrogate variable that represents the variety of temperature and moisture conditions available to species as local habitats. It expresses the logic that a higher variety of topo-climate niches should support higher diversity (especially plant) and support species persistence given climatic change.

To calculate D, the multi-scale Topographic Position Index (mTPI), being a dominant control of soil moisture (T), was used for measuring hillslope position. The mTPI was combined with the square-root transform for mTPI>0 (T') and with the standard deviation of the Continuous Heat-Insolation Load Index (CHILI), calculated at multiple scales (C') as: D = 1 - ((1-T') * (1-C'). It is based on the 30m "AVE" band of JAXA's ALOS DEM (available in EE as JAXA/ALOS/AW3D30_V1_1).

The Conservation Science Partners (CSP) Ecologically Relevant Geomorphology (ERGo) Datasets, Landforms and Physiography contain detailed, multi-scale data on landforms and physiographic (aka land facet) patterns. Although there are many potential uses of these data, the original purpose for these data was to develop an ecologically relevant classification and map of landforms and physiographic classes that are suitable for climate adaptation planning. Because there is large uncertainty associated with future climate conditions and even more uncertainty around ecological responses, providing information about what is unlikely to change offers a strong foundation for managers to build robust climate adaptation plans. The quantification of these features of the landscape is sensitive to the resolution, so we provide the highest resolution possible given the extent and characteristics of a given index.

## Coverage and time range

- Coverage: Global
- Time range: 2006-01-24 to 2011-05-13

## Resolution and specifications

- Spatial resolution: about 270 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| constant | ALOS-derived topographic diversity | 270 |  |

## What you can use it for

- Landform context for climate adaptation planning
- Terrain factors for species distribution and habitat modelling
- Surrogate variables for evapotranspiration and local microclimate

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('CSP/ERGo/1_0/Global/ALOS_topoDiversity');
```

- Earth Engine ID: `CSP/ERGo/1_0/Global/ALOS_topoDiversity`
- Providers: Conservation Science Partners, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/CSP_ERGo_1_0_Global_ALOS_topoDiversity

## License and citation

- License: CC-BY-NC-SA-4.0
- Keywords: aspect, csp, elevation, elevation-topography, ergo, geophysical, global, landforms, slope, topography
- Citation: Theobald, D. M., Harrison-Atlas, D., Monahan, W. B., & Albano, C. M.
(2015). Ecologically-relevant maps of landforms and physiographic diversity
for climate adaptation planning. PloS one, 10(12),
[e0143619](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0143619)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Global ALOS Landforms](/en/pages/960bfb36/)
- [Global ALOS mTPI (Multi-Scale Topographic Position Index)](/en/pages/e565b408/)
- [Global ALOS CHILI (Continuous Heat-Insolation Load Index)](/en/pages/91d663d7/)
- [Global SRTM Topographic Diversity](/en/pages/dd16aaff/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
