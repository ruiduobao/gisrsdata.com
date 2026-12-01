---
title: "LHScat Quality Control"
date: 2026-11-03 12:00:00
---

# LHScat Quality Control

<!-- imgpipe:hero -->
![LHScat Quality Control sample image](/img/datasets/0d341d16.jpg)

*Sample image from the Google Earth Engine data catalog (projects/ee-pkurelab/assets/LHScatQC); © the data provider.*
<!-- /imgpipe:hero -->

Original name: LHScat Quality Control

## What this dataset is

The LHScat dataset is the first long-term (since 1992), high-resolution (∼8.9 km) 
monthly C-band satellite radar backscatter dataset over global land areas. It integrated 
signals from the European Remote Sensing satellite (ERS; 1992–2001; C-band; 5.3 GHz),
Quick Scatterometer (QSCAT, 1999–2009; Ku-band; 13.4 GHz), and the Advanced 
Scatterometer (ASCAT; since 2007; C-band; 5.255 GHz). The 6-year data gap between 
C-band ERS and ASCAT was filled by modelling a substitute C-band signal during 1999–2009 
from Ku-band QSCAT signals and climatic information. The quality of the merged radar 
signal was assessed by computing the Pearson correlation coefficient (Pearson\'s r) and Root Mean Square Error (RMSE) 
between the C-band and the corrected Ku-band signals in the overlapping years (1999–2001 and 2007–2009). 
Since the signals were merged from several sensors, the Pearson\'s r and RMSE values can be used to select 
pixels with high data merging quality. For more detailed information, please refer to the paper 
describing LHScat dataset(https://essd.copernicus.org/articles/15/1577/2023/).

## Coverage and time range

- Coverage: Spatial: global land; temporal: 1992 to 2021; resolution: 8,900 m.
- Time range: 1992-04-01 to 2021-08-31

## Resolution and specifications

- Spatial resolution: about 8,900 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Pearsonr | Pearson correlation coefficient (Pearson's r) between the monthly C-band and corrected Ku-band signals in the overlapping years. | 8900 |  |
| RMSE | Root Mean Square Error (RMSE) between the monthly C-band and corrected Ku-band signals in the overlapping years. | 8900 |  |

## What you can use it for

- Select radar pixels with high merging quality.
- Assess multi-sensor fusion quality.
- Quality control for backscatter analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('projects/ee-pkurelab/assets/LHScatQC');
```

- Earth Engine ID: `projects/ee-pkurelab/assets/LHScatQC`
- Providers: PKURELAB, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_ee-pkurelab_assets_LHScatQC

## License and citation

- License: CC-BY-NC-4.0
- Keywords: ascat, c-bands, ers, ku-band, qscat, radar, satellite-imagery
- Citation: Tao, S., Ao, Z., Wigneron, J.-P., Saatchi, S., Ciais, P., Chave, J., Le Toan, T., Frison, P.-L., Hu, X., Chen, C., Fan, L., Wang, M., Zhu, J., Zhao, X., Li, X., Liu, X., Su, Y., Hu, T., Guo, Q., Wang, Z., Tang, Z., Liu, Y. Y., and Fang, J.: A global long-term, high-resolution satellite radar backscatter data record (1992–2022+): merging C-band ERS/ASCAT and Ku-band QSCAT, Earth Syst. Sci. Data, 15, 1577-1596, [https://doi.org/10.5194/essd-15-1577-2023](https://doi.org/10.5194/essd-15-1577-2023), 2023.
                  Tao, S., Chave, J., Frison, P.-L., Le Toan, T., Ciais, P., Fang, J., Wigneron, J.-P., Santoro, M., Yang, H., Li, X., Labrière, N., and Saatchi, S.: Increasing and widespread vulnerability of intact tropical rainforests to repeated droughts, Proc. Natl. Acad. Sci. USA, 119, e2116626119, [https://doi.org/10.1073/pnas.2116626119](https://doi.org/10.1073/pnas.2116626119), 2022.

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [LHScat:A global long-term, high-resolution satellite radar backscatter datasets](/pages/c9ede575/)
- [2000 Greenland Mosaic - Greenland Ice Mapping Project (GIMP)](/en/pages/c8cdeaa2/)
- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
