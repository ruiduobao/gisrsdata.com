---
title: "TerraClimate:  Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces, University of Idaho"
date: 2026-11-03 12:00:00
---

# TerraClimate:  Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces, University of Idaho

<!-- imgpipe:hero -->
![TerraClimate:  Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces, University of Idaho sample image](/img/datasets/a996bfa2.jpg)

*Sample image from the Google Earth Engine data catalog (IDAHO_EPSCOR/TERRACLIMATE); © the data provider.*
<!-- /imgpipe:hero -->

Original name: TerraClimate:  Monthly Climate and Climatic Water Balance for Global Terrestrial Surfaces, University of Idaho

## What this dataset is

TerraClimate is a dataset of monthly climate and climatic water balance for
global terrestrial surfaces. It uses climatically aided interpolation,
combining high-spatial resolution climatological normals from the
[WorldClim dataset](https://www.worldclim.org/), with coarser spatial
resolution, but time-varying data from
[CRU Ts4.0](https://data.ceda.ac.uk/badc/cru/data/cru_ts/) and the
[Japanese 55-year Reanalysis (JRA55)](https://jra.kishou.go.jp/JRA-55/index_en.html).
Conceptually, the procedure applies interpolated time-varying anomalies
from CRU Ts4.0/JRA55 to the high-spatial resolution climatology of
WorldClim to create a high-spatial resolution dataset that covers a broader
temporal record.

Temporal information is inherited from CRU Ts4.0 for most global land
surfaces for temperature, precipitation, and vapor pressure. However,
JRA55 data is used for regions where CRU data had zero climate stations
contributing (including all of Antarctica, and parts of Africa,
South America, and scattered islands). For primary climate variables of
temperature, vapor pressure, and precipitation, the University of Idaho
provides additional data on the number of stations (between 0 and 8) that
contributed to the CRU Ts4.0 data used by TerraClimate. JRA55 was used
exclusively for solar radiation and wind speeds.

TerraClimate additionally produces monthly surface water balance datasets
using a water balance model that incorporates reference evapotranspiration,
precipitation, temperature, and interpolated plant extractable soil water
capacity. A modified Thornthwaite-Mather climatic water-balance model and
extractable soil water storage capacity data was used at a 0.5° grid from
Wang-Erlandsson et al. (2016).

Data Limitations:

1. Long-term trends in data are inherited from parent datasets.
    TerraClimate should not be used directly for independent assessments of
    trends.

2. TerraClimate will not capture temporal variability at finer scales than
    parent datasets and thus is not able to capture variability in
    orographic precipitation ratios and inversions.

3. The water balance model is very simple and does not account for
    heterogeneity in vegetation types or their physiological response to
    changing environmental conditions.

4. Limited validation in data-sparse regions (e.g., Antarctica).

## Coverage and time range

- Coverage: Global terrestrial surfaces
- Time range: 1958-01-01 to 2024-12-01

## Resolution and specifications

- Spatial resolution: about 4,638.3 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| aet | Actual evapotranspiration, derived using a one-dimensional soil water balance model | 4638.3 |  |
| def | Climate water deficit, derived using a one-dimensional soil water balance model | 4638.3 |  |
| pdsi | Palmer Drought Severity Index | 4638.3 |  |
| pet | Reference evapotranspiration (ASCE Penman-Montieth) | 4638.3 |  |
| pr | Precipitation accumulation | 4638.3 |  |
| ro | Runoff, derived using a one-dimensional soil water balance model | 4638.3 |  |
| soil | Soil moisture, derived using a one-dimensional soil water balance model | 4638.3 |  |
| srad | Downward surface shortwave radiation | 4638.3 |  |
| swe | Snow water equivalent, derived using a one-dimensional soil water balance model | 4638.3 |  |
| tmmn | Minimum temperature | 4638.3 |  |
| tmmx | Maximum temperature | 4638.3 |  |
| vap | Vapor pressure | 4638.3 |  |
| vpd | Vapor pressure deficit | 4638.3 |  |
| vs | Wind-speed at 10m | 4638.3 |  |

## What you can use it for

- Global drought and water balance analysis
- Climate change impact studies
- Ecological modelling forcing data

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('IDAHO_EPSCOR/TERRACLIMATE');
```

- Earth Engine ID: `IDAHO_EPSCOR/TERRACLIMATE`
- Providers: University of California Merced, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/IDAHO_EPSCOR_TERRACLIMATE

## License and citation

- License: CC0-1.0
- Keywords: climate, drought, evapotranspiration, geophysical, global, merced, monthly, palmer, pdsi, precipitation, runoff, temperature, vapor, water-vapor, weather-and-climate, wind
- Citation: Abatzoglou, J.T., S.Z. Dobrowski, S.A. Parks, K.C. Hegewisch, 2018,
Terraclimate, a high-resolution global dataset of monthly climate and
climatic water balance from 1958-2015, Scientific Data 5:170191,
[doi:10.1038/sdata.2017.191](https://doi.org/10.1038/sdata.2017.191)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ESA CCI Above-Ground Biomass for 2007, 2010, 2015-2022 (v6.0)](/en/pages/e9028b43/)
- [WAPOR Actual Evapotranspiration and Interception 2.0](/en/pages/f46d014b/)
- [WAPOR Actual Evapotranspiration and Interception 3.0](/en/pages/aca03f09/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
