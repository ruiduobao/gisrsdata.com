---
title: "MACAv2-METDATA: University of Idaho, Multivariate Adaptive Constructed Analogs Applied to Global Climate Models"
date: 2026-11-03 12:00:00
---

# MACAv2-METDATA: University of Idaho, Multivariate Adaptive Constructed Analogs Applied to Global Climate Models

<!-- imgpipe:hero -->
![MACAv2-METDATA: University of Idaho, Multivariate Adaptive Constructed Analogs Applied to Global Climate Models sample image](/img/datasets/7bfbde76.jpg)

*Sample image from the Google Earth Engine data catalog (IDAHO_EPSCOR/MACAv2_METDATA); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MACAv2-METDATA: University of Idaho, Multivariate Adaptive Constructed Analogs Applied to Global Climate Models

## What this dataset is

The MACAv2-METDATA dataset is a collection of 20 global
climate models covering the conterminous USA. The Multivariate Adaptive
Constructed Analogs (MACA) method is a statistical downscaling
method which utilizes a training dataset (i.e. a meteorological
observation dataset) to remove historical biases and match spatial
patterns in climate model output.

The MACA method was used to downscale the model output from 20
global climate models (GCMs) of the Coupled Model Inter-Comparison
Project 5 (CMIP5) for the historical GCM forcings (1950-2005) and
the future Representative Concentration Pathways (RCPs) RCP 4.5
and RCP 8.5 scenarios (2006-2100) from the native resolution of
the GCMS to 4km.

The full list of models can be found at:
[https://climate.northwestknowledge.net/MACA/GCMs.php](https://climate.northwestknowledge.net/MACA/GCMs.php)

## Coverage and time range

- Coverage: Conterminous United States
- Time range: 1900-01-01 to 2100-12-31

## Resolution and specifications

- Spatial resolution: about 4,638.3 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| tasmax | Maximum daily temperature near surface | 4638.3 |  |
| tasmin | Minimum daily temperature near surface | 4638.3 |  |
| rhsmax | Maximum daily relative humidity near surface, not present in models CCSM4 or NorESM1-M | 4638.3 |  |
| rhsmin | Minimum daily relative humidity near surface, not present in models CCSM4 or NorESM1-M | 4638.3 |  |
| huss | Average daily specific humidity near surface | 4638.3 |  |
| pr | Average daily precipitation amount at surface | 4638.3 |  |
| rsds | Average daily downward shortwave radiation at surface | 4638.3 |  |
| uas | Average daily eastward component of wind near surface | 4638.3 |  |
| vas | Average daily northward component of wind near surface | 4638.3 |  |

## What you can use it for

- Downscaled climate change projections
- Wildfire and ecological impact assessment
- Water resources planning

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('IDAHO_EPSCOR/MACAv2_METDATA');
```

- Earth Engine ID: `IDAHO_EPSCOR/MACAv2_METDATA`
- Providers: University of California Merced, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/IDAHO_EPSCOR_MACAv2_METDATA

## License and citation

- License: CC0-1.0
- Keywords: climate, conus, geophysical, idaho, maca, monthly, weather-and-climate
- Citation: Abatzoglou J.T. and Brown T.J., A comparison of statistical downscaling
methods suited for wildfire applications, International Journal
of Climatology(2012) [doi:10.1002/joc.2312](https://doi.org/10.1002/joc.2312).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ERA5 Monthly Aggregates — ECMWF Climate Reanalysis](/en/pages/87085b9b/)
- [ERA5 Daily Aggregates — ECMWF Climate Reanalysis](/en/pages/9ae9975a/)
- [CHELSA Climate Data](/en/pages/1849d6/)
- [CHIRPS Precipitation Daily Near-Real-Time: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, IMERG-based)](/pages/09ea3f30/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
