---
title: "Landsat 8 Level 2 Surface Reflectance and Surface Temperature"
date: 2026-11-03 12:00:00
---

# Landsat 8 Level 2 Surface Reflectance and Surface Temperature

<!-- imgpipe:hero -->
![Landsat 8 Level 2 Surface Reflectance and Surface Temperature sample image](/img/datasets/778e3960.jpg)

*Sample image from the Google Earth Engine data catalog (LANDSAT/LC08/C02/T1_L2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS Landsat 8 Level 2, Collection 2, Tier 1

## What this dataset is

This is the analysis-ready version of Landsat 8 imagery. Raw satellite images are hazed by the atmosphere; this Level 2 product has been atmospherically corrected and gives you two products you can use directly:

- **Surface reflectance** — how much sunlight the ground actually reflects, the right starting point for studying vegetation, water and cities;
- **Surface temperature** — how hot the ground is, used for urban heat islands, drought and similar work.

The data come from the OLI and TIRS sensors aboard Landsat 8. Each scene covers about 170 km × 183 km on a standardized reference grid (WRS-2). Surface reflectance is produced with the LaSRC algorithm; surface temperature uses a single-channel algorithm developed jointly by the Rochester Institute of Technology (RIT) and NASA's Jet Propulsion Laboratory (JPL).

Limitations noted by the data provider:

- Surface temperature requires both optical and thermal data, so **night-time scenes cannot be processed to surface temperature**;
- Some assets contain only surface reflectance — the temperature bands are then present but empty (`PROCESSING_LEVEL` is `L2SR`; assets with both are `L2SP`);
- Surface temperature relies on ASTER GED emissivity data, which is missing in some persistently cloudy regions — those areas have permanent gaps in the temperature bands;
- A known error exists in surface temperature retrievals near clouds and possibly cloud shadows (Cook et al., 2014).

## Coverage and time range

- Coverage: global land, tiled by WRS-2 scenes (about 170 km × 183 km each)
- Time range: 2013-03-18 to 2026-10-26

## Resolution and specifications

- Spatial resolution: 30 m (one pixel is about the size of a basketball court)
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength | Scale | Offset | Units |
| --- | --- | --- | --- | --- | --- | --- |
| SR_B1 | Band 1 (ultra blue, coastal aerosol) surface reflectance | 30 | 0.435-0.451 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B2 | Band 2 (blue) surface reflectance | 30 | 0.452-0.512 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B3 | Band 3 (green) surface reflectance | 30 | 0.533-0.590 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B4 | Band 4 (red) surface reflectance | 30 | 0.636-0.673 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B5 | Band 5 (near infrared) surface reflectance | 30 | 0.851-0.879 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B6 | Band 6 (shortwave infrared 1) surface reflectance | 30 | 1.566-1.651 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_B7 | Band 7 (shortwave infrared 2) surface reflectance | 30 | 2.107-2.294 &mu;m | 0.0000275 | -0.2 | dimensionless |
| SR_QA_AEROSOL | Aerosol attributes | 30 |  | — | — | — |
| ST_B10 | Band 10 surface temperature. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 | 10.60-11.19 &mu;m | 0.00341802 | 149.0 | K |
| ST_ATRAN | Atmospheric Transmittance. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.0001 | — | — |
| ST_CDIST | Pixel distance to cloud. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.01 | — | km |
| ST_DRAD | Downwelled Radiance. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.001 | — | W/(m²·sr·µm) |
| ST_EMIS | Emissivity of Band 10 estimated from ASTER GED. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.0001 | — | — |
| ST_EMSD | Emissivity standard deviation. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.0001 | — | — |
| ST_QA | Uncertainty of the Surface Temperature band. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.01 | — | K |
| ST_TRAD | Thermal band converted to radiance. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.001 | — | W/(m²·sr·µm) |
| ST_URAD | Upwelled Radiance. If `PROCESSING_LEVEL` is `L2SR`, this band is fully masked out | 30 |  | 0.001 | — | W/(m²·sr·µm) |
| QA_PIXEL | Pixel quality attributes generated from the CFMASK algorithm | 30 |  | — | — | — |
| QA_RADSAT | Radiometric saturation QA | 30 |  | — | — | — |

## Value scaling (convert first, then compute indices)

The band table stores raw DN values. Never compute indices from raw DN — convert each band first with its own scale and offset: true value = DN × scale + offset.

- **Surface reflectance (SR_B1–SR_B7)**: reflectance = DN × 0.0000275 − 0.2, dimensionless. Example: red band (SR_B4) DN 10000 → 0.075, near-infrared (SR_B5) DN 20000 → 0.35, NDVI = (0.35 − 0.075) / (0.35 + 0.075) ≈ 0.6471. Computing NDVI from raw DN gives 0.3333, which is wrong.
- **Surface temperature (ST_B10 only)**: temperature (K) = DN × 0.00341802 + 149.0. This formula applies to ST_B10 only — never apply it to the other ST auxiliary bands (each has its own scale, see the band table) or to QA bands.
- **QA and flag bands**: QA_PIXEL, QA_RADSAT and SR_QA_AEROSOL have no scale or offset; they are bitmasks/flags to be read bit by bit, not scaled.
- **Mask and NoData**: masked pixels are NoData and take no part in computations; keep the original mask when scaling. Assets with `PROCESSING_LEVEL` `L2SR` contain surface reflectance only and no surface temperature — all ST bands are fully masked out, so do not use ST_B10 for them.
- **Negative reflectance and the NDVI edge case**: scaling can produce negative reflectance; the example keeps negative values and does not clip them. It does not use `normalizedDifference` (which additionally masks any pixel where either input is negative); NDVI is computed with `expression` instead, explicitly masking only pixels where the denominator (NIR + red) is 0, keeping all other pixels and the original mask.

Minimal copyable example (Earth Engine JavaScript: load → convert → NDVI):

```js
var img = ee.ImageCollection('LANDSAT/LC08/C02/T1_L2')
  .filterBounds(ee.Geometry.Point([116.4, 39.9]))
  .filterDate('2024-06-01', '2024-09-01')
  .sort('CLOUD_COVER')
  .first();

// Scale only the SR reflectance bands; QA bands are not scaled, masks are kept
var sr = img.select('SR_B.').multiply(0.0000275).add(-0.2);
// Keep the original mask, keep negative values, mask only a zero denominator:
// do not use normalizedDifference (it additionally masks any pixel where
// either input is negative); compute NDVI with expression instead
var red = sr.select('SR_B4');
var nir = sr.select('SR_B5');
var ndvi = nir.expression('(nir - red) / (nir + red)', {nir: nir, red: red})
  .updateMask(nir.add(red).neq(0))
  .updateMask(red.mask())
  .rename('NDVI');
// Red DN 10000 → 0.075, NIR DN 20000 → 0.35, NDVI ≈ 0.6471

// Convert ST_B10 separately when surface temperature is needed (unit: K);
// this band is fully masked out in L2SR assets
var lstK = img.select('ST_B10').multiply(0.00341802).add(149.0);
print('NDVI', ndvi);
```

## What you can use it for

- Vegetation monitoring, forest change and cropland mapping (the reflectance bands are the basis for indices such as NDVI)
- Tracking lakes, rivers and flood extent
- Monitoring urban expansion and land-use change
- Urban heat island, drought and irrigation studies with the surface temperature band

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('LANDSAT/LC08/C02/T1_L2');
```

- Earth Engine ID: `LANDSAT/LC08/C02/T1_L2`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2
- The underlying files are also available from a public Google Cloud Storage bucket on a requester-pays basis: [gee-public-data-landsat](https://console.cloud.google.com/storage/browser/gee-public-data-landsat), indexed in BigQuery as `earth-engine-public-data.geo_index.landsat_c2_index`

## License and citation

- License: Public domain (USGS). Landsat data released by USGS may be used and redistributed without restriction. Official terms: [USGS data citation](https://www.usgs.gov/centers/eros/data-citation)
- Attribution: crediting the "USGS/NASA Landsat Program" is the recommended credit line; it is not a licence condition.
- Platform access costs: the data itself is free. Access through commercial clouds (for example the requester-pays Google Cloud bucket noted above) may incur that platform's own storage/egress charges — a platform cost, not a licence restriction.
- Keywords: cfmask, cloud, fmask, global, l8sr, landsat, lasrc, lc08, lst, reflectance, satellite-imagery, sr, usgs

## Related datasets

- [USGS Landsat 8 Collection 2 Tier 1 Raw Scenes](/pages/080f10d0/)
- [USGS Landsat 8 Collection 2 Tier 1 TOA Reflectance](/pages/29f40295/)
- [USGS Landsat 8 Collection 2 Tier 1 and Real-Time data Raw Scenes](/pages/46395cc0/)
- [USGS Landsat 8 Collection 2 Tier 1 and Real-Time data TOA Reflectance](/pages/7cb7b9ea/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
