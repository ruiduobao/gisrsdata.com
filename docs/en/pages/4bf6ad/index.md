---
title: "Downloading Landsat 8 Imagery on Remote Sensing Cloud Platforms (GEE and PIE-Engine)"
date: 2021-12-16 02:30:12
---

# Downloading Landsat 8 Imagery on Remote Sensing Cloud Platforms (GEE and PIE-Engine)

## What this software is

This page demonstrates, side by side, how to download Landsat 8 imagery on two remote sensing cloud platforms: Google Earth Engine (GEE) and PIE-Engine.

The GEE part uploads the vector boundary of the Heze area as the study area, selects the Landsat 8 dataset (LANDSAT/LC08/C02/T1), filters it to 1 November – 1 December 2021 with cloud cover less than 5, composites it, clips it with the administrative boundary, displays it in a 3-2-1 band combination, and finally exports it to Google Drive at scale 30 in EPSG:4326. The PIE-Engine part takes the Jinan area as an example, loads the Landsat 8 Collection 2 SR dataset, filters by date and cloud cover (less than 2), removes clouds with the QA_PIXEL band, mosaics and clips the result, and exports it to the cloud drive. The complete code for both platforms is given in the text.

## Coverage and time range

- GEE example: the Heze area, 1 November to 1 December 2021
- PIE-Engine example: the Jinan area, 1 January to 5 December 2021

## Resolution and specifications

- Both examples export at scale 30 (metres) in EPSG:4326

## What you can use it for

- Filtering, compositing, clipping and exporting Landsat 8 imagery by a study-area vector boundary in GEE
- Doing the same Landsat 8 download workflow on PIE-Engine
- Comparing the JavaScript coding styles of the two platforms

## I. Downloading Landsat 8 imagery with GEE

GEE official website:

[https://code.earthengine.google.com/](https://code.earthengine.google.com/)

1. Upload the vector boundary of the download area

   ![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211214155643.png)

2. GEE code:

```
//首先，导入自己的研究区矢量数据
var ROI = ee.FeatureCollection("users/yunxingluoyun/Heze");
var ROI = ROI.geometry();

//然后，选择数据集和合成数据的时间范围
var dataset = ee.ImageCollection('LANDSAT/LC08/C02/T1')
    .filterDate('2021-11-01', '2021-12-01').filter(ee.Filter.lt("CLOUD_COVER",5));


//用clip（）函数里面的行政边界切割
var ROI_collection = ee.Algorithms.Landsat.simpleComposite(dataset).clip(ROI)

print(ROI_collection)
Map.centerObject(ROI, 7);
//显示菏泽的shp边界
Map.addLayer(ROI,{color:'yellow',fillColor: "00000000", width: 1},'Heze Boundary');

//显示ROI影像并且以321合成，后面命名
Map.addLayer(ROI_collection,{bands:["B4","B3","B2"],gamma:1.3,max:108,min:15},'Heze Image');

//下载处理好的影像
Export.image.toDrive({
  image:ROI_collection,
  description: 'Landsat8_2021_11',
  fileNamePrefix:'Landsat8_heze',
  region:ROI,
  scale:30,
  crs: "EPSG:4326",
  maxPixels:1e13
})

```

Result:

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211214155053.png)

## II. Downloading Landsat 8 imagery with PIE

PIE-Engine official website:

[https://engine.piesat.cn/workbench/sign-in](https://engine.piesat.cn/workbench/sign-in)

Example: downloading Landsat 8 imagery of the Jinan area

The PIE code is as follows:

```javascripts
//确定区域
//首先，导入自己的研究区矢量数据
var roi = pie.FeatureCollection("NGCC/CHINA_CITY_BOUNDARY")
    .filter(pie.Filter.eq("name","济南市"))
    .first()
    .geometry();


//pie然后，选择数据集和合成数据的时间范围
//加载Landsat8 Collection2 SR数据集并日期、云量筛选
var img = pie.ImageCollection('LC08/02/SR')
            .filterBounds(roi)
            .filterDate("2021-1-1", "2021-12-5")
            .filter(pie.Filter.lt("cloud_cover", 2))
            .sort()
            .map(function(image){
                var qa = image.select('QA_PIXEL');
                var cloudMask = qa.bitwiseAnd(1<<3).eq(0);
                return image.updateMask(cloudMask);})
            .select(["B2", "B3", "B4"])
            .mosaic()
            .clip(roi);
print(img);

//按影像定位地图中心
Map.centerObject(roi, 7);
//显示HY的shp边界，后面‘’里面命名
Map.addLayer(roi,{color:'yellow', fillColor: "00000000", width: 1},'济南边界');
//加载显示影像
Map.addLayer(img, {min: 6000, max: 20000, bands: ["B4", "B3", "B2"]}, "img");

//导出影像到云盘
Export.imageToCloud({
  image:img,
  description: 'Landsat8',
  assetId:'Landsat8_Jinan1',
  region:roi,
  scale:30,
  crs: "EPSG:4326",
  maxPixels:1e13
})

/**
 * 导出影像，参数分别为：
 *  image：导出影像
 *  description：导出任务描述也就是任务名称
 *  assetId：导出的《资源》中数据集合路径
 *  region：导出范围
 *  scale：分辨率30米
 * */
/*
//导出到资源下
Export.image({
    image: img,
    description: "landsat8",
    assetId: "Landsat8_Jinan",
    region: roi,
    scale: 30
});
*/
```

Result:

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211214154447.png)

## Related software

- [Downloading a Sentinel-2 NDVI Time Series in GEE](/en/pages/bdaa35/)
- [Spatiotemporal NDVI Change from Landsat 8 on PIE-Engine: A Wuhan Case Study](/en/pages/3c32e4/)
- [Implementing the ESA SNAP FUI Water-Colour Algorithm in GEE](/en/pages/554443/)
- [Microsoft Planetary Computer](/en/pages/8e8533/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
