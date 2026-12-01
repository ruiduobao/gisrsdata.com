---
title: "OpenET SIMS Monthly Evapotranspiration v2.0 [deprecated]"
date: 2026-11-03 12:00:00
---

# OpenET SIMS Monthly Evapotranspiration v2.0 [deprecated]

<!-- imgpipe:hero -->
![OpenET SIMS Monthly Evapotranspiration v2.0 [deprecated] sample image](/img/datasets/977e86b9.jpg)

*Sample image from the Google Earth Engine data catalog (OpenET/SIMS/CONUS/GRIDMET/MONTHLY/v2_0); © the data provider.*
<!-- /imgpipe:hero -->

Original name: OpenET SIMS Monthly Evapotranspiration v2.0 [deprecated]

## What this dataset is

Satellite Irrigation Management Support

The NASA Satellite Irrigation Management Support (SIMS) model was originally
developed to support satellite mapping of crop coefficients and
evapotranspiration (ET) from irrigated lands and to increase access to this
data to support use in irrigation scheduling and regional assessment of
agricultural water needs (Melton et al., 2012). SIMS uses a reflectance
based approach and incorporates the density coefficient described by Allen
and Pereira (2009) and Pereira et al. (2020) to compute basal crop
coefficients for each 30 x 30 m pixel. The primary change from the most
recent SIMS publication (Pereira et al., 2020) for implementation in OpenET
is the integration of a gridded soil water balance model to account for soil
evaporation following precipitation events. Results of the OpenET Phase I
intercomparison and accuracy assessment (Melton et al., 2022) showed that
SIMS generally performed well for cropland sites during the growing season,
but had a persistent low bias during the winter months or other time periods
with frequent precipitation. This result was anticipated, since the
reflectance-based approach used by SIMS is not sensitive to soil
evaporation. To correct for this underestimation, a soil water balance model
based on FAO-56 (Allen et al., 1998) was implemented on Google Earth Engine
and driven with gridded precipitation data from gridMET to estimate soil
evaporation coefficients. These coefficients were then combined with the
basal crop coefficients calculated by SIMS to calculate total crop
evapotranspiration using the dual crop coefficient approach. In addition,
a modest positive bias was observed in the SIMS data for periods with low
or sparse vegetative cover. To correct for this bias, updates were made to
the equations that calculate the minimum basal crop coefficient to allow
lower minimum basal crop coefficient values to be achieved. Full
documentation of the SIMS model, current algorithms, and details and
equations used in the soil water balance model are included in the
SIMS user manual.

The SIMS model calculates ET under well-watered conditions for the current
crop growth stage and condition as measured by the satellite data, and SIMS
is generally expected to have a positive bias for deficit irrigated crops
and croplands with short-term or intermittent crop water stress. At
present, SIMS is only implemented for croplands, and non-agricultural lands
are masked out in this data collection. Future research will extend the
vegetation density-crop coefficient approach used within SIMS to other land
cover types.
[Additional information](https://openetdata.org/methodologies/)

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 1999 to 2024 (monthly); resolution: 30 m.
- Time range: 1999-10-01 to 2024-12-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| et | SIMS ET value | 30 |  |
| count | Number of cloud free values | 30 |  |

## What you can use it for

- Monitor field-scale irrigation water use and evapotranspiration.
- Provide monthly ET data for water-resource management and drought assessment.
- Compare multi-model ensemble ET with single-model results.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('OpenET/SIMS/CONUS/GRIDMET/MONTHLY/v2_0');
```

- Earth Engine ID: `OpenET/SIMS/CONUS/GRIDMET/MONTHLY/v2_0`
- Providers: OpenET, Inc., Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/OpenET_SIMS_CONUS_GRIDMET_MONTHLY_v2_0

## License and citation

- License: CC-BY-4.0
- Keywords: evapotranspiration, gridmet-derived, landsat-derived, monthly, openet, water, water-vapor
- Citation: Melton, F., Huntington, J., Grimm, R., Herring, J., Hall, M., Rollison, D.,
Erickson, T., Allen, R., Anderson, M., Fisher, J., Kilic, A., Senay, G.,
volk, J., Hain, C., Johnson, L., Ruhoff, A., Blanenau, P., Bromley, M.,
Carrara, W., Daudert, B., Doherty, C., Dunkerly, C., Friedrichs, M., Guzman,
A., Halverson, G., Hansen, J., Harding, J., Kang, Y., Ketchum, D., Minor,
B., Morton, C., Revelle, P., Ortega-Salazar, S., Ott, T., Ozdogon, M.,
Schull, M., Wang, T., Yang, Y., Anderson, R., 2021. "OpenET: Filling a
Critical Data Gap in Water Management for the Western United
States. "Journal of the American Water Resources Association, 58(6),
pp.971-994.
[doi:10.1111/1752-1688.12956](https://doi.org/10.1111/1752-1688.12956)

- DOI: 10.1111/1752-1688.12956

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)
- [ECOSTRESS Land Surface Temperature and Emissivity L2 Global 70 m V002](/en/pages/f726b0e6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
