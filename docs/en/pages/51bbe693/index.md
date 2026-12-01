---
title: "USFS Tree Canopy Cover v2023-5 (CONUS and OCONUS) [deprecated]"
date: 2026-11-03 12:00:00
---

# USFS Tree Canopy Cover v2023-5 (CONUS and OCONUS) [deprecated]

<!-- imgpipe:hero -->
![USFS Tree Canopy Cover v2023-5 (CONUS and OCONUS) [deprecated] sample image](/img/datasets/51bbe693.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USFS Tree Canopy Cover v2023-5 (CONUS and OCONUS) [deprecated]

## What this dataset is

**Overview**

The Tree Canopy Cover (TCC) data suite, produced by the United States Department of Agriculture, Forest Service (USFS), 
are annual remote sensing-based map outputs spanning from 1985-2023.
These data support the National Land Cover Database (NLCD) project, 
which is managed by the US Geological Survey (USGS) as part of the Multi-Resolution Land Characteristics (MRLC) consortium. 
The project aims to use the latest technology to create a consistent, "best available" map of tree canopy cover. 
The geographic scope includes the Conterminous United States (CONUS) and OCONUS regions (Southeast Alaska (SEAK), Hawaii, 
Puerto Rico, and the US Virgin Islands (PRUSVI)).

**Products**

The TCC data suite includes three products:

* **Science TCC:** The raw, direct outputs from the model.

* **Science standard error (SE):** The model standard deviation of the predicted values from all regression trees.

* **NLCD TCC:** A refined product derived from the annual Science TCC images. It undergoes post-processing to 
reduce interannual noise, highlight long-term trends, and mask specific features (such as water and non-tree agriculture).

Each image includes a data mask band that has three values representing areas of no data (0), mapped tree canopy cover(1), 
and non-processing area (2). The non-processing areas are pixels in the study area with no cloud or cloud shadow-free data. No data
and non-processing area pixels are masked in TCC and SE images.

**Data and Methods**

We developed training data and random forest models for CONUS, SEAK, PRUSVI and HAWAII using the 
USFS Forest Inventory and Analysis (FIA) photo-interpreted TCC as reference data. We leveraged Google Earth Engine (GEE) 
(Gorelick et al., 2017) to process fitted LandTrendr and terrain predictors. Terrain data from the 3D Elevation Program (3DEP) 
(U.S. Geological Survey, 2019) include elevation, slope, sine of aspect, and cosine of aspect. 
For CONUS, we also included the Crop Data Layer (CDL) as a predictor (Lin et al., 2022).

We utilized USGS Collection 2 Landsat Tier 1 and Sentinel 2A/2B Level-1C top of atmosphere reflectance imagery to 
produce annual medoid composites. To ensure data quality, we applied various algorithms to mask clouds and shadows, 
including cFmask (Foga et al., 2017; Zhu and Woodcock, 2012), cloudScore (Chastain et al., 2019), s2cloudless (Sentinel-Hub, 2021), 
Cloud Score+ (Pasquarella et al., 2023), and TDOM (Chastain et al., 2019). Once masked, we computed annual medoids to create 
a single cloud-free composite for each year. Finally, the composite time series was temporally segmented using LandTrendr 
(Kennedy et al., 2010, 2018; Cohen et al., 2018).

For CONUS, we used 70% of the reference data for calibration and 30% for independent error assessment. 
Given the ecological diversity of CONUS, we divided the modeling area into 54 tiles (480 km × 480 km). 
On local computers we built a unique random forest model for each tile (Breiman, 2001), training it on reference data intersecting a 
5×5 window around the center tile. The models were then deployed in GEE to predict wall-to-wall TCC. For OCONUS regions, 
we used an 80/20 split and developed a single random forest model for each region.

**Additional Resources**

* Please see the [TCC Methods Brief](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/docs/TCC_v2023-5_Methods.pdf) or 
[Science of Remote Sensing journal article](https://www.sciencedirect.com/science/article/pii/S2666017225001075)
for detailed information regarding methods and accuracy assessment.

* Please see the [TCC Geodata Clearinghouse](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/)
for data downloads, metadata, and support documents.

* The string HAWAII will be updated to HI in the upcoming v2025.6 data release.

Contact [sm.fs.tcc@usda.gov] with any
questions or specific data requests.

## Coverage and time range

- Coverage: Spatial: CONUS and OCONUS; temporal: 1985 to 2023 (annual); resolution: 30 m.
- Time range: 1985-06-01 to 2023-09-30

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Science_Percent_Tree_Canopy_Cover | The raw direct model outputs. Each pixel has a mean predicted tree canopy  cover value for each year. | 30 |  |
| Science_Percent_Tree_Canopy_Cover_Standard_Error | The standard deviation of the predicted values from all regression trees we refer  to as standard error. Each pixel has a standard error for each year. | 30 |  |
| NLCD_Percent_Tree_Canopy_Cover | To produce NLCD tree canopy cover, a post-processing workflow is applied to the direct  model output that identifies and sets non-treed pixel values to zero percent  tree canopy cover. | 30 |  |
| data_mask | Three values representing areas of no data, mapped tree canopy cover, and non-processing area.  The non-processing area is where pixels within the study area have no cloud or cloud shadow-free  data available to produce an output. | 30 |  |

## What you can use it for

- Tree canopy cover mapping and change analysis.
- TCC and uncertainty for forest monitoring.
- Assess long-term forest canopy trends.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5`
- Providers: USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5

## License and citation

- License: proprietary
- Keywords: forest, gtac, landuse-landcover, redcastle-resources, usda, usfs, usgs
- Citation: USDA Forest Service. 2025. USFS Tree Canopy Cover v2023.5
(Conterminous United States and Outer Conterminous United States).
Salt Lake City, Utah.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: Science_Percent_Tree_Canopy_Cover = %; Science_Percent_Tree_Canopy_Cover_Standard_Error = %; NLCD_Percent_Tree_Canopy_Cover = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -135.286 to -56.4463, latitude 20.3838 to 52.4594. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1985-06-01 to 2023-09-30. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: tccViz (bands Science_Percent_Tree_Canopy_Cover; stretch 0 – 100; palette 14 colors); seViz (bands Science_Percent_Tree_Canopy_Cover_Standard_Error; stretch 0 – 4000; palette 000000, FFFFFF); nlcdViz (bands NLCD_Percent_Tree_Canopy_Cover; stretch 0 – 100; palette 14 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service. 2025. USFS Tree Canopy Cover v2023.5 (Conterminous United States and Outer Conterminous United States). Salt Lake City, Utah. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = v2023-5; latest-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6; predecessor-version: USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4; successor-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
