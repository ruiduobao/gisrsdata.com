---
title: "RCMAP Rangeland Component Timeseries (1985-2023), v06"
date: 2026-11-03 12:00:00
---

# RCMAP Rangeland Component Timeseries (1985-2023), v06

<!-- imgpipe:hero -->
![RCMAP Rangeland Component Timeseries (1985-2023), v06 sample image](/img/datasets/6303ae17.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER); © the data provider.*
<!-- /imgpipe:hero -->

Original name: RCMAP Rangeland Component Timeseries (1985-2023), v06

## What this dataset is

'The RCMAP (Rangeland Condition Monitoring Assessment and Projection)
dataset quantifies the percent cover of rangeland components across
western North America using Landsat imagery from 1985-2023. The RCMAP
product suite consists of ten fractional components: annual herbaceous,
bare ground, herbaceous, litter, non-sagebrush shrub, perennial herbaceous,
sagebrush, shrub, tree, and shrub height in addition to the temporal
trends of each component. Several enhancements were made to the RCMAP
process relative to prior generations. First, high-resolution training
was revised using an improved neural-net classifier and modelling approach.
These data serve as foundation to the RCMAP approach. The training
database was further improved by incorporating additional datasets. Next,
the Landsat compositing approach was improved to better capture the range
of conditions from across each year and through time. These composites are
based on Collection 2 Landsat data with improved geolocation accuracy and
dynamic range. Finally, the Canadian portion of the sagebrush biome was
included, which expanded the study area by 29,199 km2.

Processing efficiency has been increased using open-source software and
USGS High-Performance Computing (HPC) resources. The mapping area included
eight regions which were subsequently mosaicked. These data can be used to
answer critical questions regarding the influence of climate change and
the suitability of management practices. Component products can be
downloaded at
[Multi-Resolution Land Characteristics Consortium](https://www.mrlc.gov/data).

See also:

* Rigge, M., H. Shi, C. Homer, P. Danielson, and B. Granneman. 2019.
  Long-term trajectories of fractional component change in the Northern
  Great Basin, USA. Ecosphere 10(6):e02762.
  [doi:10.1002/ecs2.2762](https://doi.org/10.1002/ecs2.2762)

* Rigge, M., C. Homer, L. Cleeves, D. K. Meyer, B. Bunde, H. Shi, G. Xian,
  S. Schell, and M. Bobo. 2020. Quantifying western U.S. rangelands as
  fractional components with multi-resolution remote sensing and in situ
  data. Remote Sensing 12.
  [doi:10.3390/rs12030412](https://doi.org/10.3390/rs12030412)

* Rigge, M., C. Homer, H. Shi, D. Meyer, B.
  Bunde, B. Granneman, K. Postma, P. Danielson, A. Case, and G. Xian. 2021.
  Rangeland Fractional Components Across the Western United States
  from 1985 to 2018. Remote Sensing 13:813.
  [doi:10.3390/rs13040813](https://doi.org/10.3390/rs13040813).',

## Coverage and time range

- Coverage: Spatial: western North America; temporal: 1985 to 2023; resolution: 30 m.
- Time range: 1985-01-01 to 2023-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| rangeland_annual_herbaceous | Percent of the pixel covered by annual herbaceous vegetation. | 30 |  |
| rangeland_bare_ground | Percent of the pixel covered by bare ground. | 30 |  |
| rangeland_non_sagebrush_shrub | Percent of the pixel covered by non-sagebrush shrubs. | 30 |  |
| rangeland_herbaceous | Percent of the pixel covered by herbaceous vegetation. | 30 |  |
| rangeland_litter | Percent of the pixel covered by litter. | 30 |  |
| rangeland_sagebrush | Percent of the pixel covered by sagebrush (*Artemisia* spp). | 30 |  |
| rangeland_shrub | Percent of the pixel covered by shrub. | 30 |  |
| rangeland_shrub_height | Average height of shrubs in centimeters. | 30 |  |
| rangeland_perennial_herbaceous | Percent of the pixel covered by perennial herbaceous vegetation. | 30 |  |
| rangeland_tree | Percent of the pixel covered by tree. | 30 |  |

## What you can use it for

- Rangeland component cover and trend analysis in western North America.
- Assess climate-change impacts on rangelands.
- Long time-series component data for rangeland management.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER`
- Providers: United States Geological Survey and Bureau of Land Management, Google Earth Engine, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_COVER

## License and citation

- License: CC0-1.0
- Keywords: climate-change, disturbance, landsat-derived, landuse-landcover, nlcd, rangeland, trends
- Citation: Rigge, M.B., Bunde, B., Postma, K., and Shi, H., 2024,
Rangeland Condition Monitoring Assessment and Projection (RCMAP)
Fractional Component Time-Series Across the Western U.S. 1985-2023:
U.S. Geological Survey data release,
[doi:10.5066/P9SJXUI1](https://doi.org/10.5066/P9SJXUI1).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: rangeland_annual_herbaceous = %; rangeland_bare_ground = %; rangeland_non_sagebrush_shrub = %; rangeland_herbaceous = %; rangeland_litter = %; rangeland_sagebrush = %; rangeland_shrub = %; rangeland_shrub_height = cm; rangeland_perennial_herbaceous = %; rangeland_tree = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -128.003 to -99.6758, latitude 26.5157 to 51.5761. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1985-01-01 to 2023-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Rangeland Annual Herbaceous % (bands rangeland_annual_herbaceous; stretch 0 – 100; palette 101 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = v06. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey and Bureau of Land Management (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_COVER.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
