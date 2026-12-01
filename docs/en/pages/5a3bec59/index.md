---
title: "GTOPO30: Global 30 Arc-Second Elevation"
date: 2026-11-03 12:00:00
---

# GTOPO30: Global 30 Arc-Second Elevation

<!-- imgpipe:hero -->
![GTOPO30: Global 30 Arc-Second Elevation sample image](/img/datasets/5a3bec59.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/GTOPO30); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GTOPO30: Global 30 Arc-Second Elevation

## What this dataset is

GTOPO30 is a global digital elevation model (DEM) with
a horizontal grid spacing of 30 arc seconds (approximately 1 kilometer).
The DEM was derived from several raster and vector sources of topographic
information.  Completed in late 1996, GTOPO30 was developed over
a three-year period through a collaborative effort led by the U.S.
Geological Survey''s Center for Earth Resources Observation and
Science (EROS). The following organizations  participated by contributing
funding or source data:  the National Aeronautics  and Space Administration
(NASA), the United Nations Environment Programme/Global Resource
Information Database (UNEP/GRID), the U.S. Agency for International
Development (USAID), the Instituto Nacional de Estadistica Geografica
e Informatica (INEGI) of Mexico, the Geographical Survey Institute  (GSI)
of Japan, Manaaki Whenua Landcare Research of New Zealand, and
the  Scientific Committee on Antarctic Research (SCAR).

## Coverage and time range

- Coverage: Spatial: global; temporal: 1996; resolution: 927.67 m (30 arc-seconds).
- Time range: 1996-01-01 to 1996-01-01

## Resolution and specifications

- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| elevation | Elevation | 927.67 |  |

## What you can use it for

- Global terrain analysis and geomorphology research.
- Elevation data for hydrological and climate models.
- Terrain visualization and geomorphological mapping.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/GTOPO30');
```

- Earth Engine ID: `USGS/GTOPO30`
- Providers: United States Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_GTOPO30

## License and citation

- License: proprietary
- Keywords: dem, elevation, elevation-topography, geophysical, gtopo30, nasa, topography, usgs
- Citation: GTOPO30 DEM courtesy of the U.S. Geological Survey

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: elevation = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1996-01-01 to 1996-01-01. [Source: STAC extent.temporal.interval]
- Official visualization parameters: Elevation (bands elevation; stretch -10 – 8000; gamma [1.6]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): There are no restrictions on the use of data received from the U.S. Geological Survey's Earth Resources Observation and Science (EROS) Center. For more information, visit the USGS' [Data Use and Citation](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-data-use-and-citation) page. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United States Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GTOPO30.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)
- [How to Download the ASTER Global DEM](/en/pages/da7fa1/)
- [CryoSat-2 Antarctica 1 km DEM](/en/pages/a0390601/)
- [GHSL: Global building volume 1975-2030 (P2023A)](/en/pages/a37f30e2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
