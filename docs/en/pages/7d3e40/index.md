---
title: "Administrative Boundary Data: Sources and Download Guide"
date: 2022-01-22 16:10:28
---

# Administrative Boundary Data: Sources and Download Guide

## What this dataset is

Administrative boundary data are geographic boundary vector data divided by the administrative units of each country (countries, provinces/states, cities, counties and so on), and are among the most commonly used basic geographic information data. This page is a compilation-style tutorial that brings together commonly used sources of administrative boundary data and how to download them: the first few are worldwide administrative boundary datasets (including China) — FAO's GAUL, GADM (written as "gdam" in the original page), the US LSIB, HDX and others; the last few introduce Chinese boundary data, including the historical Chinese administrative boundaries from the University of California, Berkeley library, data from the Resource and Environment Science and Data Center of the Chinese Academy of Sciences, and the map service providers such as Tianditu, Amap, Tencent Maps and Baidu Maps.

The original page specifically warns that global administrative data and various public sources involving China's territory often have problems such as missing boundaries, so particular care is needed when using them, and it gives reference links to the Ministry of Natural Resources' guide to identifying "problem maps" and to the standard map service.

## Coverage and time range

- Coverage: administrative divisions of countries worldwide, and of China; the University of California, Berkeley provides Chinese administrative boundaries for 1949–2014
- The data years and update status differ by source — refer to each official website (the original page does not state them one by one)

## Resolution and specifications

- Data form: mainly vector boundaries; FAO GAUL has established a global unified coding system for the national level, the first administrative level and the second administrative level
- FAO GAUL also provides a WMS service (browsing only; vector data cannot be downloaded) and a WFS service (which can be loaded in QGIS and exported as vector formats such as shp and geojson)

## What you can use it for

- Downloading administrative boundaries by country and by level, for use as map base layers and as areal units for spatial statistics
- Browsing the global distribution of administrative divisions with WMS in ArcGIS or QGIS, and downloading vector data with WFS
- Studying changes in China's historical administrative divisions (1949–2014 data)
- Checking the accuracy of China's territorial boundaries against the standard map service of the Ministry of Natural Resources

## Preface

At present, the administrative data of the world and various public sources involving China's territory often have problems such as **missing boundaries**, so particular care is needed when using them.

