---
title: "SBTN Natural Lands Map v1.1"
date: 2026-11-03 12:00:00
---

# SBTN Natural Lands Map v1.1

<!-- imgpipe:hero -->
![SBTN Natural Lands Map v1.1 sample image](/img/datasets/87578adf.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/SBTN/naturalLands/v1_1/2020); © the data provider.*
<!-- /imgpipe:hero -->

Original name: SBTN Natural Lands Map v1.1

## What this dataset is

The SBTN Natural Lands Map v1.1 is a 2020 baseline map of natural and
non-natural land covers intended for use by companies setting
[science-based targets for nature](https://sciencebasedtargetsnetwork.org/companies/take-action/),
specifically the SBTN Land target #1: no conversion of natural ecosystems.

"Natural" and "non-natural" definitions were adapted from the
[Accountability Framework initiative's definition of a natural
ecosystem](https://accountability-framework.org/use-the-accountability-framework/definitions/natural-ecosystem/)
as "one that substantially resembles - in terms of species composition,
structure, and ecological function - what would be found in a given area
in the absence of major human impacts" and can include managed ecosystems
as well as degraded ecosystems that are expected to regenerate either
naturally or through management (AFi 2024). The SBTN Natural Lands Map
operationalizes this definition by using proxies based on available data
that align with AFi guidance to the extent possible.

This map was made by compiling existing global
and regional data.You can find the full technical note explaining the
methodology linked on the
[Natural Lands GitHub](https://github.com/wri/natural-lands-map).
This work was a collaboration between Land & Carbon Lab at the World
Resources Institute, World Wildlife Fund US, Systemiq, and SBTN.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2020; resolution: 30 m.
- Time range: 2020-01-01 to 2020-12-31

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| classification | Land cover classification. | 30 |  |
| natural | Land cover classification. | 30 |  |

## What you can use it for

- Baseline map for corporate science-based targets for nature.
- Assess natural-ecosystem conversion risk.
- Natural versus non-natural land-cover mapping.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WRI/SBTN/naturalLands/v1_1/2020');
```

- Earth Engine ID: `WRI/SBTN/naturalLands/v1_1/2020`
- Providers: WRI, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_SBTN_naturalLands_v1_1_2020

## License and citation

- License: CC-BY-SA-4.0
- Keywords: ecosystems, landcover, landuse-landcover, wri
- Citation: Mazur, E., M. Sims, E. Goldman, M. Schneider, M.D. Pirri, C.R. Beatty, F.
Stolle, M. Stevenson. 2025. "SBTN Natural Lands Map v1.1: Technical
Documentation". Science Based Targets for Land Version 1 - Supplementary
Material. Science Based Targets Network.
[https://sciencebasedtargetsnetwork.org/wp-content/uploads/2025/02/Technical-Guidance-2025-Step3-Land-v1_1-Natural-Lands-Map.pdf](https://sciencebasedtargetsnetwork.org/wp-content/uploads/2025/02/Technical-Guidance-2025-Step3-Land-v1_1-Natural-Lands-Map.pdf)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -60 to 75. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2020-01-01 to 2020-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Natural lands (bands natural; palette 969696, a8ddb5). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = v1.1. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WRI (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_SBTN_naturalLands_v1_1_2020.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [SBTN Natural Lands Map v1](/pages/d3ec8797/)
- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [DESS China Terrace Map v1](/en/pages/3c0d1c61/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
