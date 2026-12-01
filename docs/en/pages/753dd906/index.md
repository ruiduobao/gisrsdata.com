---
title: "PROBA-V C0 Top Of Canopy Daily Synthesis 100m [deprecated]"
date: 2026-11-03 12:00:00
---

# PROBA-V C0 Top Of Canopy Daily Synthesis 100m [deprecated]

<!-- imgpipe:hero -->
![PROBA-V C0 Top Of Canopy Daily Synthesis 100m [deprecated] sample image](/img/datasets/753dd906.jpg)

*Sample image from the Google Earth Engine data catalog (VITO/PROBAV/S1_TOC_100M); © the data provider.*
<!-- /imgpipe:hero -->

Original name: PROBA-V C0 Top Of Canopy Daily Synthesis 100m [deprecated]

## What this dataset is

Proba-V is a satellite mission tasked to map land cover and vegetation
growth. It was designed to provide continuity for the VGT optical instrument
from the SPOT-4 and SPOT-5 missions.

The sensor collects data in three VNIR (visible and near-infrared) bands
and one SWIR (short-wave infrared) spectral band with a 2250km field of
view. Global images are produced every 2 days at 300m resolution, and a 100m
image from nadir observations every 5 days. These images are later
composited to produce this daily synthesis dataset. The description of
the compositing and atmospheric correction procedures can be found in
the [user manual](https://publications.vito.be/2017-1333-probav-products-user-manual.pdf).

The reflectances provided in this dataset are presented as Digital Count
Numbers (DN) and must be converted according to the guidelines in
Section 4.6.1 of the [user manual](https://publications.vito.be/2017-1333-probav-products-user-manual.pdf).

## Coverage and time range

- Coverage: Spatial: global; temporal: 2013 to 2016; resolution: 100 m.
- Time range: 2013-10-17 to 2016-12-14

## Resolution and specifications

- Spatial resolution: about 100 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| RED | Top of canopy reflectance RED channel | 100 | 658nm, FWHM: 82nm |
| NIR | Top of canopy reflectance NIR channel | 100 | 834nm, FWHM: 121nm |
| BLUE | Top of canopy reflectance BLUE channel | 100 | 460nm, FWHM: 42nm |
| SWIR | Top of canopy reflectance SWIR channel | 100 | 1610nm, FWHM: 89nm |
| NDVI | Normalized Difference Vegetation Index | 100 |  |
| SZA | Solar zenith angle | 100 |  |
| SAA | Solar azimuth angle | 100 |  |
| SWIRVAA | Viewing azimuth angles SWIR detector | 100 |  |
| SWIRVZA | Viewing zenith angle SWIR detector | 100 |  |
| VNIRVAA | Viewing azimuth angle VNIR detector | 100 |  |
| VNIRVZA | Viewing zenith angle VNIR detector | 100 |  |
| SM | Quality / Information band. | 100 |  |
| TIME | Time elapsed since the start of image collection of this mosaic | 100 |  |

## What you can use it for

- Vegetation growth and land-cover monitoring.
- Compute NDVI and other vegetation indices.
- Multi-temporal surface-reflectance analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('VITO/PROBAV/S1_TOC_100M');
```

- Earth Engine ID: `VITO/PROBAV/S1_TOC_100M`
- Providers: Vito / ESA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/VITO_PROBAV_S1_TOC_100M

## License and citation

- License: proprietary
- Keywords: esa, multispectral, nir, proba, probav, satellite-imagery, swir, vito
- Citation: Copyright ESA-BELSPO, produced by Vito

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: SZA = deg; SAA = deg; SWIRVAA = deg; SWIRVZA = deg; VNIRVAA = deg; VNIRVZA = deg; TIME = min. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2013-10-17 to 2016-12-14. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 110.4 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Band center wavelengths: RED 0.658 µm; NIR 0.834 µm; BLUE 0.46 µm; SWIR 1.61 µm. [Source: STAC summaries.eo:bands center_wavelength]
- Official visualization parameters: False Color (bands RED/NIR/BLUE; stretch 20 – 2000). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): PROBA-V 300m and 100m data are freely available for data older than 1 month. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: deprecated = true; gee:status = deprecated; version = C0; latest-version: VITO_PROBAV_C1_S1_TOC_100M; successor-version: VITO_PROBAV_C1_S1_TOC_100M. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Vito / ESA (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/VITO/VITO_PROBAV_S1_TOC_100M.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [PROBA-V C1 Top Of Canopy Daily Synthesis 100m](/pages/b9142c69/)
- [PROBA-V C1 Top Of Canopy Daily Synthesis 333m](/pages/bfc1fc5c/)
- [PROBA-V C0 Top Of Canopy Daily Synthesis 333m [deprecated]](/pages/d6873dcd/)
- [2000 Greenland Mosaic - Greenland Ice Mapping Project (GIMP)](/en/pages/c8cdeaa2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
