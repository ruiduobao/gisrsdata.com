---
title: "LandScan Population Data Global 1km"
date: 2026-11-03 12:00:00
---

# LandScan Population Data Global 1km

<!-- imgpipe:hero -->
![LandScan Population Data Global 1km sample image](/img/datasets/3ec3bff1.jpg)

*Sample image from the Google Earth Engine data catalog (projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL); © the data provider.*
<!-- /imgpipe:hero -->

Original name: LandScan Population Data Global 1km

## What this dataset is

The LandScan dataset, provided by the Oak Ridge National Laboratory (ORNL), offers a comprehensive and high-resolution global population distribution dataset that serves as a valuable resource for a wide range of applications. Leveraging state-of-the-art spatial modeling techniques and advanced geospatial data sources, LandScan provides detailed information on population counts and density at a 30 arc-second resolution, enabling precise and up-to-date insights into human settlement patterns across the globe. With its accuracy and granularity, LandScan supports diverse fields such as urban planning, disaster response, epidemiology, and environmental research, making it an essential tool for decision-makers and researchers seeking to understand and address various societal and environmental challenges on a global scale.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2000 to 2023; resolution: 1,000 m.
- Time range: 2000-01-01 to 2023-12-31

## Resolution and specifications

- Spatial resolution: about 1,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b1 | Estimated Population count | 1000 |  |

## What you can use it for

- Global population distribution mapping.
- Population data for disaster response and urban planning.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL');
```

- Earth Engine ID: `projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL`
- Providers: Oak Ridge National Laboratory, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_ORNL_LANDSCAN_GLOBAL

## License and citation

- License: CC-BY-4.0
- Keywords: demography, landscan, population
- Citation: Sims, K., Reith, A., Bright, E., Kaufman, J., Pyle, J., Epting, J., Gonzales, J., Adams, D., Powell, E., Urban, M., & Rose, A. (2023). LandScan Global 2022 [Data set]. Oak Ridge National Laboratory. https://doi.org/10.48690/1529167

- DOI: 10.48690/1529167

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)
- [LandScan High Definition Data for Ukraine, January 2022](/en/pages/c7a57ce4/)
- [TIGER: 2020 Tabulation (Census) Block ](/en/pages/17e8e957/)
- [TIGER: US Census 5-digit ZIP Code Tabulation Areas 2020](/en/pages/c4396997/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
