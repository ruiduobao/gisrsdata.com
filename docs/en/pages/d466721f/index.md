---
title: "NLCD 2016: USGS National Land Cover Database, 2016 release [deprecated]"
date: 2026-11-03 12:00:00
---

# NLCD 2016: USGS National Land Cover Database, 2016 release [deprecated]

<!-- imgpipe:hero -->
![NLCD 2016: USGS National Land Cover Database, 2016 release [deprecated] sample image](/img/datasets/d466721f.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2016_REL); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NLCD 2016: USGS National Land Cover Database, 2016 release [deprecated]

## What this dataset is

This dataset is partially superseded by newer datasets:

* Landcover and imperviousness data in
  [USGS/NLCD_RELEASES/2019_REL/NLCD](USGS_NLCD_RELEASES_2019_REL_NLCD).

NLCD (the National Land Cover Database) is a 30-m Landsat-based land cover
database spanning 8 epochs (1992, 2001, 2004, 2006, 2008, 2011, 2013 and 2016).
1992 data are primarily based on unsupervised classification of Landsat data,
while the rest of the images rely on the imperviousness data layer for the
urban classes and on a decision-tree classification for the rest. The 1992
image is not directly comparable to any later editions of NLCD.

This dataset has one image for the continental US for each of the
eight epochs, plus separate images for Alaska, Hawaii, and Puerto Rico in 2001, 2011, and 2016.
(They could not be merged in due to having a different projection from the continental US
images.)

Note that the impervious layers and tree cover layers for Alaska 2011
only have data for parts of Alaska.  For the impervious layer, only the
parts of Kenai Peninsula Borough and Anchorage Municipality are available.
Tree cover is only available on a strip along the coast from the southern
tip of the Alaskan Panhandle up through the Kenai Peninsula, plus Kodiak
Island.

NLCD 2016 Rangeland Component products characterize the percentage of each
30-meter pixel in the Western United States covered by shrub, herbaceous,
bare ground, litter, sagebrush, big sagebrush and annual herbaceous, along
with estimating shrub height and sagebrush height. These products have
been produced by USGS in collaboration with the Bureau of Land Management.

NLCD products are created by the Multi-Resolution Land Characteristics
(MRLC) Consortium, a partnership of federal agencies led by the
U.S. Geological Survey.

## Coverage and time range

- Coverage: Spatial: United States; temporal: 1992 to 2016 (eight epochs); resolution: 30 m.
- Time range: 1992-01-01 to 2017-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| landcover | All images except 2011_HI, 2011_PR, 2016_HI, and 2016_PR include the landcover classification scheme described in the [2016 Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-2016-nlcd2016-legend). The legends are also available as metadata on each image. The classes in the 2016 product legend are given below. | 30 |  |
| impervious | Percent of the pixel covered by developed impervious surface. Included in images 2001, 2001_AK, 2001_HI, 2001_PR, 2006, 2011, 2011_AK, 2016, and 2016_AK. | 30 |  |
| impervious_descriptor | Defines which impervious layer pixels are roads and provides the best fit description for impervious pixels that are not roads. Included in images 2001, 2001_AK, 2006, 2011, 2016, and 2016_AK. | 30 |  |
| urban_descriptor | The developed urban descriptor (Alaska) represents delineation of the layers that were combined to create develop features where an impervious estimate was not able to be initialized. This additional layer gives description that is identical to the impervious descriptor. Included in images 2001_AK, 2011_AK, and 2016_AK. | 30 |  |
| percent_tree_cover | Percent of the pixel that's covered by tree canopy. No masking of obvious non-tree areas is performed for this product. Included in images 2011, 2011_AK, 2011_HI, 2011_PR, 2016, 2016_AK, 2016_HI, and 2016_PR. | 30 |  |
| rangeland_annual_herbaceous | The annual only grass and forb proportion in each in 30m pixel. Included in 2016. | 30 |  |
| rangeland_bare_ground | The bare ground proportion in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_big_sagebrush | The proportion of big sagebrush canopy in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_herbaceous | The annual and perennial grass and forb proportion in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_litter | The dead plant material proportion in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_sagebrush | The proportion of sagebrush canopy in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_sagebrush_height | Average height of sagebrush. Included in 2016. | 30 |  |
| rangeland_shrub | The proportion of shrub canopy in each 30m pixel. Included in 2016. | 30 |  |
| rangeland_shrub_height | Average height of shrubs. Included in 2016. | 30 |  |

## What you can use it for

- US land-cover change analysis.
- Land-cover data for urban planning and ecological assessment.
- Analyse impervious-surface and tree-canopy change.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2016_REL');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2016_REL`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2016_REL

## License and citation

- License: CC0-1.0
- Keywords: blm, landcover, landuse-landcover, mrlc, nlcd, rangeland, shrub, shrubland, usgs
- Citation: Yang, L., Jin, S., Danielson, P., Homer, C., Gass, L., Case, A.,
Costello, C., Dewitz, J., Fry, J., Funk, M., Grannemann, B., Rigge,
M. and G. Xian. 2018,
[A New Generation of the United States National Land Cover Database: Requirements, Research Priorities, Design, and Implementation Strategies](https://www.sciencedirect.com/science/article/abs/pii/S092427161830251X),
p. 108-123.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: impervious = %; percent_tree_cover = %; rangeland_annual_herbaceous = %; rangeland_bare_ground = %; rangeland_big_sagebrush = %; rangeland_herbaceous = %; rangeland_litter = %; rangeland_sagebrush = %; rangeland_sagebrush_height = cm; rangeland_shrub = %; rangeland_shrub_height = cm. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -130.24 to -63.66, latitude 21.75 to 57.68. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1992-01-01 to 2017-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Landcover (bands landcover; stretch 0 – 95; palette 20 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 2016_REL; latest-version: USGS_NLCD_RELEASES_2019_REL_NLCD; predecessor-version: USGS_NLCD; successor-version: USGS_NLCD_RELEASES_2019_REL_NLCD. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2016_REL.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