For common map errors and how to check them yourself, see: [Ministry of Natural Resources — quickly identifying "problem maps"](https://www.mnr.gov.cn/dt/ywbb/201908/t20190802_2451218.html)

For the standard map service for world maps, national maps and provincial maps, see: [Ministry of Natural Resources — Standard Map Service System](http://bzdt.ch.mnr.gov.cn/).

To better provide boundary-accurate and conveniently usable services for China's territory, this site has compiled and built its own [provincial/city/county website](https://www.shengshixian.com/) covering long time series data of China's territory.

## Introduction to, and download tutorials for, commonly used administrative boundary data

Different countries use different names for administrative levels; for example, some countries call the first-level administrative unit a province, while others call it a state.

![](http://pics.landcover100.com/pics//image/20220119005021.png)

Administrative boundary data are basic geographic information data: the geographic division made according to the administrative units of each country. At present, articles organising administrative boundary data on the Chinese internet are not comprehensive. This article brings together commonly used sources of administrative boundary data and how to download them. The first few are administrative boundary data from around the world (including China); the last few introduce Chinese boundary data.

![](http://pics.landcover100.com/pics//image/20220122161205.png)

## FAO global administrative data

### Data introduction

The FAO GAUL global administrative data (The Global Administrative Unit Layers) were produced by the Food and Agriculture Organization (FAO) with funding support from organisations such as the Bill Gates Foundation. The production workflow of the data is: a) collect the most reliable source information; b) build the geographic features; c) cartography by the United Nations Cartographic Section (UNCS).

![](http://pics.landcover100.com/pics//image/20220122163127.png)

The GAUL dataset has established a global unified coding system for the national level, the first administrative level and the second administrative level. For the disputed territories of various countries, GAUL's approach is to further process these areas so as to maintain the territorial integrity of all disputing countries (for the processing method, refer to the two files Technicalaspects GAUL2015.pdf and G2015_DisputedAreas.dbf). GAUL is therefore considered the best global administrative boundary data, and this dataset has contributed to the standardisation of global administrative boundary data.

### Browsing and downloading the data

#### Browsing the data on the official website

(1) Go to the FAO resource search catalogue (https://data.apps.fao.org/map/catalog/srv/eng/catalog.search#/home) and search for FAO GAUL data:

![](http://pics.landcover100.com/pics//image/20220122162940.png)

Enter the first search result to see the detailed information of the data:

![](http://pics.landcover100.com/pics//image/202201211532724.jpg)

Scroll down the page to obtain the data browsing and WMS addresses.

![](http://pics.landcover100.com/pics//image/202201211605563.png)

(2) Click "add to map" to view the data with the official map browser; clicking details gives the detailed data information. Here we load the level 2 data to the official website:

![](http://pics.landcover100.com/pics//image/微信截图_20220122163154.jpg)

Clicking each vector pops up the specific information of that vector. For example, if we click Ziyang, Ziyang's information appears:

![](http://pics.landcover100.com/pics//image/微信截图_20220122163241.png)

#### Browsing data with WMS

A Web Map Service (WMS) uses data with geospatial location information to make maps, where a map is defined as a visual representation of geographic data. The WMS address can be viewed with ArcGIS and QGIS, but vector data cannot be downloaded. Obtain the WMS address: https://data.apps.fao.org/map/gsrv/gsrv1/gaul/wms, load it into ArcGIS, and select the layers to display:

![](http://pics.landcover100.com/pics//image/20220122163337.png)

After display, you can see the distribution of administrative divisions around the world:

![](http://pics.landcover100.com/pics//image/202201211639177.png)

But note: the WMS service **can only be browsed**; even if you download, you can only download raster images. Here I recommend using the WFS service instead.

#### Downloading data with WFS

A Web Feature Service (WFS) supports users in inserting, updating and editing geographic features. To use the WFS service you need QGIS. Load the obtained WFS address (https://data.apps.fao.org/map/gsrv/gsrv1/gaul/wfs?version=1.1.0&typeName=gaul:g2015_2014_1&srsName=EPSG%3A4326&maxFeatures=100000) into the server:

![](http://pics.landcover100.com/pics//image/20220122163411.png)

Now we can display the vector data, and select features and view the attribute table:

![](http://pics.landcover100.com/pics//image/20220122163428.png)

Right-click the data and click export to download the data:

![](http://pics.landcover100.com/pics//image/202201211651014.png)

Select the export data format as shp or geojson. Once the download is complete you will have the FAO global administrative vector data (including first-level and second-level administrative divisions):

![](http://pics.landcover100.com/pics//image/20220122163455.png)

When downloading the second-level data, the speed is slow. It took me about 10 minutes to fully display:

![](http://pics.landcover100.com/pics//image/20220122163517.png)

Load the downloaded data into ArcGIS and it is ready to use:

![](http://pics.landcover100.com/pics//image/202201211655427.png)

## GADM data

The Database of Global Administrative Areas (GADM, written as "gdam" in the original) is a public database, mainly a vector database of administrative areas at all levels in countries around the world. The database provides free downloads of historical administrative data, but it may not be used for commercial purposes.

![](http://pics.landcover100.com/pics//image/202201211808934.png)

Open the website homepage (https://gadm.org) and click "data" to enter the download interface,

![](http://pics.landcover100.com/pics//image/202201211813216.png)

Select a country's data to download,

![](http://pics.landcover100.com/pics//image/202201211824198.png)

Here, to avoid controversy, I use Germany's data as a demonstration. On the page, select the format you need to download; we download the shp format:

![](http://pics.landcover100.com/pics//image/202201211826711.png)

If you need data for the China area, you should also download data for Taiwan (China), Hong Kong (China), Macao (China), India and other places, and finally mosaic them together.

Here, to avoid controversy, I open the map of Germany to look at the data quality. You can see the quality of the German data: Germany has 4 levels of data in total (China has 3 levels of data):

![](http://pics.landcover100.com/pics//image/微信截图_20220122163549.jpg)

GADM data are the most widely used administrative boundary data worldwide, mainly because they are free for non-commercial use, relatively accurate, and updated in a timely manner.

## LSIB

The Large Scale International Boundaries dataset (LSIB) was produced by the US Office of the Geographer. Note that this dataset is based on information from courts, tribunals and international arbitration, and does not specifically mark disputed boundaries; domestic users are not advised to use it.

![](http://pics.landcover100.com/pics//image/20220122163628.png)

#### Data download

Open the website (https://geonode.state.gov/layers/catalog:geonode:LSIB) and click

![](http://pics.landcover100.com/pics//image/20220121232654.png)

Note that this data only contain national boundary lines, i.e. the data are line vectors.

![](http://pics.landcover100.com/pics//image/微信截图_20220122163647.jpg)

## HDX data

The HDX dataset is a dataset collected by the US Regional Office for Asia and the Pacific (ROAP) of the humanitarian coordination office, contributed by volunteers around the world.

To download, simply open the URL: https://data.humdata.org/dataset, search for "China - Subnational Administrative Boundaries", click the first dataset to enter and download it. The data can be downloaded without registration:

![](http://pics.landcover100.com/pics//image/20220122151608.png)

This dataset has provincial and municipal levels in China. Note that although this dataset includes Taiwan, it is missing two areas in the southwest.

![](http://pics.landcover100.com/pics//image/20220122150834.png)

Through a rough comparison, the quality of this dataset is worse than that of GADM and FAO, and the municipal boundaries are also inaccurate. Use it only as a reference.

![](http://pics.landcover100.com/pics//image/20220122151249.png)

## University of California, Berkeley

The library data center of the University of California, Berkeley provides China's administrative boundaries from 1949 to 2014, produced by the China Data Center of the University of Michigan. The data address is: https://geodata.lib.berkeley.edu/

![](http://pics.landcover100.com/pics//image/20220122152303.png)

At present, this data are only open to personnel of the University of California, Berkeley and users who visit the university library in person. Judging from the data that have leaked out, the data are very detailed.

![](http://pics.landcover100.com/pics//image/20220122153019.png)

If there are students from the University of Berkeley, they could try downloading it and sharing it with everyone — that would be a blessing for the geoinformation data community.

## Resource and Environment Science and Data Center, Chinese Academy of Sciences

The source of this data is stated in the original as "国际爱出地理信息" (as written on the original page), and the URL is: https://www.resdc.cn/.

![](http://pics.landcover100.com/pics//image/20220122153350.png)

This data only provide free download of provincial data; prefecture-level city, county and other data require payment. In addition, when using this dataset, note that its timeliness is insufficient and its topology problems are relatively large. The national boundary of this data is fine, so downloading the provincial-level data is very suitable.

## Map service providers

Tianditu, Amap, Tencent Maps and Baidu Maps provide administrative boundary data. Developers can not only call their administrative division data interfaces, but also obtain administrative boundary vector data through crawlers, connections to geographic databases and other methods. I will not go into detail here.

![](http://pics.landcover100.com/pics//image/20220122154539.png)

## Compilations by netizens

At present, the officially published data are of poor quality and insufficient timeliness, and some practitioners also organise this data.

![](http://pics.landcover100.com/pics//image/20220122155348.png)

![](http://pics.landcover100.com/pics//image/20220122154918.png)

## Tutorial video

I recorded a tutorial video about downloading various kinds of data; you can take a quick look:
<iframe height=600 width=98% src="//player.bilibili.com/player.html?aid=723365845&bvid=BV1iS4y1o7uY&cid=490208589&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>


## Data access

![](http://pics.landcover100.com/pics//image/20220122170759.png)

I have downloaded the FAO, GADM, LSIB, HDX and other data for readers to use. The data download address is in the comment area of the administrative division article on the Geospatial and Remote Sensing Data Hub, www.gisrsdata.com.

![](http://pics.landcover100.com/pics//image/20220122170516.png)



## References

Learn geomatics - EA.Download Administrative boundaries

Tech-tutor with Fitsum.How to Download Administrative Boundaries (Shapefiles) of Countries from GADM

Giser Last. A compilation of county-level administrative division data of China since 2010

Giser Last. Vector dataset of county-level divisions of China, 1949 to 2014

数独城事 (Shudu Chengshi). Data update and sharing of administrative division adjustments in 2021

## Related datasets

- [China 1:1,000,000 Basic Geographic Information Data](/en/pages/ee94f8/)
- [Road Vector Data](/en/pages/8b6b16/)
- [FAO GAUL: Global Administrative Unit Layers 2015, Level 1 (deprecated)](/en/pages/2a1a3734/)
- [FAO GAUL: Global Administrative Unit Layers 2025, Level 2](/en/pages/71ed3542/)

<!-- Verbatim URL strings as they appear in the original Chinese page (the original attaches Chinese punctuation/words directly to the URLs): https://data.apps.fao.org/map/catalog/srv/eng/catalog.search#/home），搜索FAO https://data.apps.fao.org/map/gsrv/gsrv1/gaul/wms，将其加载到arcgis中，选择显示的图层，： https://data.apps.fao.org/map/gsrv/gsrv1/gaul/wfs?version=1.1.0&typeName=gaul:g2015_2014_1&srsName=EPSG%3A4326&maxFeatures=100000）加载到服务器中： https://gadm.org），点击“data”进入下载界面， https://geonode.state.gov/layers/catalog:geonode:LSIB），点击 https://www.resdc.cn/。 -->
