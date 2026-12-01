---
title: "USGS Landsat 7 Collection 2 Tier 1 and Real-Time data Raw Scenes"
date: 2026-11-03 12:00:00
---

# USGS Landsat 7 Collection 2 Tier 1 and Real-Time data Raw Scenes

<!-- imgpipe:hero -->
![USGS Landsat 7 Collection 2 Tier 1 and Real-Time data Raw Scenes sample image](/img/datasets/50ce2d44.jpg)

*Sample image from the Google Earth Engine data catalog (LANDSAT/LE07/C02/T1_RT); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS Landsat 7 Collection 2 Tier 1 and Real-Time data Raw Scenes

## What this dataset is

Landsat 7 Collection 2 Tier 1 and Real-Time data DN values, representing scaled, calibrated at-sensor radiance.

Landsat scenes with the highest available data quality
are placed into Tier 1 and are considered suitable for time-series processing
analysis. Tier 1 includes Level-1 Precision Terrain (L1TP) processed data
that have well-characterized radiometry and are inter-calibrated across the
different Landsat sensors. The georegistration of Tier 1 scenes will be
consistent and within prescribed tolerances [<=12 m root mean square error
(RMSE)]. All Tier 1 Landsat data can be considered consistent and
inter-calibrated (regardless of sensor) across the full collection. See more
information [in the USGS
docs](https://www.usgs.gov/core-science-systems/nli/landsat/landsat-collections).

The T1_RT collection contains both Tier 1 and Real-Time (RT) assets.
Newly-acquired Landsat 7 ETM+ and Landsat 8 OLI/TIRS data are processed
upon downlink but use predicted ephemeris, initial bumper mode parameters,
or initial TIRS line of sight model parameters. The data is placed in the
Real-Time tier and made available for immediate download. Once the data
have been reprocessed with definitive ephemeris, updated bumper mode
parameters and refined TIRS parameters, the products are transitioned to
either Tier 1 or Tier 2 and removed from the Real-Time tier. The transition
delay from Real-Time to Tier 1 or Tier 2 is between 14 and 26 days.

Note that [Landsat 7's orbit has been drifting to an earlier acquisition time since
2017](https://www.sciencedirect.com/science/article/pii/S2666017221000134?via%3Dihub).

## Coverage and time range

- Coverage: Coverage: global; time span: 1999 to 2024; resolution: 15-60 m (multispectral 30 m).
- Time range: 1999-05-28 to 2024-01-19

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B1 | Blue | 30 | 0.45 - 0.52 &mu;m |
| B2 | Green | 30 | 0.52 - 0.60 &mu;m |
| B3 | Red | 30 | 0.63 - 0.69 &mu;m |
| B4 | Near infrared | 30 | 0.77 - 0.90 &mu;m |
| B5 | Shortwave infrared 1 | 30 | 1.55 - 1.75 &mu;m |
| B6_VCID_1 | Low-gain Thermal Infrared 1. This band has expanded dynamic range and lower radiometric resolution (sensitivity), with less saturation at high Digital Number (DN) values. Resampled from 60m to 30m. | 60 | 10.40 - 12.50 &mu;m |
| B6_VCID_2 | High-gain Thermal Infrared 1. This band has higher radiometric resolution (sensitivity), although it has a more restricted dynamic range. Resampled from 60m to 30m. | 60 | 10.40 - 12.50 &mu;m |
| B7 | Shortwave infrared 2 | 30 | 2.08 - 2.35 &mu;m |
| B8 | Panchromatic | 15 | 0.52 - 0.90 &mu;m |
| QA_PIXEL | Landsat Collection 2 TM/ETM QA Bitmask | 30 |  |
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
var dataset = ee.ImageCollection('LANDSAT/LE07/C02/T1_RT');
```

- Earth Engine ID: `LANDSAT/LE07/C02/T1_RT`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LE07_C02_T1_RT

## License and citation

- License: PDDL-1.0
- Keywords: c2, etm, global, l7, landsat, le7, nrt, radiance, rt, satellite-imagery, t1, tier1, usgs
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [USGS Landsat 7 Collection 2 Tier 1 Raw Scenes](/pages/809111b6/)
- [USGS Landsat 7 Collection 2 Tier 1 TOA Reflectance](/pages/1810cfa0/)
- [USGS Landsat 7 Collection 2 Tier 1 and Real-Time data TOA Reflectance](/pages/5228855d/)
- [USGS Landsat 7 Collection 2 Tier 2 Raw Scenes](/pages/062fea7f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
