---
title: "Estonia RGB Low Flying Orthophotos"
date: 2026-11-03 12:00:00
---

# Estonia RGB Low Flying Orthophotos

<!-- imgpipe:hero -->
![Estonia RGB Low Flying Orthophotos sample image](/img/datasets/e528fe2f.jpg)

*Sample image from the Google Earth Engine data catalog (Estonia/Maamet/orthos/rgb_low_flying); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Estonia RGB low flying orthophotos

## What this dataset is

Orthophotos are an aerial photo dataset covering Estonia.

An orthophoto is a processed aerial photo from which distortions caused
by terrain relief, camera tilt relative to the ground at the moment of
exposure and camera central projection are removed. A digital orthophoto
has a certain pixel size or resolution which shows the smallest
indivisible exposed area on the ground (Ground Sampling Distance, GSD).

Orthophotos have a nationwide coverage and correspond to the scale of
1:5000-1:10000 (pixel size 20-40 cm). Orthophotos for densely-populated
areas are produced with the pixel size of 10-16 cm.

The rgb_low_flying dataset has three bands covering densely-populated
areas: red, green, and blue.

For more information, please see the
[Estonia orthophotos documentation](https://geoportaal.maaamet.ee/eng/Spatial-Data/Orthophotos-p309.html)

## Coverage and time range

- Coverage: Estonia, densely-populated areas
- Time range: 1993-01-01 to 2021-06-16

## Resolution and specifications

- Spatial resolution: about 0.4 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| R | Red | 0.4 |  |
| G | Green | 0.4 |  |
| B | Blue | 0.4 |  |

## What you can use it for

- High-resolution aerial imagery base map
- Detailed urban and land use mapping
- Historical imagery comparison (since 1993)

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('Estonia/Maamet/orthos/rgb_low_flying');
```

- Earth Engine ID: `Estonia/Maamet/orthos/rgb_low_flying`
- Providers: Estonia orthophotos, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/Estonia_Maamet_orthos_rgb_low_flying

## License and citation

- License: proprietary
- Keywords: estonia, low-flying, orthophotos, rgb
- Citation: Map data: Estonian Land Board

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [Estonia RGB orthophotos](/pages/65b015a5/)
- [Estonia mono low flying orthophotos](/pages/ddf5edfa/)
- [Estonia mono orthophotos](/pages/baca66e9/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
