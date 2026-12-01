---
title: "MOD21C1.061 Terra Land Surface Temperature and 3-Band Emissivity Daily L3 Global 0.05 Deg CMG"
date: 2026-11-03 12:00:00
---

# MOD21C1.061 Terra Land Surface Temperature and 3-Band Emissivity Daily L3 Global 0.05 Deg CMG

<!-- imgpipe:hero -->
![MOD21C1.061 Terra Land Surface Temperature and 3-Band Emissivity Daily L3 Global 0.05 Deg CMG sample image](/img/datasets/4593321a.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/061/MOD21C1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MOD21C1.061 Terra Land Surface Temperature and 3-Band Emissivity Daily L3 Global 0.05 Deg CMG

## What this dataset is

The MOD21C1 dataset is produced daily in a 0.05 degree (5,600 meters at the
equator) Climate Modeling Grid (CMG) from daytime Level 2 Gridded (L2G)
intermediate LST products. The L2G process maps the daily MOD21 swath
granules onto a sinusoidal MODIS grid and stores all observations falling
over a gridded cell for a given day. The MOD21C1 algorithm sorts through
these observations for each cell and estimates the final LST value as an
average from all observations that are cloud free and have good LST&E
accuracies. The daytime average is weighted by the observation coverage for
that cell. Only observations having an observation coverage greater than a
15% threshold are considered. The MOD21C1 product contains the calculated
LST as well as quality control, the three emissivity bands, view zenith
angle, and time of observation.

Note that scale factors and offsets described in the MODIS documentation
for MOD21C1 bands are already applied to assets ingested into Earth
Engine.

## Coverage and time range

- Coverage: Coverage: global; time span: 2000 to 2026; resolution: 1 km (CMG 0.05 deg).
- Time range: 2000-02-24 to 2026-11-01

## Resolution and specifications

- Spatial resolution: about 1,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Count_Day | Count of Daytime Input Values | 1000 |  |
| Count_Night | Count of Nighttime Input Values | 1000 |  |
| QC_Day | Quality Control for Daytime LST and Emissivity | 1000 |  |
| QC_Night | Quality Control for Nighttime LST and Emissivity | 1000 |  |
| LST_Day | Average Daytime Land Surface Temperature | 1000 |  |
| LST_Night | Average Nighttime Land Surface Temperature | 1000 |  |
| LST_Day_err | Root-mean-square-error Daytime Land Surface Temperature | 1000 |  |
| LST_Night_err | Average Nighttime Land Surface Temperature | 1000 |  |
| Day_view_angle | Average Daytime View Zenith Angle | 1000 |  |
| Night_view_angle | Average Nighttime View Zenith Angle | 1000 |  |
| Day_view_time | Average Daytime View Time (UTC) | 1000 |  |
| Night_view_time | Average Nighttime View Time (UTC) | 1000 |  |
| Emis_29_Day | Average Daytime Band 29 Emissivity | 1000 |  |
| Emis_29_Night | Average Nighttime Band 29 Emissivity | 1000 |  |
| Emis_29_Day_err | Root-mean-square-error Daytime Band 29 Emissivity | 1000 |  |
| Emis_29_Night_err | Root-mean-square-error Nighttime Band 29 Emissivity | 1000 |  |
| Emis_31_Day | Average Daytime Band 31 Emissivity | 1000 |  |
| Emis_31_Night | Average Nighttime Band 31 Emissivity | 1000 |  |
| Emis_31_Day_err | Root-mean-square-error Daytime Band 31 Emissivity | 1000 |  |
| Emis_31_Night_err | Root-mean-square-error Nighttime Band 31 Emissivity | 1000 |  |
| Emis_32_Day | Average Daytime Band 32 Emissivity | 1000 |  |
| Emis_32_Night | Average Nighttime Band 32 Emissivity | 1000 |  |
| Emis_32_Day_err | Root-mean-square-error Daytime Band 32 Emissivity | 1000 |  |
| Emis_32_Night_err | Root-mean-square-error Nighttime Band 32 Emissivity | 1000 |  |
| View_Angle | MODIS view zenith angle | 1000 |  |
| Percent_land_in_grid | Percent of Land Detections in Grid Cell | 1000 |  |

## What you can use it for

- Land surface temperature monitoring
- Urban heat island and climate research
- Drought and evapotranspiration assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/061/MOD21C1');
```

- Earth Engine ID: `MODIS/061/MOD21C1`
- Providers: NASA LP DAAC at the USGS EROS Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MOD21C1
* [User's Guide](https://lpdaac.usgs.gov/documents/1398/MOD21_User_Guide_V61.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://lpdaac.usgs.gov/documents/1399/MOD21_ATBD.pdf)
* [General Documentation](https://ladsweb.modaps.eosdis.nasa.gov/filespec/MODIS/61/MOD21C1)

## License and citation

- License: proprietary
- Keywords: daily, emissivity, global, lst, nasa, surface-temperature, terra, usgs, weather-and-climate
- Citation: Please visit [LP DAAC 'Citing Our Data' page](https://lpdaac.usgs.gov/citing_our_data)
for information on citing LP DAAC datasets.

- DOI: 10.5067/MODIS/MOD21C1.061

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MOD11A1.061 Terra Land Surface Temperature and Emissivity Daily Global 1km](/pages/a130c488/)
- [MOD11A2.061 Terra Land Surface Temperature and Emissivity 8-Day Global 1km](/pages/154c1ce8/)
- [MOD21A1D.061 Terra Land Surface Temperature and 3-Band Emissivity Daily Global 1km](/pages/ea336063/)
- [MOD21A1N.061 Terra Land Surface Temperature and 3-Band Emissivity Daily Global 1km](/pages/a0c5f0f5/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
