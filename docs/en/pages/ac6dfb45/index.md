---
title: "USFS TreeMap v2022 [deprecated]"
date: 2026-11-03 12:00:00
---

# USFS TreeMap v2022 [deprecated]

<!-- imgpipe:hero -->
![USFS TreeMap v2022 [deprecated] sample image](/img/datasets/ac6dfb45.jpg)

*Sample image from the Google Earth Engine data catalog (USFS/GTAC/TreeMap/v2022); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USFS TreeMap v2022 [deprecated]

## What this dataset is

This product is part of the TreeMap data suite. It provides detailed spatial
information on forest characteristics including number of live and dead trees,
biomass, and carbon across the entire forested extent of the United States in
2022.

TreeMap v2022 contains 22-band 30 x 30m resolution gridded map images per study
area, of the forests of the United States circa 2022, with each band
representing an attribute derived from select Forest Inventory Analysis (FIA)
data (and one band representing the TreeMap ID). Examples of attributes include
forest type, canopy cover percent, live tree stocking, live/dead tree biomass,
and carbon in live/dead trees.

TreeMap products are the output of a random forest machine learning algorithm
that assigns the most similar FIA plot to each pixel of gridded LANDFIRE input
data. The objective is to combine the complimentary strengths of
detailed-but-spatially-sparse FIA data with less-detailed-but-spatially-
comprehensive LANDFIRE data to produce better estimations of forest
characteristics at a variety of scales. TreeMap is being used in both the
private and public sectors for projects including fuel treatment planning,
snag hazard mapping, and estimation of terrestrial carbon resources.

TreeMap is distinct from other imputed forest vegetation products in that it
provides an FIA plot identifier to each pixel whereas other datasets provide
forest characteristics such as live basal area (e.g., Ohmann and Gregory 2002;
Pierce Jr et al. 2009; Wilson, Lister, and Riemann 2012). The FIA plot
identifier can be linked to the hundreds of variables and attributes recorded
for each tree and plot in the FIA DataMart, FIA's public repository of plot
information (Forest Inventory Analysis 2022a).

The TreeMap 2022 CONUS dataset featured here updates the TreeMap 2016 dataset
to landscape conditions circa 2022 and updates the methods by: 1) using a
different suite of climate variables in the imputation and 2) improving species
composition assignments to prevent plots being imputed to areas where their
existing vegetation type was not present, an issue which affected a small number
of pixels in previous TreeMap versions.

TreeMap v2022 was produced using the methods described in
[Riley et al. (2022)](https://research.fs.usda.gov/treesearch/65597)
but differ from TreeMap v2016 in that: 1) the climatic variables were obtained
from DayMet and included precipitation, shortwave radiation, soil water
equivalent, maximum temperature, minimum temperature, vapor pressure, and vapor
pressure deficit; and 2) plots available for imputation in each LANDFIRE zone
were limited to those plots with a tree species that were present either in the
plots found within the LANDFIRE zone, or in the zones immediately bordering it,
according to the FIA plots located within the zone. This reduced not only plots
with Existing Vegetation Type not present in the zone but also plots with trees
outside of their observed range.

The results showed good correspondence between the target LANDFIRE data and the
imputed plot data, with an overall within-class agreement of 94.3% for forest
cover, 99.0% for forest height, 95.6% for vegetation group, and 95.5% for
disturbance code. Of 69,800 single-condition FIA plots available to Random
Forest, 64,745 of these (92.7%) were utilized in the imputation to 2,687,805,994
forested pixels.

**Additional Resources**

