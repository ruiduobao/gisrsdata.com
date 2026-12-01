---
title: "TNC Global Human Modification v3 (Static Snapshot 90m)"
date: 2026-11-03 12:00:00
---

# TNC Global Human Modification v3 (Static Snapshot 90m)

<!-- imgpipe:hero -->
![TNC Global Human Modification v3 (Static Snapshot 90m) sample image](/img/datasets/b32eca78.jpg)

*Sample image from the Google Earth Engine data catalog (TNC/HM/v3/90m_s); © the data provider.*
<!-- /imgpipe:hero -->

Original name: TNC Global Human Modification v3 (Static Snapshot 90m)

## What this dataset is

The Global Human Modification v3 dataset measures cumulative human pressures on global
terrestrial ecosystems (excluding Antarctica). It tracks data from 1990 to 2022 and is
intended to help quantify human impact for conservation planning, policy-making, and research.

This is the 2022 static snapshot ("s" series) available at 90 meter resolution.
Because it uses updated satellite and land-cover inputs, it is not recommended for
direct quantitative comparison with the 1990–2020 "c" series.

The modification score per pixel is calculated using the formula:
modification = footprint proportion multiplied by stressor intensity.
The data values are stored as 32-bit floats ranging from 0.0 to 1.0, where
0.0 indicates no detectable human modification and 1.0 represents the maximum modeled modification.

This dataset provides data for eight IUCN-aligned threat categories, plus one combined index.
It was rigorously validated using a spatially balanced sample from the Global Land
Use Emergent Dataset (GLUED). It achieved a root-mean-squared error (RMSE) of 0.178 at 90m.

## Coverage and time range

- Coverage: Spatial: global land (excluding Antarctica); temporal: 2022; resolution: 90 m.
- Time range: 2022-01-01 to 2022-12-31

## Resolution and specifications

- Spatial resolution: about 90 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| All_threats_combined | All threats combined (overall modification) | 90 |  |
| Agriculture | Agriculture (croplands, forestry) | 90 |  |
| Built_up | Built-Up (residential, commercial, recreation areas) | 90 |  |
| Energy_production_and_mining | Energy production and mining | 90 |  |
| Biological_resource_use | Biological resource use | 90 |  |
| Human_accessibility | Human accessibility (roads, trails, infrastructure) | 90 |  |
| Natural_system_modification | Natural system modification (e.g., dams, water regulation) | 90 |  |
| Pollution | Pollution | 90 |  |
| Transportation_and_service_corridors | Transportation and service corridors | 90 |  |

## What you can use it for

- Quantify human pressure on terrestrial ecosystems for conservation planning.
- Analyse change trends in human modification since 1990.
- Provide modification indices for policy-making and ecological research.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('TNC/HM/v3/90m_s');
```

- Earth Engine ID: `TNC/HM/v3/90m_s`
- Providers: The Nature Conservancy, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/TNC_HM_v3_90m_s

## License and citation

- License: CC-BY-4.0
- Keywords: fragmentation, human-modification, landcover, landscape-gradient, population, stressors, tnc
- Citation: Theobald, D.M., Oakleaf, J.R., Moncrieff, G., Voigt, M., Kiesecker, J. & Kennedy, C.M. (2025).
Global extent and change in human modification of terrestrial ecosystems from 1990 to 2022.
Scientific Data 12, 489.
[doi:10.1038/s41597-025-04892-2](https://doi.org/10.1038/s41597-025-04892-2)

- DOI: 10.1038/s41597-025-04892-2

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [TNC Global Human Modification v3 (Change-Consistent 300m)](/pages/17c59e77/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [Dynamic World V1](/en/pages/a78539ca/)
- [ESA WorldCereal 10 m v100](/en/pages/76b102d2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
