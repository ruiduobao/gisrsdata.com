---
title: "United Nations Geospatial Data: BNDA_simplified"
date: 2026-11-03 12:00:00
---

# United Nations Geospatial Data: BNDA_simplified

<!-- imgpipe:hero -->
![United Nations Geospatial Data: BNDA_simplified sample image](/img/datasets/b71c8d49.jpg)

*Sample image from the Google Earth Engine data catalog (UN/Geodata/BNDA_simplified/current); © the data provider.*
<!-- /imgpipe:hero -->

Original name: United Nations Geospatial Data: BNDA_simplified

## What this dataset is

The United Nations Geospatial Data, or Geodata, is a worldwide geospatial
dataset of the United Nations.

The United Nations Geodata is provided to facilitate the preparation of
cartographic materials in the United Nations includes geometry, attributes
and labels to facilitate the adequate depiction and naming of geographic
features for the preparation of maps in accordance with United Nations
policies and practices.

The geospatial dataset include polygons/areas of countries
(BNDA_simplified). Please refer this [page](https://geoportal.un.org/arcgis/home/item.html?id=e4ee80edac9d4e08b8303522dd4a5fc1)
for more information.

## Coverage and time range

- Coverage: Spatial: global; temporal: 2023; type: vector/table.
- Time range: 2023-02-11 to 2023-02-12

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| admiso | STRING | ISO-3166 alpha-3 code of the area's administrator. |
| geo_cd | INT | UN M49 geographical region code |
| georeg | STRING | UN M49 geographic region |
| globalid | STRING | GlobalID |
| globalid_1 | STRING | GlobalID_1 |
| int_cd | STRING | UN M49 intermediary region code; 0 if unset |
| intreg | STRING | UN M49 intermediary region; empty if "int_cd" is 0 |
| iso2cd | STRING | ISO-3166 alpha-2 code |
| iso3cd | STRING | ISO-3166 alpha-3 code |
| lbl_en | STRING | Cartographic label (English) |
| lbl_fr | STRING | Cartographic label (French) |
| m49_cd | STRING | UN M49 country or area code |
| nam_en | STRING | Name (English) |
| name_fr | STRING | Name (French) |
| objectid | STRING | Internal object ID number |
| st_area_sh | DOUBLE | Total area of the geometry |
| stscod | INT | Sovereignty status code:  * 0: Antarctica * 1: State * 2: Occupied Palestinian Territory * 3: Non-Self Governing Territory * 4: Territory * 5: Special Region or Province * 99: Undetermined |
| sub_cd | INT | UN M49 sub-region code |
| subreg | STRING | UN M49 sub-region |

## What you can use it for

- Cartography with UN-standard boundaries.
- Statistical aggregation by UN M49 region codes.
- Official country names and ISO code cross-reference.

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('UN/Geodata/BNDA_simplified/current');
```

- Earth Engine ID: `UN/Geodata/BNDA_simplified/current`
- Providers: United Nations Geospatial, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/UN_Geodata_BNDA_simplified_current

## License and citation

- License: proprietary_non_commercial
- Keywords: borders, countries, infrastructure-boundaries, table
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Supplementary information (verified against official STAC)

- Precise spatial extent: longitude -180 to 180, latitude -90 to 90. [Source: STAC extent.spatial.bbox]
- Temporal range (exact dates): 2023-02-11 to 2023-02-12. [Source: STAC extent.temporal.interval]
- Terms of use (verbatim): The UN Geodata is a global geospatial database available for use by the UN Secretariat and external users. It can be used for various purposes, but commercial use is prohibited. The UN retains ownership of the data, and users must credit the UN as the source in their creations. The data is provided "as is" without warranties, and the UN is not liable for any damages or losses arising from its use. Please refer this [page](https://developers.google.com/earth-engine/datasets/papers/BNDA_terms_of_use.pdf) for more information. Note: Users of the Data that are not subject to the administrative instruction ("Outside Users") may only use the Data for the purpose for which the Data is suitable, as identified by the Geospatial Information Section upon transmission of or granting access to the Data. Intellectual property over the Data shall at all times vest with the United Nations. Intellectual property over the products created using the Data shall vest with the Outside User. The United Nations shall be recognized as the source of the Data in any products created by Outside Users using the Data, unless the Outside Users alter the Data or combine the Data with other data sets. In case of doubt regarding crediting the United Nations as the Data source, please contact: geospatial@un.org. Outside Users acknowledge that any right to access and use the Data is revocable and non-transferable. Under no circumstances may the Data be used for commercial purposes. [Source: STAC gee:terms_of_use]
- Deprecation and version: gee:status = ready; version = 20230210. [Source: STAC deprecated / gee:status / version / links]
- Providers and roles: United Nations Geospatial (licensor, producer); Google Earth Engine (host). [Source: STAC providers]

> This section was added by the enrichment backfill. All facts come from the official Earth Engine STAC metadata (https://earthengine-stac.storage.googleapis.com/catalog/UN/UN_Geodata_BNDA_simplified_current.json) and are labelled with their source; where wording differs from the main text, the source noted here prevails.
## Related datasets

- [ESA WorldCereal AEZ v100](/en/pages/1c72ec66/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2015, Country Boundaries](/en/pages/6acf3380/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, First-Level Administrative Units](/en/pages/b2ab3105/)
- [FAO GAUL 500m Simplified: Global Administrative Unit Layers 2025, Second-Level Administrative Units](/en/pages/313e2d03/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
