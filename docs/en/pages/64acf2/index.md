---
title: "World Mountain Ranges and Hierarchical Inventory Dataset"
date: 2022-04-13 16:51:03
---

# World Mountain Ranges and Hierarchical Inventory Dataset

## What this dataset is

This page presents the **world mountain inventory dataset (GMBA Inventory v2.0)**, developed with the support of the Global Mountain Biodiversity Assessment (GMBA): it uses a unified mountain definition and a semi-automated method to delineate 8,616 mountain ranges worldwide, organised hierarchically — users can choose their preferred level of regional aggregation according to their needs and analysis scale, from continents down to small areas. The companion paper was published in *Scientific Data* in 2022, and the data is released on EarthEnv.

In short, past studies' estimates of the global mountain area differed by about 60% because there was no consensus on mountain boundaries; this inventory was created to solve that problem and provide a standardised reference base map for mountain research.

## Coverage and time range

- Coverage: global
- Hierarchical structure: 10 levels in total (Hier_Lvl 1–10), from continent/ocean level down to the smallest mountain polygons

## Resolution and specifications

- GMBA Inventory v2.0_standard: 8,327 partially overlapping polygons, 322 MB, ESRI Shapefile format
- GMBA Inventory v2.0_broad: 8,616 partially overlapping polygons, 252 MB, ESRI Shapefile format
- Each polygon carries a unique five-digit identifier, GMBA_V2_ID, and corresponds to a unique resource identifier in Wikidata

## What you can use it for

- Global mountain biodiversity assessment and comparative mountain science
- Spatial analysis at different scales by selecting a level of regional aggregation
- A reference base map for mountain issues in science communication and education

## **1. Research background**

The standardised delineation of the world's mountains has many applications in research, education and the science-policy interface. This dataset provides a new inventory of 8,616 mountain ranges developed with the support of the Global Mountain Biodiversity Assessment (GMBA). Building on earlier compilations, the geospatial database presented here uses a more advanced and more universal mountain definition and a semi-automated approach to achieve a globally standardised, transparent delineation of mountain ranges worldwide. The inventory is presented on EarthEnv at different hierarchical levels, allowing users to choose their preferred level of regional aggregation according to their needs and analysis scale, from continents to small areas.

The proposed mountain resource inventory is clearly defined, globally consistent and hierarchical, and is a standardised resource for referencing and addressing mountain issues in basic and applied natural science, social science, and a range of other uses in science communication and education.

## **2. Data overview**

In recent years, the number of scientific reports, reviews, assessments and cross-scale comparisons concerning pattern trends in natural and social systems has grown rapidly. These works represent a wealth of knowledge and a unique resource.

However, different regionalisation approaches have been adopted for different purposes and fields. General-purpose methods include administrative units, watersheds, landforms, ecoregions, terrestrial habitats, or GEO, IPBES or IPCC (sub-)regions and analysis units. More specific delineation schemes include the World Geographical Scheme for Recording Plant Distributions. Any layer showing the location and extent of geographic features requires detailed spatial positioning of field data and analysis at different resolutions. However, using different regionalisation data also leads to different results, which requires a clear understanding of the spatial geometry and extent of map units, backed by sufficient scientific theory.

In the field of mountain research, related studies such as biogeography and ecological science have long been hindered by a lack of consensus on the definition of mountain regions. In fact, delineating external boundaries for mountains has always been arbitrary, because mountains themselves are fuzzy terrain objects that often blend gradually into the surrounding terrain, and there is a considerable amount of (personal, cultural and regional) subjectivity in deciding what a mountain is. Because of the long-standing lack of consensus, global mountain estimates from different studies differ by about 60%.

In 2017, Körner and colleagues filled this research gap with the first global mountain inventory data (GMBA Inventory v1.0). Based on the mountain definition proposed by Körner et al. in 2011, that inventory (GMBA Inventory v1.0) consisted of 1,003 GIS vector polygons representing mountain ranges; an updated version (v1.4) including 1,047 shapes was released in 2019.

This study proposes a new world mountain inventory based on a refined mountain definition. The new inventory delineates 8,616 mountain ranges, and by introducing a hierarchical structure and using rivers to establish boundaries between continuous mountain ranges, it ensures the high precision and consistency of this study.

## **3. Production steps**

The generation of the world mountain map involves five steps:

(i) Identification and ranking of named mountain ranges and recording of range-specific information;

(ii) Manual digitisation of the general shape of the ranges;

(iii) Defining mountainous terrain (and the external boundaries of the inventory) using a DEM-based algorithm;

