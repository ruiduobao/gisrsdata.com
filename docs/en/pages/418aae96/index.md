---
title: "OpenLandMap Soil Texture Class (USDA System)"
date: 2026-11-03 12:00:00
---

# OpenLandMap Soil Texture Class (USDA System)

<!-- imgpipe:hero -->
![OpenLandMap Soil Texture Class (USDA System) sample image](/img/datasets/418aae96.jpg)

*Sample image from the Google Earth Engine data catalog (OpenLandMap/SOL/SOL_TEXTURE-CLASS_USDA-TT_M/v02); © the data provider.*
<!-- /imgpipe:hero -->

Original name: OpenLandMap Soil Texture Class (USDA System)

## What this dataset is

Soil texture classes (USDA system) for 6 soil depths (0, 10, 30, 60, 100 and 200 cm) at 250 m

Derived from predicted soil texture fractions using the soiltexture package in R.
Processing steps are described in detail [here](https://gitlab.com/openlandmap/global-layers/tree/master/soil).
Antarctica is not included.

To access and visualize maps outside of Earth Engine, use [this page](https://opengeohub.org/about-openlandmap).

If you discover a bug, artifact or inconsistency in the LandGIS maps
or if you have a question please use the following channels:

## Coverage and time range

- Coverage: Spatial: global (excluding Antarctica); temporal: 1950 to 2018; resolution: 250 m.
- Time range: 1950-01-01 to 2018-01-01

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b0 | Soil texture class (USDA system) at 0 cm depth | 250 |  |
| b10 | Soil texture class (USDA system) at 10 cm depth | 250 |  |
| b30 | Soil texture class (USDA system) at 30 cm depth | 250 |  |
| b60 | Soil texture class (USDA system) at 60 cm depth | 250 |  |
| b100 | Soil texture class (USDA system) at 100 cm depth | 250 |  |
| b200 | Soil texture class (USDA system) at 200 cm depth | 250 |  |

## What you can use it for

- Serve as base layers for global climate and land-system analysis.
- Provide environmental variables for ecological, hydrological and soil modelling.
- Compare and fuse with other global gridded products.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('OpenLandMap/SOL/SOL_TEXTURE-CLASS_USDA-TT_M/v02');
```

- Earth Engine ID: `OpenLandMap/SOL/SOL_TEXTURE-CLASS_USDA-TT_M/v02`
- Providers: EnvirometriX Ltd, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_TEXTURE-CLASS_USDA-TT_M_v02
*  [Technical issues and questions about the code](https://gitlab.com/openlandmap/global-layers/issues)
*  [General questions and comments](https://disqus.com/home/forums/landgis/)

## License and citation

- License: CC-BY-SA-4.0
- Keywords: envirometrix, opengeohub, openlandmap, soil, texture, usda
- Citation: Tomislav Hengl. (2018). Soil texture classes (USDA system) for 6 soil depths (0, 10, 30, 60, 100 and 200 cm) at 250 m (Version v02) [Data set]. Zenodo.
[10.5281/zenodo.1475451](https://doi.org/10.5281/zenodo.1475451)

- DOI: 10.5281/zenodo.1475451

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [OpenLandMap Clay Content](/pages/f45c0586/)
- [OpenLandMap Predicted Hapludalfs Probability](/pages/ef97e31c/)
- [OpenLandMap Sand Content](/pages/9cc6623a/)
- [OpenLandMap Soil Bulk Density](/pages/df36abab/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
