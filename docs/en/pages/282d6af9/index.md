---
title: "WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]"
date: 2026-11-03 12:00:00
---

# WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]

<!-- imgpipe:hero -->
![WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated] sample image](/img/datasets/282d6af9.jpg)

*Sample image from the Google Earth Engine data catalog (WorldPop/GP/100m/pop); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]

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

This dataset depict estimated number of people
residing in each grid cell in 2010, 2015, and other years.

For 2020, the breakdown of population by age and sex is available in
the [WorldPop/GP/100m/pop_age_sex](WorldPop_GP_100m_pop_age_sex)
and [WorldPop/GP/100m/pop_age_sex_cons_unadj](WorldPop_GP_100m_pop_age_sex_cons_unadj)
collections.

Further WorldPop gridded datasets on population age structures,
poverty, urban growth, and population dynamics are freely available on
the WorldPop website. WorldPop represents a collaboration between
researchers at the University of Southampton, Universite Libre de
Bruxelles, and University of Louisville. The project is principally funded by
the Bill and Melinda Gates Foundation.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2000 to 2020; resolution: 92.77 m.
- Time range: 2000-01-01 to 2021-01-01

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
var dataset = ee.ImageCollection('WorldPop/GP/100m/pop');
```

- Earth Engine ID: `WorldPop/GP/100m/pop`
- Providers: WorldPop, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop

## License and citation

- License: CC-BY-4.0
- Keywords: demography, population, worldpop
- Citation: Please cite the WorldPop website as the source: [www.worldpop.org]
(https://www.worldpop.org).

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2000-01-01 to 2021-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 92.77 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Population (bands population; stretch 0 – 50; palette 24126c, 1fff4f, d4ff50). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided. [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = 0.1; latest-version: WorldPop_GP_100m_R2025A_v1_pop; predecessor-version: WorldPop_POP; successor-version: WorldPop_GP_100m_R2025A_v1_pop. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WorldPop (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_GP_100m_pop.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WorldPop Global Project Population Data (R2025A): Estimated Residential Population per 100x100m Grid Square](/pages/093b5f8e/)
- [WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/f98431c6/)
- [WorldPop Global Project Population Data: Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/0b732317/)
- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
