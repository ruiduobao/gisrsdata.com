---
title: "Earth Timelapse v0"
date: 2026-11-03 12:00:00
---

# Earth Timelapse v0

<!-- imgpipe:hero -->
![Earth Timelapse v0 sample image](/img/datasets/4f1740e6.jpg)

*Sample image from the Google Earth Engine data catalog (projects/ee-earth-timelapse/assets/annual); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Earth Timelapse v0

## What this dataset is

The Earth Timelapse dataset provides a four-decade visual record of
planetary change spanning from 1984 to 2022. Synthesized by Google from
petabytes of spaceborne observations acquired by NASA/USGS Landsat missions
(Landsat 4, 5, 7, 8, and 9) and ESA's Copernicus Sentinel-2 constellation,
the dataset is offered as annual mosaics for visual interpretation.

The annual mosaics are globally complete, gap-filled, and water-masked
visual basemaps that power the public Google Earth Timelapse interactive
viewer. Pre-1999 observation voids are smoothly reconstructed using
pixel-wise temporal linear regression interpolation across adjacent
valid observation years. Open ocean waters are replaced with styled
NOAA ETOPO1 shaded-relief bathymetry and global water masking (using Hansen
GFC and MOD44W datasets). These data are suitable for: visual
interpretation, educational storytelling, base mapping, or custom video
exports.

Note: The RGB bands contain visually normalized 8-bit values derived from
Top-of-Atmosphere (TOA) reflectance (contrast-stretched from [0.02, 0.50]
with gamma 1.7 and matched to a MODIS BRDF baseline), not surface
reflectance. Timelapse is not recommended for quantitative radiometric
analysis.

See [the Timelapse developer documentation](https://developers.google.com/earth-engine/timelapse/about)
for more details on data characteristics, processing, and limitations.

## Coverage and time range

- Coverage: Spatial: global; temporal: 1984 to 2022 (annual); resolution: 30 m.
- Time range: 1984-01-01 to 2022-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| red | Visually normalized 8-bit red value derived from TOA reflectance (min 0.02, max 0.50, gamma 1.7, matched to MODIS BRDF; not surface reflectance). | 30 |  |
| green | Visually normalized 8-bit green value derived from TOA reflectance (min 0.02, max 0.50, gamma 1.7, matched to MODIS BRDF; not surface reflectance). | 30 |  |
| blue | Visually normalized 8-bit blue value derived from TOA reflectance (min 0.02, max 0.50, gamma 1.7, matched to MODIS BRDF; not surface reflectance). | 30 |  |

## What you can use it for

- Visual interpretation of land change and education.
- Create change timelapse videos.
- Visualization basemaps.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/ee-earth-timelapse/assets/annual');
```

- Earth Engine ID: `projects/ee-earth-timelapse/assets/annual`
- Providers: Google Earth Outreach, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_ee-earth-timelapse_assets_annual

## License and citation

- License: CC-BY-4.0
- Keywords: copernicus, global, google, landsat-derived, satellite-imagery, sentinel2-derived
- Citation: Google Earth Timelapse (Google, Landsat, Copernicus). [Online](https://developers.google.com/earth-engine/timelapse/about)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [2000 Greenland Mosaic - Greenland Ice Mapping Project (GIMP)](/en/pages/c8cdeaa2/)
- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
