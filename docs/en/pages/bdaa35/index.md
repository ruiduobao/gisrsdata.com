---
title: "Downloading a Sentinel-2 NDVI Time Series in GEE"
date: 2021-11-27 05:38:58
---

# Downloading a Sentinel-2 NDVI Time Series in GEE

## What this software is

This page is a hands-on Google Earth Engine (GEE) tutorial: in GEE you import the Sentinel-2 dataset, draw your own download area, and run a piece of JavaScript code that automatically removes clouds, computes NDVI (the Normalized Difference Vegetation Index, a commonly used indicator of vegetation growth) month by month, and batch-exports a full year of NDVI time series to Google Drive.

The code removes clouds using the QA60 band and filters on cloudiness (CLOUDY_PIXEL_PERCENTAGE less than 12); the export scale is 10 and the coordinate system is EPSG:4326. At the end, the page also gives a batch-run snippet for the browser console that starts all the export tasks at once.

## Coverage and time range

- Coverage: an area drawn by the user in GEE (the ROI in the code)
- Time: the code uses 2020 as the example, exporting the NDVI time series month by month for the whole year

## Resolution and specifications

- Export scale: 10 (metres)
- Export coordinate system: EPSG:4326
- Export method: Export.image.toDrive, to Google Drive

## What you can use it for

- Batch-downloading a full year of monthly NDVI time series for an area of your choice
- Computing NDVI from Sentinel-2 imagery after cloud removal
- Running all export tasks at once with a browser console script, instead of clicking each one

1. Import the Sentinel-2 dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122234236.png)

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122234301.png)

2. Draw the download area

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122233946.png)

3. Modify the drawn area and the dataset name

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122234551.png)

4. Run the code below

```javascript
//define ROI
var roi = ee.FeatureCollection(ROI)

//哨兵2去云处理
function s2_rmcloud(image) { 
  var qa = image.select('QA60'); 
  var cloudBitMask = 1 << 10; 
  var cirrusBitMask = 1 << 11; 
  var mask = qa.bitwiseAnd(cloudBitMask).eq(0) 
               .and(qa.bitwiseAnd(cirrusBitMask).eq(0)); 
  return image.updateMask(mask); 
} 

//在原影像中加入一个新的波段，命名为NDVI
var s2_ndvi = function(image) {
 return image.addBands(image.normalizedDifference(["B8", "B4"]).rename("NDVI"));
};

//选择某一年的NDVI时间序列数据集
var Year = '2020';
var DateTime = [Year+'-01-01', Year+'-01-31',Year+'-02-01', Year+'-02-28',Year+'-03-01',Year+'-03-31', 
    Year+'-04-01', Year+'-04-30',Year+'-05-01', Year+'-05-31',Year+'-06-01', Year+'-06-30',
    Year+'-07-01', Year+'-07-31',Year+'-08-01', Year+'-08-31',Year+'-09-01', Year+'-09-30',
    Year+'-10-01', Year+'-10-31',Year+'-11-01', Year+'-11-30',Year+'-12-01', Year+'-12-31',];
//print(DateTime);


//定义批量导出函数
function exportImage(imgCol,region,fileName) {
      Export.image.toDrive({
        image: imgCol,
        description: "NDVI",
        fileNamePrefix: "ndvi"+fileName,
        scale: 10,
        region:region,
        crs: "EPSG:4326",
        maxPixels: 1e13
      });
    }

//过滤筛选哨兵2影像中NDVI，并导出。
for(var i=0;i<DateTime.length;i+=2){
var s2_nocloud = s2_col.map(s2_rmcloud)
                       .filterBounds(roi)
                       .filterDate(DateTime[i], DateTime[i+1])
                       .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 12));
var ndvi = s2_nocloud.map(s2_ndvi).select("NDVI").reduce(ee.Reducer.mean());
var ndvi_clipped = ndvi.clipToCollection(roi);

exportImage(ndvi_clipped,roi,DateTime[i]);
}

var visParam = {min: 0, max: 1, palette: ['ffffff', '000000']};
Map.centerObject(roi,7);
Map.addLayer(roi,{color:'FFFF00'},"roi");
Map.addLayer(ndvi, visParam, "ndvi",false);
Map.addLayer(ndvi_clipped, visParam, "ndvi_clipped");

```
5. When all the export tasks in the run list are displayed, open the browser's console command-line window, copy and paste Teacher Yang's batch run code, press enter, and wait patiently.

```javascript
runTasks = function() {
    const evt = new MouseEvent('click', {bubbles: true, cancelable: true, ctrlKey: true})
    $$('.run-button' ,$$('ee-task-pane')[0].shadowRoot).forEach(function(e) {
        e.dispatchEvent(evt)
    })
}
runTasks()
```
As shown in the figure:
![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122234625.png)
Import into Google Drive.
![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122234649.png)

## Related software

- [Downloading a Sentinel-2 NDVI Time Series](/en/pages/396014/)
- [Implementing the ESA SNAP FUI Water-Colour Algorithm in GEE](/en/pages/554443/)
- [Downloading Landsat 8 Imagery on Remote Sensing Cloud Platforms (GEE and PIE-Engine)](/en/pages/4bf6ad/)
- [Spatiotemporal NDVI Change from Landsat 8 on PIE-Engine: A Wuhan Case Study](/en/pages/3c32e4/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
