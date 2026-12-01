---
title: "FORMA Raw Output NDVI"
date: 2026-11-03 12:00:00
---

# FORMA Raw Output NDVI

<!-- imgpipe:hero -->
![FORMA Raw Output NDVI sample image](/img/datasets/987a314f.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/GFW/FORMA/raw_output_ndvi); © the data provider.*
<!-- /imgpipe:hero -->

Original name: FORMA Raw Output NDVI

## What this dataset is

**NOTE from WRI**: WRI decided to stop updating FORMA alerts. The goal was
to simplify the [Global Forest Watch](https://www.globalforestwatch.org)
user experience and reduce redundancy.
We found that [Terra-i](http://www.terra-i.org/terra-i.html) and
[GLAD](https://glad-forest-alert.appspot.com/) were more frequently used.
Moreover, using GLAD as a standard, found that Terra-i outperformed
FORMA globally.

FORMA alerts are detected using a combination of two MODIS
products: NDVI (Normalized Difference Vegetation Index) and FIRMS
(Fires Information for Resource Management System). NDVI updates are
processed every 16 days, while fire updates are processed daily. Models
are developed individually for each ecogroup to relate the two inputs to
the area of clearing, using the Hansen annual tree cover loss data to train
the model. The minimum threshold to qualify as an alert is 25% of the pixel
cleared, though thresholds vary by ecogroup to minimize false positives.
Here is an [example script](https://code.earthengine.google.com/f29b1e4360f3fc36847bd789ceeb20f6)
for a quick introduction to the FORMA datasets.

The images in this ImageCollection contain the raw FORMA data calculated after new
MODIS NDVI data becomes available, approximately every 16 days.

The image contains 4 bands. The 'delta', 'near_term_delta', and 'clearing' bands
all give a percentage of clearing (from 0 to 100) for different accumulation periods.
Accuracy gives a measure of confidence in these predictions
(0 = very little confidence, 100 is high confidence).

## Coverage and time range

- Coverage: Spatial: tropical forests; temporal: 2012 to 2019; resolution: 250 m.
- Time range: 2012-01-01 to 2019-04-23

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| delta | Percentage of clearing in the last 96 days | 250 |  |
| near_term_delta | Percentage of clearing in the last 32 days | 250 |  |
| accuracy | Confidence in predictions | 250 |  |
| clearing | Percentage of clearing in the last 365 days | 250 |  |

## What you can use it for

- Near-real-time tropical forest clearing alerts.
- Monitor deforestation hotspots.
- Leads for forest enforcement and verification.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WRI/GFW/FORMA/raw_output_ndvi');
```

- Earth Engine ID: `WRI/GFW/FORMA/raw_output_ndvi`
- Providers: World Resources Institute / Global Forest Watch, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_GFW_FORMA_raw_output_ndvi

## License and citation

- License: proprietary
- Keywords: daily, deforestation, forest, forest-biomass, forma, gfw, modis, monitoring, wri
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: delta = %; near_term_delta = %; accuracy = %; clearing = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -120 to 180, latitude -50 to 40. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2012-01-01 to 2019-04-23. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 250 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Percent of clearing in the last 365 days (bands clearing; stretch 0 – 1). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The FORMA datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI and GFW, where applicable, as the source of the data. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute / Global Forest Watch (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GFW_FORMA_raw_output_ndvi.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [FORMA Vegetation T-Statistics](/pages/cb9137be/)
- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
