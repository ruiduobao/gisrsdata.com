---
title: "WorldClim Climatology V1"
date: 2026-11-03 12:00:00
---

# WorldClim Climatology V1

<!-- imgpipe:hero -->
![WorldClim Climatology V1 sample image](/img/datasets/827e02c7.jpg)

*Sample image from the Google Earth Engine data catalog (WORLDCLIM/V1/MONTHLY); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WorldClim Climatology V1

## What this dataset is

WorldClim version 1 has average monthly global climate data for minimum,
mean, and maximum temperature and for precipitation.

WorldClim version 1 was developed by Robert J. Hijmans, Susan Cameron,
and Juan Parra, at the Museum of Vertebrate Zoology, University
of California, Berkeley, in collaboration with Peter Jones and
Andrew Jarvis (CIAT), and with Karen Richardson (Rainforest CRC).

## Coverage and time range

- Coverage: Spatial: global land; temporal: 1960 to 1990 (monthly climatology); resolution: 927.67 m.
- Time range: 1960-01-01 to 1991-01-01

## Resolution and specifications

- Spatial resolution: about 927.67 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| tavg | Mean temperature | 927.67 |  |
| tmin | Minimum temperature | 927.67 |  |
| tmax | Maximum temperature | 927.67 |  |
| prec | Precipitation | 927.67 |  |

## What you can use it for

- Species distribution modelling and niche analysis.
- Bioclimatic variables for climate-impact assessment.
- Global climate pattern analysis.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WORLDCLIM/V1/MONTHLY');
```

- Earth Engine ID: `WORLDCLIM/V1/MONTHLY`
- Providers: University of California, Berkeley, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WORLDCLIM_V1_MONTHLY

## License and citation

- License: CC-BY-SA-4.0
- Keywords: berkeley, climate, monthly, precipitation, temperature, weather, weather-and-climate, worldclim
- Citation: Hijmans, R.J., S.E. Cameron, J.L. Parra, P.G. Jones and A. Jarvis,
2005. Very High Resolution Interpolated Climate Surfaces for Global Land
Areas. International Journal of Climatology 25: 1965-1978.
[doi:10.1002/joc.1276](https://doi.org/10.1002/joc.1276).


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: tavg = °C; tmin = °C; tmax = °C; prec = mm. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1960-01-01 to 1991-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 927.67 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Mean Temperature (C) (bands tavg; stretch -40 – 30; palette blue, purple, cyan, green, yellow, red; gain [0.1]). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: University of California, Berkeley (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WORLDCLIM/WORLDCLIM_V1_MONTHLY.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WorldClim BIO Variables V1](/pages/2e6cb25a/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 2.0 Final)](/en/pages/82b64c2f/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0)](/en/pages/babe4e05/)
- [CHIRPS Precipitation Daily Reanalysis: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, ERA5-based)](/en/pages/11a19c2e/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
