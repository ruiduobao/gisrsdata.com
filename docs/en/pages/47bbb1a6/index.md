---
title: "MYD11A2.061 Aqua Land Surface Temperature and Emissivity 8-Day Global 1km"
date: 2026-11-03 12:00:00
---

# MYD11A2.061 Aqua Land Surface Temperature and Emissivity 8-Day Global 1km

<!-- imgpipe:hero -->
![MYD11A2.061 Aqua Land Surface Temperature and Emissivity 8-Day Global 1km sample image](/img/datasets/47bbb1a6.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/061/MYD11A2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MYD11A2.061 Aqua Land Surface Temperature and Emissivity 8-Day Global 1km

## What this dataset is

The MYD11A2 V6.1 product provides an average 8-day land
surface temperature (LST)  in a 1200 x 1200 kilometer grid.  Each
pixel value in MYD11A2 is a simple average of all the corresponding
MYD11A1 LST pixels collected within that 8 day period. The MYD11A2 does a
simple averaging of all daily LST values, without any filtering for specific
QA bits. Each of the MYD11A2 QA values are set based on what majority of
input daily QA values are for any given pixel.

The 8 day compositing period was chosen because twice that period is
the exact ground track repeat period of the Terra and Aqua platforms.
In this product, along with both the day- and night-time surface
temperature bands and their quality indicator (QC) layers, are
also MODIS bands 31 and 32 and eight observation layers.

## Coverage and time range

- Coverage: Coverage: global; time span: 2002 to 2026; resolution: 1 km.
- Time range: 2002-07-04 to 2026-10-16

## Resolution and specifications

- Spatial resolution: about 1,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| LST_Day_1km | Day land surface temperature | 1000 |  |
| QC_Day | Daytime LST quality indicators | 1000 |  |
| Day_view_time | Local time of day observation | 1000 |  |
| Day_view_angl | View zenith angle of day observation | 1000 |  |
| LST_Night_1km | Night land surface temperature | 1000 |  |
| QC_Night | Nighttime LST quality indicators | 1000 |  |
| Night_view_time | Local time of night observation | 1000 |  |
| Night_view_angl | View zenith angle of night observation | 1000 |  |
| Emis_31 | Band 31 emissivity | 1000 |  |
| Emis_32 | Band 32 emissivity | 1000 |  |
| Clear_sky_days | Days in clear-sky conditions | 1000 |  |
| Clear_sky_nights | Nights in clear-sky conditions | 1000 |  |

## What you can use it for

- Land surface temperature monitoring
- Urban heat island and climate research
- Drought and evapotranspiration assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/061/MYD11A2');
```

- Earth Engine ID: `MODIS/061/MYD11A2`
- Providers: NASA LP DAAC at the USGS EROS Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MYD11A2
* [User's Guide](https://lpdaac.usgs.gov/documents/118/MOD11_User_Guide_V6.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://lpdaac.usgs.gov/documents/119/MOD11_ATBD.pdf)
* [General Documentation](https://ladsweb.modaps.eosdis.nasa.gov/filespec/MODIS/61/MYD11A2)

## License and citation

- License: proprietary
- Keywords: 8-day, aqua, emissivity, global, lst, modis, myd11a2, nasa, surface-temperature, usgs, weather-and-climate
- Citation: Please visit [LP DAAC 'Citing Our Data' page](https://lpdaac.usgs.gov/citing_our_data)
for information on citing LP DAAC datasets.

- DOI: 10.5067/MODIS/MYD11A2.061

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MOD11A1.061 Terra Land Surface Temperature and Emissivity Daily Global 1km](/pages/a130c488/)
- [MOD11A2.061 Terra Land Surface Temperature and Emissivity 8-Day Global 1km](/pages/154c1ce8/)
- [MOD21A1D.061 Terra Land Surface Temperature and 3-Band Emissivity Daily Global 1km](/pages/ea336063/)
- [MOD21A1N.061 Terra Land Surface Temperature and 3-Band Emissivity Daily Global 1km](/pages/a0c5f0f5/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
