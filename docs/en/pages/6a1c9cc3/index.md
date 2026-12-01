---
title: "GPWv4: UN-Adjusted Population Count [deprecated]"
date: 2026-11-03 12:00:00
---

# GPWv4: UN-Adjusted Population Count [deprecated]

<!-- imgpipe:hero -->
![GPWv4: UN-Adjusted Population Count [deprecated] sample image](/img/datasets/6a1c9cc3.jpg)

*Sample image from the Google Earth Engine data catalog (CIESIN/GPWv4/unwpp-adjusted-population-count); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GPWv4: Gridded Population of the World Version 4, UN-Adjusted Population Count [deprecated]

## What this dataset is

The Gridded Population of the World, Version 4 (GPWv4) models the distribution of global human population for the years 2000, 2005, 2010, 2015 and 2020 on 30 arc-second (approximately 1 km) grid cells. Population is distributed to cells by proportional allocation from census and administrative units. Input data were collected at the most detailed spatial resolution available from the 2010 round of censuses (conducted between 2005 and 2014) and extrapolated to produce estimates for each modelled year.

These population count grids contain estimates of the number of persons per 30 arc-second grid cell. The relative spatial distribution is consistent with national censuses and population registers, but the totals are adjusted to match the 2015 Revision of UN World Population Prospects country totals. There is one image for each modelled year. See the [general documentation](https://beta.sedac.ciesin.columbia.edu/data/set/gpw-v4-population-count-adjusted-to-2015-unwpp-country-totals/docs). Note: this is the earlier GPWv4 release, marked deprecated — GPWv4.11 is the current revision.

## Coverage and time range

- Coverage: Global
- Time range: 2000-01-01 to 2020-01-01

## Resolution and specifications

- Spatial resolution: about 927.67 m (30 arc-seconds, about 1 km)
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| population-count | The estimated number of persons per 30 arc-second grid cell. | 927.67 |  |

## What you can use it for

- Headcounts that add up to UN country totals (legacy GPWv4 release)
- Cross-country population comparisons on a consistent basis
- Reproducing studies built on the original GPWv4

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('CIESIN/GPWv4/unwpp-adjusted-population-count');
```

- Earth Engine ID: `CIESIN/GPWv4/unwpp-adjusted-population-count`
- Providers: CIESIN, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/CIESIN_GPWv4_unwpp-adjusted-population-count

## License and citation

- License: CC-BY-4.0
- Keywords: ciesin, gpw, population
- Citation: Center for International Earth Science Information Network - CIESIN -
Columbia University. 2016. Gridded Population of the World, Version 4
(GPWv4): Population Count Adjusted to Match 2015 Revision of UN WPP Country
Totals. Palisades, NY: NASA Socioeconomic Data and Applications Center
(SEDAC). [https://doi.org/10.7927/H4SF2T42](https://doi.org/10.7927/H4SF2T42).
Accessed DAY MONTH YEAR.

- DOI: 10.7927/H4SF2T42

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [GPWv4: Population Density [deprecated]](/en/pages/732e4764/)
- [GPWv4: Population Count [deprecated]](/en/pages/969607b9/)
- [GPWv4: UN-Adjusted Population Density [deprecated]](/en/pages/e8970ec8/)
- [GPWv4: Ancillary Data Grids [deprecated]](/en/pages/ceffa7f4/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
