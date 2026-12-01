---
title: "GMTED2010: Global Multi-resolution Terrain Elevation Data 2010"
date: 2026-11-03 12:00:00
---

# GMTED2010: Global Multi-resolution Terrain Elevation Data 2010

<!-- imgpipe:hero -->
![GMTED2010: Global Multi-resolution Terrain Elevation Data 2010 sample image](/img/datasets/6ee1de03.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/GMTED2010_FULL); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GMTED2010: Global Multi-resolution Terrain Elevation Data 2010

## What this dataset is

The Global Multi-resolution Terrain Elevation Data
2010 (GMTED2010) dataset contains elevation data for the globe
collected from various sources at 7.5 arc-seconds resolution. More details
are available in the dataset [report](https://pubs.usgs.gov/of/2011/1073/pdf/of2011-1073.pdf).

The primary source dataset for GMTED2010 is NGA''s SRTM Digital
Terrain Elevation Data (DTED&reg;, [https://www2.jpl.nasa.gov/srtm/](https://science.jpl.nasa.gov/projects/srtm/))
(void-filled) 1-arc-second data. For the geographic areas outside
the SRTM coverage area and to fill in remaining holes in the SRTM
data, the following sources were used: non-SRTM DTED&reg;, Canadian
Digital Elevation Data (CDED) at two resolutions, Satellite Pour
l''Observation de la Terre (SPOT 5) Reference3D, National Elevation
Dataset (NED) for the continental United States and Alaska, GEODATA
9 second digital elevation model (DEM) for Australia, an Antarctica
satellite radar and laser altimeter DEM, and a Greenland satellite
radar altimeter DEM.

This dataset replaces the GTOPO30 Elevation Model.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2010; resolution: 231.92 m (7.5 arc-seconds).
- Time range: 2010-01-01 to 2010-01-01

## Resolution and specifications

- Spatial resolution: about 231.92 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| std | Standard Deviation | 231.92 |  |
| min | Minimum | 231.92 |  |
| med | Median | 231.92 |  |
| mea | Mean | 231.92 |  |
| max | Maximum | 231.92 |  |
| dsc | Sample | 231.92 |  |
| be75 | Breakline emphasis maintains the critical topographic features (streams or ridges) within the landscape by maintaining any minimum elevation or maximum elevation value on a breakline that passes within the specified analysis window. | 231.92 |  |

## What you can use it for

- Global terrain analysis and geomorphology research.
- Elevation data for hydrological and climate models.
- Terrain visualization and geomorphological mapping.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/GMTED2010_FULL');
```

- Earth Engine ID: `USGS/GMTED2010_FULL`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_GMTED2010_FULL

## License and citation

- License: proprietary
- Keywords: dem, elevation, elevation-topography, geophysical, srtm, topography, usgs
- Citation: Global Multi-resolution Terrain Elevation Data 2010 courtesy of
the U.S. Geological Survey

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: std = m; min = m; med = m; mea = m; max = m; dsc = m; be75 = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -56 to 84. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2010-01-01 to 2010-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 231.92 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Minimum Elevation (bands min; stretch -100 – 6500; gamma [3.5]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1.1; latest-version: USGS_GMTED2010_FULL; predecessor-version: USGS_GMTED2010. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GMTED2010_FULL.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)
- [How to Download the ASTER Global DEM](/en/pages/da7fa1/)
- [CryoSat-2 Antarctica 1 km DEM](/en/pages/a0390601/)
- [GHSL: Global building volume 1975-2030 (P2023A)](/en/pages/a37f30e2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
