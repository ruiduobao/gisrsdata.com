---
title: "WWF HydroSHEDS Hydrologically Conditioned DEM, 30 Arc-Seconds"
date: 2026-11-03 12:00:00
---

# WWF HydroSHEDS Hydrologically Conditioned DEM, 30 Arc-Seconds

<!-- imgpipe:hero -->
![WWF HydroSHEDS Hydrologically Conditioned DEM, 30 Arc-Seconds sample image](/img/datasets/9c87f349.jpg)

*Sample image from the Google Earth Engine data catalog (WWF/HydroSHEDS/30CONDEM); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WWF HydroSHEDS Hydrologically Conditioned DEM, 30 Arc-Seconds

## What this dataset is

HydroSHEDS is a mapping product that provides hydrographic
information for regional and global-scale applications in a consistent
format. It offers a suite of geo-referenced datasets (vector and
raster) at various scales, including river networks, watershed
boundaries, drainage directions, and flow accumulations. HydroSHEDS
is based on elevation data obtained in 2000 by NASA's Shuttle Radar
Topography Mission (SRTM).

This hydrologically conditioned elevation dataset is
the result of an iterative conditioning and correction process.
Note that the conditioning process alters the original DEM and
may render it incorrect for applications other than deriving drainage
directions. Endorheic basins (inland sinks) are ''seeded'' with
a no-data cell at their lowest point in order to terminate the
flow. Full details of the underlying digital elevation model are
available in the HydroSHEDS website and documentation.

This dataset is at 30 arc-second resolution. The datasets available
at 30 arc-seconds are the Hydrologically Conditioned DEM, Drainage
(Flow) Direction, and Flow Accumulation.

Note that the quality of the HydroSHEDS data is significantly lower for regions above
60 degrees northern latitude as there is no underlying SRTM elevation data available
and thus a coarser-resolution DEM was (HYDRO1k provided by USGS).

HydroSHEDS was developed by the World Wildlife Fund (WWF)
Conservation Science Program in partnership with the U.S. Geological
Survey, the International Centre for Tropical Agriculture, The
Nature Conservancy, and the Center for Environmental Systems Research
of the University of Kassel, Germany.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2000; resolution: 927.67 m (30 arc-seconds).
- Time range: 2000-02-11 to 2000-02-22

## Resolution and specifications

- Spatial resolution: about 927.67 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b1 | Elevation | 927.67 |  |

## What you can use it for

- Global hydrological analysis and watershed delineation.
- Derive drainage directions and flow accumulation.
- DEM and basin data for hydrological models.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WWF/HydroSHEDS/30CONDEM');
```

- Earth Engine ID: `WWF/HydroSHEDS/30CONDEM`
- Providers: WWF, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_30CONDEM

## License and citation

- License: proprietary
- Keywords: conditioned, dem, elevation, geophysical, hydrography, hydrology, hydrosheds, srtm, surface-ground-water, topography, water, wwf
- Citation: Lehner, B., Verdin, K., Jarvis, A. (2008): New global hydrography
derived from spaceborne elevation data. Eos, Transactions, AGU,
89(10): 93-94.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: b1 = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -67.3 to 60. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2000-02-11 to 2000-02-22. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 927.67 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Elevation (bands b1; stretch -50 – 3000; gamma [2]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): HydroSHEDS data are free for non-commercial and commercial use. For more information, please refer to the [License Agreement](https://www.hydrosheds.org/page/license). (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WWF (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroSHEDS_30CONDEM.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WWF HydroSHEDS Hydrologically Conditioned DEM, 15 Arc-Seconds](/pages/9f6e3c04/)
- [WWF HydroSHEDS Hydrologically Conditioned DEM, 3 Arc-Seconds](/pages/7c0d9cbb/)
- [WWF HydroSHEDS Void-Filled DEM, 3 Arc-Seconds](/pages/3df06780/)
- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
