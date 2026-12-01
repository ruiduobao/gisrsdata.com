---
title: "MYD10A1.005 Aqua Snow Cover Daily Global 500m [deprecated]"
date: 2026-11-03 12:00:00
---

# MYD10A1.005 Aqua Snow Cover Daily Global 500m [deprecated]

<!-- imgpipe:hero -->
![MYD10A1.005 Aqua Snow Cover Daily Global 500m [deprecated] sample image](/img/datasets/36bd8918.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/MYD10A1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MYD10A1.005 Aqua Snow Cover Daily Global 500m [deprecated]

## What this dataset is

The MYD10A1 V5 Snow Cover Daily Global 500m product
contains snow cover, snow albedo, fractional snow cover, and quality
assessment (QA) data. Snow cover data are based on a snow mapping
algorithm that employs a Normalized Difference Snow Index (NDSI)
and other criteria tests.

## Coverage and time range

- Coverage: Coverage: global; time span: 2002 to 2016; resolution: 500 m.
- Time range: 2002-07-04 to 2016-12-25

## Resolution and specifications

- Spatial resolution: about 500 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Snow_Cover_Daily_Tile | NDSI snow cover plus other results. This value is computed for MOD10_L2 and retrieved when the observation of the day is selected. Possible values are: 0-100 (NDSI snow cover). | 500 |  |
| Snow_Spatial_QA | A basic estimate of the quality of the algorithm result. This value is computed for MOD10_L2 and retrieved with the corresponding observation of the day. | 500 |  |
| Snow_Albedo_Daily_Tile | Snow albedo percentage plus other results. | 500 |  |
| Fractional_Snow_Cover | Snow cover percentage plus other results. | 500 |  |

## What you can use it for

- Snow cover monitoring and snow phenology
- Hydrology and snowmelt runoff modeling
- Climate change research

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/MYD10A1');
```

- Earth Engine ID: `MODIS/MYD10A1`
- Providers: NSIDC, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_MYD10A1

## License and citation

- License: proprietary
- Keywords: albedo, aqua, cryosphere, daily, geophysical, global, modis, myd10a1, nsidc, snow
- Citation: Hall, D. K., V. V. Salomonson, and G. A. Riggs. 2006. MODIS/Terra
Snow Cover Daily L3 Global 500m Grid. Version 5. Boulder, Colorado
USA: NASA National Snow and Ice Data Center Distributed Active
Archive Center.

- DOI: 10.5067/ZFAEMQGSR4XD

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ECMWF Near-Realtime IFS Atmospheric Forecasts](/en/pages/3fdfa56d/)
- [ERA5-Land Monthly Averaged by Hour of Day — ECMWF Climate Reanalysis](/en/pages/39c04517/)
- [ERA5-Land Monthly Aggregated — ECMWF Climate Reanalysis](/en/pages/0889ecdc/)
- [ERA5-Land Hourly — ECMWF Climate Reanalysis](/en/pages/0a0b8372/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
