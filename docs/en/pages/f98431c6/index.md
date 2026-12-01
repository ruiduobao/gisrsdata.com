---
title: "WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square"
date: 2026-11-03 12:00:00
---

# WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square

<!-- imgpipe:hero -->
![WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square sample image](/img/datasets/f98431c6.jpg)

*Sample image from the Google Earth Engine data catalog (WorldPop/GP/100m/pop_age_sex_cons_unadj); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square

## What this dataset is

Global high-resolution, contemporary data on human population distributions are
a prerequisite for the accurate measurement of the impacts of population
growth, for monitoring changes, and for planning interventions. The WorldPop
project aims to meet these needs through the provision of detailed and open
access population distribution datasets built using transparent and
peer-reviewed approaches.

Full details on the methods and datasets used in constructing the
data, along with open access publications, are provided on the
[WorldPop website](https://www.worldpop.org/). In brief, recent census-based
population counts matched to their associated administrative units are
disaggregated to ~100x100m grid cells through machine learning approaches
that exploit the relationships between population densities and a range of
geospatial covariate layers. The mapping approach
is Random Forest-based dasymetric redistribution.

This dataset contains top-down constrained breakdown of
estimated population by age and gender groups. Currently only 2020 data
are present.

Top-down constrained age/sex structure estimate datasets for individual
countries for 2020 at 100m spatial resolution with country totals adjusted to
match the corresponding official United Nations population estimates that have
been prepared by the Population Division of the Department of Economic and
Social Affairs of the United Nations Secretariat
([2019 Revision of World Population Prospects](https://population.un.org/wpp/Download/Files/1_Indicators%20(Standard)/EXCEL_FILES/1_Population/WPP2019_POP_F01_1_TOTAL_POPULATION_BOTH_SEXES.xlsx)).

[See explanation of constrained vs unconstrained datasets](https://www.worldpop.org/methods/top_down_constrained_vs_unconstrained).

Further WorldPop gridded datasets on population age structures,
poverty, urban growth, and population dynamics are freely available on
the WorldPop website. WorldPop represents a collaboration between
researchers at the University of Southampton, Universite Libre de
Bruxelles, and University of Louisville. The project is principally funded by
the Bill and Melinda Gates Foundation.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2020; resolution: 92.77 m.
- Time range: 2020-01-01 to 2021-01-01

## Resolution and specifications

- Spatial resolution: about 92.77 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| population | Estimated number of people residing in each grid cell | 92.77 |  |
| M_0 | Estimated number of men between 0 and 1 years old residing in each grid cell | 92.77 |  |
| M_1 | Estimated number of men between 1 and 4 years old residing in each grid cell | 92.77 |  |
| M_5 | Estimated number of men between 5 and 9 years old residing in each grid cell | 92.77 |  |
| M_10 | Estimated number of men between 10 and 14 years old residing in each grid cell | 92.77 |  |
| M_15 | Estimated number of men between 15 and 19 years old residing in each grid cell | 92.77 |  |
| M_20 | Estimated number of men between 20 and 24 years old residing in each grid cell | 92.77 |  |
| M_25 | Estimated number of men between 25 and 29 years old residing in each grid cell | 92.77 |  |
| M_30 | Estimated number of men between 30 and 34 years old residing in each grid cell | 92.77 |  |
| M_35 | Estimated number of men between 35 and 39 years old residing in each grid cell | 92.77 |  |
| M_40 | Estimated number of men between 40 and 44 years old residing in each grid cell | 92.77 |  |
| M_45 | Estimated number of men between 45 and 49 years old residing in each grid cell | 92.77 |  |
| M_50 | Estimated number of men between 50 and 54 years old residing in each grid cell | 92.77 |  |
| M_55 | Estimated number of men between 55 and 59 years old residing in each grid cell | 92.77 |  |
| M_60 | Estimated number of men between 60 and 64 years old residing in each grid cell | 92.77 |  |
| M_65 | Estimated number of men between 65 and 69 years old residing in each grid cell | 92.77 |  |
| M_70 | Estimated number of men between 70 and 74 years old residing in each grid cell | 92.77 |  |
| M_75 | Estimated number of men between 75 and 79 years old residing in each grid cell | 92.77 |  |
| M_80 | Estimated number of men 80 years old or above residing in each grid cell | 92.77 |  |
| F_0 | Estimated number of women between 0 and 1 years old residing in each grid cell | 92.77 |  |
| F_1 | Estimated number of women between 1 and 4 years old residing in each grid cell | 92.77 |  |
| F_5 | Estimated number of women between 5 and 9 years old residing in each grid cell | 92.77 |  |
| F_10 | Estimated number of women between 10 and 14 years old residing in each grid cell | 92.77 |  |
| F_15 | Estimated number of women between 15 and 19 years old residing in each grid cell | 92.77 |  |
| F_20 | Estimated number of women between 20 and 24 years old residing in each grid cell | 92.77 |  |
| F_25 | Estimated number of women between 25 and 29 years old residing in each grid cell | 92.77 |  |
| F_30 | Estimated number of women between 30 and 34 years old residing in each grid cell | 92.77 |  |
| F_35 | Estimated number of women between 35 and 39 years old residing in each grid cell | 92.77 |  |
| F_40 | Estimated number of women between 40 and 44 years old residing in each grid cell | 92.77 |  |
| F_45 | Estimated number of women between 45 and 49 years old residing in each grid cell | 92.77 |  |
| F_50 | Estimated number of women between 50 and 54 years old residing in each grid cell | 92.77 |  |
| F_55 | Estimated number of women between 55 and 59 years old residing in each grid cell | 92.77 |  |
| F_60 | Estimated number of women between 60 and 64 years old residing in each grid cell | 92.77 |  |
| F_65 | Estimated number of women between 65 and 69 years old residing in each grid cell | 92.77 |  |
| F_70 | Estimated number of women between 70 and 74 years old residing in each grid cell | 92.77 |  |
| F_75 | Estimated number of women between 75 and 79 years old residing in each grid cell | 92.77 |  |
| F_80 | Estimated number of women 80 years old or above residing in each grid cell | 92.77 |  |

## What you can use it for

- High-resolution population distribution mapping.
- Population data for disaster-risk and public-health planning.
- Analyse population age/sex structures.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WorldPop/GP/100m/pop_age_sex_cons_unadj');
```

- Earth Engine ID: `WorldPop/GP/100m/pop_age_sex_cons_unadj`
- Providers: WorldPop, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop_age_sex_cons_unadj

## License and citation

- License: CC-BY-4.0
- Keywords: demography, population, worldpop
- Citation: Please cite the WorldPop website as the source: [www.worldpop.org]
(https://www.worldpop.org).

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2020-01-01 to 2021-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 92.77 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Population (bands population; stretch 0 – 50; palette 24126c, 1fff4f, d4ff50). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WorldPop (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_GP_100m_pop_age_sex_cons_unadj.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WorldPop Global Project Population Data (R2025A): Estimated Residential Population per 100x100m Grid Square](/pages/093b5f8e/)
- [WorldPop Global Project Population Data: Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/0b732317/)
- [WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]](/pages/282d6af9/)
- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
