---
title: "WRI Aqueduct Baseline Monthly Version 4.0"
date: 2026-11-03 12:00:00
---

# WRI Aqueduct Baseline Monthly Version 4.0

<!-- imgpipe:hero -->
![WRI Aqueduct Baseline Monthly Version 4.0 sample image](/img/datasets/5bb9bca6.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/Aqueduct_Water_Risk/V4/baseline_monthly); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WRI Aqueduct Baseline Monthly Version 4.0

## What this dataset is

Aqueduct 4.0 is the latest iteration of WRI's water risk framework designed
to translate complex hydrological data into intuitive indicators of water
related risk. This dataset has curated 13 water risk indicators for
quantity, quality and reputational concerns into a comprehensive framework.
For 5 of the 13 indicators, a global hydrological model called PCR-GLOBWB 2
has been used to generate novel datasets on sub-basic water supply.
The PCR-GLOBWB 2 model is also used to project future sub-basin water
conditions using CMIP6 climate forcings. The projections center around
three periods (2030, 2050, and 2080) under three future scenarios
(business-as-usual SSP 3 RCP 7.0, optimistic SSP 1 RCP 2.6, and
pessimistic SSP 5 RCP 8.5).

The water risk indicators have been aggregated by category (quantity,
quality, reputational, and overall) into composite risk scores using
sector-specific weighting schemes. In addition, select sub-basin scores have
been aggregated into country and provincial administrative boundaries using
a weighted average approach, where sub-basins with more demand have a higher
influence over the final administrative score.

The WRI Aqueduct baseline monthly dataset provides monthly data on key water
risk indicators which includes indicators such as baseline water stress,
baseline water depletion and interannual variability.This monthly data
allows for a more detailed analysis of water risk dynamics throughout the
year, which is crucial for understanding seasonal water scarcity, planning
for water management interventions, and adapting to changing water
availability patterns.

