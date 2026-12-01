---
title: "IrrMapper Irrigated Lands, Version 1.1 [deprecated]"
date: 2026-11-03 12:00:00
---

# IrrMapper Irrigated Lands, Version 1.1 [deprecated]

<!-- imgpipe:hero -->
![IrrMapper Irrigated Lands, Version 1.1 [deprecated] sample image](/img/datasets/f8e57c67.jpg)

*Sample image from the Google Earth Engine data catalog (UMT/Climate/IrrMapper_RF/v1_1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: IrrMapper Irrigated Lands, Version 1.1 [deprecated]

## What this dataset is

IrrMapper is an annual classification of irrigation status in the 11
Western United States made at Landsat scale (i.e., 30 m) using the
Random Forest algorithm, covering years 1986 - present.

While the [IrrMapper paper](https://www.mdpi.com/2072-4292/12/14/2328)
describes classification of four classes (i.e., irrigated, dryland,
uncultivated, wetland), the dataset is converted to a binary
classification of irrigated and non-irrigated.

'Irrigated' refers to the detection of any irrigation during the year.
The IrrMapper random forest model was trained using an extensive
geospatial database of land cover from each of four irrigated- and
non-irrigated classes, including over 50,000 human-verified irrigated
fields, 38,000 dryland fields, and over 500,000 square kilometers of
uncultivated lands.

For version 1.1, the original training data was re-run on Landsat
Collection 2 and brought up-to-date.

## Coverage and time range

- Coverage: Spatial: 11 western US states; temporal: 1986 to 2018 (annual); resolution: 30 m.
- Time range: 1986-01-01 to 2018-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| classification | Irrigated pixels have the value of 1, the other pixels are masked out. | 30 |  |

## What you can use it for

- Map irrigated agriculture and water use in the western US.
- Study irrigation impacts on streamflow and water resources.
- Long time-series irrigation extent for agricultural management.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('UMT/Climate/IrrMapper_RF/v1_1');
```

- Earth Engine ID: `UMT/Climate/IrrMapper_RF/v1_1`
- Providers: University of Montana / Montana Climate Office, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UMT_Climate_IrrMapper_RF_v1_1

## License and citation

- License: CC-BY-4.0
- Keywords: agriculture, irrigated-land, landsat-derived
- Citation: Ketchum, D.; Jencso, K.; Maneta, M.P.; Melton, F.; Jones, M.O.; Huntington, J.
IrrMapper: A Machine Learning Approach for High Resolution Mapping of
Irrigated Agriculture Across the Western U.S.,
Remote Sens. 2020, 12, 2328. [doi:10.3390/rs12142328](https://doi.org/10.3390/rs12142328)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -124.5 to -99, latitude 31.3 to 49. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1986-01-01 to 2018-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: IrrMapper Irrigated Lands (1986 - 2018) (bands classification; stretch 0 – 1; palette blue). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 1.1; latest-version: UMT_Climate_IrrMapper_RF_v1_2; successor-version: UMT_Climate_IrrMapper_RF_v1_2. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of Montana / Montana Climate Office (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UMT/UMT_Climate_IrrMapper_RF_v1_1.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [IrrMapper Irrigated Lands, Version 1.2](/pages/9b77de6e/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
