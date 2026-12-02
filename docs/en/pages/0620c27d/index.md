---
title: "Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)"
date: 2026-11-03 12:00:00
---

# Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)

<!-- imgpipe:hero -->
![Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR) sample image](/img/datasets/0620c27d.jpg)

*Sample image from the Google Earth Engine data catalog (COPERNICUS/S2_SR_HARMONIZED); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-2A (SR)

## What this dataset is

After 2022-01-25, Sentinel-2 scenes with PROCESSING_BASELINE '04.00' or above have their DN (value) range shifted by 1000. The HARMONIZED collection shifts data in newer scenes to be in the same range as in older scenes.

Sentinel-2 is a wide-swath, high-resolution, multi-spectral imaging mission supporting Copernicus Land Monitoring studies, including the monitoring of vegetation, soil and water cover, as well as observation of inland waterways and coastal areas.

The Sentinel-2 L2 data are downloaded from CDSE. They were computed by running sen2cor. WARNING: 2017-2018 L2 coverage in the EE collection is not yet global. The assets contain 12 UINT16 spectral bands representing SR scaled by 10000 (unlike in L1 data, there is no B10). There are also several more L2-specific bands (see band list for details). See the [Sentinel-2 User Handbook](https://sentinel.esa.int/documents/247904/685211/Sentinel-2_User_Handbook) for details.

QA60 is a bitmask band that contained rasterized cloud mask polygons until 2022-01-25, when these polygons stopped being produced. Starting 2024-02-28, legacy-consistent QA60 bands are constructed from the MSK_CLASSI cloud classification bands. For more details, [see the full explanation of how cloud masks are computed](https://sentinel.esa.int/web/sentinel/technical-guides/sentinel-2-msi/level-1c/cloud-masks).

EE asset ids for Sentinel-2 L2 assets have the format COPERNICUS/S2_SR/20151128T002653_20151128T102149_T56MNN: the first numeric part is the sensing date and time, the second numeric part is the product generation date and time, and the final 6-character string is a unique granule identifier indicating its UTM grid reference (see [MGRS](https://en.wikipedia.org/wiki/Military_Grid_Reference_System)).

For datasets to assist with cloud and/or cloud shadow detection, see [COPERNICUS/S2_CLOUD_PROBABILITY](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_CLOUD_PROBABILITY) and [GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_CLOUD_SCORE_PLUS_V1_S2_HARMONIZED).

For more details on Sentinel-2 radiometric resolution, [see this page](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-2-msi/resolutions/radiometric).

## Coverage and time range

- Coverage: Global land and coastal areas
- Time range: 2017-03-28 to 2026-11-03

## Resolution and specifications

- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength | Scale | Units |
| --- | --- | --- | --- | --- | --- |
| B1 | Aerosols | 60 | 443.9nm (S2A) / 442.3nm (S2B) | 0.0001 | dimensionless |
| B2 | Blue | 10 | 496.6nm (S2A) / 492.1nm (S2B) | 0.0001 | dimensionless |
| B3 | Green | 10 | 560nm (S2A) / 559nm (S2B) | 0.0001 | dimensionless |
| B4 | Red | 10 | 664.5nm (S2A) / 665nm (S2B) | 0.0001 | dimensionless |
| B5 | Red Edge 1 | 20 | 703.9nm (S2A) / 703.8nm (S2B) | 0.0001 | dimensionless |
| B6 | Red Edge 2 | 20 | 740.2nm (S2A) / 739.1nm (S2B) | 0.0001 | dimensionless |
| B7 | Red Edge 3 | 20 | 782.5nm (S2A) / 779.7nm (S2B) | 0.0001 | dimensionless |
| B8 | NIR | 10 | 835.1nm (S2A) / 833nm (S2B) | 0.0001 | dimensionless |
| B8A | Red Edge 4 | 20 | 864.8nm (S2A) / 864nm (S2B) | 0.0001 | dimensionless |
| B9 | Water vapor | 60 | 945nm (S2A) / 943.2nm (S2B) | 0.0001 | dimensionless |
| B11 | SWIR 1 | 20 | 1613.7nm (S2A) / 1610.4nm (S2B) | 0.0001 | dimensionless |
| B12 | SWIR 2 | 20 | 2202.4nm (S2A) / 2185.7nm (S2B) | 0.0001 | dimensionless |
| AOT | Aerosol Optical Thickness | 10 |  | 0.001 | — |
| WVP | Water Vapor Pressure. The height the water would occupy if the vapor were condensed into liquid and spread evenly across the column. | 10 |  | 0.001 | cm |
| SCL | Scene Classification Map (The "No Data" value of 0 is masked out) | 20 |  | — | — |
| TCI_R | True Color Image, Red channel | 10 |  | — | — |
| TCI_G | True Color Image, Green channel | 10 |  | — | — |
| TCI_B | True Color Image, Blue channel | 10 |  | — | — |
| MSK_CLDPRB | Cloud Probability Map (missing in some products) | 20 |  | — | — |
| MSK_SNWPRB | Snow Probability Map (missing in some products) | 10 |  | — | — |
| QA10 | Always empty | 10 |  | — | — |
| QA20 | Always empty | 20 |  | — | — |
| QA60 | Cloud mask. Masked out between 2022-01-25 to 2024-02-28 inclusive. | 60 |  | — | — |
| MSK_CLASSI_OPAQUE | Opaque clouds classification band (0=no clouds, 1=clouds). Masked out before February 2024. | 60 |  | — | — |
| MSK_CLASSI_CIRRUS | Cirrus clouds classification band (0=no clouds, 1=clouds). Masked out before February 2024. | 60 |  | — | — |
| MSK_CLASSI_SNOW_ICE | Snow/ice classification band (0=no snow/ice, 1=snow/ice). Masked out before February 2024. | 60 |  | — | — |

## Value scaling (convert first, then compute indices)

- **Reflectance bands (B1–B12)**: reflectance = DN × 0.0001 (the “scaled by 10000” storage noted above), with no offset. Example: red band (B4) DN 2500 → 0.25, near-infrared (B8) DN 7500 → 0.75.
- **AOT and WVP**: their scale is 0.001 (WVP unit: cm), different from the reflectance bands — do not mix them up.
- **QA and classification bands are not scaled**: QA60, SCL, TCI and MSK_* bands have no scale — never multiply them by 0.0001. Read QA60 bit by bit as a cloud mask and SCL by class value (0 is NoData and masked out); masked pixels take no part in computations.

Minimal copyable example (Earth Engine JavaScript: load → convert → NDVI):

```js
var img = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED')
  .filterBounds(ee.Geometry.Point([116.4, 39.9]))
  .filterDate('2024-06-01', '2024-09-01')
  .sort('CLOUDY_PIXEL_PERCENTAGE')
  .first();

// Scale only the reflectance bands B1–B12; QA60, SCL and other bands stay unscaled
var sr = img.select('B.*').multiply(0.0001);
var ndvi = sr.normalizedDifference(['B8', 'B4']).rename('NDVI');
print('NDVI', ndvi);
```

## What you can use it for

- Surface reflectance time series with a consistent value range
- Vegetation and land-cover analysis without own atmospheric correction
- Cloud screening with SCL and MSK bands

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('COPERNICUS/S2_SR_HARMONIZED');
```

- Earth Engine ID: `COPERNICUS/S2_SR_HARMONIZED`
- Providers: European Union/ESA/Copernicus, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED

## License and citation

- License: Copernicus Sentinel dedicated open terms — free, full and open access to Sentinel data. This is a dedicated Copernicus licence, not CC and not public domain. Official FAQ: [CDSE FAQ](https://documentation.dataspace.copernicus.eu/FAQ.html)
- Attribution (required, use the sentence matching the case): for communicating or distributing the original data to the public — "Contains Copernicus Sentinel data [year]"; for adapted data — "Contains modified Copernicus Sentinel data [year]" (wording per the CDSE FAQ).
- Scope note: these EO data terms do not extend to portal/website artwork or other website material.
- Platform access costs: download via CDSE is free with registration; third-party platforms apply their own terms, which are not part of the data licence.
- Keywords: copernicus, esa, eu, msi, reflectance, satellite-imagery, sentinel, sr
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ASTER L1T Radiance](/en/pages/b48e6fb4/)
- [Landsat 8 Level 2 Surface Reflectance and Surface Temperature](/en/pages/778e3960/)
- [Harmonized Sentinel-2 MSI: MultiSpectral Instrument, Level-1C (TOA)](/en/pages/07bc7cbd/)
- [Sentinel-1 SAR GRD: C-band Ground Range Detected (log scaling)](/en/pages/5986ee6b/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
