---
title: "USGS GAP Puerto Rico 2001"
date: 2026-11-03 12:00:00
---

# USGS GAP Puerto Rico 2001

<!-- imgpipe:hero -->
![USGS GAP Puerto Rico 2001 sample image](/img/datasets/38065de9.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/GAP/PR/2001); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS GAP Puerto Rico 2001

## What this dataset is

The GAP/LANDFIRE National Terrestrial Ecosystems data represents a detailed
vegetation and land cover classification for the Conterminous U.S., Alaska,
Hawaii, and Puerto Rico.GAP/LF 2011 Ecosystems for the Conterminous U.S. is
an update of the National Gap Analysis Program Land Cover Data - Version 2.2.
Alaska ecosystems have been updated by LANDFIRE to 2012 conditions (LANDFIRE 2012).
Hawaii and Puerto Rico data represent the 2001 time-frame (Gon et al. 2006, Gould et al. 2008).
The classification scheme used for the Alaska and the lower 48 states is based
on NatureServe's Ecological System Classification (Comer et al. 2003), while
Puerto Rico and Hawaii's map legend are based on island specific classification
systems (Gon et al. 2006, Gould et al. 2008).

## Coverage and time range

- Coverage: Spatial: Puerto Rico; temporal: 2001; resolution: 30 m.
- Time range: 2001-01-01 to 2002-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| landcover | Landcover class descriptions | 30 |  |

## What you can use it for

- Ecosystem and vegetation mapping.
- Land cover for biodiversity conservation planning.
- Analyse species habitat distributions.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/GAP/PR/2001');
```

- Earth Engine ID: `USGS/GAP/PR/2001`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_GAP_PR_2001

## License and citation

- License: proprietary
- Keywords: ecosystems, gap, landcover, landfire, usgs, vegetation
- Citation: Gould, W. A. C. Alarcon, B. Fevold, M.E. Jimenez, S. Martinuzzi, G. Potts, M. Quinones,
M. Solorzona, E. Ventosa.  2008.  The Puerto Rico Gap Analysis Project. Volume 1: Land cover,
vertebrate species distribution, and land stewardship.  Gen. Tech. Rep. IITF-GRT-39. Rio
Piedras, Pr.  USDA, Forest Service, International Institute of Tropical Forestery.  165. p.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -67.96 to -65.22, latitude 17.87 to 18.53. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2001-01-01 to 2002-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 15 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: GAP Purto Rico (bands landcover; stretch 1 – 70). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 2001. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GAP_PR_2001.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [USGS GAP Alaska 2001](/pages/9142dddd/)
- [USGS GAP CONUS 2011](/pages/907bae80/)
- [USGS GAP Hawaii 2001](/pages/28a481ca/)
- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
