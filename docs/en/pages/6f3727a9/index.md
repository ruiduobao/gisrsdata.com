---
title: "LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (8-Daily 1km)"
date: 2026-11-03 12:00:00
---

# LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (8-Daily 1km)

<!-- imgpipe:hero -->
![LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (8-Daily 1km) sample image](/img/datasets/6f3727a9.jpg)

*Sample image from the Google Earth Engine data catalog (projects/malariaatlasproject/assets/LST_Night_v061/1km/8-Daily); © the data provider.*
<!-- /imgpipe:hero -->

Original name: LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (8-Daily 1km)

## What this dataset is

Nighttime Land Surface Temperature (LST) are derived from the ~1km MODIS [MOD11A2 v6.1](https://lpdaac.usgs.gov/products/mod11a2v061/) products.
The 8-daily composites are converted to degrees Celsius and then gap-filled using the approach outlined in [Weiss et al (2014)](https://doi.org/10.1016/j.isprsjprs.2014.10.001) 
to eliminate missing data caused by factors such as cloud cover. 
After gap-filling the data was clipped to thresholds of [-100, 100] to ensure valid values.

The gap-filled 8-daily ~1km outputs are then aggregated temporally to produce monthly and annual products.

## Coverage and time range

- Coverage: Spatial: global; temporal: March 2001 to December 2024; resolution: 5,000 m (nominal 1 km).
- Time range: 2001-03-01 to 2024-12-26

## Resolution and specifications

- Spatial resolution: about 5,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Mean | The mean value of nighttime land surface temperature for each aggregated pixel. | 5000 |  |

## What you can use it for

- Environmental covariates for malaria risk mapping.
- Gap-filled surface variables for epidemiological modelling.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/malariaatlasproject/assets/LST_Night_v061/1km/8-Daily');
```

- Earth Engine ID: `projects/malariaatlasproject/assets/LST_Night_v061/1km/8-Daily`
- Providers: The Malaria Atlas Project, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_LST_Night_v061_1km_8-Daily

## License and citation

- License: CC-BY-NC-SA-4.0
- Keywords: lst, map, surface-temperature, weather-and-climate
- Citation: Weiss, D.J., P.M. Atkinson, S. Bhatt, B. Mappin, S.I. Hay & P.W. Gething
(2014) An effective approach for gap-filling continental scale remotely
sensed time-series. ISPRS Journal of Photogrammetry and Remote Sensing,
98, 106-118. 
[doi:10.1016/j.isprsjprs.2014.10.001](https://doi.org/10.1016/j.isprsjprs.2014.10.001)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (Annual 1km)](/pages/13f243dd/)
- [LST Night: Malaria Atlas Project Gap-Filled Nighttime Land Surface Temperature (Monthly 1km)](/pages/f32db577/)
- [DMSP OLS: Global Radiance-Calibrated Nighttime Lights Version 4, Defense Meteorological Program Operational Linescan System](/en/pages/a2c92c1d/)
- [DMSP OLS: Nighttime Lights Time Series Version 4, Defense Meteorological Program Operational Linescan System](/en/pages/65a6304d/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
