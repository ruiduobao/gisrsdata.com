---
title: "ESA WorldCover 2020 10 m Land Cover — Introduction and Download Tutorial"
date: 2021-12-05 00:15:21
---

# ESA WorldCover 2020 10 m Land Cover — Introduction and Download Tutorial

## What this dataset is

A land cover dataset is, in plain terms, a map that "classifies" the Earth's surface: every pixel (the small grid cell of the image) is labelled as forest, grassland, water, built-up area and so on. The **WorldCover** dataset introduced on this page is the 2020 global 10 m land cover product produced by the European Space Agency (ESA) together with research institutions around the world, made from Sentinel-1 and Sentinel-2 satellite data.

This page first introduces the dataset's land cover classes and accuracy, and compares it with peer products such as Esri and FROM; it then gives three ways to obtain it: registering and downloading from the official viewer, clipping and exporting by study area with code on GEE (Google Earth Engine, Google's cloud geospatial platform), and other routes such as WMS/WMTS services and Zenodo.

## Coverage and time range

- Coverage: global
- Time: 2020

## Resolution and specifications

- Spatial resolution: 10 m
- Source imagery: Sentinel-1 and Sentinel-2
- Overall accuracy: 74.4 (as stated in section 1.3 of the original page; section 2.1.3 of the original page gives the overall accuracy as 74%)
- The official download, once extracted, contains two files: Map (the land cover image) and Quality (a per-pixel product quality image)

## What you can use it for

- A base map of current land cover for a region, for statistics on the area and distribution of each class
- Cross-comparison and validation against other 10 m products such as Esri and FROM-GLC
- Input data for studies that need fine surface classification, such as urban expansion and ecological monitoring
- Clipping the global dataset to your own study area and exporting it directly, following the GEE code on this page

## 1 About the data

### 1.1 Introduction

The World Cover dataset is the 2020 global 10 m land cover product produced by the European Space Agency together with research institutions around the world.

