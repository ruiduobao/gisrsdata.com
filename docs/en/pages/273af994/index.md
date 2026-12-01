---
title: "Hansen Global Forest Change v1.11 (2000-2023) [deprecated]"
date: 2026-11-03 12:00:00
---

# Hansen Global Forest Change v1.11 (2000-2023) [deprecated]

<!-- imgpipe:hero -->
![Hansen Global Forest Change v1.11 (2000-2023) [deprecated] sample image](/img/datasets/273af994.jpg)

*Sample image from the Google Earth Engine data catalog (UMD/hansen/global_forest_change_2023_v1_11); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Hansen Global Forest Change v1.11 (2000-2023) [deprecated]

## What this dataset is

Results from time-series analysis of Landsat images in characterizing
global forest extent and change.

The 'first' and 'last' bands are reference multispectral imagery from the
first and last available years for Landsat spectral bands corresponding to
red, NIR, SWIR1, and SWIR2.  Reference composite imagery represents median
observations from a set of quality-assessed growing-season observations for
each of these bands.

Please see the [User Notes](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2023-v1.11/download.html)
for this Version 1.11 update, as well as the associated journal article:
Hansen, Potapov, Moore, Hancher et al. "High-resolution global maps of
21st-century forest cover change." Science 342.6160 (2013): 850-853.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2000 to 2023; resolution: 30.92 m.
- Time range: 2000-01-01 to 2023-12-31

## Resolution and specifications

- Spatial resolution: about 30.92 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| treecover2000 | Tree canopy cover for year 2000, defined as canopy closure for all vegetation taller than 5m in height. | 30.92 |  |
| loss | Forest loss during the study period, defined as a stand-replacement disturbance (a change from a forest to non-forest state). | 30.92 |  |
| gain | Forest gain during the period 2000-2012, defined as the inverse of loss (a non-forest to forest change entirely within the study period). Note that this has not been updated in subsequent versions. | 30.92 |  |
| first_b30 | Landsat Red cloud-free image composite (corresponding to Landsat 5/7  band 3 and Landsat 8/9 band 4). Reference multispectral imagery from  the first available year, typically 2000. | 30.92 | 0.63-0.69&micro;m |
| first_b40 | Landsat NIR cloud-free image composite (corresponding to Landsat 5/7  band 4 and Landsat 8/9 band 5). Reference multispectral imagery from  the first available year, typically 2000. | 30.92 | 0.77-0.90&micro;m |
| first_b50 | Landsat SWIR1 cloud-free image composite (corresponding to Landsat 5/7  band 5 and Landsat 8/9 band 6). Reference multispectral imagery from  the first available year, typically 2000. | 30.92 | 1.55-1.75&micro;m |
| first_b70 | Landsat SWIR2 cloud-free image composite (corresponding to Landsat 5/7  band 7 and Landsat 8/9 band 7). Reference multispectral imagery from  the first available year, typically 2000. | 30.92 | 2.09-2.35&micro;m |
| last_b30 | Landsat Red cloud-free image composite (corresponding to Landsat 5/7  band 3 and Landsat 8/9 band 4). Reference multispectral imagery from  the last available year, typically the last year of the study period. | 30.92 | 0.63-0.69&micro;m |
| last_b40 | Landsat NIR cloud-free image composite (corresponding to Landsat 5/7  band 4 and Landsat 8/9 band 5). Reference multispectral imagery from  the last available year, typically the last year of the study period. | 30.92 | 0.77-0.90&micro;m |
| last_b50 | Landsat SWIR1 cloud-free image composite (corresponding to Landsat 5/7  band 5 and Landsat 8/9 band 6). Reference multispectral imagery from  the last available year, typically the last year of the study period. | 30.92 | 1.55-1.75&micro;m |
| last_b70 | Landsat SWIR2 cloud-free image composite (corresponding to Landsat 5/7  band 7 and Landsat 8/9 band 7). Reference multispectral imagery from  the last available year, typically the last year of the study period. | 30.92 | 2.09-2.35&micro;m |
| datamask | Three values representing areas of no data, mapped land surface, and permanent water bodies. | 30.92 |  |
| lossyear | Year of gross forest cover loss event. Forest loss during the study period, defined as a stand-replacement disturbance, or a change from a forest to non-forest state. Encoded as either 0 (no loss) or else a value in the range 1-23, representing loss detected primarily in the year 2001-2023, respectively. | 30.92 |  |

## What you can use it for

- Global deforestation monitoring and annual loss statistics.
- Assess forest carbon-stock change and REDD+ activities.
- Year-2000 tree-cover baseline for land-use change studies.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('UMD/hansen/global_forest_change_2023_v1_11');
```

- Earth Engine ID: `UMD/hansen/global_forest_change_2023_v1_11`
- Providers: Hansen/UMD/Google/USGS/NASA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UMD_hansen_global_forest_change_2023_v1_11

## License and citation

- License: CC-BY-4.0
- Keywords: forest, forest-biomass, geophysical, hansen, landsat-derived, umd
- Citation: Hansen, M. C., P. V. Potapov, R. Moore, M. Hancher, S. A. Turubanova, A.
Tyukavina, D. Thau, S. V. Stehman, S. J. Goetz, T. R. Loveland, A.
Kommareddy, A. Egorov, L. Chini, C. O. Justice, and J. R. G. Townshend.
2013. "High-Resolution Global Maps of 21st-Century Forest Cover Change."
Science 342 (15 November): 850-53.
[10.1126/science.1244693](https://doi.org/10.1126/science.1244693)
Data available on-line at:
[https://glad.earthengine.app/view/global-forest-change](https://glad.earthengine.app/view/global-forest-change).

- DOI: 10.1126/science.1244693

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: treecover2000 = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2000-01-01 to 2023-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 27.83 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Band center wavelengths: first_b30 0.66 µm; first_b40 0.835 µm; first_b50 1.65 µm; first_b70 2.22 µm; last_b30 0.66 µm; last_b40 0.835 µm; last_b50 1.65 µm; last_b70 2.22 µm. [Source: STAC summaries.eo:bands center_wavelength]
- Official visualization parameters: Tree Canopy Cover (bands treecover2000; stretch 0 – 100; palette 3d3d3d, 080a02, 080a02, 080a02, 106e12, 37a930, 03ff17). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = v1.11; latest-version: UMD_hansen_global_forest_change_2025_v1_13; predecessor-version: UMD_hansen_global_forest_change_2022_v1_10; successor-version: UMD_hansen_global_forest_change_2024_v1_12. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Hansen/UMD/Google/USGS/NASA (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UMD/UMD_hansen_global_forest_change_2023_v1_11.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Hansen Global Forest Change v1.13 (2000-2025)](/pages/443eace0/)
- [Hansen Global Forest Change v1.0 (2000-2012) [deprecated]](/pages/eb88f3b3/)
- [Hansen Global Forest Change v1.1 (2000-2013) [deprecated]](/pages/6b23004b/)
- [Hansen Global Forest Change v1.10 (2000-2022) [deprecated]](/pages/c8f806c6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
