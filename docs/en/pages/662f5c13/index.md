---
title: "iSDAsoil USDA Texture Class"
date: 2026-11-03 12:00:00
---

# iSDAsoil USDA Texture Class

<!-- imgpipe:hero -->
![iSDAsoil USDA Texture Class sample image](/img/datasets/662f5c13.jpg)

*Sample image from the Google Earth Engine data catalog (ISDASOIL/Africa/v1/texture_class); © the data provider.*
<!-- /imgpipe:hero -->

Original name: iSDAsoil USDA Texture Class

## What this dataset is

USDA Texture Class at soil depths of 0-20 cm and 20-50 cm.
In areas of dense jungle (generally over central Africa), model accuracy is
low and therefore artifacts such as banding (striping) might be seen.

Soil property predictions were made by
[Innovative Solutions for Decision Agriculture Ltd. (iSDA)](https://isda-africa.com/)
at 30 m pixel size using machine learning coupled with remote sensing data
and a training set of over 100,000 analyzed soil samples.

Further information can be found in the
[FAQ](https://www.isda-africa.com/isdasoil/faq/) and
[technical information documentation](https://www.isda-africa.com/isdasoil/technical-information/). To submit an issue or request support, please visit
[the iSDAsoil site](https://isda-africa.com/isdasoil).

## Coverage and time range

- Coverage: Africa
- Time range: 2001-01-01 to 2017-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| texture_0_20 | USDA Texture Class at 0-20 cm depth | 30 |  |
| texture_20_50 | USDA Texture Class at 20-50 cm depth | 30 |  |

## What you can use it for

- African soil property mapping
- Precision agriculture decisions
- Land degradation assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('ISDASOIL/Africa/v1/texture_class');
```

- Earth Engine ID: `ISDASOIL/Africa/v1/texture_class`
- Providers: iSDA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/ISDASOIL_Africa_v1_texture_class

## License and citation

- License: CC-BY-4.0
- Keywords: africa, aluminium, isda, soil
- Citation: Hengl, T., Miller, M.A.E., Kri&zcaron;an, J., et al. African soil properties and nutrients
mapped at 30 m spatial resolution using two-scale ensemble machine learning.
Sci Rep 11, 6130 (2021).
[doi:10.1038/s41598-021-85639-y](https://doi.org/10.1038/s41598-021-85639-y)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [iSDAsoil Bulk Density, <2mm Fraction](/pages/9e6d23d2/)
- [iSDAsoil Clay Content](/pages/b359c603/)
- [iSDAsoil Depth to Bedrock](/pages/d2d6b77f/)
- [iSDAsoil Effective Cation Exchange Capacity](/pages/c734392b/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
