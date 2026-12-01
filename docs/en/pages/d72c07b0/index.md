---
title: "YCEO Surface Urban Heat Islands: Spatially-Averaged Monthly Composites of Daytime and Nighttime Intensity"
date: 2026-11-03 12:00:00
---

# YCEO Surface Urban Heat Islands: Spatially-Averaged Monthly Composites of Daytime and Nighttime Intensity

<!-- imgpipe:hero -->
![YCEO Surface Urban Heat Islands: Spatially-Averaged Monthly Composites of Daytime and Nighttime Intensity sample image](/img/datasets/d72c07b0.jpg)

*Sample image from the Google Earth Engine data catalog (YALE/YCEO/UHI/UHI_monthly_averaged/v4); © the data provider.*
<!-- /imgpipe:hero -->

Original name: YCEO Surface Urban Heat Islands: Spatially-Averaged Monthly Composites of Daytime and Nighttime Intensity

## What this dataset is

This dataset contains annual, summertime, and wintertime surface urban
heat island (SUHI) intensities for day and night for over 10,000 urban clusters
throughout the world. The dataset was created using the MODIS 8-day TERRA and
AQUA land surface temperature (LST) products, the Landscan urban extent
database, the Global Multi-resolution Terrain Elevation Data 2010, and the
European Space Agency (ESA) Climate Change Initiative (CCI) land cover data
using the Simplified Urban-Extent Algorithm. The product is available both at
the pixel level (at 300 m resolution after downscaling) and as urban cluster
means from 2003 to 2018. The monthly composites are only available as urban
cluster means.

A summary of older versions,
including changes from the dataset created and analyzed in the originally
published manuscript can be found on the
[Yale Center for Earth Observation website](https://yceo.yale.edu/research/global-surface-uhi-explorer).
The dataset can also be explored using the [Global Surface UHI
Explorer web application](https://yceo.users.earthengine.app/view/uhimap).

The dataset is split into the following six components:

1. **UHI_all_averaged:** Image containing cluster-mean
composite daytime and nighttime SUHI intensity for annual, summer,
and winter.

2. **UHI_monthly_averaged:** Image containing cluster-mean
monthly composites of daytime and nighttime SUHI intensity.

3. **UHI_yearly_averaged:** Image collection of cluster-mean
yearly composites of daytime and nighttime SUHI intensity from 2003.
to 2018.

4. **UHI_yearly_pixel:** Image collection of spatially
disaggregated (nominal scale of 300 m) annual daytime and nighttime
SUHI intensity from 2003 to 2018.

5. **Summer_UHI_yearly_pixel:** Image collection of spatially
disaggregated (nominal scale of 300 m) summertime daytime and
nighttime SUHI intensity from 2003 to 2018.

6. **Winter_UHI_yearly_pixel:** Image collection of spatially
disaggregated (nominal scale of 300 m) wintertime daytime and
nighttime SUHI intensity from 2003 to 2018.

This asset is the second component.

## Coverage and time range

- Coverage: Spatial: global urban clusters; temporal: 2003 to 2018; resolution: 300 m.
- Time range: 2003-01-01 to 2018-12-31

## Resolution and specifications

- Spatial resolution: about 300 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Jan_day_UHI | January Daytime UHI | 300 |  |
| Jan_night_UHI | January Nighttime UHI | 300 |  |
| Feb_day_UHI | February Daytime UHI | 300 |  |
| Feb_night_UHI | February Nighttime UHI | 300 |  |
| Mar_day_UHI | March Daytime UHI | 300 |  |
| Mar_night_UHI | March Nighttime UHI | 300 |  |
| Apr_day_UHI | April Daytime UHI | 300 |  |
| Apr_night_UHI | April Nighttime UHI | 300 |  |
| May_day_UHI | May Daytime UHI | 300 |  |
| May_night_UHI | May Nighttime UHI | 300 |  |
| Jun_day_UHI | June Daytime UHI | 300 |  |
| Jun_night_UHI | June Nighttime UHI | 300 |  |
| Jul_day_UHI | July Daytime UHI | 300 |  |
| Jul_night_UHI | July Nighttime UHI | 300 |  |
| Aug_day_UHI | August Daytime UHI | 300 |  |
| Aug_night_UHI | August Nighttime UHI | 300 |  |
| Sep_day_UHI | September Daytime UHI | 300 |  |
| Sep_night_UHI | September Nighttime UHI | 300 |  |
| Oct_day_UHI | October Daytime UHI | 300 |  |
| Oct_night_UHI | October Nighttime UHI | 300 |  |
| Nov_day_UHI | November Daytime UHI | 300 |  |
| Nov_night_UHI | November Nighttime UHI | 300 |  |
| Dec_day_UHI | December Daytime UHI | 300 |  |
| Dec_night_UHI | December Nighttime UHI | 300 |  |

## What you can use it for

- Global urban heat island intensity analysis.
- Study vegetation control on heat islands.
- Data for urban heat-risk assessment.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('YALE/YCEO/UHI/UHI_monthly_averaged/v4');
```

- Earth Engine ID: `YALE/YCEO/UHI/UHI_monthly_averaged/v4`
- Providers: Yale Center for Earth Observation (YCEO), Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/YALE_YCEO_UHI_UHI_monthly_averaged_v4

## License and citation

- License: CC-BY-4.0
- Keywords: climate, uhi, urban, weather-and-climate, yale
- Citation: Chakraborty, T., & Lee, X. (2019). A simplified urban-extent algorithm
to characterize surface urban heat islands on a global scale and examine
vegetation control on their spatiotemporal variability. International
Journal of Applied Earth Observation and Geoinformation, 74, 269-280.
[doi:10.1016/j.jag.2018.09.015](https://doi.org/10.1016/j.jag.2018.09.015)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: °C: Jan_day_UHI, Jan_night_UHI, Feb_day_UHI, Feb_night_UHI, Mar_day_UHI, Mar_night_UHI, Apr_day_UHI, Apr_night_UHI, May_day_UHI, May_night_UHI, Jun_day_UHI, Jun_night_UHI, Jul_day_UHI, Jul_night_UHI, Aug_day_UHI, Aug_night_UHI, Sep_day_UHI, Sep_night_UHI, Oct_day_UHI, Oct_night_UHI, Nov_day_UHI, Nov_night_UHI, Dec_day_UHI, Dec_night_UHI. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -49.98 to 69.7. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2003-01-01 to 2018-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 300 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: January Daytime UHI (bands Jan_day_UHI; stretch -1.5 – 7.5; palette 313695, 74add1, fed976, feb24c, fd8d3c, fc4e2a, e31a1c, b10026). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 4. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: Yale Center for Earth Observation (YCEO) (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/YALE/YALE_YCEO_UHI_UHI_monthly_averaged_v4.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [YCEO Surface Urban Heat Islands: Pixel-Level Annual Daytime and Nighttime Intensity](/pages/2bf0c0f9/)
- [YCEO Surface Urban Heat Islands: Pixel-Level Composites of Yearly Summertime Daytime and Nighttime Intensity](/pages/11d25185/)
- [YCEO Surface Urban Heat Islands: Pixel-Level Yearly Composites of Wintertime Daytime and Nighttime Intensity](/pages/b0a40dc1/)
- [YCEO Surface Urban Heat Islands: Spatially-Averaged Daytime and Nighttime Intensity for Annual, Summer, and Winter](/pages/05bf15d2/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
