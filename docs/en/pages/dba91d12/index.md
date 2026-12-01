---
title: "RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06"
date: 2026-11-03 12:00:00
---

# RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06

<!-- imgpipe:hero -->
![RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06 sample image](/img/datasets/dba91d12.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS_YEAR); © the data provider.*
<!-- /imgpipe:hero -->

Original name: RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06

## What this dataset is

This collection includes RCMAP yearly products from 1985 through 2023. The RCMAP (Rangeland Condition Monitoring Assessment and Projection)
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

The temporal patterns were assessed in each RCMAP component with two
approaches, 1) linear trends and 2) a breaks and stable states method
with an 8-year temporal moving window based on structural change at the
pixel level. Linear trend products include slope and p-value calculated
from least squares linear regression. The slope represents the average
percent cover change per year over the times-series and the p-value
reflects the confidence of change in each pixel. The structural change
method partitions the time-series into segments of similar slope values,
with statistically significant breakpoints indicating perturbations to the
prior trajectory. The break point trends analysis suite relies on
structural break methods, resulting in the identification of the number
and timing of breaks in the time-series, and the significance of each
segment. The following statistics were produced: 1) for each component,
each year, the presence/absence of breaks, 2) the slope, p-value, and
standard error of the segment occurring in each year, 3) the overall
model R2 (quality of model fit to the temporal profile), and 4) an index,
Total Change Intensity. This index reflects the total amount of change
occurring across components in that pixel. The linear and structural
change methods generally agreed on patterns of change, but the latter
found breaks more often, with at least one break point in most pixels.
The structural change model provides more robust statistics on the
significant minority of pixels with non-monotonic trends, while
detrending some interannual signal potentially superfluous from a
long-term perspective.

## Coverage and time range

- Coverage: Spatial: western North America; temporal: 1985 to 2023; resolution: 30 m.
- Time range: 1985-01-01 to 2023-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| annual_herbaceous_break_point | Annual structural breaks in each component of annual herbaceous present or absent | 30 |  |
| bare_ground_break_point | Annual structural breaks in each component of bare ground present or absent | 30 |  |
| herbaceous_break_point | Annual structural breaks in each component of herbaceous present or absent | 30 |  |
| litter_break_point | Annual structural breaks in each component of litter present or absent | 30 |  |
| sagebrush_break_point | Annual structural breaks in each component of sagebrush present or absent | 30 |  |
| shrub_break_point | Annual structural breaks in each component of shrub present or absent | 30 |  |
| shrub_height_break_point | Annual structural breaks in each component of shrub height present or absent | 30 |  |
| non_sagebrush_shrub_break_point | Annual structural breaks in each component of non sagebrush shrub present or absent | 30 |  |
| perennial_herbaceous_break_point | Annual structural breaks in each component of perennial herbaceous present or absent | 30 |  |
| tree_break_point | Annual structural breaks in each component of tree present or absent | 30 |  |
| annual_herbaceous_segment_pvalue | P-values of structural break segments within each component of annual herbaceous per year | 30 |  |
| bare_ground_segment_pvalue | P-values of structural break segments within each component of bare ground per year | 30 |  |
| herbaceous_segment_pvalue | P-values of structural break segments within each component of herbaceous per year | 30 |  |
| litter_segment_pvalue | P-values of structural break segments within each component of litter per year | 30 |  |
| sagebrush_segment_pvalue | P-values of structural break segments within each component of sagebrush per year | 30 |  |
| shrub_segment_pvalue | P-values of structural break segments within each component of shrub per year | 30 |  |
| shrub_height_segment_pvalue | P-values of structural break segments within each component of shrub height per year | 30 |  |
| non_sagebrush_shrub_segment_pvalue | P-values of structural break segments within each component of non sagebrush shrub per year | 30 |  |
| perennial_herbaceous_segment_pvalue | P-values of structural break segments within each component of perennial herbaceous per year | 30 |  |
| tree_segment_pvalue | P-values of structural break segments within each component of tree per year | 30 |  |
| annual_herbaceous_segment_slope | Annual slope of structural break segments within each component of annual herbaceous | 30 |  |
| bare_ground_segment_slope | Annual slope of structural break segments within each component of bare ground | 30 |  |
| herbaceous_segment_slope | Annual slope of structural break segments within each component of herbaceous | 30 |  |
| litter_segment_slope | Annual slope of structural break segments within each component of litter | 30 |  |
| sagebrush_segment_slope | Annual slope of structural break segments within each component of sagebrush | 30 |  |
| shrub_segment_slope | Annual slope of structural break segments within each component of shrub | 30 |  |
| shrub_height_segment_slope | Annual slope of structural break segments within each component of shrub height | 30 |  |
| non_sagebrush_shrub_segment_slope | Annual slope of structural break segments within each component of non sagebrush shrub | 30 |  |
| perennial_herbaceous_segment_slope | Annual slope of structural break segments within each component of perennial herbaceous | 30 |  |
| tree_segment_slope | Annual slope of structural break segments within each component of tree | 30 |  |

## What you can use it for

- Rangeland component cover and trend analysis in western North America.
- Assess climate-change impacts on rangelands.
- Long time-series component data for rangeland management.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS_YEAR');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS_YEAR`
- Providers: United States Geological Survey and Bureau of Land Management, Google Earth Engine, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS_YEAR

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

- Band units: count: annual_herbaceous_break_point, bare_ground_break_point, herbaceous_break_point, litter_break_point, sagebrush_break_point, shrub_break_point, shrub_height_break_point, non_sagebrush_shrub_break_point, perennial_herbaceous_break_point, tree_break_point; P-value: annual_herbaceous_segment_pvalue, bare_ground_segment_pvalue, herbaceous_segment_pvalue, litter_segment_pvalue, sagebrush_segment_pvalue, shrub_segment_pvalue, shrub_height_segment_pvalue, non_sagebrush_shrub_segment_pvalue, perennial_herbaceous_segment_pvalue, tree_segment_pvalue; % change/y: annual_herbaceous_segment_slope, bare_ground_segment_slope, herbaceous_segment_slope, litter_segment_slope, sagebrush_segment_slope, shrub_segment_slope, shrub_height_segment_slope, non_sagebrush_shrub_segment_slope, perennial_herbaceous_segment_slope, tree_segment_slope. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -128.003 to -99.6758, latitude 26.5157 to 51.5761. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1985-01-01 to 2023-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: annual_herbaceous_segment_pvalue (bands annual_herbaceous_segment_pvalue; stretch 0 – 100; palette 101 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = v06. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey and Bureau of Land Management (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS_YEAR.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
