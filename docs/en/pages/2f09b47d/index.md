---
title: "Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA) [deprecated]"
date: 2026-11-03 12:00:00
---

# Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA) [deprecated]

<!-- imgpipe:hero -->
![Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA) [deprecated] sample image](/img/datasets/2f09b47d.jpg)

*Sample image from the Google Earth Engine data catalog (COPERNICUS/S2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA) [deprecated]

## What this dataset is

See also collection COPERNICUS/S2_HARMONIZED, which shifts data with PROCESSING_BASELINE '04.00' or above (after 2022-01-25) to be in the same range as in older scenes.

Sentinel-2 is a wide-swath, high-resolution, multi-spectral imaging mission supporting Copernicus Land Monitoring studies, including the monitoring of vegetation, soil and water cover, as well as observation of inland waterways and coastal areas.

The Sentinel-2 data contain 13 UINT16 spectral bands representing TOA reflectance scaled by 10000. See the [Sentinel-2 User Handbook](https://sentinel.esa.int/documents/247904/685211/Sentinel-2_User_Handbook) for details. QA60 is a bitmask band that contained rasterized cloud mask polygons until Feb 2022, when these polygons stopped being produced. Starting in February 2024, legacy-consistent QA60 bands are constructed from the MSK_CLASSI cloud classification bands. For more details, [see the full explanation of how cloud masks are computed](https://sentinel.esa.int/web/sentinel/technical-guides/sentinel-2-msi/level-1c/cloud-masks).

Each Sentinel-2 product (zip archive) may contain multiple granules, and each granule becomes a separate Earth Engine asset. EE asset ids for Sentinel-2 assets have the format COPERNICUS/S2/20151128T002653_20151128T102149_T56MNN: the first numeric part is the sensing date and time, the second numeric part is the product generation date and time, and the final 6-character string is a unique granule identifier indicating its UTM grid reference (see [MGRS](https://en.wikipedia.org/wiki/Military_Grid_Reference_System)).

The Level-2 data produced by ESA can be found in the collection [COPERNICUS/S2_SR](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR).

For datasets to assist with cloud and/or cloud shadow detection, see [COPERNICUS/S2_CLOUD_PROBABILITY](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_CLOUD_PROBABILITY) and [GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_CLOUD_SCORE_PLUS_V1_S2_HARMONIZED).

For more details on Sentinel-2 radiometric resolution, [see this page](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-2-msi/resolutions/radiometric). Note: this collection is marked deprecated; the harmonized collection is recommended.

## Coverage and time range

- Coverage: Global land and coastal areas
- Time range: 2015-06-27 to 2026-11-03

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B1 | Aerosols | 60 | 443.9nm (S2A) / 442.3nm (S2B) |
| B2 | Blue | 10 | 496.6nm (S2A) / 492.1nm (S2B) |
| B3 | Green | 10 | 560nm (S2A) / 559nm (S2B) |
| B4 | Red | 10 | 664.5nm (S2A) / 665nm (S2B) |
| B5 | Red Edge 1 | 20 | 703.9nm (S2A) / 703.8nm (S2B) |
| B6 | Red Edge 2 | 20 | 740.2nm (S2A) / 739.1nm (S2B) |
| B7 | Red Edge 3 | 20 | 782.5nm (S2A) / 779.7nm (S2B) |
| B8 | NIR | 10 | 835.1nm (S2A) / 833nm (S2B) |
| B8A | Red Edge 4 | 20 | 864.8nm (S2A) / 864nm (S2B) |
| B9 | Water vapor | 60 | 945nm (S2A) / 943.2nm (S2B) |
| B10 | Cirrus | 60 | 1373.5nm (S2A) / 1376.9nm (S2B) |
| B11 | SWIR 1 | 20 | 1613.7nm (S2A) / 1610.4nm (S2B) |
| B12 | SWIR 2 | 20 | 2202.4nm (S2A) / 2185.7nm (S2B) |
| QA10 | Always empty | 10 |  |
| QA20 | Always empty | 20 |  |
| QA60 | Cloud mask. Masked out between February 2022 and February 2024. | 60 |  |
| MSK_CLASSI_OPAQUE | Opaque clouds classification band (0=no clouds, 1=clouds). Masked out before February 2024. | 60 |  |
| MSK_CLASSI_CIRRUS | Cirrus clouds classification band (0=no clouds, 1=clouds). Masked out before February 2024. | 60 |  |
| MSK_CLASSI_SNOW_ICE | Snow/ice classification band (0=no snow/ice, 1=snow/ice). Masked out before February 2024. | 60 |  |

## What you can use it for

- Top-of-atmosphere reflectance for custom atmospheric correction
- Long Sentinel-2 time series (legacy range)
- Vegetation, soil and water monitoring

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('COPERNICUS/S2');
```

- Earth Engine ID: `COPERNICUS/S2`
- Providers: European Union/ESA/Copernicus, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2

## License and citation

- License: proprietary
- Keywords: copernicus, esa, eu, msi, radiance, satellite-imagery, sentinel
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ASTER L1T Radiance](/en/pages/b48e6fb4/)
- [Landsat 8 Level 2 Surface Reflectance and Surface Temperature](/en/pages/778e3960/)
- [Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA)](/en/pages/07bc7cbd/)
- [Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)](/en/pages/0620c27d/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
