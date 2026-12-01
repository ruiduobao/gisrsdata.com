---
title: "PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (MODIS Edition)"
date: 2026-11-03 12:00:00
---

# PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (MODIS Edition)

<!-- imgpipe:hero -->
![PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (MODIS Edition) sample image](/img/datasets/877f8294.jpg)

*Sample image from the Google Earth Engine data catalog (projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a); © the data provider.*
<!-- /imgpipe:hero -->

Original name: PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (MODIS Edition)

## What this dataset is

The dataset is produced by the Large Scale Hydrology Lab, which specializes in advancing global and 
regional water cycle research by synthesizing multi-source Earth observations with process-based modeling.

The PML-V2.2a (MODIS Edition) product provides global terrestrial evapotranspiration (ET) and gross 
primary production (GPP) at a 500-m, 8-day resolution from 2000 to 2024. Forced by MSWEP and MSWX data, 
this version features an expanded bottom-up calibration using 208 flux sites and refined parameterizations 
that explicitly distinguish irrigated from rainfed croplands.

Validation confirms high accuracy across plant functional types (NSE > 0.60, absolute bias < 5%) 
and reliable basin-scale water-balance performance (NSE: 0.89–0.91). Optimized for high-resolution 
eco-hydrological monitoring, this MODIS-based record provides a robust historical baseline. Due to 
satellite orbital drift, this asset will no longer be updated post-2024. For near-present monitoring 
and data extending to 2025, please refer to the companion VIIRS Edition asset, which ensures seamless data continuity.

This dataset is part of the broader PML-V2.2 suite, where the description paper is available at [Earth System Science Data](https://doi.org/10.5194/essd-18-5663-2026). 
For the long-term and consolidated record (1982-near present, PML-V2.2a/b/c at 0.1° resolution with different remote sensing forcings), 
please visit the [TPDC data repository](https://doi.org/10.11888/Terre.tpdc.303314).

## Coverage and time range

- Coverage: Spatial: global; temporal: 2000 to 2024 (8-day); resolution: 500 m.
- Time range: 2000-03-05 to 2024-12-26

## Resolution and specifications

- Spatial resolution: about 500 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| GPP | Gross primary production | 500 |  |
| ET | Evapotranspiration | 500 |  |
| Ec | Transpiration | 500 |  |
| Es | Soil evaporation | 500 |  |
| Ei | Interception evaporation | 500 |  |
| PET | Potential evapotranspiration (PET) estimated using the Shuttleworth-simplified  Penman equation. | 500 |  |
| Ew | Evaporation from water bodies, snow, and ice, estimated using the Penman equation with unlimited water supply. | 500 |  |

## What you can use it for

- Global evapotranspiration and GPP estimation.
- Data for eco-hydrological monitoring.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a');
```

- Earth Engine ID: `projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a`
- Providers: Large Scale Hydrology Lab, PML_V2, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_pml_evapotranspiration_PML_OUTPUT_PML_V22a

## License and citation

- License: CC-BY-4.0
- Keywords: evapotranspiration, gpp, plant-productivity, water-vapor
- Citation: Xu, Z., Zhang, Y., Kong, D., Ma, N., and Zhang, X., 2026. Extended global
terrestrial evapotranspiration and gross primary production dataset from
1982 to near present. Earth Syst. Sci. Data, 18, 5663-5695,
[doi:10.5194/essd-18-5663-2026](https://doi.org/10.5194/essd-18-5663-2026)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (VIIRS Edition)](/pages/ea4a3021/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
