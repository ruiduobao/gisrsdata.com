---
title: "MOD09GQ.005 Terra Surface Reflectance Daily L2G Global 250m [deprecated]"
date: 2026-11-03 12:00:00
---

# MOD09GQ.005 Terra Surface Reflectance Daily L2G Global 250m [deprecated]

<!-- imgpipe:hero -->
![MOD09GQ.005 Terra Surface Reflectance Daily L2G Global 250m [deprecated] sample image](/img/datasets/34ab71f7.jpg)

*Sample image from the Google Earth Engine data catalog (MODIS/MOD09GQ); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MOD09GQ.005 Terra Surface Reflectance Daily L2G Global 250m [deprecated]

## What this dataset is

The MODIS Surface Reflectance products
provide an estimate of the surface spectral reflectance as it would be
measured at ground level in the absence of atmospheric scattering or
absorption. Low-level data are corrected for atmospheric gases and
aerosols, yielding a level-2 basis for several higher-order gridded
level-2 (L2G) and level-3 products.

MOD09GQ provides Bands
1 and 2 at a 250-meter resolution in a daily gridded L2G product in
the Sinusoidal projection. Science Data Sets provided for this product
include reflectance for Bands 1 and 2, a quality rating, observation
coverage, and observation number. This product is meant to be used in
conjunction with the MOD09GA where important quality and viewing
geometry information is stored.

Please visit [LP DAAC 'Citing Our Data' page](https://lpdaac.usgs.gov/citing_our_data) for information on citing LP DAAC datasets.

## Coverage and time range

- Coverage: Coverage: global; time span: 2000 to 2017; resolution: 250 m.
- Time range: 2000-02-24 to 2017-03-30

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| num_observations | Number of observations per 250m pixel | 250 |  |
| sur_refl_b01 | Surface reflectance band 1 | 250 | 620-670nm |
| sur_refl_b02 | Surface reflectance for band 2 | 250 | 841-876nm |
| QC_250m | Surface reflectance quality assurance | 250 |  |
| obscov | Observation coverage percent | 250 |  |

## What you can use it for

- Surface reflectance and land-cover analysis
- Vegetation and phenology monitoring
- Atmospheric correction research

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('MODIS/MOD09GQ');
```

- Earth Engine ID: `MODIS/MOD09GQ`
- Providers: NASA LP DAAC at the USGS EROS Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/MODIS_MOD09GQ

## License and citation

- License: proprietary
- Keywords: daily, global, mod09gq, modis, satellite-imagery, surface-reflectance, terra, usgs
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)
- [Cloud Score+ S2_HARMONIZED V1](/en/pages/4a61128e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
