---
title: "Oya: 5km Quasi-Global Precipitation Estimates"
date: 2026-11-03 12:00:00
---

# Oya: 5km Quasi-Global Precipitation Estimates

<!-- imgpipe:hero -->
![Oya: 5km Quasi-Global Precipitation Estimates sample image](/img/datasets/1f5accf0.jpg)

*Sample image from the Google Earth Engine data catalog (projects/global-precipitation-nowcast/assets/global_estimation); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Oya: 5km Quasi-Global Precipitation Estimates

## What this dataset is

Oya is a quasi-global, high-resolution precipitation estimation dataset
derived from geostationary (GEO) satellite observations.

The Oya model utilizes the full spectrum of visible and infrared (VIS-IR)
channels from a constellation of GEO satellites — including GOES-16/18,
Meteosat-9/10, and Himawari-8/9 — to generate precipitation estimates
covering 60°N to 60°S.

To address the inherent data imbalance between rain and no-rain events,
Oya employs a two-stage deep learning approach. It combines two U-Net
models: one specialized for precipitation detection and another for
Quantitative Precipitation Estimation (QPE). The models are
trained using high-resolution GPM Combined Radar-Radiometer Algorithm
(CORRA) v07 data as ground truth and are pre-trained on IMERG-Final
retrievals to enhance robustness.

Oya demonstrates superior performance compared to existing operational
GEO-based baselines, such as the PERSIANN DynamicInfrared Rain Rate
(PDIR-Now) and the Convective Rainfall Rate (CRR), across all precipitation
intensities. It also outperforms Passive Microwave (PMW) based products like
the Integrated Multisatellite Retrievals for GPM (IMERG) Early and is
competitive with research-grade products like IMERG Final, which has a
3.5-month latency. This dataset includes a half-hourly historical record
generated from 2004 with a spatial resolution of 5km.

Limitations:

* Geographic Decline: Retrieval accuracy is highest in tropical zones and
  degrades at higher latitudes. This is attributed to geostationary satellite
  viewing angle effects, specifically limb darkening and parallax shift.
* Topographic Challenges: The model shows reduced performance in arid and
  high-altitude regions, notably the Tibetan Plateau.
* Indirect Observation: As an IR/VIS-based product, Oya infers precipitation
  from cloud-top properties rather than directly sensing raindrops (as radar
  or passive microwave instruments do).

Google makes no commitment about future updates to this dataset.

**Note: The associated paper, Oya: Deep Learning for Accurate Global
Precipitation Estimation, has not yet gone through formal peer review. It
would be released on arxiv soon.**

## Coverage and time range

- Coverage: Spatial: 60°N to 60°S; temporal: 2004 to 2026 (half-hourly); resolution: 5,000 m.
- Time range: 2004-01-01 to 2026-05-26

## Resolution and specifications

- Spatial resolution: about 5,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| precipitation | Precipitation estimate | 5000 |  |

## What you can use it for

- Quasi-global precipitation estimation and monitoring.
- High-resolution precipitation for hydrology and weather analysis.
- Evaluate deep-learning precipitation retrieval.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('projects/global-precipitation-nowcast/assets/global_estimation');
```

- Earth Engine ID: `projects/global-precipitation-nowcast/assets/global_estimation`
- Providers: Google, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/projects_global-precipitation-nowcast_assets_global_estimation

## License and citation

- License: CC-BY-4.0
- Keywords: climate, geophysical, gpm, precipitation, weather
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 2.0 Final)](/en/pages/82b64c2f/)
- [CHIRPS Precipitation Pentad: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0)](/en/pages/babe4e05/)
- [CHIRPS Precipitation Daily Reanalysis: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, ERA5-based)](/en/pages/11a19c2e/)
- [CHIRPS Precipitation Daily Near-Real-Time: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, IMERG-based)](/en/pages/09ea3f30/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
