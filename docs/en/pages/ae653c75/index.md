---
title: "geoBoundaries: Political administrative boundaries at Municipality level (ADM2), v6.0.0"
date: 2026-11-03 12:00:00
---

# geoBoundaries: Political administrative boundaries at Municipality level (ADM2), v6.0.0

<!-- imgpipe:hero -->
![geoBoundaries: Political administrative boundaries at Municipality level (ADM2), v6.0.0 sample image](/img/datasets/ae653c75.jpg)

*Sample image from the Google Earth Engine data catalog (WM/geoLab/geoBoundaries/600/ADM2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: geoBoundaries: Political administrative boundaries at Municipality level (ADM2), v6.0.0

## What this dataset is

The geoBoundaries Global Database of Political Administrative Boundaries
Database is an online, open license resource of boundaries (i.e., state,
county) for every country in the world. Currently 199 total entities are
tracked, including all 195 UN member states, Greenland, Taiwan, Niue, and
Kosovo.

Comprehensive Global Administrative Zones (CGAZ) is a set of global
composites for administrative boundaries. Disputed areas are removed and
replaced with polygons following US Department of State definitions. It has
three boundary levels ADM0, ADM1, and ADM2, clipped to international
boundaries (US Department of State), with gaps filled between borders.

This dataset is part of CGAZ. It was ingested from
[version 6.0.0](https://github.com/wmgeolab/geoBoundaries/tree/1289e40e366c7b320550be1ee0614a9472d572d4)
of Global Composite Files with DBF_DATE_LAST_UPDATE=2023-09-13.
It shows boundaries at level 
ADM2 (municipality-level boundaries).

## Coverage and time range

- Coverage: Spatial: global; temporal: 2023; type: vector/table.
- Time range: 2023-09-14 to 2023-09-14

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| shapeGroup | STRING | Unique country code |
| shapeName | STRING | Administrative region name |
| shapeType | STRING | Boundary type:  * ADM0: Country level * ADM1: District level * ADM2: Municipality level |
| shapeID | DOUBLE | Unique ID assigned to the shape |

## What you can use it for

- Global administrative boundary mapping.
- Country and administrative boundaries for spatial analysis.
- Administrative statistics and visualization.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('WM/geoLab/geoBoundaries/600/ADM2');
```

- Earth Engine ID: `WM/geoLab/geoBoundaries/600/ADM2`
- Providers: William and Mary geoLab, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WM_geoLab_geoBoundaries_600_ADM2

## License and citation

- License: CC-BY-4.0
- Keywords: borders, countries, infrastructure-boundaries, table
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2023-09-14 to 2023-09-14. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): geoBoundaries datasets are provided under the CC BY 4.0 license, which allows for most commmercial, noncommercial, and academic uses. See [provider terms of use](https://www.geoboundaries.org/index.html#usage). [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 6.0.0. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: William and Mary geoLab (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WM/WM_geoLab_geoBoundaries_600_ADM2.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [geoBoundaries: Political administrative boundaries at Country level (ADM0), v6.0.0](/pages/3f48090d/)
- [geoBoundaries: Political administrative boundaries at District level (ADM1), v6.0.0](/pages/cad0e333/)
- [ESA WorldCereal AEZ v100](/en/pages/1c72ec66/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Country Boundaries](/en/pages/6acf3380/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
