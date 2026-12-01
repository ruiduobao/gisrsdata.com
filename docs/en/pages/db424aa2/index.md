---
title: "SOLUS: Soil properties of the conterminous United States at 100-m resolution"
date: 2026-11-03 12:00:00
---

# SOLUS: Soil properties of the conterminous United States at 100-m resolution

<!-- imgpipe:hero -->
![SOLUS: Soil properties of the conterminous United States at 100-m resolution sample image](/img/datasets/db424aa2.jpg)

*Sample image from the Google Earth Engine data catalog (USDA/SOLUS100/V0); © the data provider.*
<!-- /imgpipe:hero -->

Original name: SOLUS: Soil properties of the conterminous United States at 100-m resolution

## What this dataset is

SOLUS (Soil Landscapes of the United States) is a national map product
developed by the National Cooperative Soil Survey that is focused on
providing a consistent set of spatially continuous soil property maps to
support large scope soil investigations and land use decisions. SOLUS maps
use a digital soil mapping framework that combines multiple sources of soil
survey data with environmental covariate data and machine learning.
SOLUS100 is 100 m spatial resolution. Each 100 m raster cell represents
a 100 m by 100 m square on the ground with soil property values
estimated at seven depths: 0, 5, 15, 30, 60, 100, and 150 cm.

It provides estimates for soil organic carbon, bulk density, pH,
texture fractions (clay, silt, sand), calcium carbonate equivalent,
and depth to an anylithic contact (e.g. bedrock).

Each soil property is represented by a separate image in this collection.
For each soil property except depth to anylithic contact, bands are
provided for 7 depths: 0, 5, 15, 30, 60, 100, and 150cm. For each depth,
4 layers are provided: predicted value, lower 95% confidence limit,
upper 95% confidence limit, and a relative property index.
For depth to anylithic contact, a single image provides the 4 layers
representing depth in cm.

Image IDs correspond to soil properties:

*   `soc`: Soil organic carbon (%)
*   `bd`: Bulk density (g/cm^3)
*   `phh2o`: pH in water
*   `claytotal`: Clay (%)
*   `silttotal`: Silt (%)
*   `sandtotal`: Sand (%)
*   `caco3`: Calcium Carbonate (%)
*   `anylithicdpt`: Depth to an Anylithic Contact (cm)

## Coverage and time range

- Coverage: Spatial: CONUS; temporal: 2023; resolution: 100 m.
- Time range: 2023-12-15 to 2024-01-01

## Resolution and specifications

- Spatial resolution: about 100 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| r_0_cm_p | Predicted value of soil property at 0cm depth | 100 |  |
| r_0_cm_l | Lower 95% confidence limit of soil property at 0cm depth | 100 |  |
| r_0_cm_h | Upper 95% confidence limit of soil property at 0cm depth | 100 |  |
| r_0_cm_rpi | Relative property index of soil property at 0cm depth | 100 |  |
| r_5_cm_p | Predicted value of soil property at 5cm depth | 100 |  |
| r_5_cm_l | Lower 95% confidence limit of soil property at 5cm depth | 100 |  |
| r_5_cm_h | Upper 95% confidence limit of soil property at 5cm depth | 100 |  |
| r_5_cm_rpi | Relative property index of soil property at 5cm depth | 100 |  |
| r_15_cm_p | Predicted value of soil property at 15cm depth | 100 |  |
| r_15_cm_l | Lower 95% confidence limit of soil property at 15cm depth | 100 |  |
| r_15_cm_h | Upper 95% confidence limit of soil property at 15cm depth | 100 |  |
| r_15_cm_rpi | Relative property index of soil property at 15cm depth | 100 |  |
| r_30_cm_p | Predicted value of soil property at 30cm depth | 100 |  |
| r_30_cm_l | Lower 95% confidence limit of soil property at 30cm depth | 100 |  |
| r_30_cm_h | Upper 95% confidence limit of soil property at 30cm depth | 100 |  |
| r_30_cm_rpi | Relative property index of soil property at 30cm depth | 100 |  |
| r_60_cm_p | Predicted value of soil property at 60cm depth | 100 |  |
| r_60_cm_l | Lower 95% confidence limit of soil property at 60cm depth | 100 |  |
| r_60_cm_h | Upper 95% confidence limit of soil property at 60cm depth | 100 |  |
| r_60_cm_rpi | Relative property index of soil property at 60cm depth | 100 |  |
| r_100_cm_p | Predicted value of soil property at 100cm depth | 100 |  |
| r_100_cm_l | Lower 95% confidence limit of soil property at 100cm depth | 100 |  |
| r_100_cm_h | Upper 95% confidence limit of soil property at 100cm depth | 100 |  |
| r_100_cm_rpi | Relative property index of soil property at 100cm depth | 100 |  |
| r_150_cm_p | Predicted value of soil property at 150cm depth | 100 |  |
| r_150_cm_l | Lower 95% confidence limit of soil property at 150cm depth | 100 |  |
| r_150_cm_h | Upper 95% confidence limit of soil property at 150cm depth | 100 |  |
| r_150_cm_rpi | Relative property index of soil property at 150cm depth | 100 |  |
| r_cm_p | Predicted depth to anylithic contact in cm | 100 |  |
| r_cm_l | Lower 95% confidence limit of depth to anylithic contact in cm | 100 |  |
| r_cm_h | Upper 95% confidence limit of depth to anylithic contact in cm | 100 |  |
| r_cm_rpi | Relative property index of depth to anylithic contact | 100 |  |

## What you can use it for

- Soil organic carbon stock and carbon accounting.
- Soil-property base maps for precision agriculture.
- Support land-use decisions and soil surveys.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('USDA/SOLUS100/V0');
```

- Earth Engine ID: `USDA/SOLUS100/V0`
- Providers: USDA-ARS, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USDA_SOLUS100_V0

## License and citation

- License: proprietary
- Keywords: soil, usda
- Citation: Nauman, T. W., Kienast-Brown, S., Roecker, S. M., Brungard, C., White,
D., Philippe, J., & Thompson, J. A. (2024). Soil landscapes of the
United States (SOLUS): developing predictive soil property maps of the
conterminous United States using hybrid training sets. Soil Science
Society of America Journal, 1-20.
[doi:10.1002/saj2.20769](https://doi.org/10.1002/saj2.20769)

- DOI: 10.1002/saj2.20769

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: r_cm_p = cm; r_cm_l = cm; r_cm_h = cm. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -125 to -66, latitude 24 to 50. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2023-12-15 to 2024-01-01. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 100 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Soil Organic Carbon (bands r_0_cm_p; stretch 0 – 2000). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The SOLUS dataset is in the public domain and is available without restriction on use or distribution. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: USDA-ARS (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_SOLUS100_V0.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [NLDAS-2: North American Land Data Assimilation System Forcing Fields](/en/pages/4a88073a/)
- [OpenLandMap Soil Water Content at 33kPa (Field Capacity)](/en/pages/cf9a4017/)
- [OpenLandMap USDA Soil Taxonomy Great Groups](/en/pages/cea3aca8/)
- [OpenLandMap Soil pH in H2O](/en/pages/781eee94/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
