---
title: "HUC12: USGS Watershed Boundary Dataset of Subwatersheds"
date: 2026-11-03 12:00:00
---

# HUC12: USGS Watershed Boundary Dataset of Subwatersheds

<!-- imgpipe:hero -->
![HUC12: USGS Watershed Boundary Dataset of Subwatersheds sample image](/img/datasets/9497bce4.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/WBD/2017/HUC12); © the data provider.*
<!-- /imgpipe:hero -->

Original name: HUC12: USGS Watershed Boundary Dataset of Subwatersheds

## What this dataset is

The Watershed Boundary Dataset (WBD) is a comprehensive
aggregated collection of hydrologic unit (HU) data consistent
with the national criteria for delineation and resolution. It
defines the areal extent of surface water drainage to a point
except in coastal or lake front areas where there could be multiple
outlets as stated by the [Federal Standards and Procedures for
the National Watershed Boundary Dataset](https://pubs.usgs.gov/tm/11/a3).
Watershed boundaries are determined solely upon science-based
hydrologic principles, not favoring any administrative boundaries
or special projects, nor particular program or agency. The intent
of defining HUs for the WBD is to establish a baseline drainage
boundary framework, accounting for all land and surface areas.

The HUs are delineated at 1:24,000-scale in the conterminous
United States, 1:25,000-scale in Hawaii and the Caribbean, and
1:63,360-scale in Alaska, meeting the National Map Accuracy Standards
(NMAS). WBDs are represented as polygons that define the boundary
of the HUs. The HUs are given a Hydrologic Unit Code (HUC) that
ranges from 2 digits to 12 digits. These codes describe where
the unit is in the country and the level of the unit. The number
of digits in a HUC is related to 6 levels of detail for the WBD:
the lower level polygons cover larger areas than higher level
ones. The higher the level, the more digits to the HUC, since
previous levels are nested in it.

The WBD polygons attributes
include HUCs, size (in the form of acres and square kilometers),
name, downstream HUC, type of watershed, non-contributing areas,
and flow modifications. WBD line attributes contain the highest
level of hydrologic unit for each boundary, line source information
and flow modifications.

*Calculated by the data provider.

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2017; type: vector/table.
- Time range: 2017-04-22 to 2017-04-23

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| areaacres | STRING | Size of the feature in acres |
| areasqkm | STRING | Size of the feature in square kilometers |
| gnis_id | STRING | A unique number to relate the name of the hydrologic unit to the GNIS names database (always empty) |
| loaddate | STRING | Date when the data were loaded into the official provider database |
| metasource | STRING | A unique identifier that links the element to the metadata tables |
| name | STRING | GNIS name for the geographic area in which the hydrologic unit is located |
| shape_area | STRING | Area of feature in internal units squared |
| shape_leng | STRING | Length of feature in internal units |
| sourcedata | STRING | A space provided for a brief description of the type of base data used to update or change the current WBD (always empty) |
| sourcefeat | STRING | Identifies the parent of the feature if the feature is the result of a split or merge (always empty) |
| sourceorig | STRING | Description of the agency that created the base data used to improve the WBD (always empty) |
| states | STRING | Identifies the State(s) or outlying areas that the hydrologic unit falls within or touches |
| tnmid | STRING | A unique 40-character field that identifies each element in the database exclusively |
| huc12 | STRING | Unique hydrologic unit code |
| humod | STRING | Hydrologic unit modification attribute(s) |
| hutype | STRING | The 12-digit hydrologic unit type attribute is a single-letter abbreviation for watershed type from the list of official names provided in the WBD Standards |
| noncontr00 | STRING | Area, in acres, of hydrologic units that do not contribute to downstream accumulation of streamflow under normal flow conditions (always empty) |
| noncontrib | STRING | Area, in square kilometers, of hydrologic units that do not contribute to downstream accumulation of streamflow under normal flow conditions (always empty) |
| tohuc | STRING | Code for the 12-digit hydrologic unit that is downstream from and naturally receives the majority of the flow from this unit |

| Name         | Level | Digit | HU Code |
|--------------|-------|-------|---------|
| Region       | 1     | 2     | 2       |
| Subregion    | 2     | 4     | 4       |
| Basin        | 3     | 6     | 6       |
| Subbasin     | 4     | 8     | 8       |
| Watershed    | 5     | 10    | 10      |
| Subwatershed | 6     | 12    | 12      |

## What you can use it for

- US watershed boundary and hydrologic-unit analysis.
- Watershed framework for hydrological models.
- Water-resources management by HUC level.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('USGS/WBD/2017/HUC12');
```

- Earth Engine ID: `USGS/WBD/2017/HUC12`
- Providers: United States Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_WBD_2017_HUC12

## License and citation

- License: proprietary
- Keywords: hydrology, surface-ground-water, table, usgs, water, watershed, wbd
- Citation: Coordinated effort between the United States Department of Agriculture-Natural
Resources Conservation Service (USDA-NRCS), the United States Geological
Survey (USGS), and the Environmental Protection Agency (EPA). The
Watershed Boundary Dataset (WBD) was created from a variety of
sources from each state and aggregated into a standard national
layer for use in strategic planning and accountability. Watershed
Boundary Dataset for HUC# [Online WWW]. Available URL: (https://datagateway.nrcs.usda.gov)
[Accessed 22/04/2017].


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -14.69 to 71.567. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2017-04-22 to 2017-04-23. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_WBD_2017_HUC12.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [HUC02: USGS Watershed Boundary Dataset of Regions](/pages/348487a1/)
- [HUC04: USGS Watershed Boundary Dataset of Subregions](/pages/b9192551/)
- [HUC06: USGS Watershed Boundary Dataset of Basins](/pages/3d3c64c9/)
- [HUC08: USGS Watershed Boundary Dataset of Subbasins](/pages/92e609f8/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
