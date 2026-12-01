---
title: "Harmonized World Soil Database (HWSD v1.2)"
date: 2022-10-18 22:36:24
---

# Harmonized World Soil Database (HWSD v1.2)

## What this dataset is

The **Harmonized World Soil Database (HWSD), version 1.2**, was jointly released in 2012 by the Food and Agriculture Organization of the United Nations (FAO), the International Institute for Applied Systems Analysis (IIASA) in Vienna, the International Soil Reference and Information Centre (ISRIC), the Institute of Soil Science, Chinese Academy of Sciences (ISSCAS), and the Joint Research Centre of the European Commission (JRC). For two soil layers — topsoil (0–300 mm) and subsoil (300–1000 mm) — it provides many soil attribute parameters, including organic carbon, pH, water storage capacity, soil depth, cation exchange capacity, soil texture and soil components.

The data come in two parts: a raster file, hwsd.bil (each pixel value is a soil mapping unit code), and an Access database, HWSD.mdb (which stores the detailed attribute table HWSD_DATA). By joining the raster pixel values to the MU_GLOBAL field of the database table, you can look up the soil type and attributes of every pixel. This page explains the full workflow: downloading, building a raster attribute table, joining, and looking up soil types (the SU_SYM90 field).

## Coverage and time range

- Coverage: global
- Release: jointly released in 2012, version HWSD 1.2

## Resolution and specifications

- Spatial resolution: not stated on the original page
- The raster file hwsd.bil has a bit depth of 16 bits, unsigned integer; opened directly in ArcMap it has no attribute table — you need to build an attribute table for the integer raster with an ArcGIS tool, then join it to the attribute table in HWSD.mdb

## What you can use it for

- Looking up the soil type anywhere in the world (the SU_SYM90 field; type names are in the appendix of the technical documentation)
- Obtaining soil attribute parameters such as organic carbon, pH and water storage capacity for ecological, agricultural and environmental research
- Exporting the joined attribute table, translating it, and joining it back to get Chinese soil type names (the text below demonstrates this workflow)

## Data introduction

The Food and Agriculture Organization of the United Nations (FAO), the International Institute for Applied Systems Analysis (IIASA) in Vienna, the International Soil Reference and Information Centre (ISRIC), the Institute of Soil Science, Chinese Academy of Sciences (ISSCAS), and the European Commission Joint Research Centre (JRC) jointly released the Harmonized World Soil Database (version 1.2, HWSD 1.2) in 2012. The database provides, for topsoil (0–300 mm) and subsoil (300–1000 mm), a variety of soil attribute parameter data including organic carbon, pH, water storage capacity, soil depth, soil cation exchange capacity, soil texture and soil components.

This is currently the most easily obtainable global soil dataset, and it is widely used in all kinds of research. I used it over the past two days and put together this guide to how to use it. I only used the soil types and nothing complicated, so this is a rough write-up.

## Data download

The Harmonized World Soil Database can be downloaded for free from the FAO official website.

- Download address: https://www.fao.org/soils-portal/soil-survey/soil-maps-and-databases/harmonized-world-soil-database-v12/en/

- Download tool: [Tool sharing: how to quickly download online resources](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247488208&idx=1&sn=5808715dcb6ecd8b72cd1848163b66e3&scene=21#wechat_redirect)

- - MOTRIX can download these resources quickly; it is very handy, free and open source

Download all of these files.

## Data processing

### Opening the Harmonized World Soil Database

Open the HWSD_RASTER folder. Inside there is a file called hwsd.bil, which is the raster file of the soil data; you can drag it directly into ArcMap to open it.  ![](http://pics.landcover100.com/pics/20222218/634eba44f1b7b.png)

<div align="center">Drag this bil file into ArcMap</div>

The data bit depth is 16 bits, unsigned integer. Opened directly in ArcMap it has no attribute table.

![hwsd.bil opened directly has no attribute table](http://pics.landcover100.com/pics/20222218/634eba61c044e.png)

<div align="center">hwsd.bil opened directly has no attribute table</div>

Use the Data Management Tools – Raster – Raster Properties – Build Raster Attribute Table tool in ArcToolbox to create an attribute table for the raster. Note that this tool can only create attribute tables for integer rasters.

![](http://pics.landcover100.com/pics/20222218/634ebaabbbe88.png)

<div align="center">Creating a raster attribute table</div>

Among the files downloaded earlier there is also an HWSD.mdb. This is an Access database, which ArcGIS also supports — in ArcGIS it is called a personal geodatabase — and it stores the attribute information of the soil data.

You can browse HWSD.mdb directly from the Catalog panel in ArcMap and drag HWSD_DATA in to open it. Scroll in the figure below to see the loaded result.

![](http://pics.landcover100.com/pics/20222218/634ebabdb2023.png)

![](http://pics.landcover100.com/pics/20222218/634ebacf6d516.png)

Use a join to connect the pixel values of hwsd.bil with the MU_GLOBAL field in the HWSD_DATA database table.

- Detailed explanation of joins: [GIS basic tutorial: working with attribute tables (updated 2021-01-23)](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247490465&idx=2&sn=0b1672ffb9d8e40b75a93f4e9a214f86&scene=21#wechat_redirect)

![](http://pics.landcover100.com/pics/20222218/634ebb002c8d1.png)

<div align="center">Joining the raster attribute table to HWSD_DATA gives the detailed soil attributes</div>

### How to understand the contents of the soil database

Among the last items downloaded from the website there is an HWSD_Documentation.pdf, which is the technical documentation of the Harmonized World Soil Database. The primary key used for the join above was also found in this document.

![](http://pics.landcover100.com/pics/20222218/634ebb1479a3a.png)

<div align="center">Page 15 states that this is the primary key, which can link the raster and the database</div>

Page 16 covers soil types. The one mainly used now is SU_SYM90, corresponding to the SU_SYM90 field in HWSD_DATA; for the specific soil type names you still need to check the appendix.

![1666104337292.png](http://pics.landcover100.com/pics/20222218/634ebbab94960.png)

<div align="center">The SU_SYM90 field is the soil type field in HWSD_DATA</div>

Pages 35 and 36 of the PDF contain the soil type names.

In the joined raster attribute table, SU_SYM90 is the soil type.

![](http://pics.landcover100.com/pics/20222218/634ebc264b356.png)

<div align="center">Explanation of soil type names</div>

The PDF is all in English; to turn it into Chinese you need to translate it. I recommend the CNKI Translation Assistant — for technical terms its translations should be more reliable than Baidu's.

![](http://pics.landcover100.com/pics/20222218/634ebc5354e3f.png)

<div align="center">CNKI Translation Assistant website: https://dict.cnki.net/index#</div>

By joining the attribute table, exporting it, translating it with CNKI, and then joining it back, you can obtain the soil types in Chinese.

![](http://pics.landcover100.com/pics/20222218/634ebc7613a68.png)

<div align="center">Soil types in Chinese</div>

## Related datasets

- [Soil Data: Chinese Soil Types and the FAO World Soil Map](/en/pages/51e761/)
- [Soil Moisture](/en/pages/6a6d03/)
- [OpenLandMap Soil Texture Class (USDA System)](/en/pages/418aae96/)
- [OpenLandMap Soil pH in H2O](/en/pages/781eee94/)