This [technical note](https://www.wri.org/research/aqueduct-40-updated-decision-relevant-global-water-risk-indicators)
explains in detail the framework, methodology, and data used
in developing Aqueduct Floods.

## Coverage and time range

- Coverage: Spatial: global; temporal: baseline and 2030/2050/2080 projections; type: vector/table.
- Time range: 2010-01-01 to 2080-12-31

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| fid_1 | INT | Feature Id |
| pfaf_id | INT | Six digit Pfafstetter code for the [hydrological basin](https://hydrosheds.org/page/hydrobasins) |
| bwd_01_cat | INT | Baseline water depletion category for January |
| bwd_01_label | STRING | Baseline water depletion label for January |
| bwd_01_raw | DOUBLE | Baseline water depletion raw value for January |
| bwd_01_score | DOUBLE | Baseline water depletion score for January |
| bwd_02_cat | INT | Baseline water depletion category for February |
| bwd_02_label | STRING | Baseline water depletion label for February |
| bwd_02_raw | DOUBLE | Baseline water depletion raw value for February |
| bwd_02_score | DOUBLE | Baseline water depletion score for February |
| bwd_03_cat | INT | Baseline water depletion category for March |
| bwd_03_label | STRING | Baseline water depletion label for March |
| bwd_03_raw | DOUBLE | Baseline water depletion raw value for March |
| bwd_03_score | DOUBLE | Baseline water depletion score for March |
| bwd_04_cat | INT | Baseline water depletion category for April |
| bwd_04_label | STRING | Baseline water depletion label for April |
| bwd_04_raw | DOUBLE | Baseline water depletion raw value for April |
| bwd_04_score | DOUBLE | Baseline water depletion score for April |
| bwd_05_cat | INT | Baseline water depletion category for May |
| bwd_05_label | STRING | Baseline water depletion label for May |
| bwd_05_raw | DOUBLE | Baseline water depletion raw value for May |
| bwd_05_score | DOUBLE | Baseline water depletion score for May |
| bwd_06_cat | INT | Baseline water depletion category for June |
| bwd_06_label | STRING | Baseline water depletion label for June |
| bwd_06_raw | DOUBLE | Baseline water depletion raw value for June |
| bwd_06_score | DOUBLE | Baseline water depletion score for June |
| bwd_07_cat | INT | Baseline water depletion category for July |
| bwd_07_label | STRING | Baseline water depletion label for July |
| bwd_07_raw | DOUBLE | Baseline water depletion raw value for July |
| bwd_07_score | DOUBLE | Baseline water depletion score for July |
| bwd_08_cat | INT | Baseline water depletion category for August |
| bwd_08_label | STRING | Baseline water depletion label for August |
| bwd_08_raw | DOUBLE | Baseline water depletion raw value for August |
| bwd_08_score | DOUBLE | Baseline water depletion score for August |
| bwd_09_cat | INT | Baseline water depletion category for September |
| bwd_09_label | STRING | Baseline water depletion label for September |
| bwd_09_raw | DOUBLE | Baseline water depletion raw value for September |
| bwd_09_score | DOUBLE | Baseline water depletion score for September |
| bwd_10_cat | INT | Baseline water depletion category for October |
| bwd_10_label | STRING | Baseline water depletion label for October |
| bwd_10_raw | DOUBLE | Baseline water depletion raw value for October |
| bwd_10_score | DOUBLE | Baseline water depletion score for October |
| bwd_11_cat | INT | Baseline water depletion category for November |
| bwd_11_label | STRING | Baseline water depletion label for November |
| bwd_11_raw | DOUBLE | Baseline water depletion raw value for November |
| bwd_11_score | DOUBLE | Baseline water depletion score for November |
| bwd_12_cat | INT | Baseline water depletion category for December |
| bwd_12_label | STRING | Baseline water depletion label for December |
| bwd_12_raw | DOUBLE | Baseline water depletion raw value for December |
| bwd_12_score | DOUBLE | Baseline water depletion score for December |
| bws_01_cat | INT | Baseline water stress category for January |
| bws_01_label | STRING | Baseline water stress label for January |
| bws_01_raw | DOUBLE | Baseline water stress raw value for January |
| bws_01_score | DOUBLE | Baseline water stress score for January |
| bws_02_cat | INT | Baseline water stress category for February |
| bws_02_label | STRING | Baseline water stress label for February |
| bws_02_raw | DOUBLE | Baseline water stress raw value for February |
| bws_02_score | DOUBLE | Baseline water stress score for February |
| bws_03_cat | INT | Baseline water stress category for March |
| bws_03_label | STRING | Baseline water stress label for March |
| bws_03_raw | DOUBLE | Baseline water stress raw value for March |
| bws_03_score | DOUBLE | Baseline water stress score for March |
| bws_04_cat | INT | Baseline water stress category for April |
| bws_04_label | STRING | Baseline water stress label for April |
| bws_04_raw | DOUBLE | Baseline water stress raw value for April |
| bws_04_score | DOUBLE | Baseline water stress score for April |
| bws_05_cat | INT | Baseline water stress category for May |
| bws_05_label | STRING | Baseline water stress label for May |
| bws_05_raw | DOUBLE | Baseline water stress raw value for May |
| bws_05_score | DOUBLE | Baseline water stress score for May |
| bws_06_cat | INT | Baseline water stress category for June |
| bws_06_label | STRING | Baseline water stress label for June |
| bws_06_raw | DOUBLE | Baseline water stress raw value for June |
| bws_06_score | DOUBLE | Baseline water stress score for June |
| bws_07_cat | INT | Baseline water stress category for July |
| bws_07_label | STRING | Baseline water stress label for July |
| bws_07_raw | DOUBLE | Baseline water stress raw value for July |
| bws_07_score | DOUBLE | Baseline water stress score for July |
| bws_08_cat | INT | Baseline water stress category for August |
| bws_08_label | STRING | Baseline water stress label for August |

## What you can use it for

- Global water-risk assessment and ranking.
- Risk indicators for water management and investment decisions.
- Analyse water-stress change under future scenarios.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('WRI/Aqueduct_Water_Risk/V4/baseline_monthly');
```

- Earth Engine ID: `WRI/Aqueduct_Water_Risk/V4/baseline_monthly`
- Providers: World Resources Institute, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Water_Risk_V4_baseline_monthly

## License and citation

- License: proprietary
- Keywords: aqueduct, flood, monitoring, surface-ground-water, table, wri
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2010-01-01 to 2080-12-31. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): The WRI datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI, where applicable, as the source of the data. For more information check [WRI's open data commitment](https://www.wri.org/data/open-data-commitment), (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 4.0. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Water_Risk_V4_baseline_monthly.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [WRI Aqueduct Baseline Annual Version 4.0](/pages/82934379/)
- [WRI Aqueduct Future Annual Version 4.0](/pages/0943ca32/)
- [GFPLAIN250m: Global 250m Floodplain Dataset](/en/pages/fcae03ea/)
- [GLCF: Landsat Global Inland Water](/en/pages/500a347f/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
