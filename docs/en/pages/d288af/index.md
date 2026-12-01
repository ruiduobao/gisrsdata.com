---
title: "FROM-GLC 2017 10 m Land Cover — Introduction and Download Tutorial"
date: 2021-12-05 00:15:21
---

# FROM-GLC 2017 10 m Land Cover — Introduction and Download Tutorial

## What this dataset is

A land cover dataset is a map that classifies the Earth's surface pixel by pixel. The **FROM-GLC 2017 10 m** dataset introduced on this page was produced by Professor Gong Peng's team on the GEE (Google Earth Engine) platform: using 130,000 sample points worldwide and a random forest classification method applied to Sentinel-2 imagery, they mapped global land cover for 2017 at 10 m resolution. The dataset has 10 classes in total, and its overall accuracy is 72.76%.

This page gives two download methods: downloading tiles directly by latitude and longitude from the Tsinghua website (no registration or review needed), and clipping and exporting by administrative boundary on the PIE-Engine remote sensing cloud platform, with the complete code.

## Coverage and time range

- Coverage: global
- Time: 2017

## Resolution and specifications

- Spatial resolution: 10 m
- Classes: 10 in total (cropland, forest, grassland, shrubland, wetland, water, tundra, impervious surface, bareland, snow/ice), coded 10–100; see the table in the main text
- Overall accuracy: 72.76%
- The official website provides downloads by image tile; the tile name gives the latitude and longitude of its lower-left corner, in even-number increments, up to a maximum latitude of 84° N/S

## What you can use it for

- A base map of global or regional land cover in 2017
- Cross-comparison and validation against other 10 m products such as ESA WorldCover and Esri
- Base data for land use / land cover change studies
- Exporting data clipped to an administrative boundary directly, following the PIE-Engine code on this page

## 1. About the data

### 1.1 Introduction

Professor Gong Peng's team, based on the Google Earth Engine platform, used 130,000 sample points worldwide and a random forest classification method on Sentinel-2 imagery to map global land cover in 2017 at 10 m resolution. The dataset is divided into 10 classes in total.

|   Class   |        Name         | Code |
| :------: | :-----------------: | :--: |
|   Cropland   |      Cropland       |  10  |
|   Forest   |       Forest        |  20  |
|   Grassland   |      Grassland      |  30  |
|   Shrubland   |      Shrubland      |  40  |
|   Wetland   |       Wetland       |  50  |
|   Water   |        Water        |  60  |
|   Tundra   |       Tundra        |  70  |
| Impervious surface | Impervious  surface |  80  |
|   Bareland   |      Bareland       |  90  |
|   Snow/Ice   |      Snow/Ice       | 100  |

### 1.2 Data accuracy

The overall accuracy of this dataset is 72.76%. The user accuracy and producer accuracy of each class are shown in the table below:

