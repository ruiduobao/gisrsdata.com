---
title: "WHRC Pantropical National Level Carbon Stock Dataset"
date: 2026-11-03 12:00:00
---

# WHRC Pantropical National Level Carbon Stock Dataset

<!-- imgpipe:hero -->
![WHRC Pantropical National Level Carbon Stock Dataset sample image](/img/datasets/60b6e347.jpg)

*Sample image from the Google Earth Engine data catalog (WHRC/biomass/tropical); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WHRC Pantropical National Level Carbon Stock Dataset

## What this dataset is

A national-level map of above-ground live woody biomass density for
tropical countries at 500m. This dataset was assembled from a combination
of co-located field measurements, LiDAR observations, and imagery recorded
from the Moderate Resolution Imaging Spectroradiometer (MODIS).

## Coverage and time range

- Coverage: Spatial: tropical countries; temporal: 2012; resolution: 500 m.
- Time range: 2012-01-29 to 2012-01-29

## Resolution and specifications

- Spatial resolution: about 500 m
- Data type: Image, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| Mg | Megagrams of aboveground live woody biomass per Hectare | 500 |  |

## What you can use it for

- Tropical aboveground biomass and carbon-stock assessment.
- Carbon density for deforestation emission estimates.
- National-level carbon mapping.

## How to get it

In Earth Engine:

```js
var dataset = ee.Image('WHRC/biomass/tropical');
```

- Earth Engine ID: `WHRC/biomass/tropical`
- Providers: WHRC, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WHRC_biomass_tropical

## License and citation

- License: proprietary_non_commercial
- Keywords: aboveground, biomass, carbon, forest-biomass, geophysical, pantropical, tropical, umd, whrc
- Citation: A. Baccini, S J. Goetz, W.S. Walker, N. T. Laporte, M. Sun, D.
Sulla-Menashe, J. Hackler, P.S.A. Beck, R. Dubayah, M.A. Friedl, S. Samanta
and R. A. Houghton. Estimated carbon dioxide emissions from tropical
deforestation improved by carbon-density maps. 2012 Nature Climate Change,
[doi:10.1038/NCLIMATE1354](https://doi.org/10.1038/NCLIMATE1354)


> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: Mg = Mg/ha. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2012-01-29 to 2012-01-29. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 500 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Aboveground Live Woody Biomass (bands Mg; stretch 0 – 350; palette 17 colors). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): - The national level dataset is freely available for use for scientific, conservation, and educational purposes. - Users acknowledge that they themselves are responsible for determining whether the dataset is of sufficient quality and appropriateness for their objectives. - Users agree that they will make reasonable efforts to provide appropriate feedbacks and notification of any significant errors that they identify in the dataset. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: WHRC (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WHRC/WHRC_biomass_tropical.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)
- [ECOSTRESS Land Surface Temperature and Emissivity L2 Global 70 m V002](/en/pages/f726b0e6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
