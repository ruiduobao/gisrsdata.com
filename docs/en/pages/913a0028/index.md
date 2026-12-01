---
title: "USDA NASS Cropland Data Layers"
date: 2026-11-03 12:00:00
---

# USDA NASS Cropland Data Layers

<!-- imgpipe:hero -->
![USDA NASS Cropland Data Layers sample image](/img/datasets/913a0028.jpg)

*Sample image from the Google Earth Engine data catalog (USDA/NASS/CDL); © the data provider.*
<!-- /imgpipe:hero -->

Original name: USDA NASS Cropland Data Layers

## What this dataset is

The Cropland Data Layer (CDL) is a crop-specific land cover data layer
created annually for the continental United States using moderate
resolution satellite imagery and extensive agricultural ground truth.
The CDL is created by the USDA, National Agricultural Statistics
Service (NASS), Research and Development Division, Geospatial
Information Branch, Spatial Analysis Research Section.

For detailed FAQ please visit [CropScape and Cropland Data
Layers - FAQs](https://www.nass.usda.gov/Research_and_Science/Cropland/sarsfaqs2.php).

To explore details about the classification accuracies and utility of
the data, see
[state-level omission and commission errors by crop type and year](https://www.nass.usda.gov/Research_and_Science/Cropland/metadata/meta.php).

The asset date is aligned with the calendar year of harvest. For most crops
the planted and harvest year are the same. Some exceptions: winter wheat is
unique, as it is planted in the prior year. A hay crop like alfalfa could
have been planted years prior.

For winter wheat the data also have a class called
"Double Crop Winter Wheat/Soybeans". Some mid-latitude areas of the US have
conditions such that a second crop (usually soybeans) can be planted
immediately after the harvest of winter wheat and itself still be harvested
within the same year. So for mapping winter wheat areas use both classes
(use both values 24 and 26).

While the CDL date is aligned with year of harvest, the map itself is
more representative of what was planted. In other words, a small percentage
of fields on a given year will not be harvested.

Some non-agricultural categories are duplicate due to
[two very different epochs in methodology](https://www.google.com/url?sa=D&q=https%3A%2F%2Fwww.nass.usda.gov%2FResearch_and_Science%2FCropland%2F).

The non-ag codes 63-65 and 81-88 are holdovers from the older
methodology and will only appear in CDLs from 2007 and earlier. The non-ag
codes from 111-195 are from the current methodology which uses the USGS NLCD
as non-ag training and will only appear in CDLs 2007 and newer.

2007 was a transition year so there may be both sets of categories in the
2007 national product but will not appear within the same state.

Note: The 2024 CDL only has the data band. The cultivated and
confidence bands are yet to be released by the provider.

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 1997 to 2025 (annual); resolution: 30 m.
- Time range: 1997-01-01 to 2025-01-01

## Resolution and specifications

- Spatial resolution: about 30 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| cropland | Main crop-specific land cover classification. | 30 |  |
| cultivated | Classification layer for identifying cultivated and non-cultivated land cover. Available from 2013 to 2023. | 30 |  |
| confidence | Per-pixel predicted confidence of the given classification, with 0 being the least confident and 100 the most confident. Available from 2008 to 2023 (Note: Confidence for Florida and Washington D.C. is unavailable for 2010). | 30 |  |

## What you can use it for

- US crop planting statistics and yield estimation.
- Analyse crop rotation and land-use change.
- Crop distribution data for agricultural policy and insurance.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USDA/NASS/CDL');
```

- Earth Engine ID: `USDA/NASS/CDL`
- Providers: USDA National Agricultural Statistics Service, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USDA_NASS_CDL

## License and citation

- License: proprietary
- Keywords: agriculture, cdl, crop, landcover, nass, usda
- Citation: USDA National Agricultural Statistics Service Cropland Data Layer. {YEAR}.
Published crop-specific data layer [Online]. Available at
[https://nassgeodata.gmu.edu/CropScape/](https://nassgeodata.gmu.edu/CropScape/)
(accessed {DATE}; verified {DATE}). USDA-NASS, Washington, DC.


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -127 to -65, latitude 24 to 51. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 1997-01-01 to 2025-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 30 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Crop Landcover (bands cropland; stretch 11 – 95; palette 133 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The NASS Cropland Data Layer has no copyright restrictions. The CDL is considered public domain and free to redistribute. However, NASS would appreciate acknowledgment for the usage of our CDL product. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA National Agricultural Statistics Service (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_NASS_CDL.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [TUBerlin/BigEarthNet/v1](/en/pages/06aa410b/)
- [CSP gHM: Global Human Modification](/en/pages/1227f44f/)
- [DESS China Terrace Map v1](/en/pages/3c0d1c61/)
- [Dynamic World V1](/en/pages/a78539ca/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
