---
title: "HLSL30: HLS-2 Landsat Operational Land Imager Surface Reflectance and TOA Brightness Daily Global 30m"
date: 2026-11-03 12:00:00
---

# HLSL30: HLS-2 Landsat Operational Land Imager Surface Reflectance and TOA Brightness Daily Global 30m

<!-- imgpipe:hero -->
![HLSL30: HLS-2 Landsat Operational Land Imager Surface Reflectance and TOA Brightness Daily Global 30m sample image](/img/datasets/7a357ddf.jpg)

*Sample image from the Google Earth Engine data catalog (NASA/HLS/HLSL30/v002); © the data provider.*
<!-- /imgpipe:hero -->

Original name: HLSL30: HLS-2 Landsat Operational Land Imager Surface Reflectance and TOA Brightness Daily Global 30m

## What this dataset is

The Harmonized Landsat Sentinel-2 (HLS) project provides consistent surface
reflectance (SR) and top of atmosphere (TOA) brightness data from a virtual
constellation of satellite sensors. The Operational Land Imager (OLI) is
housed aboard the joint NASA/USGS Landsat 8 and Landsat 9 satellites, while
the Multi-Spectral Instrument (MSI) is mounted aboard Europe's Copernicus
Sentinel-2A and Sentinel-2B satellites. The combined measurement enables
global observations of the land every 2 to 3 days at 30m spatial
resolution.
The HLS project uses a set of algorithms
to obtain seamless products from OLI and MSI that include atmospheric
correction, cloud and cloud-shadow masking, spatial co-registration and
common gridding, illumination and view angle normalization, and spectral
bandpass adjustment.

The HLS project distributes data as two separate products: HLSL30
(Landsat 8/9) and HLSS30 (Sentinel-2 A/B). They both provide 30m Nadir
Bidirectional Reflectance Distribution Function (BRDF), Adjusted Reflectance
(NBAR).

* [General Documentation](https://lpdaac.usgs.gov/products/hlsl30v002/)
* S30 catalog link: [NASA/HLS/HLSS30/v002](NASA_HLS_HLSS30_v002)

## Coverage and time range

- Coverage: Coverage: global; time span: 2013 to 2026; resolution: 30 m.
- Time range: 2013-04-11 to 2026-10-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| B1 | Coastal Aerosol | 30 |  |
| B2 | Blue | 30 |  |
| B3 | Green | 30 |  |
| B4 | Red | 30 |  |
| B5 | NIR | 30 |  |
| B6 | SWIR1 | 30 |  |
| B7 | SWIR2 | 30 |  |
| B9 | Cirrus | 30 |  |
| B10 | TIRS1 | 30 |  |
| B11 | TIRS2 | 30 |  |
| Fmask | Quality Bits | 30 |  |
| SZA | Sun Zenith Angle | 30 |  |
| SAA | Sun Azimuth Angle | 30 |  |
| VZA | View Zenith Angle | 30 |  |
| VAA | View Azimuth Angle | 30 |  |

## What you can use it for

- Surface reflectance and vegetation monitoring
- Land use and cover change
- Joint Landsat and Sentinel-2 analysis

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('NASA/HLS/HLSL30/v002');
```

- Earth Engine ID: `NASA/HLS/HLSL30/v002`
- Providers: NASA LP DAAC, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/NASA_HLS_HLSL30_v002
* [User's Guide](https://lpdaac.usgs.gov/documents/1698/HLS_User_Guide_V2.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://lpdaac.usgs.gov/documents/769/HLS_ATBD_V15_provisional.pdf)

## License and citation

- License: proprietary
- Keywords: landsat, nasa, satellite-imagery, sentinel, usgs
- Citation: Masek, J., Ju, J., Roger, J., Skakun, S., Vermote, E., Claverie, M., Dungan,
J., Yin, Z., Freitag, B., Justice, C. (2021). HLS Operational Land Imager
Surface Reflectance and TOA Brightness Daily Global 30m v2.0 [Data set].
NASA EOSDIS Land Processes Distributed Active Archive Center.
Accessed 2023-09-12 from https://doi.org/10.5067/HLS/HLSL30.002


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [HLSS30: HLS Sentinel-2 Multi-spectral Instrument Surface Reflectance Daily Global 30m](/pages/5c17c33d/)
- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
