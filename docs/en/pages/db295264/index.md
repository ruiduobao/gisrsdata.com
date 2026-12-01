---
title: "Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata"
date: 2026-11-03 12:00:00
---

# Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata

<!-- imgpipe:hero -->
![Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata sample image](/img/datasets/db295264.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/LIMA/SR_METADATA); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata

## What this dataset is

The Landsat Image Mosaic of Antarctica (LIMA) is a seamless
and virtually cloudless mosaic created from processed
Landsat 7 ETM+ scenes.

Processed Landsat Scenes (16 bit) are Level 1Gt NLAPS
scenes converted to 16 bit, processed with sun-angle
correction, and converted to reflectance values
([Bindschadler 2008](https://lima.usgs.gov/LIMA_paper.pdf)).

Each Landsat scene is processed with elevation
data and sun-angle correction to ensure surface features
were accurately represented. The sun's angle in Antarctica
gives the appearance of a setting sun. Because of the low
sun angle, as Landsat passes over Antarctica, the outer
edges of the continent appear brighter than areas closer
to the South Pole, so scenes have bright and dark areas.
Inconsistent sun angles and shadows where corrected for
these scenes. Without this process, mosaicking would produce
a patchwork of scenes since each scene would have a brighter
and a darker side.

This is a table which contains metadata for the Image Collection
[USGS/LIMA/SR](USGS_LIMA_SR)

## Coverage and time range

- Coverage: Spatial: Antarctica; temporal: 1999 to 2002; type: vector/table.
- Time range: 1999-06-30 to 2002-09-04

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| ACQ_DATE | STRING | Acquisition date in YYYY-MM-DD format |
| PATH | INT | WRS path |
| POLY_ID | INT | Unique ID assigned to a polygon |
| ROW | INT | WRS row |
| SCENE_ID | STRING | Scene ID |
| SENSOR | STRING | Sensor |
| SPACE | STRING | Name of the satellite used to gather data |

## What you can use it for

- Antarctic ice-sheet and coastline mapping.
- Landsat baseline imagery for polar research.
- Monitor Antarctic surface change.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('USGS/LIMA/SR_METADATA');
```

- Earth Engine ID: `USGS/LIMA/SR_METADATA`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_LIMA_SR_METADATA

## License and citation

- License: proprietary
- Keywords: antarctica, ice, landsat-derived, lima, mosaic, satellite-imagery, sr, table, usgs
- Citation: Bindschadler, R., Vornberger, P., Fleming, A., Fox, A., Mullins, J.,
Binnie, D., Paulson, S., Granneman, B., and Gorodetzky, D., 2008,
The Landsat Image Mosaic of Antarctica, Remote Sensing of
Environment, 112, pp. 4214-4226.
[PDF](https://lima.usgs.gov/LIMA_paper.pdf)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to -55. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1999-06-30 to 2002-09-04. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): These images are in the public domain and can be used freely and without acknowledgement. However, credit to the Landsat Image Mosaic of Antarctica (LIMA) Project is greatly appreciated. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_LIMA_SR_METADATA.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit)](/pages/9953b2c2/)
- [Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic](/pages/68f1885d/)
- [CFSR: Climate Forecast System Reanalysis Harmonized](/en/pages/a2388741/)
- [CFSV2: NCEP Climate Forecast System Version 2, 6-Hourly Products Harmonized](/en/pages/a1cd75f1/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
