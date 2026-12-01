---
title: "MODIS 2-year Nadir BRDF-Adjusted Reflectance (NBAR) Mosaic"
date: 2026-11-03 12:00:00
---

# MODIS 2-year Nadir BRDF-Adjusted Reflectance (NBAR) Mosaic

<!-- imgpipe:hero -->
![MODIS 2-year Nadir BRDF-Adjusted Reflectance (NBAR) Mosaic sample image](/img/datasets/57595a2a.jpg)

*Sample image from the Google Earth Engine data catalog (WHBU/NBAR_2YEAR); © the data provider.*
<!-- /imgpipe:hero -->

Original name: MODIS 2-year Nadir BRDF-Adjusted Reflectance (NBAR) Mosaic

## What this dataset is

The mosaics are created by using the MODIS 8-Day 500 meter
BRDF-Albedo Quality product.  Data Quality flags are used to select
the best observations from the MODIS 8-day 500 meter Nadir
BRDF-Adjusted Reflectance imagery product.  This specific mosaic picks
observations from the three highest quality categories over
a 2-year period of MODIS data.

The MODIS NBAR annual mosaics have been used by government
agencies and NGOs in tropical countries as input to generate
aboveground biomass/carbon maps. The Woods Hole Research Center has
been using the dataset for country capacity building and technical
training workshops in tropical countries.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2001 to 2017; resolution: 463 m.
- Time range: 2001-01-01 to 2017-01-01

## Resolution and specifications

- Spatial resolution: about 463 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Nadir_Reflectance_Band1 | Best NBAR at local solar noon for band 1 | 463 | 620-670nm |
| Nadir_Reflectance_Band2 | Best NBAR at local solar noon for band 2 | 463 | 841-876nm |
| Nadir_Reflectance_Band3 | Best NBAR at local solar noon for band 3 | 463 | 459-479nm |
| Nadir_Reflectance_Band4 | Best NBAR at local solar noon for band 4 | 463 | 545-565nm |
| Nadir_Reflectance_Band5 | Best NBAR at local solar noon for band 5 | 463 | 1230-1250nm |
| Nadir_Reflectance_Band6 | Best NBAR at local solar noon for band 6 | 463 | 1628-1652nm |
| Nadir_Reflectance_Band7 | Best NBAR at local solar noon for band 7 | 463 | 2105-2155nm |

## What you can use it for

- Annual surface-reflectance compositing.
- Input for tropical biomass/carbon mapping.
- Long time-series vegetation monitoring.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WHBU/NBAR_2YEAR');
```

- Earth Engine ID: `WHBU/NBAR_2YEAR`
- Providers: Baccini, A. (Woods Hole Research Center), Sulla-Menashe, D. (Boston University), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WHBU_NBAR_2YEAR

## License and citation

- License: proprietary
- Keywords: albedo, annual, bu, mcd43a4, modis-derived, nbar, reflectance, satellite-imagery, whrc
- Citation: Baccini, A., Laporte, N., Goetz, S. J., Sun, M., & Dong, H. (2008). A first map of tropical Africa's above-ground biomass derived from satellite imagery. Environmental Research Letters, 3(4), 045011. [doi:10.1088/1748-9326/3/4/045011](https://doi.org/10.1088/1748-9326/3/4/045011)

- DOI: 10.1088/1748-9326/3/4/045011

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -60.1 to 60.1. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2001-01-01 to 2017-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 463 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Band center wavelengths: Nadir_Reflectance_Band1 0.645 µm; Nadir_Reflectance_Band2 0.8585 µm; Nadir_Reflectance_Band3 0.469 µm; Nadir_Reflectance_Band4 0.555 µm; Nadir_Reflectance_Band5 1.24 µm; Nadir_Reflectance_Band6 1.64 µm; Nadir_Reflectance_Band7 2.13 µm. [Source: STAC summaries.eo:bands center_wavelength]
- Official visualization parameters: False Color (bands Nadir_Reflectance_Band2/Nadir_Reflectance_Band6/Nadir_Reflectance_Band1; stretch 0,0,0 – 5000,9000,7000). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): MODIS data and products acquired through the LP DAAC have no restrictions on subsequent use, sale, or redistribution. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Baccini, A. (Woods Hole Research Center), Sulla-Menashe, D. (Boston University) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WHBU/WHBU_NBAR_2YEAR.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [2000 Greenland Mosaic - Greenland Ice Mapping Project (GIMP)](/en/pages/c8cdeaa2/)
- [ALOS/AVNIR-2 ORI](/en/pages/d4abf354/)
- [ALOS-2 PALSAR-2 StripMap Level 2.1](/en/pages/b836b19e/)
- [ASTER L1T Radiance](/en/pages/b48e6fb4/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
