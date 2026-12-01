---
title: "European Primary Forest Dataset - Points"
date: 2026-11-03 12:00:00
---

# European Primary Forest Dataset - Points

<!-- imgpipe:hero -->
![European Primary Forest Dataset - Points sample image](/img/datasets/95de453f.jpg)

*Sample image from the Google Earth Engine data catalog (HU_BERLIN/EPFD/V2/points); © the data provider.*
<!-- /imgpipe:hero -->

Original name: European Primary Forest Dataset - Points

## What this dataset is

European primary forest data harmonizes 48 different, mostly field-based
datasets of primary forests, and contains 18,411 individual patches
(41.1 Mha) spread across 33 countries. It includes includes mainly
old-growth, late-successional forests, but also some early seral stages
and young forests that originated after natural disturbances and natural
regeneration, without subsequent management.

For more information, including a complete list of authors and their
affiliations, please see the
[dataset documentation](https://www.nature.com/articles/s41597-021-00988-7)
This dataset is a point-based, where each point represents the
approximate center of a primary forest.

## Coverage and time range

- Coverage: Europe (33 countries)
- Time range: 2000-01-01 to 2019-12-31

## Resolution and specifications

- Data type: FeatureCollection, accessed through Google Earth Engine

| Field | Type | Description |
| --- | --- | --- |
| BIOGEOGRAP | STRING | Biogeographical region is defined by the European Environmental Agency, one of: Alpine, Arctic, Atlantic, Black Sea, Boreal, Continental, Macaronesia, Mediterranean, Pannonian, or Steppic. |
| CONTACT_PE | STRING | Contact person |
| DOMINANT_1 | STRING | Species (latin name) of the dominant tree species of the overstorey |
| DOMINANT_2 | STRING | Species (latin name) of the second dominant tree species of the overstorey (if any) |
| DOMINANT_T | STRING | Species (latin name) of the third dominant tree species of the overstorey (if any) |
| FOREST_NAM | STRING | Name of the forest stand (if applicable, otherwise can be name of the wider area) |
| FOREST_SHA | DOUBLE | Actual share of the polygon covered by forest, assuming that primary forests in high naturalness classes, and having a large extent, may encompass land temporarily or permanently not covered by forest. |
| FOREST_TYP | INT | Main forest type according to the forest categories defined by the European Environmental Agency, based on the map of Potential Vegetation type for Europe. Possible values:  * 1: Boreal * 2: Hemiboreal-nemoral * 3: Alpine coniferous * 4: Acidophilus oak-birch * 5: Mesophytic deciduous * 6: Lowland beech * 7: Montane beech * 8: Thermophilus deciduous * 9: Broadleaved evergreen * 10: Coniferous Mediterranean * 11: Mire and swamp * 12: Floodplain * 13: Non-riverine Alder-birch-aspen |
| FOREST_T_1 | INT | Second main forest type according to the forest categories defined by the European Environmental Agency, based on the map of Potential Vegetation types for Europe |
| ID_Dataset | STRING | ID of the data set |
| LAST_DISTU | STRING | LAST_DISTURBANCE1_TYPE, type of the last disturbance event. Possible values:  * 1: Fire * 2: Windthrow * 3: Flood * 4: Landslide Avalanche * 5: Logging/harvesting * 6: Diseases/insect outbreak * 7: OTHER natural * 8: OTHER anthropogenic |
| LAST_DIS_1 | INT | LAST_DISTURBANCE1_YEAR, year when disturbance event 1 happened |
| LAST_DIS_2 | INT | LAST_DISTURBANCE1_INTENSITY, intensity of disturbance event 1. Possible values:  * 1: Light (<20% of the stand disturbed) * 2: Moderate (20-70% of the stand disturbed) * 3: Stand replacing (>70% of the stand disturbed) |
| LAST_DIS_3 | STRING | LAST_DISTURBANCE2_TYPE, type of the penultimate disturbance event Possible values:  * 1: Fire * 2: Windthrow * 3: Flood * 4: Landslide Avalanche * 5: Logging/harvesting * 6: Diseases/insect outbreak * 7: OTHER natural * 8: OTHER anthropogenic |
| LAST_DIS_4 | INT | LAST_DISTURBANCE2_YEAR, year when disturbance event 2 happened |
| LAST_DIS_5 | INT | LAST_DISTURBANCE2_INTENSITY, intensity of disturbance event 2. Possible values:  * 1: Light (<20% of the stand disturbed) * 2: Moderate (20-70% of the stand disturbed) * 3: Stand replacing (>70% of the stand disturbed) |
| LOCATION | STRING | Municipality, Protected Area, or Region in which the primary forest remnant is located |
| NATURALNES | INT | Naturalness level of the primary forest remnant: Possible values:  * 10: n10 - Primeval Forest * 9: n9 - Virgin Forest * 8: n8 - Frontier Forest * 7: n7 - Near-virgin Forest * 6: n6 - Old-growth Forest * 5: n5 - Long Untouched Forest * 0: UNKNOWN |
| Notes | STRING | Optional additional remarks to the forest points/polygon |
| OBJECTID | STRING | Object ID |
| PROTECTION | INT | Legal protection status of the forest stand as derived from the World Database of Protected. The original IUCN classification was simplified to three classes:  * Strictly protected (IUCN category I); * Protected (IUCN categories II-VI + not classified); * Not protected.  In case more updated/precise information was available from our data contributors, these were given priority. Possible values:  * 0: Not protected * 1: Protected * 2: Strictly protected |
| RELEVANT_L | STRING | Any relevant sources of information describing the forest remnant (including journal articles, local reports and websites) |
| Source | STRING | Directly attributable source/ownership attribution of the forest remnant data |
| THREATS_1 | INT | Threat (if any) that is most likely to endanger the primary forest remnant. Possible values:  * 1: Plantation development * 2: Anthropogenic Fires * 3: Tourism/recreation * 4: Infrastructure development (including touristic) * 5: Mismanagement * 6: Illegal logging * 7: Timber and fuelwood extraction * 8: Non-Timber Forest Products extraction * 9: Urbanization and housing construction * 10: Climate change * 11: Biodiversity loss |
| THREATS_2 | INT | Threat (if any) that is most likely to endanger the primary forest remnant. |
| DATA_AVAIL | STRING | Data availability |
| FOREST_EXT | DOUBLE | The total extent of the primary forest patch in hectares. This field is only relevant when a polygon feature IS NOT available for the forest patch. |
| FOREST_E_1 | INT | The order of magnitude of the extent of a primary forest remnant patch. This field is only relevant when a polygon feature IS NOT available for the forest patch and no precise measurement of the total extent of the forest remnant is available. Possible values:  * 1: 1-10 ha * 2: 11-100 ha * 3: 101-1000 ha * 4: >1001 ha |
| PUBLICATIO | STRING | Publication |

## What you can use it for

- European primary forest inventory and protection assessment
- Forest naturalness and disturbance history research
- Biodiversity conservation planning

## How to get it

In Earth Engine:

```js
var dataset = ee.FeatureCollection('HU_BERLIN/EPFD/V2/points');
```

- Earth Engine ID: `HU_BERLIN/EPFD/V2/points`
- Providers: Geography Department, Humboldt University of Berlin, Berlin, Germany, Google Earth Engine
- Official catalog page: https://developers.google.com/earth-engine/datasets/catalog/HU_BERLIN_EPFD_V2_points

## License and citation

- License: CC-BY-4.0
- Keywords: europe, forest, forest-biomass, table
> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.

## Related datasets

- [European Primary Forest Dataset - Polygons](/pages/66501b6e/)
- [CSIRO Global Biodiversity Indicators](/en/pages/5e19a751/)
- [ESA CCI Above-Ground Biomass for 2007, 2010, 2015-2022 (v6.0)](/en/pages/e9028b43/)
- [WAPOR Actual Evapotranspiration and Interception 2.0](/en/pages/f46d014b/)

> This page is adapted from the official Google Earth Engine data catalog (STAC). The text and metadata belong to the data provider.
