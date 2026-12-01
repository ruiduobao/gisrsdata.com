---
title: "Esri Land Cover 2020 10 m — Introduction and Download Tutorial"
date: 2021-12-05 00:15:21
---

# Esri Land Cover 2020 10 m — Introduction and Download Tutorial

## What this dataset is

A land cover dataset is a map that classifies the Earth's surface pixel by pixel: each pixel is labelled as water, trees, crops, built area and so on. The **Esri Land Cover 2020 10 m** dataset introduced on this page comes from Esri, is based on 10 m Sentinel imagery, and is a global land cover dataset produced using deep learning methods. It has ten classes in total, listed below, and its overall accuracy is 85%.

This page gives two download routes: selecting an area on the official website, and loading, mosaicking, clipping and exporting on GEE (Google Earth Engine, Google's cloud geospatial platform).

## Coverage and time range

- Coverage: global
- Time: 2020

## Resolution and specifications

- Spatial resolution: 10 m
- Classes: 10 in total; see the table in the main text for classes and codes
- Overall accuracy: 85%
- The data comes with its own colour map, so no manual colouring is needed when opening it in GIS software; in GEE the data is not yet mosaicked and needs to be mosaicked before use

## What you can use it for

- A base map of current land cover for a region, for statistics on the area and distribution of each class
- Cross-comparison and validation against other 10 m products such as ESA WorldCover and FROM-GLC
- Base data for thematic change analyses of cities, cropland, forest and more
- Clipping and exporting the land cover map of your own study area, following the GEE code on this page

## 1. About the data

The Esri_Land_Cover_2020_10m data comes from Esri. Based on 10 m Sentinel imagery data, it is a global land cover dataset produced using deep learning methods. The dataset has ten classes in total, as follows:

|   Class   |        Name        | Code |
| :------: | :----------------: | :--: |
|   Water   |       Water        |  1   |
|   Trees   |       Trees        |  2   |
|   Grass   |       Grass        |  3   |
| Flooded vegetation | Flooded vegetation |  4   |
|   Crops   |       Crops        |  5   |
|   Scrub/shrub   |    Scrub/shrub     |  6   |
|   Built Area   |     Built Area     |  7   |
|   Bare ground   |    Bare ground     |  8   |
|   Snow/Ice   |      Snow/Ice      |  9   |
|    Clouds    |       Clouds       |  10  |

The classification result of this dataset is as follows:

![](http://pics.landcover100.com/pics//image/20211204213847.png)

The overall accuracy of this data is **85%**, and the confusion matrix is as follows:
![](http://pics.landcover100.com/pics//image/20211204205244.png)
The distribution of the imagery of the Esri global land cover data is as follows:
![在这里插入图片描述](https://img-blog.csdnimg.cn/f5bcb3a2da6146c594e34804d471e97c.png?x-oss-process=image/watermark,type_ZHJvaWRzYW5zZmFsbGJhY2s,shadow_50,text_Q1NETiBA6ZSQ5aSa5a6d55qE5Zyw55CG56m66Ze0,size_20,color_FFFFFF,t_70,g_se,x_16)

## 2. Download tutorial

### 2.1 Download from the official website

First go to the official website, and a download window pops up:

![](http://pics.landcover100.com/pics//image/20211204205510.png)

Click the link to download the global imagery. If you only want to download data for a specific area, zoom to your study area. For example, to download the land cover data of Beijing:

![](http://pics.landcover100.com/pics//image/20211204205909.png)

Left-click with the mouse, and a download box pops up:

![](http://pics.landcover100.com/pics//image/20211204210002.png)

Click again to download, and the file download starts automatically. After the download finishes, open it in GIS software.

![](http://pics.landcover100.com/pics//image/20211204210210.png)

The data comes with its own colour map, so there is no need to set colours manually. If the data does not fully cover your study area, download a few more scenes, then mosaic and clip them to the study area.

### 2.2 GEE download

The ESRI data has now been shared on the Google Earth Engine platform. However, the ESRI data is not mosaicked in GEE and needs a mosaic.

![](http://pics.landcover100.com/pics//image/20211204212324.png)

The first step is to set the parameters and load the ESRI data.

```javascript
//显示参数设置
var imageVisParam_ESRI = {"opacity":1,"bands":["b1"],"min":1,"max":10,"palette":["8dffda","14ff31","686dff","ff9b54","ff712d","ff66b4"]};

//浏览全球土地覆盖数据
var ESRI = ee.ImageCollection("projects/sat-io/open-datasets/landcover/ESRI_Global-LULC_10m")
Map.addLayer(ESRI,imageVisParam_ESRI,"ESRI_landcover")
```

![](http://pics.landcover100.com/pics//image/20211204212613.png)

The second step is to load the region of interest (ROI) to download.

```javascript
//导入研究区
var ROI  =  ee.FeatureCollection("users/kitmyfaceplease2/lezhixian").geometry()
Map.centerObject(ROI, 8)
Map.addLayer(ROI, {color: 'FF0000', fillColor: '00000000', width: 1}, "ROI")
```

The third step is to filter the images and clip them:  
The ESRI data needs the **mosaic** function.

```javascript
//筛选数据             
var ESRI_ROI_landcover=ESRI
              .filterBounds(ROI)
              .mosaic()
              .clip(ROI)

//研究区土地覆盖影像
Map.addLayer(ESRI_ROI_landcover,imageVisParam_ESRI,"ESRI_ROI_landcover")
```

![](http://pics.landcover100.com/pics//image/20211204212643.png)

The third step is to export the image:

```javascript
//下载
Export.image.toDrive({
    image:ESRI_ROI_landcover,
    description: "ESRI_ROI_landcover",
    region:ROI,
    scale:10,
    maxPixels:1e13
});
```

![](http://pics.landcover100.com/pics//image/20211204212659.png)

GEE code link:

https://code.earthengine.google.com/a38ccac06dcc858b83a65b01b3427819

## References

Karra, Kontgis, et al. “Global land use/land cover with Sentinel-2 and deep learning.” IGARSS 2021-2021 IEEE International Geoscience and Remote Sensing Symposium. IEEE, 2021.

https://esri.maps.arcgis.com/apps/instant/media/index.html?appid=fc92d38533d440078f17678ebc20e8e2

PIE&GEE 下载ESA、Esri与FROM三款10米土地覆盖数据代码.https://zhuanlan.zhihu.com/p/424767735

## Related datasets

- [ESA WorldCover 2020 10 m Land Cover](/en/pages/186d71/)
- [FROM-GLC 2017 10 m Land Cover](/en/pages/d288af/)
- [Dynamic World V1](/en/pages/a78539ca/)
- [ESA WorldCover 10m v200](/en/pages/08a038e5/)

## Author

![](http://pics.landcover100.com/pics//image/20211128044430.png)
