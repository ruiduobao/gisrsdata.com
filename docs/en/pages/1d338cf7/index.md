---
title: "Global Annual Mangrove Fractional Canopy Cover (1984-2023)"
date: 2026-11-03 12:00:00
---

# Global Annual Mangrove Fractional Canopy Cover (1984-2023)

<!-- imgpipe:hero -->
![Global Annual Mangrove Fractional Canopy Cover (1984-2023) sample image](/img/datasets/1d338cf7.jpg)

*Sample image from the Google Earth Engine data catalog (projects/mangrovedatahub2/assets/CGMD-AFCC30); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global Annual Mangrove Fractional Canopy Cover (1984-2023)

## What this dataset is

This dataset provides global annual mangrove fractional canopy cover (FCC) at 30-m spatial resolution from 1984 to 2023 to support 
large-scale analyses of long-term mangrove dynamics, including canopy degradation and recovery, blue carbon assessment, and coastal ecosystem monitoring. 
FCC quantifies the proportion of each Landsat pixel occupied by mangrove canopy and is expressed as a percentage ranging from 0% to 100%.

The dataset was generated using time-series Landsat imagery within the Google Earth Engine platform. 
Annual Landsat composites were produced after strict cloud, cloud-shadow, and low-quality observation filtering. 
FCC was then estimated using a linear spectral unmixing approach and spatially constrained to the global mangrove extent for each year.

The FCC estimates were evaluated against high-resolution Planet imagery across different regions, with root mean square error (RMSE) ranging from 9% to 22%.

Users should note that FCC values are derived from annual median Landsat composites. 
As a result, canopy changes occurring late in a calendar year may be captured in the following year's composite, 
which can introduce a one-year lag in the timing of detected FCC change.
For quick visualization and exploratory analysis, users are encouraged to access 
[the CGMD Earth Engine App](https://zhenzhang.users.earthengine.app/view/globalmangrovedynamic).

## Coverage and time range

- Coverage: Spatial: global; temporal: 1984 to 2023 (annual); resolution: 30 m.
- Time range: 1984-01-01 to 2023-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| FCC | Mangrove fractional canopy cover stored as integer percentage cover from 0 to 100 | 30 |  |

## What you can use it for

- Global mangrove dynamics analysis.
- Data for blue carbon assessment and coastal monitoring.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/mangrovedatahub2/assets/CGMD-AFCC30');
```

- Earth Engine ID: `projects/mangrovedatahub2/assets/CGMD-AFCC30`
- Providers: The Mangrove Lab, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_mangrovedatahub2_assets_CGMD-AFCC30

## License and citation

- License: CC-BY-4.0
- Keywords: annual, coastal, forest-biomass, global, landsat-derived, mangrove, vegetation-indices, wetland
- Citation: Zhang, Z., Murray, N., Song, X., ... & Friess, D. (2026) Continuous Global Mangrove Dynamics: Annual mangrove fractional canopy cover, 1984-2023 [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18496588



> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Global Annual Mangrove Extent (1984-2023)](/pages/d9b25120/)
- [ECMWF Near-Realtime IFS Wave Forecasts](/en/pages/2f7bc360/)
- [ECMWF Near-Realtime IFS Wave (Short-Cutoff) Forecasts](/en/pages/423330ad/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V1)](/en/pages/9e90afdc/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
