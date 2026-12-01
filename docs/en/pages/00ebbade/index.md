---
title: "FLDAS: Famine Early Warning Systems Network (FEWS NET) Land Data Assimilation System"
date: 2026-11-03 12:00:00
---

# FLDAS: Famine Early Warning Systems Network (FEWS NET) Land Data Assimilation System

<!-- imgpipe:hero -->
![FLDAS: Famine Early Warning Systems Network (FEWS NET) Land Data Assimilation System sample image](/img/datasets/00ebbade.jpg)

*Sample image from the Google Earth Engine data catalog (NASA/FLDAS/NOAH01/C/GL/M/V001); © the data provider.*
<!-- /imgpipe:hero -->

Original name: FLDAS: Famine Early Warning Systems Network (FEWS NET) Land Data Assimilation System

## What this dataset is

The FLDAS dataset (McNally et al. 2017), was designed to assist with food
security assessments in data-sparse, developing country settings. It
includes information on many climate-related variables including moisture
content, humidity, evapotranspiration, average soil temperature, total
precipitation rate, etc.

There are multiple different FLDAS datasets; this one uses Noah version
3.6.1 surface model with CHIRPS-6 hourly rainfall that has been
downscaled using the [NASA Land Surface Data Toolkit](https://lis.gsfc.nasa.gov/software/ldt).
which is part of the [Land Information System
framework](LIS; [https://lis.gsfc.nasa.gov/](https://lis.gsfc.nasa.gov/)). Temporal desegregation is required so that daily
rainfall inputs can be used in both energy and water balance calculations

For forcing data, this simulation uses a combination of the new version of Modern-Era
Retrospective analysis for Research and Applications version 2 (MERRA-2) data and Climate
Hazards Group InfraRed Precipitation with Station data (CHIRPS), a quasi-global rainfall
dataset designed for seasonal drought monitoring and trend analysis (Funk et al., 2015).

## Coverage and time range

- Coverage: Coverage: global; time span: 1982 to 2026; resolution: 11,132 m.
- Time range: 1982-01-01 to 2026-09-01

## Resolution and specifications

- Spatial resolution: about 11,132 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Evap_tavg | Evapotranspiration | 11132 |  |
| LWdown_f_tavg | Downward longwave radiation flux | 11132 |  |
| Lwnet_tavg | Net longwave radiation flux | 11132 |  |
| Psurf_f_tavg | Surface pressure | 11132 |  |
| Qair_f_tavg | Specific humidity | 11132 |  |
| Qg_tavg | Soil heat flux | 11132 |  |
| Qh_tavg | Sensible heat net flux | 11132 |  |
| Qle_tavg | Latent heat net flux | 11132 |  |
| Qs_tavg | Storm surface runoff | 11132 |  |
| Qsb_tavg | Baseflow-groundwater runoff | 11132 |  |
| RadT_tavg | Surface radiative temperature | 11132 |  |
| Rainf_f_tavg | Total precipitation rate | 11132 |  |
| SnowCover_inst | Snow cover fraction | 11132 |  |
| SnowDepth_inst | Snow depth | 11132 |  |
| Snowf_tavg | Snowfall rate | 11132 |  |
| SoilMoi00_10cm_tavg | Soil moisture (0 - 10 cm underground) | 11132 |  |
| SoilMoi10_40cm_tavg | Soil moisture (10 - 40 cm underground) | 11132 |  |
| SoilMoi100_200cm_tavg | Soil moisture (100 - 200 cm underground) | 11132 |  |
| SoilMoi40_100cm_tavg | Soil moisture (40 - 100 cm underground) | 11132 |  |
| SoilTemp00_10cm_tavg | Soil temperature (0 - 10 cm underground) | 11132 |  |
| SoilTemp10_40cm_tavg | Soil temperature (10 - 40 cm underground) | 11132 |  |
| SoilTemp100_200cm_tavg | Soil temperature (100 - 200 cm underground) | 11132 |  |
| SoilTemp40_100cm_tavg | Soil temperature (40 - 100 cm underground) | 11132 |  |
| SWdown_f_tavg | Surface downward shortwave radiation | 11132 |  |
| SWE_inst | Snow water equivalent | 11132 |  |
| Swnet_tavg | Net shortwave radiation flux | 11132 |  |
| Tair_f_tavg | Near surface air temperature | 11132 |  |
| Wind_f_tavg | Near surface wind speed | 11132 |  |

## What you can use it for

- Land surface hydrology and drought monitoring
- Climate research
- Agriculture and food security assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('NASA/FLDAS/NOAH01/C/GL/M/V001');
```

- Earth Engine ID: `NASA/FLDAS/NOAH01/C/GL/M/V001`
- Providers: NASA GES DISC at NASA Goddard Space Flight Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/NASA_FLDAS_NOAH01_C_GL_M_V001
* [Readme](https://hydro1.gesdisc.eosdis.nasa.gov/data/FLDAS/FLDAS_NOAH01_C_GL_M.001/doc/README_FLDAS.pdf)
* [How-to](https://disc.gsfc.nasa.gov/information/howto?tags=hydrology)
* [GES DISC Hydrology Documentation](https://disc.gsfc.nasa.gov/information/documents?title=Hydrology%20Documentation)

## License and citation

- License: proprietary
- Keywords: climate, cryosphere, evapotranspiration, famine, fldas, humidity, ldas, monthly, nasa, precipitation, runoff, snow, soil, soil-moisture, soil-temperature, temperature, water-vapor, weather-and-climate, wind
- Citation: If you use these data in your research or applications, please include a
reference in your publication(s) similar to the following example:
Amy McNally NASA/GSFC/HSL (2018), FLDAS Noah Land Surface Model L4 Global
Monthly 0.1 x 0.1 degree (MERRA-2 and CHIRPS), Greenbelt, MD, USA, Goddard
Earth Sciences Data and Information Services Center (GES DISC), Accessed:
[Data Access Date], [doi:10.5067/5NHC22T9375G](https://doi.org/10.5067/5NHC22T9375G)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ECMWF Near-Realtime IFS Atmospheric Forecasts](/en/pages/3fdfa56d/)
- [ERA5-Land Monthly Averaged by Hour of Day — ECMWF Climate Reanalysis](/en/pages/39c04517/)
- [ERA5-Land Monthly Aggregated — ECMWF Climate Reanalysis](/en/pages/0889ecdc/)
- [ERA5-Land Hourly — ECMWF Climate Reanalysis](/en/pages/0a0b8372/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