![](http://pics.landcover100.com/pics//image/20211204221613.png)

The resolution of this data product is 10 m, and it is made from Sentinel-1 and Sentinel-2 data.

![](http://pics.landcover100.com/pics//image/20211204221915.png)

### 1.2 Land cover classes

The detailed definition of each land cover class is shown below.

![ESA土地覆盖类别](http://pics.landcover100.com/pics///62738ae289c7c.png)

### 1.3 Data accuracy

The overall accuracy is 74.4; details are shown in the table below:

![](http://pics.landcover100.com/pics//image/a26665163b091d71fe777cdf5b12d35.png)

### 1.4 Product comparison

![](http://pics.landcover100.com/pics//image/20211204220216.png)

From left to right are the Esri dataset, FROM, ESA_WorldCover and Google imagery. Although ESRI has the highest accuracy, its product is not detailed enough.

![](http://pics.landcover100.com/pics//image/20211204220551.png)

## 2 Data download

## 2.1 Download from the official website

#### 2.1.1 Website registration

First go to the official website (https://viewer.esa-worldcover.org/worldcover), then click Register:
![](http://pics.landcover100.com/pics//image/20211020223905.png)

Then fill in your real information (everyone is encouraged to fill in real information, to help the data publishers' statistics):
![](http://pics.landcover100.com/pics//image/20211020223955.png)
After filling in the information, you are taken directly to the download interface.

#### 2.1.2 Data download

In the Layer interface, tick the 2020 land cover data:
![](http://pics.landcover100.com/pics//image/20211020224157.png)
Then click download and select the region to download. Four methods are provided for selecting the download region (download the data of the current window, draw a point of interest, a region of interest, etc.):
![](http://pics.landcover100.com/pics//image/20211020224333.png)
After selecting the region, a download window appears:
![](http://pics.landcover100.com/pics//image/20211020224456.png)
Tick the images you need to download and click download; the website then transcodes the data in the background:
![](http://pics.landcover100.com/pics//image/20211020224829.png)
Once transcoding reaches 100%, the download window pops up.

#### 2.1.3 Using the data

After the download finishes, extract the archive and you will see two files:
![](http://pics.landcover100.com/pics//image/20211020224952.png)
Map is the land cover image we need, and Quality is the product quality image corresponding to each pixel:
![](http://pics.landcover100.com/pics//image/20211020225143.png)
Load it into a GIS and you can see the land cover image ready for normal use.
![](http://pics.landcover100.com/pics//image/20211020225241.png)
![](http://pics.landcover100.com/pics//image/20211020225256.png)
The overall accuracy of this product is 74%, but as a 10 m data product it is still very practical.

### 2.2 GEE download

The first step is to set the parameters and load the ESA data.

```javascript
//显示参数设置
var imageVisParam_ESA = {"opacity":1,"bands":["Map"],"min":10,"max":110,"palette":["8dffda","14ff31","686dff","ff9b54","ff712d","ff66b4"]};
//浏览全球土地覆盖数据
var ESA  = ee.ImageCollection("ESA/WorldCover/v100")
Map.addLayer(ESA,imageVisParam_ESA,"ESA_landcover")
```

![](https://img-blog.csdnimg.cn/b0fb600cfaca46c4bc953e106c4787f2.gif)

The second step is to load the region of interest (ROI) to download.  
The code I uploaded uses the administrative area data of Lezhi County, Ziyang City, Sichuan Province.

```javascript
//导入研究区
var ROI  =  ee.FeatureCollection("users/kitmyfaceplease2/lezhixian").geometry()
Map.centerObject(ROI, 8)
Map.addLayer(ROI, {color: 'FF0000', fillColor: '00000000', width: 1}, "ROI")
```

The third step is to filter the images and clip them:
Note that the ESA data has already been mosaicked into a single global image in GEE, so it can be clipped directly.

```javascript
//筛选数据             
var ESA_ROI_landcover=ESA
              .filterBounds(ROI)
              .mosaic()
              .clip(ROI)

//研究区土地覆盖影像
Map.addLayer(ESA_ROI_landcover,imageVisParam_ESA,"ESRI_ROI_landcover")
```

![](http://pics.landcover100.com/pics//image/202110230219706.gif)
The third step is to export the image:

```javascript
//下载
Export.image.toDrive({
    image:ESA_ROI_landcover,
    description: "ESA_ROI_landcover",
    region:ROI,
    scale:10,
    maxPixels:1e13
});
```

![](http://pics.landcover100.com/pics//image/202110230228079.png)

Code link:

https://code.earthengine.google.com/6ba5ff6808c532bc20bce44eeaf85c5e  

### 2.3 Other download methods

#### 2.3.1 The WMS method

The ESA data provides WMS/WMTS services, which can also be used for downloading:

WMTS：https : //services.terrascope.be/wmts/v2
WMS：https : //services.terrascope.be/wms/v2

#### 2.3.1 Zenodo

Download address: https://zenodo.org/record/5571936#.YatzTvlByUl

![](http://pics.landcover100.com/pics//image/20211204215623.png)

## References

WorldCover_PUM_V1.0.https://esa-worldcover.s3.amazonaws.com/v100/2020/docs/WorldCover_PUM_V1.0.pdf

https://viewer.esa-worldcover.org/worldcover

PIE&GEE 下载ESA、Esri与FROM三款10米土地覆盖数据代码.https://zhuanlan.zhihu.com/p/424767735

## Related datasets

- [Esri Land Cover 2020 10 m](/en/pages/a8b180/)
- [FROM-GLC 2017 10 m Land Cover](/en/pages/d288af/)
- [ESA WorldCover 10m v200](/en/pages/08a038e5/)
- [ESA WorldCover 10m v100](/en/pages/69070083/)

## Author

![](http://pics.landcover100.com/pics//image/20211128044430.png)
