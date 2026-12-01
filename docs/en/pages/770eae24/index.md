---
title: "WRI Aqueduct Floods Hazard Maps Version 2"
date: 2026-11-03 12:00:00
---

# WRI Aqueduct Floods Hazard Maps Version 2

<!-- imgpipe:hero -->
![WRI Aqueduct Floods Hazard Maps Version 2 sample image](/img/datasets/770eae24.jpg)

*Sample image from the Google Earth Engine data catalog (WRI/Aqueduct_Flood_Hazard_Maps/V2); © the data provider.*
<!-- /imgpipe:hero -->

Original name: WRI Aqueduct Floods Hazard Maps Version 2

## What this dataset is

Aqueduct Floods data measures riverine and coastal food risks under both
current baseline conditions and future projections in 2030, 2050, and 2080.
In addition to providing hazard maps and assessing risks, Aqueduct Floods
helps to conduct comprehensive cost-benefit analysis to evaluate the value
of dike flood protection strategies.

Aqueduct Floods aims to empower disaster risk analysts and managers with
quantitative information on food risks and adaptation strategy costs, and to
help inform policy and investment decision-making.

Google Earth Engine team recommendation:

This dataset can be used for:

* Larger scale regional analysis: what is the broad risk to the big area of
  the size of a US county level / large city?
* Preliminary assessments: when you need a quick, regional-scale "first
  look" at potential changes in river discharge without needing precise
  floodplain inundation maps.
* Relative changes: This looks at different climate scenarios so can be
  used for generalized changes in magnitude of impacts

This dataset should not be used for:

* Detailed flood inundation mapping: such as looking at properties specific
  risk
* Flat, lowland rivers: the simplification of the equations do not take
  into account backwater effects (water flowing backwards) which happens a
  lot in flood plains
* Analyzing hydraulic structures: it is not suitable for assessing the
  specific impact of structures like bridges, levees, or weirs that cause
  significant backwater effects

Please see
[the technical note](https://files.wri.org/d8/s3fs-public/aqueduct-floods-methodology.pdf)
from data provider for full details on the methods used and to
understand if this data is right for your application.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2010 to 2080 (incl. projections); resolution: 1,000 m.
- Time range: 2010-01-01 to 2080-12-31

## Resolution and specifications

- Spatial resolution: about 1,000 m
- Data type: ImageCollection, accessed through Google Earth Engine

| Band | Description | Resolution (m) | Wavelength |
| --- | --- | --- | --- |
| inundation_depth | Flood inundation depth | 1000 |  |

## What you can use it for

- Regional-scale preliminary flood-risk assessment.
- Compare flood-impact changes across climate scenarios.
- Cost-benefit evaluation of dike protection strategies.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('WRI/Aqueduct_Flood_Hazard_Maps/V2');
```

- Earth Engine ID: `WRI/Aqueduct_Flood_Hazard_Maps/V2`
- Providers: World Resources Institute, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Flood_Hazard_Maps_V2

## License and citation

- License: proprietary
- Keywords: flood, monitoring, surface-ground-water, wri
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Band units: inundation_depth = m. [Source: STAC summaries.eo:bands gee:units]
- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2010-01-01 to 2080-12-31. [Source: STAC extent.temporal.interval]
- Native ground sample distance (GSD): 1000 m (may differ from the nominal pyramid pixel size; state which one you cite). [Source: STAC summaries.gsd]
- Official visualization parameters: Aqueduct Flood Hazard Maps (bands inundation_depth; stretch 0 – 1; palette ffffff, 0000ff). [Source: STAC summaries.gee:visualizations]
- Terms of use (verbatim): The WRI datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI, where applicable, as the source of the data. For more information check [WRI's open data commitment](https://www.wri.org/data/open-data-commitment), (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: World Resources Institute (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Flood_Hazard_Maps_V2.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [GFPLAIN250m: Global 250m Floodplain Dataset](/en/pages/fcae03ea/)
- [GLCF: Landsat Global Inland Water](/en/pages/500a347f/)
- [GRACE Monthly Mass Grids Release 06 Version 04 - Land](/en/pages/d281cddf/)
- [GRACE Monthly Mass Grids Release 6.3 Version 4 - Global Mascons](/en/pages/180b7c10/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
