---
title: "Proclamation: USGS GAP PAD-US v2.0"
date: 2026-11-03 12:00:00
---

# Proclamation: USGS GAP PAD-US v2.0

<!-- imgpipe:hero -->
![Proclamation: USGS GAP PAD-US v2.0 sample image](/img/datasets/97ecd8a0.jpg)

*Sample image from the Google Earth Engine data catalog (USGS/GAP/PAD-US/v20/proclamation); © the data provider.*
<!-- /imgpipe:hero -->

Original name: Proclamation: USGS GAP PAD-US v2.0

## What this dataset is

PAD-US is America's official national inventory of U.S. terrestrial and
marine protected areas that are dedicated to the preservation of biological
diversity and to other natural, recreation and cultural uses, managed for these
purposes through legal or other effective means.  This database is separated
into 4 separate table assets: designation, easement, fee, and proclamation.

The 'Proclamation' asset includes boundaries that provide
additional context for the features in the 'Fee', 'Designation', or 'Easement'
assets, suitable for display as an outline because internal ownership is not
represented. These include Military Lands, Proclamation Boundaries (National
Park Service and Forest Service), or Approved Acquisition Boundaries (U.S. Fish
and Wildlife Service).

The PAD-US database strives to be a complete inventory of areas dedicated to
the preservation of biological diversity, and other natural (including
extraction), recreational or cultural uses, managed for these purposes through
legal or other effective means.  PAD-US is an aggregation of \"best available\"
spatial data provided by agencies and organizations at a point in time.  This
includes both fee ownership of lands as well as management through leases,
easements, or other binding agreements.  The data also tracks Congressional
designations, Executive designations, and administrative designations
identified in management plans (e.g. Bureau of Land Management's 'Area of
Environmental Concern').  These factors provide for a robust dataset offering a
spatial representation of the complex U.S. protected areas network.  It is
important to have in mind a specific analysis question when approaching how to
work with the data.  As a full inventory of areas aggregated from authoritative
source data, PAD-US includes overlapping designation types and small boundary
discrepancies between agency datasets.  Overlapping designations largely occur
in the Federal estate of the 'Designation' or 'Combined' feature classes (e.g.
'Wilderness Area' over a 'Wild and Scenic River' and 'National Forest').

It is important to note the presence of overlaps, especially when trying to
calculate area statistics; overlapping boundaries count the same area of ground
multiple times.  While minor boundary discrepancies remain, most major overlaps
have been removed from the 'Fee' asset and this is the best source for
overall land area calculations by land manager ('Manager Name') within the
PAD-US database (data gaps limit calculations by fee ownership or 'Owner
Name').  Statistics summarizing 'Public Access' or Protection Status ('GAP
Status Code') by managing agency or organization from an analysis of the PAD-US
1.4 'Combined' feature class are [available](https://www.usgs.gov/core-science-systems/science-analytics-and-synthesis/gap/science/pad-us-statistics-and-reports)
and will be updated with PAD-US 2.0.  As the PAD-US database is a direct
aggregation of source data, the PAD-US development team does not alter spatial
linework.  The exception is to \"clip\" lands data along State boundary lines
(using the authoritative State boundary file provided by the U.S. Census
Bureau) and remove the small segments of boundaries created by this process
associated with State or local lands (not Federal or nonprofit lands).  Some
boundary discrepancies (or slivers) remain in the dataset.  Data overlaps have
been identified and are shared, along with the U.S. Census Bureau State
jurisdictional boundary file, with agency data stewards to facilitate edits in
source files that will then be incorporated in subsequent PAD-US versions over
time. The PAD-US database is built in collaboration with many partners and
data stewards.
[Information regarding data stewards is available](https://www.usgs.gov/core-science-systems/science-analytics-and-synthesis/gap/science/pad-us-data-stewards).

## Coverage and time range

- Coverage: Spatial: United States; temporal: 2018; type: vector/table.
- Time range: 2018-09-01 to 2018-09-01

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| Agg_Src | STRING | Source of data aggregator. |
| Category | STRING | The type of protection: designation, easement, fee, marine, other, proclamation, or unknown. |
| Comments | STRING | Additional comments. |
| Date_Est | STRING | Year protected area established. |
| Des_Tp | STRING | The detailed type of designation, e.g. 'area of critical environmental concern', 'local park', 'national park', 'wilderness area', etc. |
| EsmtHldr | STRING | The organization that holds the easement. |
| EHoldTyp | STRING | The type of easement holder. |
| FeatClass | DOUBLE | Unique id. |
| GAP_Sts | STRING | The level of protection or "status":  * 1: managed for biodiversity, disturbance events proceed or are mimicked * 2: managed for biodiversity, disturbance events suppressed * 3: managed for multiple uses, subject to extractive (e.g. mining or logging) or OHV use * 4: no known mandate for biodiversity protection. |
| GAPCdDt | STRING | Date the status code was determined. |
| GAPCdSrc | STRING | Source of the status code. |
| GIS_Acres | DOUBLE | Number of acres of the protected area calculated. |
| GIS_Src | STRING | The source of the GIS data. |
| Src_Date | STRING | The date the GIS data represent. |
| IUCN_Cat | STRING | The level of protection using IUCN protection status:  * Ia: Strict nature reserves * Ib: Wilderness areas * II: National park * III: Natural monument or feature * IV: Habitat/species management; Other Conservation Area; Unassigned * V: Protected landscape / seascape * VI: Protected area with sustainable use of natural resources |
| IUCNCtDt | STRING | Date of the IUCN category. |
| IUCNCtSrc | STRING | Source of the IUCN protected status. |
| Loc_Ds | STRING | Designation of the protected area at the local level. |
| Loc_Mang | STRING | The manager of the protected area. |
| Loc_Nm | STRING | The name of the protected area. |
| Loc_Own | STRING | The owner of the protected area. |
| Mang_Name | STRING | The name of the managing organization. |
| Mang_Type | STRING | The manager type. |
| Own_Name | STRING | The name of the owner of the protected area. |
| Own_Type | STRING | The type of owner organization. |
| Access | STRING | Accessibility to the protected area. |
| Access_Dt | STRING | The date of the access. |
| Access_Src | STRING | The source of the access data. |
| ID | STRING | The id of the protected area. |
| State_Nm | STRING | State names in two letter abbreviations |
| Unit_Nm | STRING | Units name |
| WDPA_Cd | STRING | The site code associated with the WDPA dataset. |

## What you can use it for

- US protected-area inventory and area statistics.
- Assess protection levels by GAP status.
- Boundary data for land management and conservation planning.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('USGS/GAP/PAD-US/v20/proclamation');
```

- Earth Engine ID: `USGS/GAP/PAD-US/v20/proclamation`
- Providers: US Geological Survey, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/USGS_GAP_PAD-US_v20_proclamation

## License and citation

- License: proprietary
- Keywords: conservation-easements, designation, infrastructure-boundaries, management, ownership, protected-areas, public-lands, table, usgs
- Citation: U.S. Geological Survey (USGS) Gap Analysis Project (GAP), 2018,
Protected Areas Database of the United States (PAD-US): U.S.
Geological Survey data release, [doi:10.5066/P955KPLE](https://doi.org/10.5066/P955KPLE).

- DOI: 10.5066/P955KPLE

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2018-09-01 to 2018-09-01. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): The Digital Object Identifier [doi:10.5066/P955KPLE](https://doi.org/10.5066/P955KPLE) for PAD-US 2.0 provides the persistent reference that should be used to obtain the data for use. The U.S. Geological Survey and all contributing data partners shall not be held liable for improper or incorrect use of the data described and (or) contained herein. All information is created with a specific end use or uses in mind. This is especially true for GIS data, which is expensive to produce and must be directed to meet the immediate program needs. These data were created with the expectation that they would be used for other applications; however, inappropriate uses are listed below. This list is in no way exhaustive but should serve as a guide to assess whether a proposed use can or cannot be supported by these data. For many uses, it is unlikely that PAD-US will provide the only data needed, and for uses with a regulatory outcome, authoritative agency data and field surveys should verify the result. PAD-US is recommended for users seeking basic information about more than one agency or organizations lands. Users should seek authoritative source data directly to answer questions regarding one agency or those requiring more frequent updates. Ultimately, it will be the responsibility of each data user to determine if these data can answer the question being asked. Inappropriate uses include: Using PAD-US for applications or analyses associated with one agency or a particular unit (agencies are always the best and authoritative source of their lands data and many publish updates more frequently than PAD-US). Using some data to map small areas (less than thousands of hectares), typically requiring mapping resolution at 1:24,000 scale (as boundary quality varies by data source) and using aerial photographs or ground surveys in areas where data are incomplete. Combining these data with other data finer than 1:100,000 scale to produce new hybrid maps or answer queries. Generating specific areal measurements from the data finer than the nearest thousand hectares. Representing boundaries as a legal representation for regulation or acquisition. Establishing definite occurrence or non-occurrence of any feature for an exact geographic area. Determining abundance, health, or condition of any feature. Using the data without acquiring and reviewing the metadata. (Note: the license field on this page reads "proprietary", which is a catalogue category label; the terms above govern actual use) [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: US Geological Survey (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GAP_PAD-US_v20_proclamation.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [Designation: USGS GAP PAD-US v2.0](/pages/3a617def/)
- [Easement: USGS GAP PAD-US v2.0](/pages/3311e509/)
- [Fee: USGS GAP PAD-US v2.0](/pages/c7440348/)
- [ESA WorldCereal AEZ v100](/en/pages/1c72ec66/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
