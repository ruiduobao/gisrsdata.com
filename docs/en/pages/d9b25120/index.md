---
title: "Global Annual Mangrove Extent (1984-2023)"
date: 2026-11-03 12:00:00
---

# Global Annual Mangrove Extent (1984-2023)

<!-- imgpipe:hero -->
![Global Annual Mangrove Extent (1984-2023) sample image](/img/datasets/d9b25120.jpg)

*Sample image from the Google Earth Engine data catalog (projects/mangrovedatahub2/assets/CGMD-Extent30); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global Annual Mangrove Extent (1984-2023)

## What this dataset is

The CGMD-Extent30 (Continuous Global Mangrove Dynamics-Annual Mangrove Extent at 30-m resolution) dataset provides global annual mangrove extent from 1984 to 2023. 
The dataset is distributed as a single Earth Engine `FeatureCollection`, with each feature representing a mapped mangrove polygon for a specific year.

The dataset was generated from long-term Landsat time-series observations within the Google Earth Engine platform. 
We first mapped mangrove extent for three baseline periods, representing the 1980s, 2010, and 2023, using cloud-free Landsat composites, 
prior global mangrove maps, automatically derived training samples, localized machine-learning classifiers, and post-classification refinements. 
True mangrove loss and gain between baseline periods were then identified using a change-detection procedure, 
and annual mangrove extent maps for intervening years were reconstructed using a temporal consistency algorithm.

The dataset was validated using independent reference samples. For static mangrove extent, 
global user's and producer's accuracies were approximately 90%. For mangrove change, including loss and gain, 
user's and producer's accuracies were approximately 80%.

This dataset is designed to support large-scale analyses of long-term mangrove area dynamics, 
including loss, gain, persistence, coastal ecosystem monitoring, and blue carbon assessment.

Because the dataset is provided at annual temporal resolution, the timing of detected changes should be interpreted at the yearly scale. 
Changes that occurred late in a calendar year may be detected in the following annual map, resulting in a potential temporal offset of up to one year. 
In addition, transient mangrove losses lasting less than three years were treated as degradation rather than persistent extent loss; 
therefore, these areas remain classified as mangroves in the annual extent product.
For quick visualization and exploratory analysis, users are encouraged to access 
[the CGMD Earth Engine App](https://zhenzhang.users.earthengine.app/view/globalmangrovedynamic).

## Coverage and time range

- Coverage: Spatial: global; temporal: 1984 to 2023 (annual); format: polygon vectors.
- Time range: 1984-01-01 to 2023-12-31

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| year | INT | Data year, ranging from 1984 to 2023. |
| gridcode | INT | Source flag for the mapped mangrove extent. A value of 1 indicates extent derived from clear Landsat observations; a value of 2 indicates gap-filled extent using the latest available clear Landsat observation. |
| area_km2 | DOUBLE | Polygon area in square kilometers, calculated under the Behrmann equal-area projection. |

## What you can use it for

- Global mangrove dynamics analysis.
- Data for blue carbon assessment and coastal monitoring.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('projects/mangrovedatahub2/assets/CGMD-Extent30');
```

- Earth Engine ID: `projects/mangrovedatahub2/assets/CGMD-Extent30`
- Providers: The Mangrove Lab, Dr. Zhen Zhang, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_mangrovedatahub2_assets_CGMD-Extent30

## License and citation

- License: CC-BY-4.0
- Keywords: annual, coastal, forest-biomass, global, landsat-derived, landuse-landcover, mangrove, table, wetland
- Citation: Zhang, Z., Murray, N., Song, X., ... & Friess, D. (2026). Unexpected expansion and regrowth in Earth's mangrove forests over the past four decades. Science. https://doi.org/10.1126/science.aec9773


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Global Annual Mangrove Fractional Canopy Cover (1984-2023)](/pages/1d338cf7/)
- [ECMWF Near-Realtime IFS Wave Forecasts](/en/pages/2f7bc360/)
- [ECMWF Near-Realtime IFS Wave (Short-Cutoff) Forecasts](/en/pages/423330ad/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V1)](/en/pages/9e90afdc/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
