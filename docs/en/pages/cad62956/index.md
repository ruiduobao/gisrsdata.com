---
title: "Murray Global Intertidal Change Data Mask"
date: 2026-11-03 12:00:00
---

# Murray Global Intertidal Change Data Mask

<!-- imgpipe:hero -->
![Murray Global Intertidal Change Data Mask sample image](/img/datasets/cad62956.jpg)

*Sample image from the Google Earth Engine data catalog (UQ/murray/Intertidal/v1_1/data_mask); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Murray Global Intertidal Change Data Mask

## What this dataset is

The Murray Global Intertidal Change Dataset contains global maps of tidal flat
ecosystems produced via a supervised classification of 707,528 Landsat
Archive images. Each pixel was classified into tidal flat, permanent water
or other with reference to a globally distributed set of training data.

The classification was implemented along the entire global coastline
between 60° North and 60° South from 1 January 1984 to 31 December 2016.
The image collection consists consists of a time-series of 11 global maps
of tidal flats at 30m pixel resolution for set time-periods (1984-1986;
1987-1989; 1990-1992; 1993-1995; 1996-1998; 1999-2001; 2002-2004;
2005-2007; 2008-2010; 2011-2013; 2014-2016)

Flag indicating the spatial limits of the implementation of the tidal flat
classifier as defined by altitudinal (+100m) and bathymetric (-100m) limits.

## Coverage and time range

- Coverage: Spatial: global coastline (60°N to 60°S); temporal: 1984 to 2016 (11 periods); resolution: 30 m.
- Time range: 1984-01-01 to 2017-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| datamask | A flag to indicate data inclusion. | 30 |  |

## What you can use it for

- Monitor global tidal-flat distribution and change.
- Assess coastal ecosystems and migratory-bird habitats.
- Intertidal baseline for coastal-zone management.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('UQ/murray/Intertidal/v1_1/data_mask');
```

- Earth Engine ID: `UQ/murray/Intertidal/v1_1/data_mask`
- Providers: Murray/UQ/Google/USGS/NASA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UQ_murray_Intertidal_v1_1_data_mask

## License and citation

- License: CC-BY-4.0
- Keywords: coastal, google, intertidal, landsat-derived, murray, surface-ground-water, tidal-flats, uq
- Citation: Murray, N.J., Phinn, S.R., DeWitt, M., Ferrari, R., Johnston, R., Lyons, M.B.,
Clinton, N., Thau, D. & Fuller, R.A. (2019) The global distribution and
trajectory of tidal flats. Nature, 565, 222-225.
[doi:10.1038/s41586-018-0805-8](https://doi.org/10.1038/s41586-018-0805-8),

- DOI: 10.1038/s41586-018-0805-8

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: datamask = occurrence. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -60 to 60. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1984-01-01 to 2017-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Data mask (bands datamask; stretch 0 – 1; palette 000000, ffffff). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) This work is licensed under a Creative Commons Attribution 4.0 International License. Any use of the intertidal data must include proper acknowledgement, including citing the associated journal article. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = v1.1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Murray/UQ/Google/USGS/NASA (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UQ/UQ_murray_Intertidal_v1_1_data_mask.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Murray Global Intertidal Change Classification](/pages/a7fd1501/)
- [Murray Global Intertidal Change QA Pixel Count](/pages/627e2271/)
- [ECMWF Near-Realtime IFS Wave Forecasts](/en/pages/2f7bc360/)
- [ECMWF Near-Realtime IFS Wave (Short-Cutoff) Forecasts](/en/pages/423330ad/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
