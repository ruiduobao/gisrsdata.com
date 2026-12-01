---
title: "Soil Data: Chinese Soil Types and the FAO World Soil Map — Introduction and Download Guide"
date: 2021-12-23 01:44:38
---

# Soil Data: Chinese Soil Types and the FAO World Soil Map — Introduction and Download Guide

## What this dataset is

This page introduces two soil datasets and shows how to download them. Soil data are spatial data recording soil types and properties from place to place. The two datasets covered here are:

- **The national soil data of the Chinese Academy of Sciences**: the spatial distribution data of soil types in China, digitised from the *1:1,000,000 Soil Map of the People's Republic of China* compiled and published by the National Soil Survey Office in 1995, downloadable from the Resource and Environment Science and Data Center website;
- **The FAO global soil data**: the world soil map compiled by the Food and Agriculture Organization (FAO) and UNESCO. According to the original page, it is still the only global overview soil map of soil resources.

## Coverage and time range

- Chinese Academy of Sciences data: covers all of China; the source map is the 1:1,000,000 soil map compiled and published in 1995
- FAO data: global coverage; compilation was decided in 1961 and took more than twenty years to complete

## Resolution and specifications

- Chinese Academy of Sciences data: 1:1,000,000 scale, using the traditional "soil genetic classification" system, with the sub-class as the basic mapping unit — 12 soil orders, 61 soil groups and 227 sub-classes in total; the soil attribute database has 2,647 records and 16 attribute items; after downloading and extracting, you get a soil type code table and shp data
- FAO data: 1:5,000,000 scale; a soil map PDF and soil vector shp data are available for download

## What you can use it for

- Viewing the soil type distribution of an area and making soil type maps (the text below demonstrates mapping with Sichuan Province as an example)
- Background soil data for agricultural, ecological and other research
- Clipping the vector data to your own study area for further analysis

## Introduction to, and download tutorials for, two soil datasets

## The national soil data of the Chinese Academy of Sciences

### Introduction:

The spatial distribution data of soil types in China were digitised from the *1:1,000,000 Soil Map of the People's Republic of China* compiled and published by the National Soil Survey Office in 1995. They use the traditional "soil genetic classification" system, with the sub-class as the basic mapping unit, divided into 12 soil orders, 61 soil groups and 227 sub-classes. The soil attribute database has 2,647 records and 16 attribute data items, basically covering all types of soil in China and their main attribute characteristics.

![](http://pics.landcover100.com/pics//image/20211222222219.png)

### **Data download**

Go to the official website of the Resource and Environment Science and Data Center (https://www.resdc.cn/):

![](http://pics.landcover100.com/pics//image/20211222221821.png)

If you have an account, log in directly; if not, register first:

![](http://pics.landcover100.com/pics//image/20211222221913.png)

After logging in to the website, select the soil type distribution data in the resource catalogue:

![](http://pics.landcover100.com/pics//image/20211222222002.png)

On the web page, scroll the data to the very bottom and choose to download the data:

![](http://pics.landcover100.com/pics//image/20211222222313.png)

After the data are downloaded and extracted, you will find a soil type code table and shp data. The download is now complete:

![](http://pics.landcover100.com/pics//image/20211222222418.png)

## The FAO global soil data

### Introduction

At the 7th International Congress of Soil Science in 1960, scientists proposed making a global soil map. So in 1961 the Food and Agriculture Organization and UNESCO decided to compile a world soil map at a scale of 1:5,000,000. After more than twenty years of effort, with the cooperation of countless soil scientists around the world, the FAO Soil Map was produced. This dataset is still the only global overview soil map of soil resources.

![](http://pics.landcover100.com/pics//image/20211222221627.png)

### Data download

Go to the FAO soil data website (https://www.fao.org/soils-portal/data-hub/soil-maps-and-databases/faounesco-soil-map-of-the-world/en/).
First download the legend document, then select the soil vector data:

![](http://pics.landcover100.com/pics//image/20211222210519.png)

Once the soil data documentation is downloaded, you can see the English names and abbreviations of the various soil types:

![](http://pics.landcover100.com/pics//image/20211222212502.png)

Click Digital Soil Map of the World (Geonetwork) to enter the FAO data portal, and click to search for soil data:

![](http://pics.landcover100.com/pics//image/20211222214551.png)

Select the first result and click to enter the data page:

![](http://pics.landcover100.com/pics//image/20211222214859.png)

You can choose to download the global soil map and the vector map; just click to download. The soil map can be used as a colour reference, and the vector map is for the reader's study area:

![](http://pics.landcover100.com/pics//image/20211222215030.png)

Download the global soil map PDF to see the current global distribution of soil types:
![](http://pics.landcover100.com/pics//image/20211222215328.png)

Download the soil vector shp map, extract it, and open the DSMW.lyr file in ArcGIS:
![](http://pics.landcover100.com/pics//image/20211222215826.png)

At this point you will see that the data are not displayed; click to repair the data source,
![](http://pics.landcover100.com/pics//image/20211222220043.png)

Link DSMW.lyr to DSMW.shp, and the soil data will be coloured automatically:
![](http://pics.landcover100.com/pics//image/20211222215718.png)

Then you can make a map. Here I take Sichuan Province as an example:
![](http://pics.landcover100.com/pics//image/20211222220307.png)

I recorded a **video** of the whole process from download to mapping. If you are interested, you can watch it:
<iframe height=600 width=98% src="//player.bilibili.com/player.html?aid=337611956&bvid=BV13R4y1s7JB&cid=466546737&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>

## In closing:

Because of my limited knowledge, I have not found soil type data from other channels. If you know of other channels, please leave a message and let me know, so I can fill in the gaps. Thank you.

## References:

https://www.resdc.cn

https://www.youtube.com/watch?v=f1n4RQx9T0Y&ab_channel=GIS%26RSSolution

https://www.fao.org/soils-portal/data-hub/soil-maps-and-databases/faounesco-soil-map-of-the-world/en/

![](http://pics.landcover100.com/pics//image/20211128044430.png)

## Related datasets

- [Harmonized World Soil Database (HWSD v1.2)](/en/pages/0fa893/)
- [Soil Moisture](/en/pages/6a6d03/)
- [OpenLandMap Soil Texture Class (USDA System)](/en/pages/418aae96/)
- [OpenLandMap Soil Organic Carbon Content](/en/pages/5e17d7ce/)

<!-- Verbatim URL strings as they appear in the original Chinese page (the original attaches Chinese punctuation/words directly to the URLs): https://www.resdc.cn/）： https://www.fao.org/soils-portal/data-hub/soil-maps-and-databases/faounesco-soil-map-of-the-world/en/）， -->
