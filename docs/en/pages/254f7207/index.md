---
title: "iSDAsoil Fertility Capability Classification"
date: 2026-11-03 12:00:00
---

# iSDAsoil Fertility Capability Classification

<!-- imgpipe:hero -->
![iSDAsoil Fertility Capability Classification sample image](/img/datasets/254f7207.jpg)

*Sample image from the Google Earth Engine data catalog (ISDASOIL/Africa/v1/fcc); © the data provider.*
<!-- /imgpipe:hero -->

Original name: iSDAsoil Fertility Capability Classification

## What this dataset is

Soil fertility capability classification derived using slope, chemical,
and physical soil properties.  For more information about this layer, please
visit [this page](https://www.isda-africa.com/isdasoil/faq/#faq7).

The classes for the 'fcc' band apply to pixel values that must be
back-transformed with `x modulo 3000`.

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
| fcc | Fertility Capability Classification.  Styling has been made according to the number of fertility constraints:  * 0 constraints: #1a9641 * 1 constraint: #fff1af * 2 constraints: #feb66a * 3 constraints: #f3854e * 4 constraints: #e54f35 * 5 or more constraints: #d7191c | 30 |  |

## What you can use it for

- African soil property mapping
- Precision agriculture decisions
- Land degradation assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('ISDASOIL/Africa/v1/fcc');
```

- Earth Engine ID: `ISDASOIL/Africa/v1/fcc`
- Providers: iSDA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/ISDASOIL_Africa_v1_fcc

## License and citation

- License: CC-BY-4.0
- Keywords: africa, fcc, isda, soil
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
