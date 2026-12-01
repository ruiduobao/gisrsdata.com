---
title: "US EPA Ecoregions (Level IV)"
date: 2026-11-03 12:00:00
---

# US EPA Ecoregions (Level IV)

<!-- imgpipe:hero -->
![US EPA Ecoregions (Level IV) sample image](/img/datasets/ac6dd98c.jpg)

*Sample image from the Google Earth Engine data catalog (EPA/Ecoregions/2013/L4); © the data provider.*
<!-- /imgpipe:hero -->

Original name: US EPA Ecoregions (Level IV)

## What this dataset is

The U.S. Environmental Protection Agency (USEPA) provides
the Ecoregions dataset to serve as a spatial framework for the
research, assessment, management, and monitoring of ecosystems
and ecosystem components. Ecoregions denote areas of general
similarity in ecosystems and in the type, quality, and quantity
of environmental resources. These general-purpose regions are
critical for structuring and implementing ecosystem management
strategies across federal agencies, state agencies, and nongovernmental
organizations that are responsible for different types of resources
within the same geographical areas.

The approach used to
compile this map is based on the premise that ecological regions
can be identified through the analysis of patterns of biotic
and abiotic phenomena, including geology, physiography, vegetation,
climate, soils, land use, wildlife, and hydrology. The relative
importance of each characteristic varies from one ecological
region to another.

This dataset includes the USEPA ecoregions
classification scheme, as well as the scheme from the Commission
for Environmental Cooperation (CEC). Ecoregions are hierarchical,
with Level IV being the most detailed and Level I defining the
broadest classifications. Because of this hierarchy, Level III
features retain information from Levels I and II. The CEC divided
all of North America in distinct ecoregions for Levels I, II,
and III, while the USEPA did so only for the United States at
Level III and Level IV. The columns starting with 'us_' belong
to the USEPA scheme, and the columns starting with 'na_' belong
to the CEC scheme. The ingested version of this dataset contains
features for the conterminous United States only (that is, Alaska
and Hawaii are not included). Methods used to define the ecoregions
are explained in Omernik (1995, 2004), Omernik and others (2000),
and Gallant and others (1989).

*Calculated by the data provider.

## Coverage and time range

- Coverage: Conterminous United States
- Time range: 2013-04-16 to 2013-04-17

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| l1_key | STRING | NA Level I Code and Name |
| l2_key | STRING | NA Level II Code and Name |
| l3_key | STRING | US Level III Code and Name |
| na_l1code | STRING | Code for Level I Ecoregion (North America/CEC) |
| na_l1name | STRING | Name for Level I Ecoregion (North America/CEC) |
| na_l2code | STRING | Code for Level II Ecoregion (North America/CEC) |
| na_l2name | STRING | Name for Level II Ecoregion (North America/CEC) |
| na_l3code | STRING | Code for Level III Ecoregion (North America/CEC) |
| na_l3name | STRING | Name for Level III Ecoregion (North America/CEC) |
| shape_area | DOUBLE | Area of the feature's geometry in its original format |
| shape_leng | DOUBLE | Length of the edges in the feature's geometry in its original format |
| us_l3code | STRING | Code for Level III Ecoregion (US/USEPA) |
| us_l3name | STRING | Name for Level III Ecoregion (US/USEPA) |
| l4_key | STRING | US Level IV Code and Name |
| us_l4code | STRING | Code for Level IV Ecoregion (US/USEPA) |
| us_l4name | STRING | Name for Level IV Ecoregion (US/USEPA) |

## What you can use it for

- Spatial framework for ecosystem assessment and management
- Summarizing environmental resources by ecoregion
- Biodiversity and land management studies

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('EPA/Ecoregions/2013/L4');
```

- Earth Engine ID: `EPA/Ecoregions/2013/L4`
- Providers: United States Environmental Protection Agency, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/EPA_Ecoregions_2013_L4

## License and citation

- License: proprietary
- Keywords: ecoregions, ecosystems, epa, table
- Citation: Commission for Environmental Cooperation. 1997. Ecological regions
of North America: toward a common perspective. Commission for Environmental
Cooperation, Montreal, Quebec, Canada. 71p. Map (scale 1:12,500,000).
Revised 2006.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [US EPA Ecoregions (Level III)](/pages/3da07cd6/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [World Settlement Footprint 2015](/en/pages/a545a891/)
- [Global Oil Palm Extent and Planting Year (1990–2021) v1.2](/en/pages/36b9933f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
