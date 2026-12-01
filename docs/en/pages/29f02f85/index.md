---
title: "GPM: Monthly Global Precipitation Measurement (GPM) vRelease 07"
date: 2026-11-03 12:00:00
---

# GPM: Monthly Global Precipitation Measurement (GPM) vRelease 07

<!-- imgpipe:hero -->
![GPM: Monthly Global Precipitation Measurement (GPM) vRelease 07 sample image](/img/datasets/29f02f85.jpg)

*Sample image from the Google Earth Engine data catalog (NASA/GPM_L3/IMERG_MONTHLY_V07); © the data provider.*
<!-- /imgpipe:hero -->

Original name: GPM: Monthly Global Precipitation Measurement (GPM) vRelease 07

## What this dataset is

Global Precipitation Measurement (GPM) is an international
satellite mission to provide next-generation observations of
rain and snow worldwide every three hours. The Integrated Multi-satellitE
Retrievals for GPM (IMERG) is the unified algorithm that provides
rainfall estimates combining data from all passive-microwave
instruments in the GPM Constellation.

This algorithm is intended to intercalibrate, merge, and interpolate
all satellite microwave precipitation estimates, together with
microwave-calibrated infrared (IR) satellite estimates, precipitation
gauge analyses, and potentially other precipitation estimators at fine
time and space scales for the TRMM and GPM eras over the entire globe.
The system is run several times for each observation time, first
giving a quick estimate and successively providing better estimates
as more data arrive. The final step uses monthly gauge data to
create research-level products. See [IMERG Technical Documentation](https://pmm.nasa.gov/sites/default/files/document_files/IMERG_doc.pdf)
for more details on the algorithm.

This collection contains data from
[GPM_3IMERGM_07](https://disc.gsfc.nasa.gov/datasets/GPM_3IMERGM_07/summary)

## Coverage and time range

- Coverage: Coverage: global; time span: 1998 to 2025; resolution: 11,132 m.
- Time range: 1998-01-01 to 2025-09-01

## Resolution and specifications

- Spatial resolution: about 11,132 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| gaugeRelativeWeighting | Weighting of gauge precipitation relative to the multi-satellite precipitation | 11132 |  |
| precipitation | Merged satellite-gauge precipitation estimate | 11132 |  |
| precipitationQualityIndex | Quality Index for precipitation field | 11132 |  |
| probabilityLiquidPrecipitation | Accumulation-weighted probability of liquid precipitation phase | 11132 |  |
| randomError | Random error for merged satellite-gauge precipitation | 11132 |  |

## What you can use it for

- Precipitation monitoring and hydrological modeling
- Climate research
- Flood and drought assessment

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('NASA/GPM_L3/IMERG_MONTHLY_V07');
```

- Earth Engine ID: `NASA/GPM_L3/IMERG_MONTHLY_V07`
- Providers: NASA GES DISC at NASA Goddard Space Flight Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/NASA_GPM_L3_IMERG_MONTHLY_V07
* [Algorithm Theoretical Basis Document](https://arthurhou.pps.eosdis.nasa.gov/Documents/IMERG_V07_ATBD_final.pdf)
* [IMERG Quality Index](https://docserver.gesdisc.eosdis.nasa.gov/public/project/GPM/IMERGV06_QI.pdf)
* [Caveats for IMERG extension into TRMM era](https://docserver.gesdisc.eosdis.nasa.gov/public/project/GPM/IMERGV06_TRMMera-caveats.pdf)
* [IMERG Technical Documentation](https://arthurhou.pps.eosdis.nasa.gov/Documents/IMERG_TechnicalDocumentation_final.pdf)
* [Release notes; New Morphing algorithm](https://gpm.nasa.gov/sites/default/files/2024-02/IMERG_V07_ReleaseNotes_240221.pdf)
* [Remote-Sensing Reflectance](https://gpm1.gesdisc.eosdis.nasa.gov/data/GPM_L3/doc/README.GPM.pdf)
* [Anomalies](https://gpmweb2https.pps.eosdis.nasa.gov/tsdis/AB/docs/gpm_anomalous.html)

## License and citation

- License: proprietary
- Keywords: climate, geophysical, gpm, imerg, jaxa, monthly, nasa, precipitation, weather
- Citation: Huffman, G.J., E.F. Stocker, D.T. Bolvin, E.J. Nelkin, Jackson Tan (2019),
GPM IMERG Final Precipitation L3 1 month 0.1 degree x 0.1 degree V07,
Greenbelt, MD, Goddard Earth Sciences Data and Information Services Center
(GES DISC), Accessed: [Data Access Date], 10.5067/GPM/IMERG/3B-MONTH/07

- DOI: 10.5067/GPM/IMERG/3B-MONTH/07

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [GPM: Global Precipitation Measurement (GPM) Release 07](/pages/3e858db5/)
- [GPM: Monthly Global Precipitation Measurement (GPM) v6](/pages/0308328b/)
- [GPM: Global Precipitation Measurement (GPM) Release 06 [deprecated]](/pages/427935f4/)
- [ERA5 Monthly Aggregates — ECMWF Climate Reanalysis](/en/pages/87085b9b/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