(iv) Automatic refinement of the boundaries within the digitised and named ranges;

(v) Preparation of the final layers.

The generated products include the refined mountain definition GMBA Definition v2.0, two versions of the inventory, GMBA Inventory v2.0 standard and GMBA Inventory v2.0 broad, and a set of tools for using the inventory.

![Mountain data production workflow](http://pics.landcover100.com/pics///62568e29ad872.png)

**Note:** Map names in bold and underlined represent the final products. The illustrations represent combinations of the different mountain outlines used in this paper. Solid, dashed and dotted rectangles represent each of the three outlines (K1, K2 and K3). The grey area in b indicates the intersection of the three layers: the Boolean operator AND, used as the training area for determining the elevation range threshold of each NAW, while c indicates the geometric union of the three layers: the Boolean operator OR, used to create the "broad" mountain delineation layer.

## **4. Data methods**

### **Identification and ranking of mountain ranges**

The first step identified mountain ranges worldwide: mountain ranges already identified in GMBA Inventory v1.4 were adopted, and other named mountain ranges not yet included in existing resources were searched for. Added ranges can be adjacent to, contain, or be included within ranges of GMBA Inventory v1.4. All identified ranges were recorded in a Microsoft Access relational database and given a name, a unique 5-digit identifier (GMBA_V2_ID) corresponding to the unique resource identifier (URL) in Wikidata. This URI allows access to the range names in all available languages and their Wikipedia page URLs, and lists other identifiers for a given range in various other repositories (e.g. GeoNames or PEMRACS).

Resources used for our search include world atlases, topographic maps, encyclopaedias, online gazetteers and reference websites, mountain classification systems, and national or regional landscape, geomorphological or physical geography maps and publications. The complete list of references and sources can be found on GitHub at https://www.github.com/GMBA-biodiversity/Inventory上找到。

### **Mountain range digitisation**

All identified "childless" ranges, i.e. the smallest mapping units, were digitised in a vector GIS layer. For this, we used the Google Maps Terrain layer as the background and the WHYMAP river layer as the spatial reference. The digitisation, completed in QGIS, used the WGS 84/Pseudo-Mercator (EPSG 3857) coordinate reference system to draw the shape of each range's core area.

### **Definition of mountainous terrain**

To distinguish mountainous from non-mountainous terrain, the study developed a simple algorithm: it is based on the ruggedness (highest minus lowest elevation, in metres) within circular neighbourhood analysis windows (NAWs) of eight different sizes (1–20 pixels (about 250 m–5 km)) and an empirical threshold for each NAW.

![](http://pics.landcover100.com/pics///62568db57957c.png)

a. Distribution of elevation range values for mountainous NAWs (numbered I to VIII) determined from the geometric intersection of K1, K2 and K3. b. Relationship between minimum elevation range and NAW area (n=920). c. The NAWs and their corresponding thresholds. d. Overlap percentages between GMBA Definition v2: the intersection of the eight NAW threshold pairs and the area defined by each NAW threshold pair. e. The percentage of mountainous area eliminated from the combinations of the other 7 NAW thresholds by each NAW threshold (I to VIII). The bars highlighted in both figures indicate the combination of three NAW threshold pairs that gives the highest overlap for GMBA Definition v2.

### **Refining the internal boundaries of the ranges**

To generate the final layers, the GMBA_V2_ID values were assigned to all intermediate raster cells by using the ArcMap Cost Allocation tool, extending the polygons to the nearest surrounding rivers. For this, GMBA Definition v2 was intersected with the rasterised river layer from Hydrosheds, producing a mask layer: for areas that are mountainous but not rivers, the value is 1; for non-mountainous areas or rivers, the mask value is Nodata. This mask was then combined with the digitised vector layer of named ranges, and the 5-digit GMBA_V2_ID value of the nearest digitised range shape was assigned to each cell. The resulting raster map was finally converted to shapes of the minimum mountain mapping units.

### **Preparation of the final products**

To create the final products, the parent–child relationships recorded in the "Mountain database" were converted into unique hierarchical paths, from the basic mapping units to the highest level of aggregation (continents and oceans). We then combined the mountain shapefile layer with an export query of the "Mountain database" into an attribute table containing the complete hierarchy of each mapped range.

![Mountain display](http://pics.landcover100.com/pics///62568d7937ac6.png)

a: Part of the GMBA Mountain Inventory v2.0_standard for Anatolia, showing the main mountain systems and their smallest subdivisions. b–d: Subdivisions of the Pontic Mountains from level 5 to 7. e: The hierarchical path to the Ilgaz Mountains, a sub-range of the western Pontic Mountains highlighted in red in d.

## **5. Data attributes**

**GMBA Inventory v2.0_standard:**

The main version of GMBA Inventory 2.0, in which the polygons represent actual mountain ranges and can be used for analysis; intersected with GMBA Definition v2.0 for higher precision. Contains 8,327 partially overlapping polygons, size: 322 MB, format: ESRI Shapefile

**GMBA Inventory v2.0_broad:**

A version of GMBA Inventory 2.0 in which the polygons extend far beyond GMBA Definition v2.0 into the surrounding landscape. The polygons in this layer do not include only actual mountainous terrain. Contains 8,616 partially overlapping polygons, size: 252 MB, format: ESRI Shapefile

![GMBA mountain data](http://pics.landcover100.com/pics///62568d52c3d74.png)

**Attribute description:**

**GMBA_V2_ID:** A five-digit unique identifier for a mountain range, linking the polygons in the shapefile to the entries in the mountain database

**GMBA_V1_ID:** The polygon ID in GMBA Inventory v1.0

**MapName:** The mountain range name, used to label the polygons on the map (different ranges with the same name are duplicated)

**WikiDataUR:** Unique resource identifier URI, starting with the letter Q, identifying the mountain range in the Wikidata repository

**MapUnit:** Categorical variable (2 unique values). Basic denotes all polygons that are basic mapping units. Selecting the polygons marked Basic returns all the smallest mountain polygons in the inventory. Aggregate denotes those polygons that have children, being aggregations of Basic polygons.

**Hier_Lvl:** A number from 1 to 10 identifying the level of each polygon in the hierarchy; the layer can be decomposed into ten levels with it.

**Feature:** Categorical variable (14 unique values)

**Area:** The planar area of the mountain polygon calculated in the Mollweide projection, in km2; not applicable to GMBA Inventory v2.0_broad

**Perimeter:** The calculated perimeter of the mountain polygon, in km

**Elev_Low:** The lowest elevation calculated from the DEM

**Elev_High:** The highest elevation calculated from the DEM

**Path:** The complete hierarchical path from level 1 continent/ocean to the mountain range (using DBaseName).

**PathID:** The complete hierarchical path to the mountain range

**Level_01 to 10:** The level of each mountain range, the same as the levels in Path, but one level per column

**Select_300:** A customisation of 292 mountain ranges, usable for analysis at global and IPCC or IPBES regional levels.

**Countries:** The names of the countries/regions intersecting the mountain range

**CountryCodes:** The Alpha-3 ISO codes of the countries/regions intersecting the mountain range

**DBaseName:** The unique mountain range name in the database, used for identification

**LocalNames:** The names Wikidata gives the range or landform in the language of the country where it is located

**AsciiName:** The MapName without diacritics

**Name_xx:** The range names in Arabic/Chinese/English/French/German/Portuguese/Russian/Spanish.

**ColorAll:** A number from 1 to 6, for colouring polygons with six different colours such that no contiguous polygons share the same colour.

**ColorBasic:** The same as above, for the Basic layer

**Color300:** The same as above, for the 300 layer

## **6. Data access**

**Access the download link:** [https://doi.org/10.48601/earthenv-t9k2-1407](https://doi.org/10.48601/earthenv-t9k2-1407)

2 Here, 1 standard ALL, one broad All, a total of four compressed packages
![Mountain data download](http://pics.landcover100.com/pics///6256f09b01704.jpg)

## 7. About the paper

**Citation format:**

Snethlage, M.A., Geschke, J., Ranipeta, A. et al. A hierarchical inventory of the world's mountains for global comparative mountain science. Sci Data 9, 149 (2022).

**Original article link:** https://doi.org/10.1038/s41597-022-01256-y

**Publisher: Springer Nature**

**Publication date: 01.April.2022**

## License and citation

Data download: [https://doi.org/10.48601/earthenv-t9k2-1407](https://doi.org/10.48601/earthenv-t9k2-1407). Cite as: Snethlage, M.A., Geschke, J., Ranipeta, A. et al. A hierarchical inventory of the world's mountains for global comparative mountain science. Sci Data 9, 149 (2022).

## Related datasets

- [National 1:200,000 Regional Hydrogeological Map Spatial Database](/en/pages/0e8ad4/)
- [National Mineral Deposit Database — Download and Application](/en/pages/60cf59/)
- [Global GLIMS Glacier Database](/en/pages/e52602/)
- [Global 30 m Forest Cover and Change Dataset](/en/pages/00800e/)

## Author
![](http://pics.landcover100.com/pics///6256d13826cc3.png)