* Please see the [TreeMap 2016 Publication](https://www.fs.usda.gov/research/treesearch/65597)
  for more detailed information regarding methods and accuracy assessment.

* The [TreeMap Data Explorer](https://apps.fs.usda.gov/lcms-viewer/treemap.html)
  is a web-based application that provides users the ability to view and
  download TreeMap attribute data.

* Visit the [TreeMap Research Data Archive](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0031)
  for the full dataset download, metadata, and support documents.

* Visit the [TreeMap Raster Data Gateway](https://data.fs.usda.gov/geodata/rastergateway/treemap/)
  for TreeMap attribute data downloads, metadata, and support documents.

* See the [FIA Database Manual version 9.3](https://research.fs.usda.gov/understory/forest-inventory-and-analysis-database-user-guide-nfi)
  for more detailed information on the attributes included in TreeMap 2020.

* The [Treemap 2016 vintage](https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2016)
  contains landscape conditions of the forests of the United States circa 2016.

* The [Treemap 2020 vintage](https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2020)
  contains landscape conditions of the forests of the United States circa 2020.

Contact [sm.fs.treemaphelp@usda.gov] with any
questions or specific data requests.

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2022; resolution: 30 m.
- Time range: 2022-01-01 to 2023-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| ALSTK | All-Live-Tree Stocking. The sum of stocking percent values of all live trees on the condition. | 30 |  |
| BALIVE | Live Tree Basal Area. Basal area in square feet per acre of all live trees ≥1.0 inch d.b.h./d.r.c. sampled in the condition. | 30 |  |
| CANOPYPCT | Live Canopy Cover. Derived from the Forest Vegetation Simulator. | 30 |  |
| CARBON_D | Carbon, Standing Dead. Calculated via the following FIA query: Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| CARBON_DWN | Carbon, Down Dead. Carbon (tons per acre) of woody material >3 inches in diameter on the ground, and stumps and their roots >3 inches in diameter. Estimated from models based on geographic area, forest type, and live tree carbon density (Smith and Heath 2008). | 30 |  |
| CARBON_L | Carbon, Live Above Ground. Calculated via the following FIA query: Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| DRYBIO_D | Dry Standing Dead Tree Biomass, Above Ground. Calculated via the following FIA query: Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| DRYBIO_L | Dry Live Tree Biomass, Above Ground. Calculated via the following FIA query: Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| FLDSZCD | Field Stand-Size Class Code - Field-assigned classification of the predominant (based on stocking) diameter class of live trees within the condition. | 30 |  |
| FLDTYPCD | Field Forest Type Code - A code indicating the forest type, assigned by the field crew, based on the tree species or species groups forming a plurality of all live stocking. The field crew assesses the forest type based on the acre of forest land around the plot, in addition to the species sampled on the condition. | 30 |  |
| FORTYPCD | Algorithm Forest Type Code - This is the forest type used for reporting purposes. It is primarily derived using a computer algorithm, except when less than 25 percent of the plot samples a particular forest condition or in a few other cases. | 30 |  |
| GSSTK | Growing-Stock Stocking. The sum of stocking percent values of all growing-stock trees on the condition. | 30 |  |
| QMD | Stand Quadratic Mean Diameter. The quadratic mean diameter, or the diameter of the tree of average basal area, on the condition. Based on live trees ≥1.0 inch d.b.h./d.r.c. | 30 |  |
| SDIsum | Sum of Stand Density Index. Stand density index (SDI). A relative measure of stand density for live trees (greater than or equal to 1.0 inch d.b.h./d.r.c.) on the condition, expressed as a sum of the maximum stand density index (SDI). | 30 |  |
| STANDHT | Height of dominant trees. Derived from the Forest Vegetation Simulator. | 30 |  |
| STDSZCD | Algorithm Stand-Size Class Code - A classification of the predominant (based on stocking) diameter class of live trees within the condition assigned using an algorithm. | 30 |  |
| TPA_DEAD | Dead Trees Per Acre. Number of dead standing trees per acre (DIA >= 5”). Calculated via the following FIA query: Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| TPA_LIVE | Live Trees Per Acre. Number of live trees per acre (DIA > 1"). Calculated via the following FIA query: Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1) AND ((TREE.DIA)>=1)) | 30 |  |
| TM_ID | Raw TreeMap identifier dataset values. This dataset is useful to see spatial groupings of individual modeled plot values. | 30 |  |
| VOLBFNET_L | Volume, Live (log rule: Int’l ¼ inch). Calculated via the following FIA query: Sum VOLBFNET * TPA_UNADJ WHERE (((TREE.TREECLCD)=2) AND ((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| VOLCFNET_D | Volume, Standing Dead. Calculated via the following FIA query: Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| VOLCFNET_L | Volume, Live. Calculated via the following FIA query: Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |

## What you can use it for

- Spatial estimation of forest biomass and carbon stocks.
- Forest attributes for fuel-treatment planning and snag hazard mapping.
- Scale plot-level forest inventory data to landscapes.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USFS/GTAC/TreeMap/v2022');
```

- Earth Engine ID: `USFS/GTAC/TreeMap/v2022`
- Providers: USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_TreeMap_v2022

## License and citation

- License: proprietary
- Keywords: aboveground, biomass, carbon, climate-change, conus, forest, forest-biomass, forest-inventory-and-analysis, forest-type, fsic-go, gtac, landcover, landfire, redcastle-resources, tree-cover, us, usda, usfs, vegetation
- Citation: Houtman, R. M., L. S. T. Leatherman, S. N. Zimmer, I. W. Housman, A. Shrestha,
J. D. Shaw, K. L. Riley:  2025. TreeMap 2022 CONUS: A tree-level model of the
forests of the conterminous United States circa 2022. Fort Collins,
CO: Forest Service Research Data Archive.
[doi:10.2737/RDS-2025-0032](https://doi.org/10.2737/RDS-2025-0032)



> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: %: ALSTK, CANOPYPCT, GSSTK; ft^2/acre: BALIVE; tons/acre: CARBON_D, CARBON_DWN, CARBON_L, DRYBIO_D, DRYBIO_L; in: QMD; Dimensionless: SDIsum, TM_ID; ft: STANDHT; count/acre: TPA_DEAD, TPA_LIVE; sawlog-board-ft/acre: VOLBFNET_L; ft^3/acre: VOLCFNET_D, VOLCFNET_L. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -128.977 to -65.2545, latitude 22.7686 to 51.6497. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2022-01-01 to 2023-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: ALSTK_Viz (bands ALSTK; stretch 0 – 100; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); BALIVE_Viz (bands BALIVE; stretch 24 – 217; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); CANOPYPCT_Viz (bands CANOPYPCT; stretch 0 – 100; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); CARBON_D_Viz (bands CARBON_D; stretch 0 – 9; palette ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01); CARBON_DWN_Viz (bands CARBON_DWN; stretch 0 – 7; palette ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01); CARBON_L_Viz (bands CARBON_L; stretch 2 – 59; palette 1a1a01, 422818, 73382f, a54742, d2624d, e48751, eca855, f4cc68, fbec9a, ffffcc); DRYBIO_D_Viz (bands DRYBIO_D; stretch 0 – 10; palette ffffcc, fbec9a, f4cc68, eca855, e48751, d2624d, a54742, 73382f, 422818, 1a1a01); DRYBIO_L_Viz (bands DRYBIO_L; stretch 4 – 118; palette 1a1a01, 422818, 73382f, a54742, d2624d, e48751, eca855, f4cc68, fbec9a, ffffcc); GSSTK_Viz (bands GSSTK; stretch 0 – 100; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); QMD_Viz (bands QMD; stretch 2 – 25; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); SDIsum_Viz (bands SDIsum; stretch 30 – 460; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); STANDHT_Viz (bands STANDHT; stretch 23 – 194; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); TPA_DEAD_Viz (bands TPA_DEAD; stretch 38 – 126; palette 00404d, 134b42, 265737, 3a652a, 52741c, 71870b, 969206, c5ae32, e7cd68, ffe599); TPA_LIVE_Viz (bands TPA_LIVE; stretch 252 – 1666; palette ffe599, e7cd68, c5ae32, 969206, 71870b, 52741c, 3a652a, 265737, 134b42, 00404d); VOLBFNET_L_Viz (bands VOLBFNET_L; stretch 441 – 36522; palette ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3); VOLCFNET_D_Viz (bands VOLCFNET_D; stretch 5 – 1326; palette ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3); VOLCFNET_L_Viz (bands VOLCFNET_L; stretch 137 – 5790; palette ffff66, c4ea67, 98cb6d, 7bae74, 60927b, 497b85, 396b94, 2e599f, 2446a9, 1a33b3). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the appropriate citation: Houtman, R. M., L. S. T. Leatherman, S. N. Zimmer, I. W. Housman, A. Shrestha, J. D. Shaw, K. L. Riley: 2025. TreeMap 2022 CONUS: A tree-level model of the forests of the conterminous United States circa 2022. Fort Collins, CO: Forest Service Research Data Archive. [doi:10.2737/RDS-2025-0032](https://doi.org/10.2737/RDS-2025-0032) See [TreeMap Research Data Archive](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0032) for additional information. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = v2022; latest-version: projects_gtac-data-publish_assets_TreeMap_Product_Version_2023-1; predecessor-version: USFS_GTAC_TreeMap_v2020; successor-version: projects_gtac-data-publish_assets_TreeMap_Product_Version_2023-1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USFS/USFS_GTAC_TreeMap_v2022.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [USFS Landscape Change Monitoring System  v2024-10 (CONUS and OCONUS) [deprecated]](/pages/fde64ac6/)
- [USFS Landscape Change Monitoring System v2020.5 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/b89ba2b0/)
- [USFS Landscape Change Monitoring System v2020.6 (Puerto Rico - US Virgin Islands only) [deprecated]](/pages/92ac8d46/)
- [USFS Landscape Change Monitoring System v2021.7 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/ff17e0cf/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
