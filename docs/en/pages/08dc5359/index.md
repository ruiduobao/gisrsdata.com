---
title: "JRC Global Surface Water Mapping Layers, v1.3 [deprecated]"
date: 2026-11-03 12:00:00
---

# JRC Global Surface Water Mapping Layers, v1.3 [deprecated]

<!-- imgpipe:hero -->
![JRC Global Surface Water Mapping Layers, v1.3 [deprecated] sample image](/img/datasets/08dc5359.jpg)

*Sample image from the Google Earth Engine data catalog (JRC/GSW1_3/GlobalSurfaceWater); © the data provider.*
<!-- /imgpipe:hero -->

Original name: JRC Global Surface Water Mapping Layers, v1.3 [deprecated]

## What this dataset is

This dataset contains maps of the location and temporal
distribution of surface water from 1984 to 2020 and provides
statistics on the extent and change of those water surfaces.
For more information see the associated journal article: [High-resolution
mapping of global surface water and its long-term changes](https://www.nature.com/nature/journal/v540/n7633/full/nature20584.html)
(Nature, 2016) and the online [Data Users Guide](https://storage.googleapis.com/global-surface-water/downloads_ancillary/DataUsersGuidev2.pdf).

These data were generated using 4,453,989 scenes from Landsat
5, 7, and 8 acquired between 16 March 1984 and 31 December 2020.
Each pixel was individually classified into water / non-water
using an expert system and the results were collated into a monthly
history for the entire time period and two epochs (1984-1999,
2000-2020) for change detection.

This mapping layers product consists of 1 image containing 7 bands.
It maps different facets of the spatial and temporal distribution of
surface water over the last 35 years. Areas where water has
never been detected are masked.

## Coverage and time range

- Coverage: Coverage: global; time span: March 1984 to December 2020; resolution: 30 m.
- Time range: 1984-03-16 to 2021-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| occurrence | The frequency with which water was present. | 30 |  |
| change_abs | Absolute change in occurrence between two epochs: 1984-1999 vs 2000-2019. | 30 |  |
| change_norm | Normalized change in occurrence. (epoch1-epoch2)/(epoch1+epoch2) * 100 | 30 |  |
| seasonality | Number of months water is present. | 30 |  |
| recurrence | The frequency with which water returns from year to year. | 30 |  |
| transition | Categorical classification of change between first and last year. | 30 |  |
| max_extent | Binary image containing 1 anywhere water has ever been detected. | 30 |  |

## What you can use it for

- Global surface water extent and change analysis
- Long-term lake and reservoir monitoring
- Flood and wetland studies

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('JRC/GSW1_3/GlobalSurfaceWater');
```

- Earth Engine ID: `JRC/GSW1_3/GlobalSurfaceWater`
- Providers: EC JRC / Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/JRC_GSW1_3_GlobalSurfaceWater

## License and citation

- License: proprietary
- Keywords: geophysical, google, jrc, landsat-derived, surface, surface-ground-water, water
- Citation: Jean-Francois Pekel, Andrew Cottam, Noel Gorelick, Alan S. Belward,
High-resolution mapping of global surface water and its long-term changes.
Nature 540, 418-422 (2016). ([doi:10.1038/nature20584](https://doi.org/10.1038/nature20584))


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [JRC Global Surface Water Metadata, v1.3 [deprecated]](/pages/c39f768e/)
- [JRC Monthly Water History, v1.3 [deprecated]](/pages/46ad4f43/)
- [JRC Monthly Water Recurrence, v1.3 [deprecated]](/pages/748c5c9b/)
- [JRC Yearly Water Classification History, v1.3 [deprecated]](/pages/adb7aac6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
