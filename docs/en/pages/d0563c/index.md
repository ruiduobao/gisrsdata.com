---
title: "GlobeLand30 (GLC30) 2000 / 2010 / 2020 at 30 m"
date: 2022-04-04 12:39:33
---

# GlobeLand30 (GLC30) 2000 / 2010 / 2020 at 30 m

## What this dataset is

**GlobeLand30 (GLC30)**, introduced on this page, is a global land cover dataset at 30 m spatial resolution developed in China, currently in 2000, 2010 and 2020 versions. It divides the global land surface into 10 first-level types (cropland, forest, grassland, shrubland, wetland, water, tundra, artificial surface, bare land, and glaciers and permanent snow), and is China's first globally released basic geographic information data product.

This page works as the dataset's "manual": the mathematical basis (coordinate system and projection), the classification system definition table, data contents and tiling/storage rules, file naming rules, data sources, accuracy, the official download method, and the steps for mosaicking the tiles into a complete national result. Whenever you need to check what a class code means, decode a tile's name, or mosaic downloaded tiles, you can come back to this page.

## Coverage and time range

- Coverage: global (the region between 85° S and 85° N uses the UTM projection; the regions between 85° and 90° use a polar azimuthal projection)
- Time: three versions — 2000, 2010 and 2020

## Resolution and specifications

- Spatial resolution: 30 m
- Coordinate system: WGS-84
- Classes: 10 first-level types, coded 10–100; tundra has four subtypes coded 71–74
- Tiling: 5° × 6° tiles within 60° N/S, 5° × 12° tiles between 60° and 85°, and a single tile above 85°; the V2000 and V2010 versions have 853 tiles each, V2020 has 966 tiles
- Accuracy: V2010 overall accuracy 83.50% (Kappa 0.78); V2020 overall accuracy 85.72% (Kappa 0.82)

## What you can use it for

- Base data for global or national land cover status and change analysis (the 2000/2010/2020 versions are comparable)
- Checking the exact meaning of each class code against the classification definition table
- Identifying and selecting the tiles you need by the naming rules, then mosaicking them into a complete regional result following the steps on this page

## Introduction to GlobeLand30

GlobeLand30 is a global land cover dataset at 30 m spatial resolution developed in China. There are currently GlobeLand30 2000, 2010 and 2020 versions.

## **1** **Mathematical basis**

The GlobeLand30 data uses the WGS-84 coordinate system.

For the region between 85° S and 85° N, the projection is UTM, in 6-degree zones, with coordinates in metres and no zone number prefix.

For the regions between 85° and 90° N/S, the projection is a polar azimuthal projection, tangent to the Earth at the north and south poles.

## **2 Classification system**

The GlobeLand30 data includes 10 first-level types in total: cropland, forest, grassland, shrubland, wetland, water, tundra, artificial surface, bare land, and glaciers and permanent snow. The classification system definitions are given in Table 1.

| **Type**       | **Content**                                                     | **Code** |
| -------------- | ------------------------------------------------------------ | -------- |
| Cropland           | Land used for growing crops, including paddy fields, irrigated dry land, rain-fed dry land, vegetable plots, forage planting land, greenhouse land, land mainly planted with crops with some fruit trees and other economic trees, and shrub economic crop planting land such as tea gardens and coffee gardens. | 10       |
| Forest           | Land covered by trees with a canopy cover of more than 30%, including deciduous broad-leaved forest, evergreen broad-leaved forest, deciduous coniferous forest, evergreen coniferous forest and mixed forest, as well as open forest with a canopy cover of 10–30%. | 20       |
| Grassland           | Land covered by natural herbaceous vegetation with a cover of more than 10%, including steppe, meadow, savanna, desert steppe, and urban artificial grassland. | 30       |
| Shrubland         | Land covered by shrubs with a shrub cover of more than 30%, including mountain shrub, deciduous and evergreen shrub, and desert shrub in arid areas with a cover of more than 10%. | 40       |
| Wetland           | Land at the junction of land and water with shallow standing water or over-wet soil, mostly growing marsh or hygrophytic plants. It includes inland marshes, lake marshes, river floodplain wetlands, forest/shrub wetlands, peat bogs, mangroves and salt marshes. | 50       |
| Water           | Areas covered by liquid water within the land extent, including rivers, lakes, reservoirs and ponds.     | 60       |
| Tundra           | Land in cold and high-mountain environments covered by lichens, mosses, perennial cold-tolerant herbs and shrub vegetation, including shrub tundra, herbaceous tundra, wet tundra, alpine tundra and bare tundra. | 70       |
| Artificial surface       | Surfaces formed by artificial construction activities, including all kinds of settlements such as towns, industrial and mining sites, and transport facilities, excluding contiguous green land and water inside construction land. | 80       |
| Bare land           | Naturally covered land with vegetation cover below 10%, including deserts, sandy land, gravel land, bare rock and saline-alkali land. | 90       |
| Glaciers and permanent snow | Land covered by permanent snow, glaciers and ice caps, including permanent snow and glaciers in high-mountain areas and polar ice caps. | 100      |

