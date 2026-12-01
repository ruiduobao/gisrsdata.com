---
title: "WWF HydroSHEDS Flow Accumulation, 15 Arc-Seconds"
date: 2026-11-03 12:00:00
---

# WWF HydroSHEDS Flow Accumulation, 15 Arc-Seconds

<!-- imgpipe:hero -->
![WWF HydroSHEDS Flow Accumulation, 15 Arc-Seconds sample image](/img/datasets/39081aa4.jpg)

*Sample image from the Google Earth Engine data catalog (WWF/HydroSHEDS/15ACC); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WWF HydroSHEDS Flow Accumulation, 15 Arc-Seconds

## What this dataset is

HydroSHEDS is a mapping product that provides hydrographic
information for regional and global-scale applications in a consistent
format. It offers a suite of geo-referenced datasets (vector and
raster) at various scales, including river networks, watershed
boundaries, drainage directions, and flow accumulations. HydroSHEDS
is based on elevation data obtained in 2000 by NASA's Shuttle Radar
Topography Mission (SRTM).

This flow accumulation dataset defines the amount of
upstream area (in number of cells) draining into each cell. The
drainage direction layer is used to define which cells flow into
the target cell. The number of accumulated cells is essentially
a measure of the upstream catchment area. However, since the
cell size of the HydroSHEDS data set depends on latitude, the
cell accumulation value cannot directly be translated into drainage
areas in square kilometers. Values range from 1 at topographic
highs (river sources) to very large numbers (on the order of
millions of cells) at the mouths of large rivers.

This dataset is at 15 arc-second resolution. The datasets available
 at 15 arc-seconds are the Hydrologically Conditioned DEM, Drainage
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

- Coverage: Spatial: global; temporal: 2000; resolution: 463.83 m (15 arc-seconds).
- Time range: 2000-02-11 to 2000-02-22

## Resolution and specifications

- Spatial resolution: about 463.83 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| b1 | Flow accumulation | 463.83 |  |

## What you can use it for

- Global hydrological analysis and watershed delineation.
- Derive drainage directions and flow accumulation.
- DEM and basin data for hydrological models.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WWF/HydroSHEDS/15ACC');
```

- Earth Engine ID: `WWF/HydroSHEDS/15ACC`
- Providers: WWF, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_15ACC

## License and citation

- License: proprietary
- Keywords: accumulation, drainage, flow, geophysical, hydrography, hydrology, hydrosheds, srtm, surface-ground-water, water, wwf
- Citation: Lehner, B., Verdin, K., Jarvis, A. (2008): New global hydrography
derived from spaceborne elevation data. Eos, Transactions, AGU,
89(10): 93-94.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -67.3 to 62. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2000-02-11 to 2000-02-22. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 463.83 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Flow Accumulation (bands b1; stretch 0 – 500; palette 12 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): HydroSHEDS data are free for non-commercial and commercial use. For more information, please refer to the [License Agreement](https://www.hydrosheds.org/page/license). (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WWF (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroSHEDS_15ACC.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WWF HydroSHEDS Basins Level 1](/pages/013cb671/)
- [WWF HydroSHEDS Basins Level 10](/pages/bc06f139/)
- [WWF HydroSHEDS Basins Level 11](/pages/21372992/)
- [WWF HydroSHEDS Basins Level 12](/pages/ab1057dc/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
