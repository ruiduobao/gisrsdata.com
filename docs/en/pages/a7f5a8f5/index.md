---
title: "NEON Digital Elevation Model (DEM)"
date: 2026-11-03 12:00:00
---

# NEON Digital Elevation Model (DEM)

<!-- imgpipe:hero -->
![NEON Digital Elevation Model (DEM) sample image](/img/datasets/a7f5a8f5.jpg)

*Sample image from the Google Earth Engine data catalog (projects/neon-prod-earthengine/assets/DEM/001); © the data provider.*
<!-- /imgpipe:hero -->

Original name: NEON Digital Elevation Model (DEM)

## What this dataset is

Digital models of the surface (DSM) and terrain (DTM) derived from [NEON LiDAR data](
https://www.neonscience.org/data-collection/lidar). DSM: Surface features (topographic
information with vegetation and man-made structures present). DTM: Bare earth elevation
(topographic information with vegetation and man-made structures removed). Images are
given in meters above mean sea level and mosaicked onto a spatially uniform grid at
1 m resolution. Availability in GEE may not represent full availability in the NEON
Data Portal (linked below). Additional sites and years can be added to GEE upon request
by emailing listaopgee@battelleecology.org.

See [NEON Data Product DP3.30024.001](
https://data.neonscience.org/data-products/DP3.30024.001) for more details.

Documentation: [Elevation - LiDAR (DP3.30024.001) Quick Start Guide](
https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30024.001v1?inline=true&fallback=html)

Get started by exploring the [Intro to AOP Data in Google Earth Engine Tutorial Series](
https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series)

Browse and interact with AOP data in the [NEON AOP GEE Data Viewer App](
https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop)

## Coverage and time range

- Coverage: Spatial: NEON sites, USA; temporal: 2013 to 2026; resolution: 1 m.
- Time range: 2013-01-01 to 2026-05-14

## Resolution and specifications

- Spatial resolution: about 1 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| DTM | Digital Terrain Model | 1 |  |
| DSM | Digital Surface Model | 1 |  |

## What you can use it for

- NEON site ecological remote sensing analysis.
- Airborne observations for vegetation and terrain research.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/DEM/001');
```

- Earth Engine ID: `projects/neon-prod-earthengine/assets/DEM/001`
- Providers: NEON, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_DEM_001

## License and citation

- License: CC0-1.0
- Keywords: airborne, dem, elevation-topography, forest, highres, lidar, neon, vegetation
- Citation: See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ALOS DSM: Global 30m  v4.1](/en/pages/774620fb/)
- [How to Download the ASTER Global DEM](/en/pages/da7fa1/)
- [ArcticDEM Strips](/en/pages/c2e20357/)
- [ArcticDEM Mosaic V4.1](/en/pages/7ffa5c19/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