The four subtypes of tundra — shrub tundra, herbaceous tundra, wet tundra and bare tundra — are coded 71, 72, 73 and 74 respectively.

## **3** **Data contents**

GlobeLand30 tile data consists of four parts: the land cover data file, the coordinate information file, the classification image index file, and the metadata file. Specifically:

\1) The land cover data file stores the land cover classification information of the tile;

\2) The coordinate information file records the coordinate information of the tile data;

\3) The classification image index file is a vector file recording the extent and acquisition time of the main images used for classification;

\4) The metadata file records the metadata information of the tile data.

For convenient copying and downloading, the tile data is compressed into a zip archive containing the four types of files above.

## **4 Storage units**

Depending on latitude, the GlobeLand30 data is stored in three tiling schemes:

1) Within 60° N/S, tiles are 5° (latitude) × 6° (longitude), and their central meridian coincides with the 6-degree zone they are in;

2) Between 60° and 85° N/S, tiles are 5° (latitude) × 12° (longitude). Since such a tile spans two 6-degree zones, it is projected on the central meridian of the odd-numbered 6-degree zone.

3) Above 85° N/S, the data is stored as a single tile.

A data name consists of 16 characters, with the following rules:

North/South abbreviation (1 character) + 6-degree zone number (2 digits) + "_" + starting latitude (2 digits) + "_" + product year (4 digits) + LC (land cover abbreviation) + resolution (3 digits). Where:

1) North/South latitude abbreviation: N for north latitude, S for south latitude.

2) 6-degree zone number: the zone number of the 6-degree zone the tile is in. For tiles spanning two 6-degree zones, fill in the odd zone number.

3) Starting latitude: in the northern hemisphere, the latitude of the tile's lower edge; in the southern hemisphere, the latitude of the tile's upper edge, as shown in Figure 1.

![GLC30编码规则](http://pics.landcover100.com/pics///624a7765a018b.png)

**Figure 1 Schematic diagram of the starting latitude of tiles in the northern and southern hemispheres**

4) Product year: the year version of the land cover product, e.g. 2000, 2010, etc.

5) Resolution: the resolution of the LC product, in whole metres only, padded with leading zeros to three digits. For example, 30 m is written as 030.

For regions above 85° N/S, the data is named as: North/South abbreviation (1 character) + 00 (2 digits) + "_" + 85 (2 digits) + "_" + product year (4 digits) + LC (land cover abbreviation) + resolution (3 digits).

For example: tile N49_25_2000LC030 represents the 2000 30 m land cover data of the rectangular region in zone 49 of the northern hemisphere (longitude range 108°–114° E), from 25° to 30° N.

The naming rules for the different file types are as follows:

1) Land cover data file: tile data name + ".tif"

2) Coordinate information file: tile data name + ".tfw"

3) Classification image index file: tile data name + "_IMG.shp"

4) Metadata file: tile data name + "_MAT.xml" (2000 and 2010 versions) / "_MAT.xls" (2020 version)

