---
title: "TIGER: US Census States 2018"
date: 2026-11-03 12:00:00
---

# TIGER: US Census States 2018

<!-- imgpipe:hero -->
![TIGER: US Census States 2018 sample image](/img/datasets/b5382785.jpg)

*Sample image from the Google Earth Engine data catalog (TIGER/2018/States); © the data provider.*
<!-- /imgpipe:hero -->

Original name: TIGER: US Census States 2018

## What this dataset is

The United States Census Bureau TIGER dataset contains the 2018 boundaries
for the primary governmental divisions of the United States. In addition
to the fifty states, the Census Bureau treats the District of Columbia,
Puerto Rico, and each of the island areas (American Samoa, the Commonwealth
of the Northern Mariana Islands, Guam, and the U.S. Virgin Islands) as the
statistical equivalents of States for the purpose of data presentation.
Each feature represents a state or state equivalent.

For full technical details on all TIGER 2018 products, see the [TIGER
technical documentation](https://www2.census.gov/geo/pdfs/maps-data/data/tiger/tgrshp2018/TGRSHP2018_TechDoc.pdf).

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2018; type: vector/table.
- Time range: 2018-01-01 to 2019-01-01

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| ALAND | DOUBLE | Land area |
| AWATER | DOUBLE | Water area |
| DIVISION | STRING | Division code |
| FUNCSTAT | STRING | Functional Status |
| GEOID | STRING | State identifier; state FIPS code |
| INTPTLAT | STRING | Internal point latitude |
| INTPTLON | STRING | Internal point longitude |
| LSAD | STRING | Legal/statistical area description for state |
| MTFCC | STRING | MAF/TIGER feature class code (=G4000) |
| NAME | STRING | State name |
| REGION | STRING | Region code |
| STATEFP | STRING | State FIPS code |
| STATENS | STRING | State GNIS code |
| STUSPS | STRING | US Postal Service state abbreviation |

## What you can use it for

- Serve as base maps and attribute tables for US census geography.
- Spatially join and map population and socio-economic data.
- Provide administrative boundaries for siting and regional analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('TIGER/2018/States');
```

- Earth Engine ID: `TIGER/2018/States`
- Providers: United States Census Bureau, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/TIGER_2018_States

## License and citation

- License: proprietary
- Keywords: census, infrastructure-boundaries, state, states, table, tiger, us
- Citation: For the creation of any reports, publications, new data sets, derived
products, or services resulting from the data set, users should
[cite the US Census Bureau](https://www.census.gov/about/policies/citation.html).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [TIGER: US Census Counties 2018](/pages/895b7d94/)
- [GHSL: Global population surfaces 1975-2030 (P2023A)](/en/pages/cf948667/)
- [LandScan High Definition Data for Ukraine, January 2022](/en/pages/c7a57ce4/)
- [VNP46A1: VIIRS Daily Gridded Day Night Band 500m Linear Lat Lon Grid Night](/en/pages/89a1d68e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
