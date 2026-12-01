---
title: "United States Drought Monitor"
date: 2026-11-03 12:00:00
---

# United States Drought Monitor

<!-- imgpipe:hero -->
![United States Drought Monitor sample image](/img/datasets/74eaf939.jpg)

*Sample image from the Google Earth Engine data catalog (projects/sat-io/open-datasets/us-drought-monitor); © the data provider.*
<!-- /imgpipe:hero -->

Original name: United States Drought Monitor

## What this dataset is

The U.S. Drought Monitor is a map released every Thursday, showing parts of the U.S. that are in drought. The map uses five classifications: abnormally dry (D0), showing areas that may be going into or are coming out of drought, and four levels of drought: moderate (D1), severe (D2), extreme (D3) and exceptional (D4). The Drought Monitor has been a team effort since its inception in 1999, produced jointly by the National Drought Mitigation Center (NDMC) at the University of Nebraska-Lincoln, the National Oceanic and Atmospheric Administration (NOAA), and the U.S. Department of Agriculture (USDA). The NDMC hosts the web site of the drought monitor and the associated data, and provides the map and data to NOAA, USDA and other agencies. It is freely available at droughtmonitor.unl.edu.

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2000 to 2026 (weekly); resolution: 250 m.
- Time range: 2000-01-04 to 2026-10-20

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| DM | Drought classes | 250 |  |

## What you can use it for

- US drought monitoring.
- Drought classification data for agriculture and water management.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/sat-io/open-datasets/us-drought-monitor');
```

- Earth Engine ID: `projects/sat-io/open-datasets/us-drought-monitor`
- Providers: National Drought Mitigation Center, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_us-drought-monitor

## License and citation

- License: proprietary
- Keywords: drought, ndmc, noaa, precipitation, usda
- Citation: National Drought Mitigation Center; U.S. Department of Agriculture; National Oceanic and Atmospheric Administration (2023). United States Drought Monitor. University of Nebraska-Lincoln. https://droughtmonitor.unl.edu/. Accessed 2023-09-17


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 2.0 Final)](/en/pages/82b64c2f/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0)](/en/pages/babe4e05/)
- [CHIRPS Precipitation Daily Reanalysis: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, ERA5-based)](/en/pages/11a19c2e/)
- [CHIRPS Precipitation Daily Near-Real-Time: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, IMERG-based)](/en/pages/09ea3f30/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
