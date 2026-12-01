---
title: "FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, First-Level Administrative Units [deprecated]"
date: 2026-11-03 12:00:00
---

# FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, First-Level Administrative Units [deprecated]

<!-- imgpipe:hero -->
![FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, First-Level Administrative Units [deprecated] sample image](/img/datasets/8265cbe1.jpg)

*Sample image from the Google Earth Engine data catalog (FAO/GAUL_SIMPLIFIED_500m/2015/level1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, First-Level Administrative Units [deprecated]

## What this dataset is

This version of GAUL dataset is simplified at 500m.

The Global Administrative Unit Layers (GAUL) compiles and disseminates the
best available information on administrative units for all the countries in
the world, providing a contribution to the standardization of the spatial
dataset representing administrative units. The GAUL always maintains global
layers with a unified coding system at country, first (e.g. departments),
and second administrative levels (e.g. districts). Where data is available,
it provides layers on a country by country basis down to third, fourth, and
lowers levels. The overall methodology consists in a) collecting the best
available data from most reliable sources, b) establishing validation
periods of the geographic features (when possible), c) adding selected data
to the global layer based on the last country boundaries map provided by
the UN Cartographic Unit (UNCS), d) generating codes using GAUL Coding
System, and e) distribute data to the users
(see [Technical Aspects of the GAUL Distribution Set](https://researchgate.net/publication/390057047_The_Global_Administrative_Unit_Layers_GAUL_2024_Technical_guidelines)).
These technical guidelines refer to the 2024 version of the dataset, but
the information is still applicable to this older version.
Note that some administrative units are multipolygon features.

## Coverage and time range

- Coverage: Global
- Time range: 2014-12-19 to 2014-12-19

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| ADM0_CODE | INT | GAUL country code |
| ADM0_NAME | STRING | UN country name |
| DISP_AREA | STRING | Unsettled territory: 'Yes' or 'No' |
| STATUS | STRING | Status of the country |
| Shape_Area | DOUBLE | Shape area |
| Shape_Leng | DOUBLE | Shape length |
| ADM1_CODE | INT | GAUL code of administrative units at first level |
| ADM1_NAME | STRING | Name of administrative units at first level |
| EXP1_YEAR | INT | Expiry year of the administrative unit |
| STR1_YEAR | INT | Creation year of the administrative unit |

## What you can use it for

- Global administrative boundary base map
- Summarizing statistics by administrative unit
- Boundary reference for mapping and spatial analysis

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('FAO/GAUL_SIMPLIFIED_500m/2015/level1');
```

- Earth Engine ID: `FAO/GAUL_SIMPLIFIED_500m/2015/level1`
- Providers: FAO UN, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/FAO_GAUL_SIMPLIFIED_500m_2015_level1

## License and citation

- License: proprietary
- Keywords: borders, departments, fao, gaul, infrastructure-boundaries, provinces, states, table, un
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Country Boundaries](/pages/6acf3380/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, First-Level Administrative Units](/pages/b2ab3105/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, Second-Level Administrative Units](/pages/313e2d03/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Second-Level Administrative Units [deprecated]](/pages/b570a7cd/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
