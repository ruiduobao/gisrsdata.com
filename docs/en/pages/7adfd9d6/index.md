---
title: "USGS Landsat 7 Level 2, Collection 2, Tier 2"
date: 2026-11-03 12:00:00
---

# USGS Landsat 7 Level 2, Collection 2, Tier 2

<!-- imgpipe:hero -->
![USGS Landsat 7 Level 2, Collection 2, Tier 2 sample image](/img/datasets/7adfd9d6.jpg)

*Sample image from the Google Earth Engine data catalog (LANDSAT/LE07/C02/T2_L2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USGS Landsat 7 Level 2, Collection 2, Tier 2

## What this dataset is

This dataset contains atmospherically corrected
surface reflectance and land surface temperature derived from the data
produced by the Landsat 7 ETM+ sensor.
These images contain 4 visible and near-infrared (VNIR) bands and
2 short-wave infrared (SWIR) bands processed to orthorectified surface
reflectance, and one thermal infrared (TIR) band processed to orthorectified
surface temperature. They also contain intermediate bands used in
calculation of the ST products, as well as QA bands.

Landsat 7 SR products are created with the Landsat Ecosystem Disturbance
Adaptive Processing System (LEDAPS) algorithm (version 3.4.0).
All Collection 2 ST products are created with a single-channel algorithm
jointly created by the Rochester Institute of Technology (RIT) and
National Aeronautics and Space Administration (NASA)
Jet Propulsion Laboratory (JPL).

Strips of collected data are packaged into overlapping \"scenes\" covering approximately
170km x 183km using a [standardized reference grid](https://landsat.gsfc.nasa.gov/about/worldwide-reference-system).

Some assets have only SR data, in which case ST bands are present but empty.
For assets with both ST and SR bands, 'PROCESSING_LEVEL' is set to 'L2SP'.
For assets with only SR bands, 'PROCESSING_LEVEL' is set to 'L2SR'.

[Additional documentation and usage examples.](/earth-engine/guides/landsat)

Landsat Collection 2 files are publicly available in a [Google Cloud Storage
bucket](https://console.cloud.google.com/storage/browser/gee-public-data-landsat)
on requester-pays basis. The files are indexed in a regularly updated
BigQuery table for ease of analysis:
[earth-engine-public-data.geo_index.landsat_c2_index](https://console.cloud.google.com/bigquery?project=earth-engine-public-data&earth-engine-public-data!2sgeo_index=&inv=1&invt=Ab4V5A&ws=!1m5!1m4!4m3!1searth-engine-public-data!2sgeo_index!3slandsat_c2_index).

Data provider notes:

* Data products must contain both optical and thermal data to be
  successfully processed to surface temperature, as ASTER NDVI is
  required to temporally adjust the ASTER GED product to the target Landsat
  scene. Therefore, night time acquisitions cannot be processed to
  surface temperature.

* A known error exists in the surface temperature retrievals relative
  to clouds and possibly cloud shadows. The characterization of these
  issues has been documented by
  [Cook et al., (2014)](https://doi.org/10.3390/rs61111244).

* ASTER GED contains areas of missing mean emissivity data required for
  successful ST product generation. If there is missing ASTER GED
  information, there will be missing ST data in those areas.

* The ASTER GED dataset is created from all clear-sky pixels of ASTER scenes
  acquired from 2000 through 2008. While this dataset has a global spatial
  extent, there are areas missing mean emissivity information due to
  persistent cloud contamination in the ASTER measurements.

* The USGS further screens unphysical values (emissivity < 0.6) in ASTER
  GED to remove any emissivity underestimation due to undetected clouds. For
  any given pixel with no ASTER GED input or unphysical emissivity value,
  the resulting Landsat ST products have missing pixels. The missing Landsat
  ST pixels will be consistent through time (1982-present) given the static
  nature of ASTER GED mean climatology data. For more information refer to
  [landsat-collection-2-surface-temperature-data-gaps-due-missing](https://www.usgs.gov/landsat-missions/landsat-collection-2-surface-temperature-data-gaps-due-missing-aster-ged)

Note that [Landsat 7's orbit has been drifting to an earlier acquisition time since
2017](https://www.sciencedirect.com/science/article/pii/S2666017221000134?via%3Dihub).

## Coverage and time range

- Coverage: Coverage: global; time span: 1999 to 2024; resolution: 30 m.
- Time range: 1999-05-28 to 2024-01-19

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| SR_B1 | Band 1 (blue) surface reflectance | 30 | 0.45-0.52 &mu;m |
| SR_B2 | Band 2 (green) surface reflectance | 30 | 0.52-0.60 &mu;m |
| SR_B3 | Band 3 (red) surface reflectance | 30 | 0.63-0.69 &mu;m |
| SR_B4 | Band 4 (near infrared) surface reflectance | 30 | 0.77-0.90 &mu;m |
| SR_B5 | Band 5 (shortwave infrared 1) surface reflectance | 30 | 1.55-1.75 &mu;m |
| SR_B7 | Band 7 (shortwave infrared 2) surface reflectance | 30 | 2.08-2.35 &mu;m |
| SR_ATMOS_OPACITY | A general interpretation of atmospheric opacity generated by LEDAPS and based on the radiance viewed over Dark Dense Vegetation (DDV) within the scene. A general interpretation of atmospheric opacity is that values (after scaling by 0.001 is applied) less than 0.1 are clear, 0.1-0.3 are average, and values greater than 0.3 indicate haze or other cloud situations. SR values from pixels with high atmospheric opacity will be less reliable, especially under high solar zenith angle conditions. The SR_ATMOS_OPACITY band is provided for advanced users and for product quality assessment and has not been validated. Most users are advised to instead use the QA_PIXEL band information for cloud discrimination. | 30 |  |
| SR_CLOUD_QA | Cloud Quality Assessment | 30 |  |
| ST_B6 | Band 6 surface temperature. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 | 10.40-12.50 &mu;m |
| ST_ATRAN | Atmospheric Transmittance. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_CDIST | Pixel distance to cloud. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_DRAD | Downwelled Radiance. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_EMIS | Emissivity estimated from ASTER GED. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_EMSD | Emissivity standard deviation. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_QA | Uncertainty of the Surface Temperature band. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_TRAD | Thermal band converted to radiance. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| ST_URAD | Upwelled Radiance. If 'PROCESSING_LEVEL' is set to 'L2SR', this band is fully masked out. | 30 |  |
| QA_PIXEL | Pixel quality attributes generated from the CFMASK algorithm. | 30 |  |
| QA_RADSAT | Radiometric saturation QA | 30 |  |

## What you can use it for

- Landsat image search and analysis
- Surface reflectance and land surface temperature applications
- Long time-series land-cover monitoring

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('LANDSAT/LE07/C02/T2_L2');
```

- Earth Engine ID: `LANDSAT/LE07/C02/T2_L2`
- Providers: USGS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LE07_C02_T2_L2

## License and citation

- License: proprietary
- Keywords: cfmask, cloud, etm, fmask, global, landsat, lasrc, le07, lst, reflectance, satellite-imagery, sr, usgs
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [USGS Landsat 7 Collection 2 Tier 1 Raw Scenes](/pages/809111b6/)
- [USGS Landsat 7 Collection 2 Tier 1 TOA Reflectance](/pages/1810cfa0/)
- [USGS Landsat 7 Collection 2 Tier 1 and Real-Time data Raw Scenes](/pages/50ce2d44/)
- [USGS Landsat 7 Collection 2 Tier 1 and Real-Time data TOA Reflectance](/pages/5228855d/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
