---
title: "Downloading a National Precipitation Map in GEE (GPM Data)"
date: 2022-02-04 15:36:18
---

# Downloading a National Precipitation Map in GEE (GPM Data)

## What this software is

This page is a Google Earth Engine (GEE) tutorial: using GPM data in GEE to download and make a national precipitation map of China. GPM (Global Precipitation Measurement) is an international satellite mission that provides global rain and snow observations every three hours; its Integrated Multi-satellitE Retrievals algorithm (IMERG) combines data from all the passive microwave instruments in the GPM constellation to provide rainfall estimates.

The GEE code given in the text loads the boundary of China (the ROI), selects the precipitationCal band of the NASA/GPM_L3/IMERG_V06 dataset from 1 July to 1 August 2021, takes the maximum, clips it to China's boundary and displays it with a colour palette, and finally exports it to Google Drive at scale 11132 in EPSG:4326.

## Coverage and time range

- Coverage: the whole of China (the ROI in the code)
- Time: 1 July to 1 August 2021, taking the maximum precipitation over the period

## What you can use it for

- Quickly making a national-scale precipitation distribution map in GEE
- Precipitation estimation and visualisation with GPM IMERG data
- Batch-exporting the precipitation raster to Google Drive

GPM: Global Precipitation Measurement (GPM) v6

Global Precipitation Measurement (GPM) is an international satellite mission that provides global rain and snow observations every three hours. The GPM Integrated Multi-satellitE Retrievals (IMERG) is a unified algorithm that combines data from all the passive microwave instruments in the GPM constellation to provide rainfall estimates.

The algorithm is designed to intercalibrate, merge and interpolate, on a global scale and at the fine time and spatial scales of the TRMM and GPM eras, all satellite microwave precipitation estimates together with microwave-calibrated infrared (IR) satellite estimates, precipitation gauge analyses and possibly other precipitation estimators. The system runs several times at each observation time, first giving a quick estimate and then successively better estimates as more data arrive. The final step uses monthly gauge data to create research-grade products. For more details about the algorithm, please refer to the [IMERG Technical Documentation](https://pmm.nasa.gov/sites/default/files/document_files/IMERG_doc.pdf).

GEE download code:

```js
//加载ROI
var roi = ee.FeatureCollection("users/yunxingluoyun/China");
var roi = roi.geometry();

var dataset = ee.ImageCollection('NASA/GPM_L3/IMERG_V06')
    .filterDate('2021-07-01', '2021-08-01');
print(dataset);
// 选择最大降水量.
var precipitation = dataset.select('precipitationCal').max().clip(roi);

//var mask = precipitation.gt(0.5);
var precipitation = precipitation//.updateMask(mask);

var palette = [
  '000096','0064ff', '00b4ff', '33db80', '9beb4a',
  'ffeb00', 'ffb300', 'ff6400', 'eb1e00', 'af0000'
];
var precipitationVis = {min: 0.0, max: 15.0, palette: palette};
Map.addLayer(precipitation, precipitationVis, 'Precipitation');
Map.centerObject(roi,7);

//导出
function exportImage(imgCol,region,fileName) {
      Export.image.toDrive({
        image: imgCol,
        description: "GPM",
        fileNamePrefix: "GPM"+fileName,
        folder:'GPM',
        scale: 11132,
        region:region,
        crs: "EPSG:4326",
        maxPixels: 1e13
 
      });
 
    }

exportImage(precipitation,roi,"20210701_20210801max");
```

Result:

![image-20220202230126378](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/image-20220202230126378.png)



## References:

[Zoom Earth | Real-Time Weather Satellite Imagery](https://zoom.earth/)

[GPM: Global Precipitation Measurement (GPM) v6 | Earth Engine Data Catalog | Google Developers (google.com)](https://developers.google.com/earth-engine/datasets/catalog/NASA_GPM_L3_IMERG_V06#bands)

[(3) Free download of meteorological data (super useful) - Zhihu (zhihu.com)](https://zhuanlan.zhihu.com/p/378693127)

## Related software

- [Zoom Earth: Real-Time Weather Satellite Imagery](/en/pages/80340e/)
- [Downloading a Sentinel-2 NDVI Time Series in GEE](/en/pages/bdaa35/)
- [Downloading Landsat 8 Imagery on Remote Sensing Cloud Platforms (GEE and PIE-Engine)](/en/pages/4bf6ad/)
- [China 1 km Monthly Precipitation Dataset (1960–2020)](/en/pages/8675b7/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
