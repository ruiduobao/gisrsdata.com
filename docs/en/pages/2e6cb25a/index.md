---
title: "WorldClim BIO Variables V1"
date: 2026-11-03 12:00:00
---

# WorldClim BIO Variables V1

<!-- imgpipe:hero -->
![WorldClim BIO Variables V1 sample image](/img/datasets/2e6cb25a.jpg)

*Sample image from the Google Earth Engine data catalog (WORLDCLIM/V1/BIO); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WorldClim BIO Variables V1

## What this dataset is

WorldClim V1 Bioclim provides bioclimatic variables that are derived from
the monthly temperature and rainfall in order to generate more biologically
meaningful values.

The bioclimatic variables represent annual trends (e.g., mean annual
temperature, annual precipitation), seasonality (e.g., annual range in
temperature and precipitation), and extreme or limiting environmental
factors (e.g., temperature of the coldest and warmest month, and
precipitation of the wet and dry quarters).

The bands scheme follows that of ANUCLIM, except that for temperature
seasonality the standard deviation was used because a coefficient of
variation does not make sense with temperatures between -1 and 1.

WorldClim version 1 was developed by Robert J. Hijmans, Susan Cameron,
and Juan Parra, at the Museum of Vertebrate Zoology, University of
California, Berkeley, in collaboration with Peter Jones and Andrew Jarvis
(CIAT), and with Karen Richardson (Rainforest CRC).

## Coverage and time range

- Coverage: Spatial: global land; temporal: 1960 to 1990; resolution: 927.67 m.
- Time range: 1960-01-01 to 1991-01-01

## Resolution and specifications

- Spatial resolution: about 927.67 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| bio01 | Annual mean temperature | 927.67 |  |
| bio02 | Mean diurnal range (mean of monthly (max temp - min temp)) | 927.67 |  |
| bio03 | Isothermality (bio02/bio07 * 100) | 927.67 |  |
| bio04 | Temperature seasonality (Standard deviation * 100) | 927.67 |  |
| bio05 | Max temperature of warmest month | 927.67 |  |
| bio06 | Min temperature of coldest month | 927.67 |  |
| bio07 | Temperature annual range (bio05-bio06) | 927.67 |  |
| bio08 | Mean temperature of wettest quarter | 927.67 |  |
| bio09 | Mean temperature of driest quarter | 927.67 |  |
| bio10 | Mean temperature of warmest quarter | 927.67 |  |
| bio11 | Mean temperature of coldest quarter | 927.67 |  |
| bio12 | Annual precipitation | 927.67 |  |
| bio13 | Precipitation of wettest month | 927.67 |  |
| bio14 | Precipitation of driest month | 927.67 |  |
| bio15 | Precipitation seasonality | 927.67 |  |
| bio16 | Precipitation of wettest quarter | 927.67 |  |
| bio17 | Precipitation of driest quarter | 927.67 |  |
| bio18 | Precipitation of warmest quarter | 927.67 |  |
| bio19 | Precipitation of coldest quarter | 927.67 |  |

## What you can use it for

- Species distribution modelling and niche analysis.
- Bioclimatic variables for climate-impact assessment.
- Global climate pattern analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WORLDCLIM/V1/BIO');
```

- Earth Engine ID: `WORLDCLIM/V1/BIO`
- Providers: University of California, Berkeley, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WORLDCLIM_V1_BIO

## License and citation

- License: CC-BY-SA-4.0
- Keywords: berkeley, bioclim, climate, coldest, diurnal, driest, isothermality, monthly, precipitation, seasonality, temperature, warmest, weather, weather-and-climate, wettest, worldclim
- Citation: Hijmans, R.J., S.E. Cameron, J.L. Parra, P.G. Jones and A. Jarvis,
2005. Very High Resolution Interpolated Climate Surfaces for Global Land
Areas. International Journal of Climatology 25: 1965-1978.
[doi:10.1002/joc.1276](https://doi.org/10.1002/joc.1276).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: °C: bio01, bio02, bio04, bio05, bio06, bio07, bio08, bio09, bio10, bio11; %: bio03; mm: bio12, bio13, bio14, bio16, bio17, bio18, bio19; Coefficient of Variation: bio15. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1960-01-01 to 1991-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 927.67 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Annual Mean Temperature (C) (bands bio01; stretch -23 – 30; palette blue, purple, cyan, green, yellow, red; gain [0.1]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of California, Berkeley (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WORLDCLIM/WORLDCLIM_V1_BIO.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WorldClim Climatology V1](/pages/827e02c7/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 2.0 Final)](/en/pages/82b64c2f/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0)](/en/pages/babe4e05/)
- [CHIRPS Precipitation Daily Reanalysis: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, ERA5-based)](/en/pages/11a19c2e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
