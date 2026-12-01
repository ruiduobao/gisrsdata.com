---
title: "OpenLandMap Soil Water Content at 33kPa (Field Capacity)"
date: 2026-11-03 12:00:00
---

# OpenLandMap Soil Water Content at 33kPa (Field Capacity)

<!-- imgpipe:hero -->
![OpenLandMap Soil Water Content at 33kPa (Field Capacity) sample image](/img/datasets/cf9a4017.jpg)

*Sample image from the Google Earth Engine data catalog (OpenLandMap/SOL/SOL_WATERCONTENT-33KPA_USDA-4B1C_M/v01); © the data provider.*
<!-- /imgpipe:hero -->

Original name: OpenLandMap Soil Water Content at 33kPa (Field Capacity)

## What this dataset is

Soil water content (volumetric %) for 33kPa and 1500kPa suctions
predicted at 6 standard depths (0, 10, 30, 60, 100 and 200 cm) at 250 m resolution

Training points are based on a global compilation of soil profiles:

Data import steps are available [here](https://gitlab.com/openlandmap/compiled-ess-point-data-sets).
Spatial prediction steps are described in detail [here](https://gitlab.com/openlandmap/global-layers/tree/master/soil/soil_water).
Note: these are actually measured and mapped soil content values; no Pedo-Transfer-Functions
have been used (except to fill in the missing NCSS bulk densities). Available
water capacity in mm (derived as a difference between field capacity and wilting
point multiplied by layer thickness) per layer is available [here](https://doi.org/10.5281/zenodo.2629148).
Antarctica is not included.

To access and visualize maps outside of Earth Engine, use [this page](https://opengeohub.org/about-openlandmap).

If you discover a bug, artifact or inconsistency in the LandGIS maps
or if you have a question please use the following channels:

## Coverage and time range

- Coverage: Spatial: global (excluding Antarctica); temporal: 1950 to 2018; resolution: 250 m.
- Time range: 1950-01-01 to 2018-01-01

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b0 | Soil water content at 33kPa (field capacity) at 0 cm depth | 250 |  |
| b10 | Soil water content at 33kPa (field capacity) at 10 cm depth | 250 |  |
| b30 | Soil water content at 33kPa (field capacity) at 30 cm depth | 250 |  |
| b60 | Soil water content at 33kPa (field capacity) at 60 cm depth | 250 |  |
| b100 | Soil water content at 33kPa (field capacity) at 100 cm depth | 250 |  |
| b200 | Soil water content at 33kPa (field capacity) at 200 cm depth | 250 |  |

## What you can use it for

- Serve as base layers for global climate and land-system analysis.
- Provide environmental variables for ecological, hydrological and soil modelling.
- Compare and fuse with other global gridded products.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('OpenLandMap/SOL/SOL_WATERCONTENT-33KPA_USDA-4B1C_M/v01');
```

- Earth Engine ID: `OpenLandMap/SOL/SOL_WATERCONTENT-33KPA_USDA-4B1C_M/v01`
- Providers: EnvirometriX Ltd, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_WATERCONTENT-33KPA_USDA-4B1C_M_v01
* [USDA NCSS](https://ncsslabdatamart.sc.egov.usda.gov/)
* [AfSPDB](https://www.isric.org/projects/africa-soil-profiles-database-afsp)
* [ISRIC WISE](https://data.isric.org/geonetwork/srv/eng/catalog.search#/metadata/a351682c-330a-4995-a5a1-57ad160e621c)
* [EGRPR](http://egrpr.esoil.ru/)
* [SPADE](https://esdac.jrc.ec.europa.eu/content/soil-profile-analytical-database-2)
* [CanNPDB](https://open.canada.ca/data/en/dataset/6457fad6-b6f5-47a3-9bd1-ad14aea4b9e0)
* [UNSODA](https://data.nal.usda.gov/dataset/unsoda-20-unsaturated-soil-hydraulic-database-database-and-program-indirect-methods-estimating-unsaturated-hydraulic-properties)
* [SWIG](https://doi.pangaea.de/10.1594/PANGAEA.885492)
* [HYBRAS](https://www.cprm.gov.br/en/Hydrology/Research-and-Innovation/HYBRAS-4208.html)
* [HydroS](https://doi.org/10.4228/ZALF.2003.273)
*  [Technical issues and questions about the code](https://gitlab.com/openlandmap/global-layers/issues)
*  [General questions and comments](https://disqus.com/home/forums/landgis/)

## License and citation

- License: CC-BY-SA-4.0
- Keywords: envirometrix, opengeohub, openlandmap, soil, watercontent
- Citation: Tomislav Hengl, & Surya Gupta. (2019). Soil water content (volumetric %) for 33kPa and 1500kPa suctions predicted at 6 standard depths (0, 10, 30, 60, 100 and 200 cm) at 250 m resolution (Version v01) [Data set]. Zenodo.
[10.5281/zenodo.2629589](https://doi.org/10.5281/zenodo.2629589)

- DOI: 10.5281/zenodo.2629589

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [OpenLandMap Clay Content](/pages/f45c0586/)
- [OpenLandMap Predicted Hapludalfs Probability](/pages/ef97e31c/)
- [OpenLandMap Sand Content](/pages/9cc6623a/)
- [OpenLandMap Soil Bulk Density](/pages/df36abab/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
