---
title: "Land Cover of North America at 30 meters, 2020"
date: 2026-11-03 12:00:00
---

# Land Cover of North America at 30 meters, 2020

<!-- imgpipe:hero -->
![Land Cover of North America at 30 meters, 2020 sample image](/img/datasets/b25aaa54.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/NLCD_RELEASES/2020_REL/NALCMS); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Land Cover of North America at 30 meters, 2020

## What this dataset is

The 2020 North American Land Cover 30-meter dataset was produced as part of
the North American Land Change Monitoring System (NALCMS), a trilateral
effort between Natural Resources Canada, the United States Geological
Survey, and three Mexican organizations including the National Institute of
Statistics and Geography (Instituto Nacional de Estad&iacute;stica y
Geograf&iacute;a), National Commission for the Knowledge and Use of the
Biodiversity (Comisi&oacute;n Nacional Para el Conocimiento y Uso de la
Biodiversidad), and the National Forestry Commission of Mexico
(Comisi&oacute;n Nacional Forestal).  The collaboration is facilitated by
the Commission for Environmental Cooperation, an international organization
created by the Canada, Mexico, and United States governments under the North
American Agreement on Environmental Cooperation to promote environmental
collaboration between the three countries.

The general objective of NALCMS is to devise, through collective effort, a
harmonized multi-scale land cover monitoring approach which ensures high
accuracy and consistency in monitoring land cover changes at the North
American scale and which meets each country's specific requirements.

This 30-meter dataset of North American Land Cover reflects land cover
information for 2020 from Mexico and Canada, 2019 over the conterminous
United States and 2021 over Alaska.  Each country developed its own
classification method to identify Land Cover classes and then provided an
input layer to produce a continental Land Cover map across North America.
Canada, Mexico, and the United States developed their own 30-meter land
cover products; see specific sections on data generation below.

The main inputs for image classification were 30-meter Landsat 8 Collection
2 Level 1 data in the three countries (Canada, the United States and
Mexico). Image selection processes and reduction to specific spectral bands
varied among the countries due to study-site-specific requirements.  While
Canada selected most images from the year 2020 with a few from 2019 and
2021, the Conterminous United States employed mainly images from 2019, while
Alaska land cover maps are mainly based on the use of images from 2021. The
land cover map for Mexico was based on land cover change detection between
2015 and 2020 Mexico Landsat 8 mosaics.

In order to generate a seamless and consistent land cover map of North
America, national maps were generated for Canada by the CCRS; for Mexico by
CONABIO, INEGI, and CONAFOR; and for the United States by the USGS. Each
country chose their own approaches, ancillary data, and land cover mapping
methodologies to create national datasets. This North America dataset was
produced by combining the national land cover datasets.  The integration of
the three national products merged four Land Cover map sections, Alaska,
Canada, the conterminous United States and Mexico.

See also:

* Natural Resources Canada has North American Land Cover information
  available online at
  [https://open.canada.ca/data/en/dataset/ee1580ab-a23d-4f86-a09b-79763677eb47](
  https://open.canada.ca/data/en/dataset/ee1580ab-a23d-4f86-a09b-79763677eb47)

* The National Commission for the Knowledge and Use of Biodiversity has
  North American Land Cover information available online at
  [https://www.biodiversidad.gob.mx/monitoreo/cobertura-suelo](
    https://www.biodiversidad.gob.mx/monitoreo/cobertura-suelo)

* The U.S. Geological Survey has North American Land Cover information
  available online at [www.mrlc.gov](https://www.mrlc.gov)

## Coverage and time range

- Coverage: Spatial: North America; temporal: 2019 to 2021 (nominal 2020); resolution: 30 m.
- Time range: 2019-01-01 to 2021-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| landcover | Land cover classification grid cell value. Values are categorized into the following. [Product Legend](   https://www.mrlc.gov/sites/default/files/inline-images/2005_nalcms_large_0.jpg). The classes in the 2020 product legend are given below. | 30 |  |

## What you can use it for

- US land-cover change analysis.
- Land-cover data for urban planning and ecological assessment.
- Analyse impervious-surface and tree-canopy change.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/NLCD_RELEASES/2020_REL/NALCMS');
```

- Earth Engine ID: `USGS/NLCD_RELEASES/2020_REL/NALCMS`
- Providers: The Commission for Environmental Cooperation (CEC), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2020_REL_NALCMS

## License and citation

- License: CC0-1.0
- Keywords: landcover, landsat, landuse-landcover, nlcd, reflectance
- Citation: North American Land Change Monitoring System download webpage.
[www.cec.org/north-american-land-change-monitoring-system](
  http://www.cec.org/north-american-land-change-monitoring-system/)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -175 to -50, latitude 14 to 84. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2019-01-01 to 2021-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: NALCMS Land Cover (bands landcover; stretch 0 – 100; palette 101 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC0-1.0](https://spdx.org/licenses/CC0-1.0.html) This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights [https://creativecommons.org/publicdomain/mark/1.0/]( https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: The Commission for Environmental Cooperation (CEC) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2020_REL_NALCMS.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
