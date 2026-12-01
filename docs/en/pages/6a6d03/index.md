---
title: "Soil Moisture: Batch Download of ESA CCI Data"
date: 2022-01-28 17:51:26
---

# Soil Moisture: Batch Download of ESA CCI Data

## What this dataset is

This page explains how to batch-download the ESA CCI soil moisture (soil water content) data. The ESA (European Space Agency) CCI (Climate Change Initiative) remote sensing soil moisture data is a multi-satellite fused soil moisture satellite data product based on active and passive microwave sensors, comprising an active dataset, a passive dataset and a combined dataset.

The official data website only provides the latest version (written as version 05.2 on the original page) for download, while the CEDA website hosts several versions of the data. The core of this page is a no-programming batch download trick: daily data means 365 files for one year, so instead of clicking them one by one, you use the Link Grabber plugin to grab all download links on a page, filter them by keyword, and download them in batch with MOTRIX.

## Coverage and time range

- Time range: 1979–2019 (a long time series)
- Coverage: not stated on the original page

## Resolution and specifications

- Spatial resolution: 0.25°
- Temporal resolution: 1 day
- Data composition: three datasets — active (ACTIVE), passive (PASSIVE) and combined (COMBINED)

## What you can use it for

- Long time-series analysis of soil moisture (soil water content)
- Batch-download ESA CCI daily soil moisture data by version and by year
- Reuse the same grab-links-and-batch-download method for other datasets distributed as one file per day

## Batch download of ESA CCI soil moisture data

## Data introduction

The ESA (European Space Agency) CCI (Climate Change Initiative) remote sensing soil moisture data is a long time series (1979-2019) multi-satellite fused soil moisture satellite data product based on active and passive microwave sensors, produced with an active dataset, a passive dataset and a combined dataset. Its spatial resolution is 0.25° and its temporal resolution is 1 day.

![](http://pics.landcover100.com/pics//image/202201281753570.png)

Thumbnail of the ESA CCI active data

## Data download

### Data website

https://www.esa-soilmoisture-cci.org/

On this website you can find the documentation and a detailed introduction to the data. However, currently only the latest version 05.2 data is provided for download. After searching, I found that the CEDA website has download addresses for multiple versions of the ESA CCI data.

https://catalogue.ceda.ac.uk/uuid/f0580e34da524770b0a5d43c033b33dc

![image](data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQImWNgYGBgAAAABQABh6FO1AAAAABJRU5ErkJggg==)Click Download to jump to the download interface

Click the directories in the figure below to jump to data of different versions and different years.

![](http://pics.landcover100.com/pics//image/202201281754202.png)

Clicking different directories lets you download data of different versions and different years

Click the download button on the page to download the soil water content data for the corresponding date.

365 days in a year — just thinking about it gives me a headache. To download a year's data, would I really have to click 365 times???

![](http://pics.landcover100.com/pics//image/202201281754675.png)

### Batch download

Of course not — batch downloading saves you! It can be done without any programming.

First, download a Link Grabber plugin from the Google Chrome web store; this lets you grab all the download address links on a web page.

![](http://pics.landcover100.com/pics//image/202201281755641.png)Link Grabber

After using Link Grabber to grab the links on the page, you will find a large number of links. We need to inspect the link contents, find the pattern, find the characteristic keywords of the links we need, and filter by them.

![](http://pics.landcover100.com/pics//image/202201281755244.png) Link Grabber grabbing links

Use keywords to filter, filter out the download links we need, and then copy them.

Filter the download links and copy them

![](http://pics.landcover100.com/pics//image/202201281755782.png)

Use MOTRIX to download (IDM is not recommended — it has inexplicable problems with forcibly changing file suffixes). Paste the copied links into a link task. Don't know MOTRIX? Please see the earlier article: [How to quickly download web resources](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247488208&idx=1&sn=5808715dcb6ecd8b72cd1848163b66e3&scene=21#wechat_redirect)

![](http://pics.landcover100.com/pics//image/202201281757964.png) MOTRIX batch download

While downloading with MOTRIX I found that if the wrong links are selected and I want to cancel all the downloads, MOTRIX has no cancel-all button. As the software author pointed out on GITHUB, you can do this:

> The current approach is to first exit Motrix, then edit the file C:\Users\<your username>\AppData\Roaming\Motrix\download.session and delete those useless links.

## Link summary

### ESA CCI website

https://www.esa-soilmoisture-cci.org/

### ACTIVE (active) data

http://data.ceda.ac.uk/neodc/esacci/soil_moisture/data/daily_files/ACTIVE![](http://pics.landcover100.com/pics//image/202201281758808.png)

### PASSIVE (passive) data:

http://data.ceda.ac.uk/neodc/esacci/soil_moisture/data/daily_files/PASSIVE![](http://pics.landcover100.com/pics//image/202201281758741.png)

### COMBINED (combined) data

http://data.ceda.ac.uk/neodc/esacci/soil_moisture/data/daily_files/COMBINED

![](http://pics.landcover100.com/pics//image/202201281758963.png)

### MOTRIX

https://motrix.app/

![](http://pics.landcover100.com/pics//image/202201281759734.png)

## Related datasets

- [NASA-USDA Global Soil Moisture Data [deprecated]](/en/pages/369d0375/)
- [OpenLandMap Soil Texture Class (USDA System)](/en/pages/418aae96/)
- [OpenLandMap Soil Organic Carbon Content](/en/pages/5e17d7ce/)
- [iSDAsoil pH](/en/pages/2442f2c8/)