![全球分幅2000年和2010年](http://www.globeland30.org/Images/Upload/202009111034530616.png)

**Figure 2 Tile distribution of GlobeLand30 V2000 and V2010 data**

The GlobeLand30 V2000 and V2010 versions each have 853 tiles in total, distributed as shown in Figure 2. The GlobeLand30 V2020 version has 966 tiles in total, distributed as shown in Figure 3.

![全球分幅2020年](http://www.globeland30.org/Images/Upload/202009111033256336.png)

**Figure 3 Tile distribution of GlobeLand30 V2020 data**

## **5** **Data sources**

The classification imagery used to develop the GlobeLand30 data is mainly 30 m multispectral imagery, including the TM5, ETM+ and OLI multispectral imagery of the US Landsat satellites and the multispectral imagery of China's HJ-1 environmental disaster reduction satellites; the 2020 version also uses 16 m resolution GF-1 multispectral imagery.

The image selection principle is: while ensuring cloud-free (or low-cloud) imagery, prefer multispectral imagery from the vegetation growing season within ±2 years of the production benchmark year or update year. For areas where imagery is hard to obtain, the acquisition time window can be relaxed to ensure complete global coverage.

## **6** **Accuracy**

The accuracy assessment of the GlobeLand30 V2010 data was led by Tongji University. From the 853 tiles worldwide, 80 tiles were sampled and more than 150,000 validation samples were laid out, giving an overall accuracy of 83.50% and a Kappa coefficient of 0.78 for the GlobeLand30 V2010 data.

The accuracy assessment of the GlobeLand30 V2020 data was led by the Aerospace Information Research Institute of the Chinese Academy of Sciences. Based on a landscape shape index sampling model, samples were laid out over the full dataset, more than 230,000 in total, giving an overall accuracy of 85.72% and a Kappa coefficient of 0.82 for the GlobeLand30 V2020 data.

## 7. Data download

GlobeLand30 is China's first globally released basic geographic information data product, a milestone, and the data can be downloaded directly from the official website:

Official website: **http://www.globeland30.org/home.html?type=data**

![GLC30官网](http://pics.landcover100.com/pics///624a9d87eb125.png)

## 8. Data mosaicking

(Mosaicking reference: WeChat public account **走天涯徐小洋地理数据科学**)

First extract the downloaded files and put all the TIFF files into one folder.

![1649056799474.png](http://pics.landcover100.com/pics///624a9c1f86c6d.png)

Use ModelBuilder to build the processing flow: project, SetNull.

![1649056822874.png](http://pics.landcover100.com/pics///624a9c36d1ff4.png)

![1649056850329.png](http://pics.landcover100.com/pics///624a9c52545d4.png)

Note that in ModelBuilder, SetNull has to be written with an SQL statement — the graphical interface is greyed out and cannot be used directly; just paste the following code for the SQL statement:

```python
Value = 0 Or Value = 255
```

Because the data volume is large, a long wait is needed……

Mosaic to New Raster — mosaic to a new raster.

![1649056961650.png](http://pics.landcover100.com/pics///624a9cc19de30.png)

Extract by Mask — extract by mask; the processing result is shown below:

![GLC30—2020年全国镶嵌结果](http://pics.landcover100.com/pics///624a9ce5af3ce.png)

**GLC30—2020 national mosaic result**

![GLC30—2010年全国镶嵌结果](http://pics.landcover100.com/pics///624a9d1e2f2e3.png)

**GLC30—2010 national mosaic result**

![GLC30—2000年全国镶嵌结果](http://pics.landcover100.com/pics///624a9d387772d.png)

**GLC30—2000 national mosaic result**

## Related datasets

- [AGLC 2000–2015 Annual Global Land Cover at 30 m](/en/pages/6e57a6/)
- [Land Cover Datasets — A Summary Table](/en/pages/37b67c/)
- [ESA Land Cover 1992–2020 at 300 m](/en/pages/90da87/)
- [GlobCover: Global Land Cover Map (2009)](/en/pages/09ad841c/)
