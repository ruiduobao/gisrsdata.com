---
title: "WorldPop Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]"
date: 2026-11-03 12:00:00
---

# WorldPop Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]

<!-- imgpipe:hero -->
![WorldPop Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated] sample image](/img/datasets/91a8ea86.jpg)

*Sample image from the Google Earth Engine data catalog (WorldPop/POP); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WorldPop Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]

## What this dataset is

High-resolution, contemporary data on human population distributions are
a prerequisite for the accurate measurement of the impacts of population
growth, for monitoring changes, and for planning interventions. The WorldPop
project aims to meet these needs through the provision of detailed and open
access population distribution datasets built using transparent and
peer-reviewed approaches.

Full details on the methods and datasets used in constructing the data,
along with open access publications, are provided on the [WorldPop
website](https://www.worldpop.org/). In brief, recent census-based
population counts matched to their associated administrative units are
disaggregated to &asymp;100x100m grid cells through machine learning
approaches that exploit the relationships between population densities and a
range of geospatial covariate layers. The datasets depict estimated number
of people residing in each grid cell in 2010, 2015, and other years.

Further WorldPop gridded datasets on population age structures,
poverty, urban growth, and population dynamics are freely available on
the WorldPop website. WorldPop represents a collaboration between
researchers at the University of Southampton, Universite Libre de
Bruxelles, and University of Louisville. The project is principally
funded by the Bill and Melinda Gates Foundation.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2010 to 2015; resolution: 92.77 m.
- Time range: 2010-01-01 to 2016-01-01

## Resolution and specifications

- Spatial resolution: about 92.77 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| population | Estimated number of people residing in each grid cell | 92.77 |  |

## What you can use it for

- High-resolution population distribution mapping.
- Population data for disaster-risk and public-health planning.
- Analyse population age/sex structures.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WorldPop/POP');
```

- Earth Engine ID: `WorldPop/POP`
- Providers: WorldPop, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WorldPop_POP

## License and citation

- License: CC-BY-4.0
- Keywords: demography, population, worldpop
- Citation: Please cite the WorldPop website as the source: [www.worldpop.org]
(www.worldpop.org).

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -59.94 to 54.08. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2010-01-01 to 2016-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 92.77 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Population (bands population; stretch 0 – 50; palette 24126c, 1fff4f, d4ff50). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided. [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 0.0; latest-version: WorldPop_GP_100m_R2025A_v1_pop; successor-version: WorldPop_GP_100m_pop. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WorldPop (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_POP.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)
- [LandScan High Definition Data for Ukraine, January 2022](/en/pages/c7a57ce4/)
- [TIGER: 2020 Tabulation (Census) Block ](/en/pages/17e8e957/)
- [TIGER: US Census 5-digit ZIP Code Tabulation Areas 2020](/en/pages/c4396997/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
