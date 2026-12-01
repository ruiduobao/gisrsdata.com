---
title: "MapBiomas Land Use and Land Cover - Ecuador V1.0"
date: 2026-11-03 12:00:00
---

# MapBiomas Land Use and Land Cover - Ecuador V1.0

<!-- imgpipe:hero -->
![MapBiomas Land Use and Land Cover - Ecuador V1.0 sample image](/img/datasets/b15ed4a1.jpg)

*Sample image from the Google Earth Engine data catalog (projects/mapbiomas-public/assets/ecuador/lulc/v1); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MapBiomas Land Use and Land Cover - Ecuador V1.0

## What this dataset is

MapBiomas Land Use and Land Cover (LULC) dataset for Ecuador is produced annually
by the MapBiomas Project using Landsat satellite imagery and machine learning
classification techniques. The dataset provides consistent annual land cover maps
at 30-meter resolution covering the period from 1985 to 2024.

Ecuador's territory encompasses four distinct natural regions: the Amazon (Oriente),
the Andes highlands (Sierra), the Pacific Coast (Costa), and the Galapagos Islands.
This geographic diversity is reflected in the classification legend, which includes
classes specific to Ecuadorian ecosystems such as Andean herbaceous and shrubby
vegetation, flooded Andean herbaceous, mangrove, and banana plantations.

Each image in the collection contains one band named "classification", with
integer values representing categorical land cover classes for that year. The
classification is based on Landsat 5 (TM), Landsat 7 (ETM+), Landsat 8 and 9
(OLI/TIRS) surface reflectance data, preprocessed to generate annual cloud-free
composites. The classification process uses automated decision trees trained with
reference samples and validated by regional experts.

For more information, classification legend, methodology, and accuracy assessments,
visit the [MapBiomas website](https://mapbiomas.org/en).

## Coverage and time range

- Coverage: Spatial: Ecuador; temporal: 1985 to 2024 (annual); resolution: 30 m.
- Time range: 1985-01-01 to 2024-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| classification | Land use and land cover classification, with integer values corresponding to MapBiomas Ecuador legend classes. | 30 |  |

## What you can use it for

- Land use and land cover change analysis.
- Monitor deforestation and landscape dynamics.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/mapbiomas-public/assets/ecuador/lulc/v1');
```

- Earth Engine ID: `projects/mapbiomas-public/assets/ecuador/lulc/v1`
- Providers: MapBiomas, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_mapbiomas-public_assets_ecuador_lulc_v1

## License and citation

- License: CC-BY-4.0
- Keywords: landsat-derived, landuse-landcover
- Citation: Souza et al. (2020) - Reconstructing Three Decades of Land Use and Land Cover
Changes in Brazilian Biomes with Landsat Archive and Earth Engine - Remote Sensing,
Volume 12, Issue 17, 10.3390/rs12172735.

[doi:10.3390/rs12172735](https://doi.org/10.3390/rs12172735)

- DOI: 10.3390/rs12172735

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [MapBiomas Land Use and Land Cover - Bolivia V1.0](/pages/2910108a/)
- [MapBiomas Land Use and Land Cover - Brazil V1.0](/pages/38f0ccc8/)
- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
