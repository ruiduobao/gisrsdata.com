---
title: "iSDAsoil Effective Cation Exchange Capacity"
date: 2026-11-03 12:00:00
---

# iSDAsoil Effective Cation Exchange Capacity

<!-- imgpipe:hero -->
![iSDAsoil Effective Cation Exchange Capacity sample image](/img/datasets/c734392b.jpg)

*Sample image from the Google Earth Engine data catalog (ISDASOIL/Africa/v1/cation_exchange_capacity); © the data provider.*
<!-- /imgpipe:hero -->

Original name: iSDAsoil Effective Cation Exchange Capacity

## What this dataset is

Effective Cation Exchange Capacity predicted mean and standard deviation
at soil depths of 0-20 cm and 20-50 cm,

Pixel values must be back-transformed with `exp(x/10)-1`.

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
| mean_0_20 | Effective Cation Exchange Capacity, predicted mean at 0-20 cm depth | 30 |  |
| mean_20_50 | Effective Cation Exchange Capacity, predicted mean at 20-50 cm depth | 30 |  |
| stdev_0_20 | Effective Cation Exchange Capacity, standard deviation at 0-20 cm depth | 30 |  |
| stdev_20_50 | Effective Cation Exchange Capacity, standard deviation at 20-50 cm depth | 30 |  |

## What you can use it for

- African soil property mapping
- Precision agriculture decisions
- Land degradation assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('ISDASOIL/Africa/v1/cation_exchange_capacity');
```

- Earth Engine ID: `ISDASOIL/Africa/v1/cation_exchange_capacity`
- Providers: iSDA, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/ISDASOIL_Africa_v1_cation_exchange_capacity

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
- [iSDAsoil Extractable Calcium](/pages/1e6a6374/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
