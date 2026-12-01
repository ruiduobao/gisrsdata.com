---
title: "USFS Tree Canopy Cover v2021-4 (CONUS and OCONUS) [deprecated]"
date: 2026-11-03 12:00:00
---

# USFS Tree Canopy Cover v2021-4 (CONUS and OCONUS) [deprecated]

<!-- imgpipe:hero -->
![USFS Tree Canopy Cover v2021-4 (CONUS and OCONUS) [deprecated] sample image](/img/datasets/cd1e5dd8.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USFS Tree Canopy Cover v2021-4 (CONUS and OCONUS) [deprecated]

## What this dataset is

This product is part of the Tree Canopy Cover (TCC) data suite. It includes modeled TCC, standard error (SE), and 
National Land Cover Database's (NLCD) TCC data for each year. TCC data produced by the the United States Department 
of Agriculture, Forest Service (USFS) are included in the Multi-Resolution Land Characteristics (MRLC) consortium 
that is part of the National Land Cover Database (NLCD) project managed by the United States (US) Geological Survey (USGS).

The Science TCC product and NLCD TCC are remote sensing-based map output produced by the USFS. The objecive of TCC Science 
and NLCD TCC are to develop a consistent approach using the latest technology and advancements in TCC mapping to produce a 
"best available" map of TCC across the Conterminous United States (CONUS) and southeast Alaska, Hawaii and 
Puerto Rico-US Virgin Islands (OCONUS).

Model outputs include Science TCC, Science SE and NLCD TCC. Science TCC and SE include data from 2008 through 2021. 
NLCD TCC include data from 2011 through 2021, with data fully masked in 2008, 2009 and 2010.

*Science TCC is the raw direct model outputs.

*Science SE is the model standard deviation of the predicted values from all regression trees. 
*The NLCD TCC product undergoes further post processing applied to the annual Science TCC images, 
which includes several masking (water and non-tree agriculture), filtering, and minimum-mapping unit (MMU) routines, 
as well as processes that reduce interannual noise and return longer duration trends.

Each image includes a data mask band that has three values representing areas of no data (0), mapped tree canopy cover(1), 
and non-processing area (2). The non-processing areas are pixels in the study area with no cloud or cloud shadow-free data. No data
and non-processing area pixels are masked in TCC and SE images.

Due to CONUS size and wide variety of ecotones, CONUS modeling was broken up into 54 480x480 km tiles. For each tile, 
a unique random forest model was built using 2011 fitted LandTrendr, 2011 CDL, and terrain data. All reference data 
that were part of the 70% available for model calibration that intersected tiles within a 5x5 window around the center 
tile were used to train the random forest model. That model was then applied to the center tile. For OCONUS, one model 
was applied to each study area, and no tiles were used.

Predictor layers for the TCC model include outputs from the LandTrendr and terrain information. These
components are all accessed and processed using Google Earth Engine (Gorelick et al., 2017).

To produce annual composites for LandTrendr, USGS Collection 2 Landsat Tier 1 and Sentinel 2A, 
2B Level-1C top of atmosphere reflectance data were used. The cFmask cloud masking algorithm 
(Foga et al., 2017), which is an implementation of Fmask 2.0 (Zhu and Woodcock, 2012) 
(Landsat-only), cloudScore (Chastain et al., 2019) (Landsat-only), and s2cloudless
(Sentinel-Hub, 2021) (Sentinel 2-only) are used to mask clouds, while TDOM
(Chastain et al., 2019) is used to mask cloud shadows (Landsat and Sentinel
2). For LandTrendr, the annual medoid is then computed to summarize cloud
and cloud shadow-free values from each year into a single composite.

The composite time series is temporally segmented using LandTrendr
(Kennedy et al., 2010; Kennedy et al., 2018; Cohen et al., 2018).

The raw composite values, LandTrendr fitted values, pair-wise differences,
segment duration, change magnitude, and slope, along with elevation, slope, sine of 
aspect, and cosine of aspect from the 10 m USGS 3D. Elevation Program (3DEP) data 
(U.S. Geological Survey, 2019), are used as independent predictor variables in a Random 
Forest (Breiman, 2001) model.

Reference data are collected from USFS Forest Inventory and Analysis (FIA) photo-interpreted 
TCC data, and used to make wall-to wall TCC predictions on a pixel-wise basis.

**Additional Resources**

Please see the [TCC Methods Brief](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/docs/TCC_v2021-4_Methods.pdf)
for more detailed information regarding methods and accuracy assessment, or the
[TCC Geodata Clearinghouse](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/)
for data downloads, metadata, and support documents.

Contact [sm.fs.tcc@usda.gov](mail to:sm.fs.tcc@usda.gov) with any
questions or specific data requests.

* **Breiman, L., 2001.**
Random Forests. In Machine Learning. *Springer*,
45: 5-32
[doi:10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

* **Chastain, R., Housman, I., Goldstein, J., Finco, M., and Tenneson, K., 2019.**
Empirical cross sensor comparison of Sentinel-2A and 2B MSI, Landsat-8 OLI, and Landsat-7 ETM
top of atmosphere spectral characteristics over the conterminous United States. In Remote
Sensing of Environment. *Science Direct*,
221: 274-285
[doi:10.1016/j.rse.2018.11.012](https://doi.org/10.1016/j.rse.2018.11.012)

* **Cohen, W. B., Yang, Z., Healey, S. P., Kennedy, R. E., and Gorelick, N., 2018.**
A LandTrendr multispectral ensemble for forest disturbance detection. In Remote Sensing of
Environment. *Science Direct*,
205: 131-140
[doi:10.1016/j.rse.2017.11.015](https://doi.org/10.1016/j.rse.2017.11.015)

* **Foga, S., Scaramuzza, P.L., Guo, S., Zhu, Z., Dilley, R.D., Beckmann,
T., Schmidt, G.L., Dwyer, J.L., Hughes, M.J., Laue, B., 2017.** Cloud
detection algorithm comparison and validation for operational Landsat data
products. In Remote Sensing of Environment.  *Science Direct*, 194: 379-390
[doi:10.1016/j.rse.2017.03.026](http://doi.org/10.1016/j.rse.2017.03.026)

* **U.S. Geological Survey, 2019.** USGS 3D Elevation Program Digital Elevation 
Model, accessed August 2022 at https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m

* **Kennedy, R. E., Yang, Z., and Cohen, W. B., 2010.**
Detecting trends in forest disturbance and recovery using yearly Landsat time series: 1.
LandTrendr - Temporal segmentation algorithms. In Remote Sensing of Environment.
*Science Direct*,
114(12): 2897-2910
[doi:10.1016/j.rse.2010.07.008](https://doi.org/10.1016/j.rse.2010.07.008)

* **Kennedy, R., Yang, Z., Gorelick, N., Braaten, J., Cavalcante, L., Cohen, W., and Healey, S., 2018.**
Implementation of the LandTrendr Algorithm on Google Earth Engine. In Remote Sensing. *MDPI*,
10(5): 691
[doi:10.3390/rs10050691](https://doi.org/10.3390/rs10050691)

* **Sentinel-Hub, 2021.**
Sentinel 2 Cloud Detector. [Online].
Available at: [https://github.com/sentinel-hub/sentinel2-cloud-detector](https://github.com/sentinel-hub/sentinel2-cloud-detector)

* **Zhu, Z., and Woodcock, C. E., 2012.**. 
Object-based cloud and cloud shadow detection in Landsat imagery. In Remote Sensing of
Environment. *Science Direct*, 
118: 83-94
[doi:10.1016/j.rse.2011.10.028](https://doi.org/10.1016/j.rse.2011.10.028)

## Coverage and time range

- Coverage: Spatial: CONUS and OCONUS; temporal: 2008 to 2021 (annual); resolution: 30 m.
- Time range: 2008-06-01 to 2021-09-30

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Science_Percent_Tree_Canopy_Cover | The raw direct model outputs. Each pixel has a mean predicted tree canopy  cover value for each year. | 30 |  |
| Science_Percent_Tree_Canopy_Cover_Standard_Error | The standard deviation of the predicted values from all regression trees we refer  to as standard error. Each pixel has a standard error for each year. | 30 |  |
| NLCD_Percent_Tree_Canopy_Cover | To produce NLCD tree canopy cover, a post-processing workflow is applied to the direct  model output that identifies and sets non-treed pixel values to zero percent  tree canopy cover. NLCD tree canopy cover data are fully masked in 2008, 2009 and 2010. | 30 |  |
| data_mask | Three values representing areas of no data, mapped tree canopy cover, and non-processing area.  The non-processing area is where pixels within the study area have no cloud or cloud shadow-free  data available to produce an output. | 30 |  |

## What you can use it for

- Tree canopy cover mapping and change analysis.
- TCC and uncertainty for forest monitoring.
- Assess long-term forest canopy trends.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2021_REL/TCC/v2021-4`
- Providers: USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4

## License and citation

- License: proprietary
- Keywords: forest, forest-biomass, gtac, landsat-derived, redcastle-resources, usda, usfs, usgs
- Citation: USDA Forest Service. 2023. USFS Tree Canopy Cover v2021.4
(Conterminous United States and Southeastern Alaska).
Salt Lake City, Utah.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: Science_Percent_Tree_Canopy_Cover = %; Science_Percent_Tree_Canopy_Cover_Standard_Error = %; NLCD_Percent_Tree_Canopy_Cover = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -135.286 to -56.4463, latitude 20.3838 to 52.4594. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2008-06-01 to 2021-09-30. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: tccViz (bands Science_Percent_Tree_Canopy_Cover; stretch 0 – 100; palette 14 colors); seViz (bands Science_Percent_Tree_Canopy_Cover_Standard_Error; stretch 0 – 4000; palette 000000, FFFFFF); nlcdViz (bands NLCD_Percent_Tree_Canopy_Cover; stretch 0 – 100; palette 14 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service. 2023. USFS Tree Canopy Cover v2021.4 (Conterminous United States and Southeastern Alaska). Salt Lake City, Utah. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = v2021-4; latest-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6; successor-version: USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
