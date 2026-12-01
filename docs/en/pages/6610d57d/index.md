---
title: "ALOS DSM: Global 30m  v3.2 [deprecated]"
date: 2026-11-03 12:00:00
---

# ALOS DSM: Global 30m  v3.2 [deprecated]

<!-- imgpipe:hero -->
![ALOS DSM: Global 30m  v3.2 [deprecated] sample image](/img/datasets/6610d57d.jpg)

*Sample image from the Google Earth Engine data catalog (JAXA/ALOS/AW3D30/V3_2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: ALOS DSM: Global 30m  v3.2 [deprecated]

## What this dataset is

ALOS World 3D - 30m (AW3D30) is a global digital surface
model (DSM) dataset with a horizontal resolution of approximately
30 meters (1 arcsec mesh). The dataset is based on the DSM dataset
(5-meter mesh version) of the [World 3D Topographic Data](https://www.aw3d.jp/en/).
More details are available in the dataset [documentation](https://www.eorc.jaxa.jp/ALOS/en/aw3d30/aw3d30v11_format_e.pdf).

Version 3.2, released in January 2021, is an improved version created by reconsidering
the format in the high latitude area, auxiliary data, and processing method. Different pixel
spacing for each latitude zone was adopted at high latitude area. Coastline data, which is one
of the auxiliary datasets, was changed, and new supplementary data was used. In addition, as a
source data for Japan, AW3D version 3 was also used. Furthermore, the method of detecting
anomalous values in the process was improved.

Note: See the code example for the recommended way of computing slope.
Unlike most DEMs in Earth Engine, this is an image collection due to
multiple resolutions of source files that make it impossible to mosaic them
into a single asset, so the slope computations need a reprojection.

The AW3D DSM elevation is calculated by an image matching process
that uses a stereo pair of optical images. Clouds, snow, and ice are
automatically identified during processing and applied the
mask information. However, mismatched points sometimes
remain especially surrounding (or at the edges of) clouds, snow,
and ice areas, which cause some height errors in the final DSM.

Here are some example areas with data values outside of valid elevation
range. Impossibly low negative values are concentrated in Antarctica around
(-63.77, -61.660), (-77.22, -150.27), and (-73.29, 168.14); in Indonesia
around (-5.36, 134.55); in Brazil around (-1.667113844, -50.6269684);
and in Peru around (-10.45048137, -75.39459876) with approximate values of
-1013, -998, -635, and -610 respectively. Impossibly high
positive values are found in several locations in the Arctic around
(79.83, -77.67) and (69.54, -75.42); in Fiji around (-16.58, 179.44)
and (-18.96, 178.39); and in Nepal around (28.50, 84.56) with
approximate values of 15369, 15213, and 10900 respectively.

## Coverage and time range

- Coverage: Coverage: global; time span: 24 January 2006 to 12 May 2011 (source data period); resolution: 30 m.
- Time range: 2006-01-24 to 2011-05-12

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| DSM | Height above sea level. Signed 16 bits. Elevation (in meter) converted from the ellipsoidal height based on ITRF97 and GRS80, using EGM96&#8224;1 geoid model. | 30 |  |
| STK | Stacking number of the scene unit DSM used in producing DSM. The band is derived by resampling the stacking number for 5m resolution DSM to 30m resolution. | 30 |  |
| MSK | 8-bit mask for the band. | 30 |  |

## What you can use it for

- Terrain analysis and geomorphology
- Hydrological modelling and watershed delineation
- Orthorectification and 3D visualisation

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('JAXA/ALOS/AW3D30/V3_2');
```

- Earth Engine ID: `JAXA/ALOS/AW3D30/V3_2`
- Providers: JAXA Earth Observation Research Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/JAXA_ALOS_AW3D30_V3_2

## License and citation

- License: proprietary
- Keywords: alos, dem, elevation, elevation-topography, geophysical, jaxa, topography
- Citation: T. Tadono, H. Ishida, F. Oda, S. Naito, K. Minakawa, H. Iwamoto
: Precise Global DEM Generation By ALOS PRISM, ISPRS Annals of
the Photogrammetry, Remote Sensing and Spatial Information Sciences,
Vol.II-4, pp.71-76, 2014. [PDF file](https://www.isprs-ann-photogramm-remote-sens-spatial-inf-sci.net/II-4/71/2014/isprsannals-II-4-71-2014.pdf)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ALOS DSM: Global 30m  v4.1](/pages/774620fb/)
- [ALOS DSM: Global 30m v1.1 [deprecated]](/pages/8561707f/)
- [ALOS DSM: Global 30m v2.1 [deprecated]](/pages/4e1fdf4b/)
- [ALOS DSM: Global 30m v2.2 [deprecated]](/pages/f8b280da/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
