---
title: "NAIP: National Agriculture Imagery Program"
date: 2026-11-03 12:00:00
---

# NAIP: National Agriculture Imagery Program

<!-- imgpipe:hero -->
![NAIP: National Agriculture Imagery Program sample image](/img/datasets/52a70103.jpg)

*Sample image from the Google Earth Engine data catalog (USDA/NAIP/DOQQ); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NAIP: National Agriculture Imagery Program

## What this dataset is

The National Agriculture Imagery Program (NAIP) acquires aerial imagery
during the agricultural growing seasons in the continental U.S.

NAIP projects are contracted each year based upon available funding and the
imagery acquisition cycle. Beginning in 2003, NAIP was acquired on
a 5-year cycle. 2008 was a transition year, and a three-year cycle began
in 2009.

NAIP imagery is acquired at a one-meter ground sample distance (GSD) with a
horizontal accuracy that matches within six meters of photo-identifiable
ground control points, which are used during image inspection.

Older images were collected using 3 bands (Red, Green, and Blue: RGB), but
newer imagery is usually collected with an additional near-infrared band
(RGBN). RGB asset ids begin with 'n_', NRG asset ids begin with 'c_', RGBN
asset ids begin with 'm_'.

Some older images have GSD of 2 meters.

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 2002 to 2023; resolution: 0.6 m.
- Time range: 2002-06-15 to 2023-11-17

## Resolution and specifications

- Spatial resolution: about 0.6 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| R | Red | 0.6 |  |
| G | Green | 0.6 |  |
| B | Blue | 0.6 |  |
| N | Near infrared | 0.6 |  |

## What you can use it for

- High-resolution agricultural and land-use mapping.
- Sub-metre aerial imagery baseline for change detection.
- Support field verification and disaster assessment.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USDA/NAIP/DOQQ');
```

- Earth Engine ID: `USDA/NAIP/DOQQ`
- Providers: USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USDA_NAIP_DOQQ

## License and citation

- License: proprietary
- Keywords: aerial, agriculture, fpac, highres, imagery, naip, orthophotos, usda
- Citation: USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: R = dn; G = dn; B = dn; N = dn. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -124.84 to -64.82, latitude 24.42 to 49.72. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2002-06-15 to 2023-11-17. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 0.6 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: True Color (bands R/G/B; stretch 0 – 255). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): Most information presented on the FSA Web site is considered public domain information. Public domain information may be freely distributed or copied, but use of appropriate byline/photo/image credits is requested. For more information visit the [FSA Policies and Links](https://www.fsa.usda.gov/help/policies-and-links) website. Users should acknowledge USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations when using or distributing this data set. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_NAIP_DOQQ.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)
- [ECOSTRESS Land Surface Temperature and Emissivity L2 Global 70 m V002](/en/pages/f726b0e6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
