---
title: "Road Vector Data: Download Guide"
date: 2022-01-06 02:43:23
---

# Road Vector Data: Download Guide

## What this dataset is

Road vector data are basic geographic information data. This page is a compilation of download tutorials that brings together many common sources of road data and how to download them: NASA's Global Roads Open Access Data Set, the national public basic geographic data (Geographic Information Professional Knowledge Service System), the GRIP global roads data of the Dutch GLOBIO team, the Peking University geographic data platform, OpenStreetMap (OSM), the VMap0 road network data, Esri's World Roads, DIVA-GIS, the UCLA geoportal World Roads, and the Global Map Japan version (roads, railways and stations).

## Coverage and time range

- Coverage: mainly global roads, together with road data for some regions of China
- Time: varies by source — for example, the NASA dataset's time range varies from the 1980s to 2010 depending on the country; VMap0 was released in 1997; the text below demonstrates downloading the 2015 road data of Chengdu

## What you can use it for

- Downloading global road vector data by continent or country, as a base layer for transport and accessibility analysis
- Clipping and downloading OSM road data (shp format) for a self-selected area with third-party platforms such as BBBike
- Comparing the completeness and accuracy of road data from different sources and choosing the data that suit your study area (the text below makes a rough comparison using the Chengdu area as an example)

## Road vector data download tutorial

Road vector data are basic geographic information data. I have put together several common methods for downloading road vector data.


## NASA road data

The Global Roads Open Access Data Set is a global road dataset produced by NASA on the basis of the United Nations Spatial Data Infrastructure transport common data. Many countries have edited this dataset. The data time range varies from the 1980s to 2010 (depending on the country), and the spatial accuracy of the dataset also varies from country to country.

