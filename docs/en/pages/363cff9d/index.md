---
title: "WDKBA: World Database of Key Biodiversity Areas (KBAs) - March 2026"
date: 2026-11-03 12:00:00
---

# WDKBA: World Database of Key Biodiversity Areas (KBAs) - March 2026

<!-- imgpipe:hero -->
![WDKBA: World Database of Key Biodiversity Areas (KBAs) - March 2026 sample image](/img/datasets/363cff9d.jpg)

*Sample image from the Google Earth Engine data catalog (projects/ee-kbas-in-gee/assets/current); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WDKBA: World Database of Key Biodiversity Areas (KBAs) - March 2026

## What this dataset is

**If you are interested in accessing the KBA dataset please complete the
[KBA data request form](https://www.keybiodiversityareas.org/request-gis-data)
which will allow access directly in GEE once approved.**

Key Biodiversity Areas (KBAs) are 'sites contributing
significantly to the global persistence of biodiversity’,
in terrestrial, freshwater and marine ecosystems. Sites
can be identified as KBAs if they meet at least one of
the KBA criteria set out in the KBA Standard (IUCN, 2016) for threatened or geographically
restricted species or ecosystems, ecological integrity, biological processes, or
irreplaceability. Both tabular and spatial data for KBAs are
managed in the World Database of Key Biodiversity Areas (WDKBA).

The identification of KBAs draws upon the efforts of huge networks
of local experts and relies on locally collected data. The process
to reassess existing or identify new KBAs, is highly inclusive,
consultative and nationally driven. Anyone with appropriate data may
propose a site as a KBA, although consultation with relevant stakeholders
at the local and national level is required when identifying the site and
needs to be documented in the proposal. KBAs can be identified by a KBA
National Coordination Group (KBA NCG) if this has been established in a
country or by an individual or small group of proposers. Further information
about KBAs can be found on the [KBA website](https://www.keybiodiversityareas.org/).

**Data Sources.** Sites of importance for biodiversity that had been identified using other
pre-existing criteria formed the basis of the KBA dataset prior to the
launch of the KBA Standard in 2016. These were principally the Important
Bird and Biodiversity Areas (IBAs) identified by BirdLife International,
plus Alliance for Zero Extinction (AZE) sites and KBAs covering multiple
taxonomic groups in freshwater, marine and terrestrial systems under previously
published criteria. Since 2016, many of these sites have been reassessed
against the Global Standard.
Currently, the global KBA network consists of >16,500 sites and these are classified
as Global (those meeting Global KBA criteria), Regional (those not meeting Global KBA
criteria but continuing	to meet other pre-existing criteria) or Global/ Regional to
be determined (those legacy sites with insufficient information to demonstrate whether
they meet Global KBA criteria). Further details about the current KBA dataset are published
on the KBA website.

**Asset Naming Conventions.** An updated version of the WDKBA is currently
released every six months. The most recent version is permanently available
as projects/ee-kbas-in-gee/assets/current. Previous versions, starting from
March 2025, are available in the format projects/ee-kbas-in-gee/assets/YYYYMM.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2016 to 2026; type: vector/table.
- Time range: 2016-01-01 to 2026-03-01

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| AzeStatus | STRING | Whether or not the KBA is an Alliance for Zero Extinction (AZE) site (confirmed or ""). |
| Country | STRING | Name of country/territory containing the KBA. |
| IbaStatus | STRING | The Important Bird and Biodiversity Area (IBA) status of the KBA, taking one of the following values: candidate, confirmed, de-listed, does not qualify, superseded or "". |
| IntName | STRING | Name of KBA to be used internationally, typically in English. |
| ISO3 | STRING | ISO3 code of country/territory containing the KBA. |
| KbaClass | STRING | The classification of KBAs as one of the following:  * Global — KBAs that meet KBA criteria. * Regional - KBAs identified prior to the KBA Standard that meet other pre-existing criteria. * Global/Regional TBD - KBAs identified prior to the KBA Standard using pre-existing criteria but with insufficient evidence to show whether they continue to meet criteria. Sites in this group are prioritised for reassessment. |
| KbaStatus | STRING | Current state of the KBA's assessment, this field equals confirmed for all published sites |
| LastUpdate | STRING | Year in which the underlying KBA data was last updated. |
| LegacyKba | STRING | Whether the KBA was identified using KBA criteria from before the publication of the [KBA standard](https://www.keybiodiversityareas.org/working-with-kbas/proposing-updating/criteria). |
| NatName | STRING | Name of KBA used nationally, typically in the language of its country. |
| Region | STRING | Name of region containing the KBA. |
| SitAreaKM2 | DOUBLE | Calculated site area in KM2. |
| SitLat | DOUBLE | Latitude coordinate of centroid. |
| SitLong | DOUBLE | Longitude coordinate of centroid. |
| SitRecID | DOUBLE | Unique identifier for a KBA. |
| Source | STRING | Origin of the spatial data. |

## What you can use it for

- Key Biodiversity Area identification and conservation planning.
- Assess protected-area coverage gaps.
- Site data for biodiversity policy.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('projects/ee-kbas-in-gee/assets/current');
```

- Earth Engine ID: `projects/ee-kbas-in-gee/assets/current`
- Providers: KBA Partnership, BirdLife International, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_ee-kbas-in-gee_assets_current

## License and citation

- License: proprietary
- Keywords: biodiversity, boundaries, ecosystems, global, iucn, management, oceans, table
- Citation: BirdLife International (year). Digital boundaries of Key Biodiversity
Areas from the World Database of Key Biodiversity Areas. Developed by
the KBA Partnership: BirdLife International, International Union for
the Conservation of Nature, American Bird Conservancy, Amphibian Survival
Alliance, Conservation International, Critical Ecosystem Partnership Fund,
Global Environment Facility, Re:Wild, NatureServe, Rainforest Trust, Royal
Society for the Protection of Birds, Wildlife Conservation Society and World
Wildlife Fund. [insert month/year of version used].  Available at http://www.keybiodiversityareas.org/kba-data/request.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ECMWF Near-Realtime IFS Wave Forecasts](/en/pages/2f7bc360/)
- [ECMWF Near-Realtime IFS Wave (Short-Cutoff) Forecasts](/en/pages/423330ad/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V1)](/en/pages/9e90afdc/)
- [GCOM-C/SGLI L3 Chlorophyll-a Concentration (V2)](/en/pages/834e6e14/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
