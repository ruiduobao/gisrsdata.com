---
title: "GPWv4.11: Water Area"
date: 2026-11-03 12:00:00
---

# GPWv4.11: Water Area

<!-- imgpipe:hero -->
![GPWv4.11: Water Area sample image](/img/datasets/0f13e587.jpg)

*Sample image from the Google Earth Engine data catalog (CIESIN/GPWv411/GPW_Water_Area); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GPWv411: Water Area (Gridded Population of the World Version 4.11)

## What this dataset is

This dataset estimates the water area (permanent ice and water) within each pixel, and was used to calculate the GPW v4.11 population density datasets. See the [general documentation](https://sedac.ciesin.columbia.edu/data/set/gpw-v4-land-water-area-rev11/docs).

The Gridded Population of the World, Version 4 (GPWv4), Revision 11 models the distribution of global human population for the years 2000, 2005, 2010, 2015 and 2020 on 30 arc-second (approximately 1 km) grid cells, distributing population by proportional allocation from census and administrative units, with inputs from the 2010 round of censuses extrapolated to each modelled year.

## Coverage and time range

- Coverage: Global
- Time range: 2000-01-01 to 2020-01-01

## Resolution and specifications

- Spatial resolution: about 927.67 m (30 arc-seconds, about 1 km)
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| water_area | Estimates for water area within each 30-arc second pixel. | 927.67 |  |

## What you can use it for

- Compute the land fraction of each pixel together with the Land Area grid
- Correct population density along coasts, lakes and rivers
- Water and ice masking for gridded analyses

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('CIESIN/GPWv411/GPW_Water_Area');
```

- Earth Engine ID: `CIESIN/GPWv411/GPW_Water_Area`
- Providers: NASA SEDAC at the Center for International Earth Science Information Network, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/CIESIN_GPWv411_GPW_Water_Area

## License and citation

- License: CC-BY-4.0
- Keywords: ciesin, gpw, nasa, population, surface-ground-water
- Citation: Center for International Earth Science Information Network - CIESIN -
Columbia University. 2018. Gridded Population of the World, Version 4
(GPWv4): Water Area, Revision 11.
Palisades, NY: NASA Socioeconomic Data and Applications Center
(SEDAC). [https://doi.org/10.7927/H4Z60M4Z](https://doi.org/10.7927/H4Z60M4Z).
Accessed DAY MONTH YEAR.

- DOI: 10.7927/H4Z60M4Z

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [GPWv4.11: Water Mask](/en/pages/d70c6d97/)
- [BLM AIM TerrADat Terrestrial Field Plots v1](/en/pages/53c74382/)
- [Dynamic Surface Water Extent from Harmonized Landsat Sentinel-2 (DSWx-HLS) V1](/pages/0bb51b32/)
- [Dynamic Surface Water Extent from Sentinel-1 (DSWx-S1) V1](/pages/e1121614/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
