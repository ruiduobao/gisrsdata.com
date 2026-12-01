---
title: "Farmscapes 2020 Vectorised"
date: 2026-11-03 12:00:00
---

# Farmscapes 2020 Vectorised

<!-- imgpipe:hero -->
![Farmscapes 2020 Vectorised sample image](/img/datasets/bf7bee38.jpg)

*Sample image from the Google Earth Engine data catalog (projects/nature-trace/assets/farmscapes/england_v1_0_vectorised); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Farmscapes 2020 Vectorised

## What this dataset is

This is the vectorised version of the [Farmscapes 2020](projects_nature-trace_assets_farmscapes_england_v1_0)
raster dataset. It provides polygon geometries representing fine-scale
semi-natural landscape features (specifically hedgerows, woodland, and stone
walls) across England's agricultural landscapes. This dataset was developed
in collaboration with the Oxford Leverhulme Centre for Nature Recovery to
serve as a baseline for applications including landscape restoration,
biodiversity monitoring, and ecological connectivity analysis.

It is derived by vectorising the high-resolution (25cm) Farmscapes 2020
probability maps, filtered to exclude 'hedge gap' features, and simplified
to retain only the feature classification attribute.

**Limitations**

* Geographic Scope: Model performance is reduced in dense urban
environments and mountainous areas, which were underrepresented in the
training data that focused primarily on rural landscapes.
* Temporal Accuracy: The source imagery was captured between 2018 and 2020.
Consequently, the dataset does not account for landscape changes that have
occurred since this period.
* Class-Specific performance: The stone wall class exhibits lower
accuracy compared to woodland and hedgerows, a result of
significant class imbalance in the training data.

## Coverage and time range

- Coverage: Spatial: England; temporal: 2018 to 2020; format: polygon vectors.
- Time range: 2018-01-01 to 2020-12-31

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| feature_name | STRING | The type of the landscape feature: "hedgerow", "copse", "linear_woodland", "stone wall", or "woodland". |

## What you can use it for

- Semi-natural feature mapping in agricultural landscapes.
- Baseline for biodiversity monitoring and ecological connectivity analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('projects/nature-trace/assets/farmscapes/england_v1_0_vectorised');
```

- Earth Engine ID: `projects/nature-trace/assets/farmscapes/england_v1_0_vectorised`
- Providers: Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_farmscapes_england_v1_0_vectorised

## License and citation

- License: CC-BY-4.0
- Keywords: biodiversity, climate, conservation, ecological-connectivity, forest, landuse-landcover, table
- Citation: Michelangelo Conserva, Alex Wilson, Charlotte Stanton, Vishal Batchu, Varun
Gulshan , "Mapping Farmed Landscapes from Remote Sensing" (in review).
[doi:10.48550/arXiv.2506.13993](https://doi.org/10.48550/arXiv.2506.13993),


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Farmscapes 2020](/pages/2e23eef3/)
- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [DESS China Terrace Map v1](/en/pages/3c0d1c61/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
