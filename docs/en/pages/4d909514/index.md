---
title: "Landsat Net Primary Production CONUS"
date: 2026-11-03 12:00:00
---

# Landsat Net Primary Production CONUS

<!-- imgpipe:hero -->
![Landsat Net Primary Production CONUS sample image](/img/datasets/4d909514.jpg)

*Sample image from the Google Earth Engine data catalog (UMT/NTSG/v2/LANDSAT/NPP); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Landsat Net Primary Production CONUS

## What this dataset is

The Landsat Net Primary Production (NPP) CONUS dataset estimates NPP using
Landsat Surface Reflectance for CONUS. NPP is the amount of
carbon captured by plants in an ecosystem, after accounting for losses due to
respiration. NPP is calculated using the MOD17 algorithm (see [MOD17 User
Guide](https://www.ntsg.umt.edu/files/modis/MOD17UsersGuide2015_v3.pdf)) with
Landsat Surface Reflectance, gridMET, and the National Land Cover Database.

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 1986 to 2020 (annual); resolution: 30 m.
- Time range: 1986-01-01 to 2020-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| annualNPP | Annual net primary production | 30 |  |
| QC | Percentage of gap-filled Landsat 16-day composites. Gaps are caused by missing data, high cloud contamination, and/or erroneous pixels. A value of 255 indicates incomplete data due to failure of the gap-filling method. | 30 |  |

## What you can use it for

- Regional carbon-cycle and ecosystem-productivity analysis.
- Assess drought impacts on vegetation productivity.
- Long time-series productivity data for crop yield estimation.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('UMT/NTSG/v2/LANDSAT/NPP');
```

- Earth Engine ID: `UMT/NTSG/v2/LANDSAT/NPP`
- Providers: University of Montana Numerical Terradynamic Simulation Group (NTSG), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UMT_NTSG_v2_LANDSAT_NPP

## License and citation

- License: proprietary
- Keywords: conus, gridmet-derived, landsat, mod17, nlcd-derived, npp, photosynthesis, plant-productivity, production, productivity, yearly
- Citation: Robinson, N.P., B.W. Allred, W.K. Smith, M.O. Jones, A. Moreno, T.A.
Erickson, D.E. Naugle, and S.W. Running. 2018. Terrestrial primary
production for the conterminous United States derived from Landsat 30 m and
MODIS 250 m. Remote Sensing in Ecology and Conservation.
[doi:10.1002/rse2.74](https://doi.org/10.1002/rse2.74)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: annualNPP = kg*C/m^2; QC = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -124.84 to -64.82, latitude 24.42 to 49.72. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1986-01-01 to 2020-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: NPP (bands annualNPP; stretch 0 – 20000; palette bbe029, 0a9501, 074b03). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): This work is in the public domain and is free of known copyright restrictions. Users should properly cite the source used in the creation of any reports and publications resulting from the use of this dataset and note the date when the data was acquired. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 0.2.0. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of Montana Numerical Terradynamic Simulation Group (NTSG) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UMT/UMT_NTSG_v2_LANDSAT_NPP.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Landsat Gross Primary Production CONUS](/pages/e57156b4/)
- [MODIS Gross Primary Production CONUS](/pages/8307084a/)
- [MODIS Net Primary Production CONUS](/pages/36a82d51/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
