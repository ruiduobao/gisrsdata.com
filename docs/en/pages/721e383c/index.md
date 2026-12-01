---
title: "FORMA Raw Output FIRMS"
date: 2026-11-03 12:00:00
---

# FORMA Raw Output FIRMS

<!-- imgpipe:hero -->
![FORMA Raw Output FIRMS sample image](/img/datasets/721e383c.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/GFW/FORMA/raw_output_firms); © the data provider.*
<!-- /imgpipe:hero -->

Original name: FORMA Raw Output FIRMS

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
MODIS FIRMS data becomes available, approximately every day.

Each band gives a percentage of clearing (from 0 to 100) for
different accumulation periods. "N" is the number of days between the latest FIRMS update
and the previous NDVI update. N is given by the 'date_delta' property.

## Coverage and time range

- Coverage: Spatial: tropical forests; temporal: 2017 to 2019; resolution: 250 m.
- Time range: 2017-04-08 to 2019-05-18

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| nday | Percentage of clearing in the last N days | 250 |  |
| delta_nday | Percentage of clearing in the last 96+N days | 250 |  |
| near_term_delta_nday | Percentage of clearing in the last 32+N days | 250 |  |

## What you can use it for

- Near-real-time tropical forest clearing alerts.
- Monitor deforestation hotspots.
- Leads for forest enforcement and verification.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WRI/GFW/FORMA/raw_output_firms');
```

- Earth Engine ID: `WRI/GFW/FORMA/raw_output_firms`
- Providers: World Resources Institute / Global Forest Watch, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_GFW_FORMA_raw_output_firms

## License and citation

- License: proprietary
- Keywords: daily, deforestation, fire, forest, forma, gfw, modis, monitoring, wri
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: nday = %; delta_nday = %; near_term_delta_nday = %. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -120 to 180, latitude -50 to 40. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2017-04-08 to 2019-05-18. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 250 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Percentage of clearing in the last N days (bands nday; stretch 0 – 0.01). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The FORMA datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI and GFW, where applicable, as the source of the data. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute / Global Forest Watch (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GFW_FORMA_raw_output_firms.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [FORMA Alert Thresholds](/pages/299d3b97/)
- [FORMA Alerts](/pages/d92138fe/)
- [FIRMS: Fire Information for Resource Management System](/en/pages/4ae50fa9/)
- [FireCCI51: MODIS Fire_cci Burned Area Pixel Product, Version 5.1](/en/pages/2a6e2416/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
