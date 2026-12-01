---
title: "Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic"
date: 2026-11-03 12:00:00
---

# Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic

<!-- imgpipe:hero -->
![Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic sample image](/img/datasets/68f1885d.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/LIMA/MOSAIC); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic

## What this dataset is

The Landsat Image Mosaic of Antarctica (LIMA) is a seamless
and virtually cloudless mosaic created from processed
Landsat 7 ETM+ scenes.

This LIMA dataset is the 16-bit Intermediate LIMA.
The mosaic consists of pan-sharpened normalized surface reflectance
scenes (Landsat ETM+ bands 1, 2, 3, and 4). The mosaic was
constructed by ordering cloud free images on top and trimming
image boundaries when tile discontinuities occurred.

## Coverage and time range

- Coverage: Spatial: Antarctica; temporal: 1999 to 2002; resolution: 15 m.
- Time range: 1999-06-30 to 2002-09-04

## Resolution and specifications

- Spatial resolution: about 15 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B1 | Blue | 15 | 0.45 - 0.52 &mu;m |
| B2 | Green | 15 | 0.52 - 0.60 &mu;m |
| B3 | Red | 15 | 0.63 - 0.69 &mu;m |
| B4 | Near infrared | 15 | 0.77 - 0.90 &mu;m |

## What you can use it for

- Antarctic ice-sheet and coastline mapping.
- Landsat baseline imagery for polar research.
- Monitor Antarctic surface change.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('USGS/LIMA/MOSAIC');
```

- Earth Engine ID: `USGS/LIMA/MOSAIC`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_LIMA_MOSAIC

## License and citation

- License: proprietary
- Keywords: antarctica, ice, landsat-derived, lima, mosaic, satellite-imagery, sr, usgs
- Citation: Bindschadler, R., Vornberger, P., Fleming, A., Fox, A., Mullins, J.,
Binnie, D., Paulson, S., Granneman, B., and Gorodetzky, D., 2008,
The Landsat Image Mosaic of Antarctica, Remote Sensing of
Environment, 112, pp. 4214-4226.
[PDF](https://lima.usgs.gov/LIMA_paper.pdf)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to -55. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1999-06-30 to 2002-09-04. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 15 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Band center wavelengths: B1 0.485 µm; B2 0.56 µm; B3 0.66 µm; B4 0.835 µm. [Source: STAC summaries.eo:bands center_wavelength]
- Official visualization parameters: Antarctica (bands B3/B2/B1; stretch 0 – 10000). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): These images are in the public domain and can be used freely and without acknowledgement. However, credit to the Landsat Image Mosaic of Antarctica (LIMA) Project is greatly appreciated. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USGS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_LIMA_MOSAIC.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit)](/pages/9953b2c2/)
- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata](/pages/db295264/)
- [CFSR: Climate Forecast System Reanalysis Harmonized](/en/pages/a2388741/)
- [CFSV2: NCEP Climate Forecast System Version 2, 6-Hourly Products Harmonized](/en/pages/a1cd75f1/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
