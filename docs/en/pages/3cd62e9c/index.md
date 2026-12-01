---
title: "RCMAP Rangeland Trends for Component Timeseries (1985-2023), v06"
date: 2026-11-03 12:00:00
---

# RCMAP Rangeland Trends for Component Timeseries (1985-2023), v06

<!-- imgpipe:hero -->
![RCMAP Rangeland Trends for Component Timeseries (1985-2023), v06 sample image](/img/datasets/3cd62e9c.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS); © the data provider.*
<!-- /imgpipe:hero -->

Original name: RCMAP Rangeland Trends for Component Timeseries (1985-2023), v06

## What this dataset is

The RCMAP (Rangeland Condition Monitoring Assessment and Projection)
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
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| annual_herbaceous_break_point | Number of structural breaks observed in the annual herbaceous time series | 30 |  |
| bare_ground_break_point | Number of structural breaks observed in the bare ground time series | 30 |  |
| herbaceous_break_point | Number of structural breaks observed in the herbaceous time series | 30 |  |
| litter_break_point | Number of structural breaks observed in the litter time series | 30 |  |
| sagebrush_break_point | Number of structural breaks observed in the sagebrush time series | 30 |  |
| shrub_break_point | Number of structural breaks observed in the shrub time series | 30 |  |
| shrub_height_break_point | Number of structural breaks observed in the shrub height time series | 30 |  |
| non_sagebrush_shrub_break_point | Number of structural breaks observed in the non sagebrush shrub time series | 30 |  |
| perennial_herbaceous_break_point | Number of structural breaks observed in the perennial herbaceous time series | 30 |  |
| tree_break_point | Number of structural breaks observed in the tree time series | 30 |  |
| annual_herbaceous_linear_model_pvalue | P-value of linear trends model for annual herbaceous time series | 30 |  |
| bare_ground_linear_model_pvalue | P-value of linear trends model for bare ground time series | 30 |  |
| herbaceous_linear_model_pvalue | P-value of linear trends model for herbaceous time series | 30 |  |
| litter_linear_model_pvalue | P-value of linear trends model for litter time series | 30 |  |
| sagebrush_linear_model_pvalue | P-value of linear trends model for sagebrush time series | 30 |  |
| shrub_linear_model_pvalue | P-value of linear trends model for shrub time series | 30 |  |
| shrub_height_linear_model_pvalue | P-value of linear trends model for shrub height time series | 30 |  |
| non_sagebrush_shrub_linear_model_pvalue | P-value of linear trends model for non sagebrush shrub time series | 30 |  |
| perennial_herbaceous_linear_model_pvalue | P-value of linear trends model for perennial herbaceous time series | 30 |  |
| tree_linear_model_pvalue | P-value of linear trends model for tree time series | 30 |  |
| annual_herbaceous_linear_model_slope | Slope of linear trends model for annual herbaceous time series | 30 |  |
| bare_ground_linear_model_slope | Slope of linear trends model for bare ground time series | 30 |  |
| herbaceous_linear_model_slope | Slope of linear trends model for herbaceous time series | 30 |  |
| litter_linear_model_slope | Slope of linear trends model for litter time series | 30 |  |
| sagebrush_linear_model_slope | Slope of linear trends model for sagebrush time series | 30 |  |
| shrub_linear_model_slope | Slope of linear trends model for shrub time series | 30 |  |
| shrub_height_linear_model_slope | Slope of linear trends model for shrub height time series | 30 |  |
| non_sagebrush_shrub_linear_model_slope | Slope of linear trends model for non sagebrush shrub time series | 30 |  |
| perennial_herbaceous_linear_model_slope | Slope of linear trends model for perennial herbaceous time series | 30 |  |
| tree_linear_model_slope | Slope of linear trends model for tree time series | 30 |  |
| annual_herbaceous_most_recent_break_point | Year of most recent break in the time-series for each component of annual herbaceous time series | 30 |  |
| bare_ground_most_recent_break_point | Year of most recent break in the time-series for each component of bare ground time series | 30 |  |
| herbaceous_most_recent_break_point | Year of most recent break in the time-series for each component of herbaceous time series | 30 |  |
| litter_most_recent_break_point | Year of most recent break in the time-series for each component of litter time series | 30 |  |
| sagebrush_most_recent_break_point | Year of most recent break in the time-series for each component of sagebrush time series | 30 |  |
| shrub_most_recent_break_point | Year of most recent break in the time-series for each component of shrub time series | 30 |  |
| shrub_height_most_recent_break_point | Year of most recent break in the time-series for each component of shrub height time series | 30 |  |
| non_sagebrush_shrub_most_recent_break_point | Year of most recent break in the time-series for each component of non sagebrush shrub time series | 30 |  |
| perennial_herbaceous_most_recent_break_point | Year of most recent break in the time-series for each component of perennial herbaceous time series | 30 |  |
| tree_most_recent_break_point | Year of most recent break in the time-series for each component of tree time series | 30 |  |
| total_change_intensity_index | Total Change Intensity is a derivative index designed to highlight the total amount of change across primary components (shrub, bare ground, litter, and herbaceous). Change indicates the slope values from the structural change analysis. Values are constructed so that 100 means the maximum observed change across all components and 0 means no change. | 30 |  |

## What you can use it for

- Rangeland component cover and trend analysis in western North America.
- Assess climate-change impacts on rangelands.
- Long time-series component data for rangeland management.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS`
- Providers: United States Geological Survey and Bureau of Land Management, Google Earth Engine, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS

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

- Band units: count: annual_herbaceous_break_point, bare_ground_break_point, herbaceous_break_point, litter_break_point, sagebrush_break_point, shrub_break_point, shrub_height_break_point, non_sagebrush_shrub_break_point, perennial_herbaceous_break_point, tree_break_point; P-value: annual_herbaceous_linear_model_pvalue, bare_ground_linear_model_pvalue, herbaceous_linear_model_pvalue, litter_linear_model_pvalue, sagebrush_linear_model_pvalue, shrub_linear_model_pvalue, shrub_height_linear_model_pvalue, non_sagebrush_shrub_linear_model_pvalue, perennial_herbaceous_linear_model_pvalue, tree_linear_model_pvalue; % change/y: annual_herbaceous_linear_model_slope, bare_ground_linear_model_slope, herbaceous_linear_model_slope, litter_linear_model_slope, sagebrush_linear_model_slope, shrub_linear_model_slope, shrub_height_linear_model_slope, non_sagebrush_shrub_linear_model_slope, perennial_herbaceous_linear_model_slope, tree_linear_model_slope; y: annual_herbaceous_most_recent_break_point, bare_ground_most_recent_break_point, herbaceous_most_recent_break_point, litter_most_recent_break_point, sagebrush_most_recent_break_point, shrub_most_recent_break_point, shrub_height_most_recent_break_point, non_sagebrush_shrub_most_recent_break_point, perennial_herbaceous_most_recent_break_point, tree_most_recent_break_point; Dimensionless: total_change_intensity_index. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -128.003 to -99.6758, latitude 26.5157 to 51.5761. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1985-01-01 to 2023-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: annual herbaceous breakpoint in integer (bands annual_herbaceous_break_point; stretch 0 – 5; palette 101 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = v06. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey and Bureau of Land Management (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
