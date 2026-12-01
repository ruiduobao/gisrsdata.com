---
title: "USGS Landsat 9 Collection 2 Tier 2 TOA Reflectance"
date: 2026-11-03 12:00:00
---

# USGS Landsat 9 Collection 2 Tier 2 TOA Reflectance

<!-- imgpipe:hero -->
![USGS Landsat 9 Collection 2 Tier 2 TOA Reflectance sample image](/img/datasets/2ee2b33c.jpg)

*Sample image from the Google Earth Engine data catalog (LANDSAT/LC09/C02/T2_TOA); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS Landsat 9 Collection 2 Tier 2 TOA Reflectance

## What this dataset is

Landsat 9 Collection 2 Tier 2
  calibrated top-of-atmosphere (TOA) reflectance.
  Calibration coefficients are extracted from the image metadata.
  See [Chander et al. (2009)](https://www.sciencedirect.com/science/article/pii/S0034425709000169)
  for details on the TOA computation.
Scenes not meeting Tier 1 criteria during
processing are assigned to Tier 2. This includes Systematic terrain (L1GT) and
Systematic (L1GS) processed scenes, as well as any L1TP scenes that do not meet
the Tier 1 specifications due to significant cloud cover, insufficient ground
control, and other factors. Users interested in Tier 2 scenes can analyze the
RMSE and other properties to determine the suitability for use in individual
applications and studies. See more information [in the USGS
docs](https://www.usgs.gov/core-science-systems/nli/landsat/landsat-collections).

## Coverage and time range

- Coverage: Coverage: global; time span: 2021 to present; resolution: 15-100 m (multispectral 30 m).
- Time range: 2021-11-02 to 2026-11-02

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B1 | Coastal aerosol | 30 | 0.43 - 0.45 &mu;m |
| B2 | Blue | 30 | 0.45 - 0.51 &mu;m |
| B3 | Green | 30 | 0.53 - 0.59 &mu;m |
| B4 | Red | 30 | 0.64 - 0.67 &mu;m |
| B5 | Near infrared | 30 | 0.85 - 0.88 &mu;m |
| B6 | Shortwave infrared 1 | 30 | 1.57 - 1.65 &mu;m |
| B7 | Shortwave infrared 2 | 30 | 2.11 - 2.29 &mu;m |
| B8 | Band 8 Panchromatic | 15 | 0.50 - 0.68 &mu;m |
| B9 | Cirrus | 30 | 1.36 - 1.38 &mu;m |
| B10 | Thermal infrared 1, resampled from 100m to 30m | 30 | 10.60 - 11.19 &mu;m |
| B11 | Thermal infrared 2, resampled from 100m to 30m | 30 | 11.50 - 12.51 &mu;m |
| QA_PIXEL | Landsat Collection 2 OLI/TIRS QA Bitmask | 30 |  |
| QA_RADSAT | Radiometric saturation QA | 30 |  |
| SAA | Solar Azimuth Angle | 30 |  |
| SZA | Solar Zenith Angle | 30 |  |
| VAA | View Azimuth Angle | 30 |  |
| VZA | View Zenith Angle | 30 |  |

## What you can use it for

- Landsat image search and analysis
- Surface reflectance and land surface temperature applications
- Long time-series land-cover monitoring

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('LANDSAT/LC09/C02/T2_TOA');
```

- Earth Engine ID: `LANDSAT/LC09/C02/T2_TOA`
- Providers: USGS/Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC09_C02_T2_TOA

## License and citation

- License: PDDL-1.0
- Keywords: c2, global, l9, landsat, lc9, satellite-imagery, toa, usgs
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [USGS Landsat 9 Collection 2 Tier 1 Raw Scenes](/pages/e4bd161a/)
- [USGS Landsat 9 Collection 2 Tier 1 TOA Reflectance](/pages/1f26c0ae/)
- [USGS Landsat 9 Collection 2 Tier 2 Raw Scenes](/pages/9e77eb63/)
- [USGS Landsat 9 Level 2, Collection 2, Tier 1](/pages/4ca33bbc/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
