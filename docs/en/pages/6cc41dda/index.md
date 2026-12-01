---
title: "iNaturalist Multispecies Open Range Maps"
date: 2026-11-03 12:00:00
---

# iNaturalist Multispecies Open Range Maps

<!-- imgpipe:hero -->
![iNaturalist Multispecies Open Range Maps sample image](/img/datasets/6cc41dda.jpg)

*Sample image from the Google Earth Engine data catalog (iNaturalist/MULTI_SPECIES/LATEST); © the data provider.*
<!-- /imgpipe:hero -->

Original name: iNaturalist Multispecies Open Range Maps

## What this dataset is

The iNaturalist Multispecies Range Dataset provides modeled geographic
ranges for thousands of species. Dataset contains species polygons, with
attributes such as taxon_id, name, scientific_name, and geomodel_version.
Ranges are estimated from iNaturalist community observations and updated on
a monthly basis. These datasets enable large-scale biodiversity analyses,
ecological modeling, and integration with other spatial data.
This dataset contains the latest available range maps for multiple species
from iNaturalist. The dataset is available through BigQuery.

## Coverage and time range

- Coverage: Spatial: global; temporal: Feb to Mar 2025 (monthly updates); format: polygon vectors.
- Time range: 2025-02-25 to 2025-03-25

## Resolution and specifications

- Data type: bigquery_table, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| taxon_id | STRING | Unique identifier for a species in iNaturalist |
| parent_taxon_id | STRING | Identifier for the immediate higher-level taxon (e.g., genus or family), giving taxonomic context. |
| name | STRING | The scientific name of the species. |
| rank | STRING | Taxonomic rank of the taxon (e.g., species, genus, family, order). Useful for filtering or grouping taxa by level. |
| iconic_taxon_id | STRING | Internal identifier for one of iNaturalist's "iconic taxa" - broad, recognizable groups such as Mammalia, Aves, Reptilia, Plantae. |
| iconic_taxon_name | STRING | The iconic taxon name of the species (e.g., Mammalia, Aves). |
| geomodel_version | STRING | The version of the geomodel used. |
| geometry | GEOMETRY | Polygon or multipolygon in WGS84 (EPSG:4326) representing the modeled distribution. |

## What you can use it for

- Multispecies range mapping.
- Range data for biodiversity analysis.
- Integrate species ranges with other spatial data.

## How to get it

In Earth Engine:

```js
var dataset = ee.ImageCollection('iNaturalist/MULTI_SPECIES/LATEST');
```

- Earth Engine ID: `iNaturalist/MULTI_SPECIES/LATEST`
- Providers: iNaturalist, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/iNaturalist_MULTI_SPECIES_LATEST

## License and citation

- License: CC-BY-4.0
- Keywords: bigquery, biodiversity, ecosystems, range, species
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2025-02-25 to 2025-03-25. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 2.23. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: iNaturalist (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/iNaturalist/iNaturalist_MULTI_SPECIES_LATEST.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [AG100: ASTER Global Emissivity Dataset 100-meter V003](/en/pages/3510f165/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ECOSTRESS Tiled Ancillary NDVI and Albedo L2 Global 70 m V002](/en/pages/a7bebe55/)
- [ECOSTRESS Land Surface Temperature and Emissivity L2 Global 70 m V002](/en/pages/f726b0e6/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
