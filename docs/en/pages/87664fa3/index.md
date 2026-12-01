---
title: "GLOBathy Global lakes bathymetry dataset"
date: 2026-11-03 12:00:00
---

# GLOBathy Global lakes bathymetry dataset

<!-- imgpipe:hero -->
![GLOBathy Global lakes bathymetry dataset sample image](/img/datasets/87664fa3.jpg)

*Sample image from the Google Earth Engine data catalog (projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GLOBathy Global lakes bathymetry dataset

## What this dataset is

The GLObal Bathymetric (GLOBathy) dataset, comprising data on over 1.4 million waterbodies globally, has been meticulously developed to harmonize with the widely recognized HydroLAKES dataset. Utilizing a sophisticated Geographic Information System (GIS)-based framework, GLOBathy constructs detailed bathymetric maps by integrating maximum depth estimates and geometric/geophysical attributes sourced from HydroLAKES. Ensuring data accuracy and reliability, GLOBathy undergoes stringent validation procedures involving 1,503 waterbodies and a diverse range of observed data sources. Consequently, GLOBathy stands as a robust and comprehensive dataset for hydrography and aquatic sciences, offering invaluable resources for researchers and professionals in these fields.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2022; resolution: 30 m.
- Time range: 2022-01-26 to 2022-01-26

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b1 | Maximum depth | 30 |  |

## What you can use it for

- Global lake bathymetry mapping.
- Depth data for hydrology and aquatic sciences.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry');
```

- Earth Engine ID: `projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry`
- Providers: Bahram Khazaei, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_GLOBathy_GLOBathy_bathymetry

## License and citation

- License: CC0-1.0
- Keywords: bathymetry, hydrology, lake, surface-ground-water
- Citation: Khazaei, Bahram; Read, Laura K; Casali, Matthew; Sampson, Kevin M; Yates, David N (2022): GLOBathy Bathymetry Rasters. figshare. Dataset. https://doi.org/10.6084/m9.figshare.c.5243309.v1

- DOI: 10.6084/m9.figshare.c.5243309.v1

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ECMWF Near-Realtime IFS Wave Forecasts](/en/pages/2f7bc360/)
- [ECMWF Near-Realtime IFS Wave (Short-Cutoff) Forecasts](/en/pages/423330ad/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V1)](/en/pages/9e90afdc/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V2)](/en/pages/834e6e14/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
