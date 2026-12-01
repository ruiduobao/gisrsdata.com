---
title: "TCB: Malaria Atlas Project Gap-Filled Tasseled Cap Brightness (Monthly 1km)"
date: 2026-11-03 12:00:00
---

# TCB: Malaria Atlas Project Gap-Filled Tasseled Cap Brightness (Monthly 1km)

<!-- imgpipe:hero -->
![TCB: Malaria Atlas Project Gap-Filled Tasseled Cap Brightness (Monthly 1km) sample image](/img/datasets/2dca5df6.jpg)

*Sample image from the Google Earth Engine data catalog (projects/malariaatlasproject/assets/TCB_v061/1km/Monthly); © the data provider.*
<!-- /imgpipe:hero -->

Original name: TCB: Malaria Atlas Project Gap-Filled Tasseled Cap Brightness (Monthly 1km)

## What this dataset is

This gap-filled Tasseled Cap Brightness (TCB) dataset was created by
applying the tasseled-cap equations defined in Lobser and Cohen (2007) to
MODIS BRDF-corrected imagery (MCD43B4). The resulting data were gap-filled
using the approach outlined in Weiss et al. (2014) to eliminate missing
data caused by factors such as cloud cover. After gap-filling the data was clipped to thresholds of [-1, 2] to ensure valid values.

The gap-filled 8-daily ~1km outputs are then aggregated temporally to produce monthly and annual products.

## Coverage and time range

- Coverage: Spatial: global; temporal: February 2001 to December 2024; resolution: 5,000 m (nominal 1 km).
- Time range: 2001-02-01 to 2024-12-01

## Resolution and specifications

- Spatial resolution: about 5,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Mean | The mean value of Tasseled Cap Brightness for each aggregated pixel. | 5000 |  |

## What you can use it for

- Environmental covariates for malaria risk mapping.
- Gap-filled surface variables for epidemiological modelling.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/malariaatlasproject/assets/TCB_v061/1km/Monthly');
```

- Earth Engine ID: `projects/malariaatlasproject/assets/TCB_v061/1km/Monthly`
- Providers: The Malaria Atlas Project, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_TCB_v061_1km_Monthly

## License and citation

- License: CC-BY-NC-SA-4.0
- Keywords: brightness, map, tasseled-cap, tcb, vegetation, vegetation-indices
- Citation: Weiss, D.J., P.M. Atkinson, S. Bhatt, B. Mappin, S.I. Hay & P.W. Gething
(2014) An effective approach for gap-filling continental scale remotely
sensed time-series. ISPRS Journal of Photogrammetry and Remote Sensing,
98, 106-118. 
[doi:10.1016/j.isprsjprs.2014.10.001](https://doi.org/10.1016/j.isprsjprs.2014.10.001)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [EVI: Malaria Atlas Project Gap-Filled Enhanced Vegetation Index (8-Daily 1km)](/pages/2203c773/)
- [EVI: Malaria Atlas Project Gap-Filled Enhanced Vegetation Index (Annual 1km)](/pages/5df803f8/)
- [EVI: Malaria Atlas Project Gap-Filled Enhanced Vegetation Index (Monthly 1km)](/pages/fcf822c6/)
- [TCB: Malaria Atlas Project Gap-Filled Tasseled Cap Brightness (8-Daily 1km)](/pages/a117ad44/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