![](http://pics.landcover100.com/pics//image/20220105234743.png)

To download this data, go to the URL: https://sedac.ciesin.columbia.edu/data/set/groads-global-roads-open-access-v1/data-download

![](http://pics.landcover100.com/pics//image/20220105235113.png)

Scroll the page to the very bottom, and download links for road data by continent will appear:

![](http://pics.landcover100.com/pics//image/20220105235515.png)

We click to download the road data of Asia. Clicking download brings up a login prompt; click "login" to log in to NASA. If you don't have an account, you can use the public account I created: (shared account password redacted — please register your own account)

![](http://pics.landcover100.com/pics//image/20220105235142.png)

After the data are downloaded, extract them and view the data. If possible, use Google imagery to check the accuracy of the road data. At a rough glance it seems not bad.

![](http://pics.landcover100.com/pics//image/20220106002738.png)

But actually, when we zoom in and load the Chengdu area, the data are clearly insufficient:

![](http://pics.landcover100.com/pics//image/20220106002838.png)

## National public basic geographic data

The Geographic Information Professional Knowledge Service System is a data download website of the Chinese Academy of Engineering. This website provides 1:250,000 road data for some regions:

![](http://pics.landcover100.com/pics//image/20220106000302.png)

First go to the URL: http://kmap.ckcest.cn, and select the national DLG data:

![](http://pics.landcover100.com/pics//image/20220106000741.png)

According to your needs, select the regional data you need to download. Note: this database does not contain road data for all regions, so **it is a matter of luck**. Here I download the 2015 road data of Chengdu:

![](http://pics.landcover100.com/pics//image/20220106001124.png)

Click download; you need to log in to an account. If you don't have an account, you need to register one:

![](http://pics.landcover100.com/pics//image/20220106001405.png)

Then return to the data download interface, and before downloading, take a look at the data information introduction.

![](http://pics.landcover100.com/pics//image/20220106001246.png)

Click the data download on the page. After the download is complete, if possible, use Google imagery to view the road data:

![](http://pics.landcover100.com/pics//image/20220106001922.png)

When using it, note that this data have undergone **confidentiality processing**, so the data are offset; the data are only suitable as a reference.

## GRIP Global Roads

The GRIP dataset is a global road integration dataset produced by the Dutch GLOBIO team from many different road datasets, aiming to provide a road dataset for global environment and biodiversity research projects. The dataset consists of two parts: a global vector road dataset and an 8 km resolution road density raster dataset.

![](http://pics.landcover100.com/pics//image/20220106003817.png)

The download URL is: www.globio.info. After entering the website, select Resource, then select Datasets

![](http://pics.landcover100.com/pics//image/20220106004227.png)

Find the road data in the datasets and click to enter:

![](http://pics.landcover100.com/pics//image/20220106004247.png)

After entering the interface, click "Download the GRIP data":

![](http://pics.landcover100.com/pics//image/20220106015427.png)

Select the corresponding region to download the data. If you are downloading data for China, select South and East Asia:

![](http://pics.landcover100.com/pics//image/20220106015626.png)

After the data download is complete, load them into GIS software to view:

![](http://pics.landcover100.com/pics//image/20220106020036.png)

## Peking University geographic data platform

The Peking University geographic data platform was established in 2017 by the College of Urban and Environmental Sciences of Peking University. The platform was established to provide comprehensive, rich and professional data information for the students, teachers and researchers of the college and the geography discipline, striving to build a geographic data sharing and exchange platform and a database describing the Earth system from different directions. The road data of this platform can **only be downloaded by teachers and students of Peking University**:

![](http://pics.landcover100.com/pics//image/20220106020326.png)

Download URL: https://geodata.pku.edu.cn/index.php?c=content&a=show&id=713

![](http://pics.landcover100.com/pics//image/20220106020259.png)









## OSM data

OpenStreetMap (OSM for short) is an online map collaboration project whose goal is to create a world map with free content that everyone can edit. The data of this platform can be downloaded freely.

![](http://pics.landcover100.com/pics//image/20220106020510.png)

To download OSM road data, you can use a third-party platform. The URL is: https://extract.bbbike.org. Open the link and move the map to the area to be downloaded:

![](http://pics.landcover100.com/pics//image/20220106020706.png)

In "format", select the download format; generally just select shp data:

![](http://pics.landcover100.com/pics//image/20220106020825.png)

Then fill in the basic information, making sure the email address is correct:

![](http://pics.landcover100.com/pics//image/20220106021015.png)

Click "here" and draw a box to select the download area. This area can be modified through "add points to polygon". After confirming the extent, click "extract":

![](http://pics.landcover100.com/pics//image/20220106021356.png)

After that, your email will receive a message containing a download link for all the vector data of that area; click the link to download:

![](http://pics.landcover100.com/pics//image/20220106021621.png)

Extract the downloaded data and find the road data, "roads":

![](http://pics.landcover100.com/pics//image/20220106021728.png)

Load the data into GIS software to view:

![](http://pics.landcover100.com/pics//image/20220106021848.png)



As for OSM data, I recorded a download and usage video; if you are interested, you can watch it:

## **VMap0 road network data**

The global VMap0 data in native VPF format can be obtained directly from the website of the National Geospatial-Intelligence Agency. The data are in the public domain, except for the boundary layer and reference libraries, whose copyright belongs to ESRI. The road network data are extracted from Vector Map Level 0 (VMap0). VMap0 was released in 1997 by the US National Imagery and Mapping Agency (NIMA), and is an updated and improved version of the Digital Chart of the World (DCW). The DCW is a 1:1,000,000 scale vector base map of the world, developed by the Environmental Systems Research Institute (ESRI) in 1992 under commission from the US Defense Mapping Agency (DMA).

Website: https://gis-lab.info/qa/vmap0.html

![VMap0 road network data](http://pics.landcover100.com/pics///624a65b2cbc7d.png)

## **Esri's World Roads**

The datasets included in ArcGIS Data and Maps are subject to different redistribution rights granted by Esri's third-party data providers. Consult the redistribution rights file to determine how a licensee may use and redistribute each specific dataset, as well as the applicable disclaimers, attribution requirements and other conditions of use.

Website: https://www.arcgis.com/home/item.html?id=83535020ce154bd5a498957c159e3a99

![1649495907557.png](http://pics.landcover100.com/pics///624a66225d446.png)

You can also find a visualisation of the roads on that website. Website: https://www.arcgis.com/home/webmap/viewer.html?layers=ed3188a199a84ce2bf7edfb97b241ec8

## **DIVA-GIS website**

This website can obtain road, elevation, population and other data resources for any country or region in the world for free — and it is free. But the only drawback is that data must be obtained by country or region.

Website: https://www.diva-gis.org/gdata

![DIVA-GIS website](http://pics.landcover100.com/pics///624a66551c59c.png)

## **UCLA geoportal World Roads**

Summary: World Roads represents the roads and ferries of the world. Description: These lines represent the roads and ferries of the world.

URL: https://apps.gis.ucla.edu/geodata/dataset/world_roads/resource/da33ffa9-b77d-4d51-926c-ec1803501e5d

![UCLA geoportal World Roads](http://pics.landcover100.com/pics///624a667a24a83.png)

## **Global Map Japan version (roads, railways and stations)**

The Japan Global Map was developed by the Geospatial Information Authority of Japan (GSI) (roads, railways and stations). The data are protected by Japanese copyright law and international treaties. The data are provided free of charge in accordance with the "Terms of Use of the Geospatial Information Authority of Japan Website".

Website: https://www.gsi.go.jp/kankyochiri/gm_japan_e.html

![Global Map Japan version](http://pics.landcover100.com/pics///62514fd43f1f5.png)

## Bonus

![](http://pics.landcover100.com/pics//image/20220106023140.png)

The national road data of OSM, the NASA road data and the GRIP road data have been uploaded to the **Remote Sensing Forum** (rserforum.com); you are welcome to extract them yourselves:

## Author

![img](http://pics.landcover100.com/pics//image/20211128044430.png)

![img](http://pics.landcover100.com/pics//image/202201281034183.png)

## References

Columbia University. https://sedac.ciesin.columbia.edu/data/set/groads-global-roads-open-access-v1

Geographic Information Professional Knowledge Service System. http://kmap.ckcest.cn

Globio. https://www.globio.info/download-grip-dataset

小猿猴Giser (Xiaoyuanhou Giser). https://mp.weixin.qq.com/s/zs9rkAeMeTsEDpAXerJ3TQ

Peking University geographic data platform. https://geodata.pku.edu.cn

## Related datasets

- [China 1:1,000,000 Basic Geographic Information Data](/en/pages/ee94f8/)
- [Administrative Boundary Data](/en/pages/7d3e40/)
- [HydroSHEDS Global Hydrography Data](/en/pages/31a524/)
- [Microsoft Global Building Footprints](/en/pages/602e84/)

<!-- Verbatim URL strings as they appear in the original Chinese page (the original attaches Chinese punctuation/words directly to the URLs): http://kmap.ckcest.cn，选中全国DLG数据： -->
