---
title: "NEON RGB Camera Imagery"
date: 2026-11-03 12:00:00
---

# NEON RGB Camera Imagery

<!-- imgpipe:hero -->
![NEON RGB Camera Imagery sample image](/img/datasets/703789c5.jpg)

*Sample image from the Google Earth Engine data catalog (projects/neon-prod-earthengine/assets/RGB/001); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NEON RGB Camera Imagery

## What this dataset is

High resolution Red-Green-Blue (RGB) orthorectified camera images mosaicked
and output onto a fixed, uniform spatial grid using nearest-neighbor resampling;
spatial resolution is 0.1 m.  The digital camera is part of a suite of instruments
on the NEON Airborne Observation Platform (AOP) that also includes a
full-waveform LiDAR system and the NEON Imaging Spectrometer. In the
orthorectification process, the digital imagery is re-mapped to the same
geographic projection as the LiDAR and imaging spectrometer data that is
acquired simultaneously. The resulting images share the same map projection
grid space as the orthorectified spectrometer and LiDAR imagery. Since the
digital camera imagery is acquired at higher spatial resolution than the
imaging spectrometer data, it can aid in identifying features in the
spectrometer images including manmade features (e.g., roads, fence lines,
and buildings) that are indicative of land-use change. Availability in
GEE may not represent full availability in the NEON Data Portal (linked below).
Additional sites and years can be added to GEE upon request by emailing
listaopgee@battelleecology.org.

See [NEON Data Product
DP3.30010.001](https://data.neonscience.org/data-products/DP3.30010.001) for
more details.

Documentation: [NEON DP3.30010.001 Camera imagery mosaic Quick Start
Guide](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30010.001v1?inline=true&fallback=html)

Get started by exploring the [Intro to AOP Data in Google Earth Engine Tutorial Series](
https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series)

Browse and interact with AOP data in the [NEON AOP GEE Data Viewer App](
https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop)

## Coverage and time range

- Coverage: Spatial: NEON sites, USA; temporal: 2013 to 2026; resolution: 0.1 m.
- Time range: 2013-01-01 to 2026-05-14

## Resolution and specifications

- Spatial resolution: about 0.1 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| R | Red | 0.1 |  |
| G | Green | 0.1 |  |
| B | Blue | 0.1 |  |

## What you can use it for

- NEON site ecological remote sensing analysis.
- Airborne observations for vegetation and terrain research.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/RGB/001');
```

- Earth Engine ID: `projects/neon-prod-earthengine/assets/RGB/001`
- Providers: NEON, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_RGB_001

## License and citation

- License: CC0-1.0
- Keywords: airborne, forest, highres, neon, orthophoto, orthophotos, rgb, vegetation
- Citation: See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [NEON Canopy Height Model (CHM)](/pages/99d51ae1/)
- [NEON Canopy Nitrogen Content (CNC)](/pages/367cdba3/)
- [NEON Surface Bidirectional Reflectance](/pages/5eca6c2f/)
- [NEON Surface Directional Reflectance](/pages/9b88087a/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
