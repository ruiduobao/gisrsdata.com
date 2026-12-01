---
title: "FORMA Alerts"
date: 2026-11-03 12:00:00
---

# FORMA Alerts

<!-- imgpipe:hero -->
![FORMA Alerts sample image](/img/datasets/d92138fe.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/GFW/FORMA/alerts); © the data provider.*
<!-- /imgpipe:hero -->

Original name: FORMA Alerts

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

The percentage of clearing takes a value of 0, no clearing detected,
or in the range [ecogroup_bound:100), where ecogroup_bound is given by
WRI/GFW/FORMA/thresholds .
The time periods over which data is collected varies by N-days, where N is the number
of days between the alert_date and the last MODIS NDVI update.

## Coverage and time range

- Coverage: Spatial: tropical forests; temporal: 2012 to 2019; resolution: 250 m.
- Time range: 2012-01-01 to 2019-05-18

## Resolution and specifications

- Spatial resolution: about 250 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| alert_delta | Percentage of clearing which during the 6 MODIS periods (96 + N days) preceding the corresponding alert_date value for the pixel | 250 |  |
| alert_date | Timestamp in milliseconds since 1970/01/01 | 250 |  |

## What you can use it for

- Near-real-time tropical forest clearing alerts.
- Monitor deforestation hotspots.
- Leads for forest enforcement and verification.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WRI/GFW/FORMA/alerts');
```

- Earth Engine ID: `WRI/GFW/FORMA/alerts`
- Providers: World Resources Institute / Global Forest Watch, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_GFW_FORMA_alerts

## License and citation

- License: proprietary
- Keywords: daily, deforestation, fire, forest, forma, gfw, modis, monitoring, wri
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: alert_delta = %; alert_date = ms. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -120 to 180, latitude -50 to 40. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2012-01-01 to 2019-05-18. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 250 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: FORMA Alerts (bands alert_delta; stretch 25 – 75; palette d65898, da68a2). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The FORMA datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI and GFW, where applicable, as the source of the data. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = Unknown; latest-version: WRI_GFW_FORMA_alerts; predecessor-version: FORMA_FORMA_500m. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute / Global Forest Watch (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GFW_FORMA_alerts.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [FORMA Alert Thresholds](/pages/299d3b97/)
- [FORMA Raw Output FIRMS](/pages/721e383c/)
- [FIRMS: Fire Information for Resource Management System](/en/pages/4ae50fa9/)
- [FireCCI51: MODIS Fire_cci Burned Area Pixel Product, Version 5.1](/en/pages/2a6e2416/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