![](http://pics.landcover100.com/pics//image/20211204203452.png)

## 2. Data download

Two data download methods are introduced here.

### 2.1 Download from the official website

#### 2.1.1 Download URL

http://data.ess.tsinghua.edu.cn/fromglc2017v1.html，打开直接进入下载界面，无需注册与审核。
(Opening this link takes you directly to the download interface, with no registration or review required.)

![](http://pics.landcover100.com/pics//image/202112031749311.png)

#### 2.1.2 Identifying the image

The website provides data downloads by the latitude and longitude of the images. The meaning of the image names is as follows:

![](http://pics.landcover100.com/pics//image/20211204200300.png)

The latitude and longitude are the coordinates of the lower-left corner of the image:

![](http://pics.landcover100.com/pics//image/20211204202121.png)

On the official website, the coordinates of each land cover image are in even-number increments, with a maximum latitude of 84° N/S:

Latitude: -84,-82...-4,-2,0,2,4...82,84

Longitude: -180,-178,..,-4,-2,0,2,4,...178

For example, to download the image of central Beijing (39°56′ N, 116°20′ E), you need the image at 38° N, 116° E:

![](http://pics.landcover100.com/pics//image/20211204201836.png)

Remember two points when downloading images: the image name represents the latitude and longitude of the lower-left corner; and the latitude and longitude increase in even numbers.

### 2.2 Download via a remote sensing cloud platform

The second image download method introduced here is PIE-Engine. PIE-Engine contains the 10 m resolution FROM_GLC data (2017).
![](http://pics.landcover100.com/pics//image/20211016233628.png) 
With this data, you can directly use PIE-Engine to export 10 m resolution land cover data clipped to an administrative boundary.

#### 2.2.1 Preparing the study area

Upload the study area data in PIE. I uploaded the administrative area data of Lezhi County, Ziyang City, Sichuan Province.
![](http://pics.landcover100.com/pics//image/20211016223921.png)
After the data is uploaded, unlike in GEE, the study area cannot be called directly and needs to be converted to geometry type.
```javascript
//研究区加载 LZ（四川省_资阳市_乐至县）
LZ= LZ.first().geometry(); 
Map.centerObject(LZ,9);    
Map.addLayer(LZ, {color: 'FF0000', fillColor: '00000000', width: 1}, "LZ")
```
#### 2.2.2 Filtering the data

First load the image collection, filter by time, select the band, mosaic and clip.
```javascript
//FROM_GLC10 徒弟覆盖数据下载                  
//加载徒弟覆盖数据 筛选、镶嵌、裁剪  
var LZ_landcover_2017=pie.ImageCollection("THU/FROM_GLC10_2017")
              .filterBounds(LZ)
              .filterDate("2017-1-01", "2017-12-31")
              .select(["B1"])
              .first()
              .clip(LZ);

//显示徒弟覆盖数据
Map.addLayer(LZ_landcover_2017,visParam,"LZ_landcover_2017")
```
One point to note here:  

PIE clips differently from GEE: a band must be specified before clipping.  

![](http://pics.landcover100.com/pics//image/20211016224900.png)


#### 2.2.3 Exporting the data

This is almost the same as in GEE: choose the download region, download path, etc.
```javascript
//下载
Export.image({
    image:LZ_landcover_2017,
    description: "LZ_landcover_2017",
    assetId: "LZ_landcover_2017",
    region:LZ,
    scale:10,
    maxPixels:1e13
});
```
Two points to note:    

ppqq If you do not know the size of the download area, remember to set maxPixels large enough;  

![](http://pics.landcover100.com/pics//image/20211016230727.png)      

ppqq After PIE finishes processing the data, in the PIE resources, click the file to download it;  

![](http://pics.landcover100.com/pics//image/20211016225636.png)

#### 2.2.4 Using the data

After downloading the data and loading it into GIS software, you can see the study area's 2017 30 m land cover data.
![](http://pics.landcover100.com/pics//image/20211016234758.png)
A 10 m land cover dataset is much more detailed than a 30 m one:  
![](http://pics.landcover100.com/pics//image/20211016235013.png)


#### 2.2.5 Code links

The code link function provides two methods.  
One is the **external link** method, for non-logged-in users:  
https://engine.piesat.cn/engine-share/shareCode.html?id=95120018f4ae488ea92c1f8b35b4c3ee 
The other is the **internal link** method, which opens directly in the editor for logged-in users:    
https://engine.piesat.cn/engine/home?sourceId=95120018f4ae488ea92c1f8b35b4c3ee

#### 2.2.6 Complete code
```javascript
//研究区加载 四川省_资阳市_乐至县
LZ= LZ.first().geometry(); 
Map.centerObject(LZ,9);    
Map.addLayer(LZ, {color: 'FF0000', fillColor: '00000000', width: 1}, "LZ")

//徒弟覆盖数据样式
var visParam = {
    min: 10,
    max: 100,
    palette: '#43B87C,#24DB99,#7EB451,#2E79BC,#2838B8,#8B2CC0,#EEE912,#BC1FA1,#17214F,#B81A74,#B5CF52,#932626,#2B328B,#AA5C5C,#2561E9,#874949,#4ECF61,#AE5151'
};

//FROM_GLC10 徒弟覆盖数据下载                  
//加载徒弟覆盖数据 筛选、镶嵌、裁剪  
var LZ_landcover_2017=pie.ImageCollection("THU/FROM_GLC10_2017")
              .filterBounds(LZ)
              .filterDate("2017-1-01", "2017-12-31")
              .select(["B1"])
              .first()
              .clip(LZ);

//显示徒弟覆盖数据
Map.addLayer(LZ_landcover_2017,visParam,"LZ_landcover_2017")

//下载
Export.image({
    image:LZ_landcover_2017,
    description: "LZ_landcover_2017",
    assetId: "LZ_landcover_2017",
    region:LZ,
    scale:10,
    maxPixels:1e13
});
```

## References

Gong P., et al., 2019. Stable classification with limited sample: transferring a 30-m resolution sample set collected in 2015 to mapping 10-m resolution global land cover in 2017,Science Bulletin

Li C, Gong P, Wang J, et al. The first all-season sample set for mapping global land cover with Landsat-8 data. Sci Bull 2017, 62, 508–515.

Finer Resolution Observation and Monitoring of Global Land Cover.http://data.ess.tsinghua.edu.cn/fromglc2017v1.html

PIE&GEE 下载ESA、Esri与FROM三款10米土地覆盖数据代码.https://zhuanlan.zhihu.com/p/424767735

## Related datasets

- [ESA WorldCover 2020 10 m Land Cover](/en/pages/186d71/)
- [Esri Land Cover 2020 10 m](/en/pages/a8b180/)
- [GlobeLand30 (GLC30) Global Land Cover at 30 m](/en/pages/d0563c/)
- [AGLC 2000–2015 Annual Global Land Cover at 30 m](/en/pages/6e57a6/)

## Author

![](http://pics.landcover100.com/pics//image/20211128044430.png)
