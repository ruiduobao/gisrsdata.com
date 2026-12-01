---
title: "Global PALSAR-2/PALSAR Yearly Mosaic, version 1"
date: 2026-11-03 12:00:00
---

# Global PALSAR-2/PALSAR Yearly Mosaic, version 1

<!-- imgpipe:hero -->
![Global PALSAR-2/PALSAR Yearly Mosaic, version 1 sample image](/img/datasets/03cf5a7a.jpg)

*Sample image from the Google Earth Engine data catalog (JAXA/ALOS/PALSAR/YEARLY/SAR); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Global PALSAR-2/PALSAR Yearly Mosaic, version 1

## What this dataset is

A newer version of this dataset with data for 2015-2021 can be found in
[JAXA/ALOS/PALSAR/YEARLY/SAR_EPOCH](JAXA_ALOS_PALSAR_YEARLY_SAR_EPOCH.html)

The global 25m PALSAR/PALSAR-2 mosaic is a seamless global
SAR image created by mosaicking strips of SAR imagery
from PALSAR/PALSAR-2. For each year and location,
the strip data were selected through visual inspection of the
browse mosaics available over the period, with those showing minimum
response to surface moisture preferentially used. In cases
where the availability was limited (e.g., because of the requirement
for observations during specific emergencies), data were necessarily
selected from the year before or after, including from 2006.
[Shimada et al. 2014](https://doi.org/10.1016/j.rse.2014.04.014)

There is no data for 2011-2014 due to the gap between ALOS and ALOS-2
temporal coverage.

The SAR imagery was ortho-rectificatied and slope corrected
using the 90m SRTM Digital Elevation Model.
A destriping process (Shimada & Isoguchi, 2002, 2010) was applied
to equalize the intensity differences between neighboring strips,
occurring largely due to seasonal and daily differences
in surface moisture conditions.

Polarization data are stored as 16-bit digital numbers (DN).
The DN values can be converted to gamma naught values
in decibel unit (dB) using the following equation:

*    &#947;&#8320; = 10log&#8321;&#8320;(DN&#178;) - 83.0 dB

Attention:

*   Backscatter values may vary significantly from path to path
    over high latitude forest areas. This is due to the change of
    backscattering intensity caused by freezing trees in winter.

More information is available in the provider's
[Dataset Description](https://www.eorc.jaxa.jp/ALOS/en/palsar_fnf/DatasetDescription_PALSAR2_Mosaic_FNF_revH.pdf).

## Coverage and time range

- Coverage: Coverage: global; time span: 2007 to 2020 (no data for 2011-2014 due to the gap between ALOS and ALOS-2); resolution: 25 m.
- Time range: 2007-01-01 to 2020-01-01

## Resolution and specifications

- Spatial resolution: about 25 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| HH | HH polarization backscattering coefficient, 16-bit DN. | 25 |  |
| HV | HV polarization backscattering coefficient, 16-bit DN. | 25 |  |
| angle | Local incidence angle. | 25 |  |
| date | Observation date (days since Jan 1, 1970). | 25 |  |
| qa | Processing information. | 25 |  |

## What you can use it for

- Surface change and disaster emergency monitoring
- Flood and land-cover mapping
- SAR remote sensing teaching and research

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('JAXA/ALOS/PALSAR/YEARLY/SAR');
```

- Earth Engine ID: `JAXA/ALOS/PALSAR/YEARLY/SAR`
- Providers: JAXA EORC, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/JAXA_ALOS_PALSAR_YEARLY_SAR

## License and citation

- License: proprietary
- Keywords: alos, alos2, eroc, jaxa, palsar, palsar2, sar, satellite-imagery
- Citation: Masanobu Shimada, Takuya Itoh, Takeshi Motooka, Manabu Watanabe,
Shiraishi Tomohiro, Rajesh Thapa, and Richard Lucas, "New Global
Forest/Non-forest Maps from ALOS PALSAR Data (2007-2010)", Remote Sensing
of Environment, 155, pp. 13-31, December 2014.
[doi:10.1016/j.rse.2014.04.014.](https://doi.org/10.1016/j.rse.2014.04.014)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [ALOS-2 PALSAR-2 StripMap Level 2.1](/pages/b836b19e/)
- [ALOS/AVNIR-2 ORI](/pages/d4abf354/)
- [Global PALSAR-2/PALSAR Yearly Mosaic, version 2.5.0](/pages/13015f55/)
- [PALSAR-2 ScanSAR Level 2.2](/pages/636ee51c/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
