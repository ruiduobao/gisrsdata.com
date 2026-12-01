---
title: "CRU TS Climate Data"
date: 2021-12-23 01:47:36
---

# CRU TS Climate Data

## What this dataset is

CRU TS is one of the most widely used climate datasets, produced by the UK National Centre for Atmospheric Science (NCAS). In plain terms, it organises global land-surface meteorological observations into month-by-month grids: every grid cell records that month's temperature, precipitation and other values, ready for climate analysis.

This page introduces the dataset, walks through downloading the 2020 precipitation data from the CRU TS website step by step, and finally uses ArcGIS to turn the 2011–2020 precipitation data into an annual precipitation map of Sichuan Province for 2020.

## Coverage and time range

- Coverage: global land surface
- Time range: 1901 to 2020, monthly data
- Versions: the official website offers all versions, and the dataset has now been updated to Version 4; this page demonstrates downloading the 2020 precipitation data

## Resolution and specifications

- Spatial resolution: 0.5°
- Variables: 10 datasets based on near-surface measurements — temperature (mean, minimum, maximum and diurnal temperature range), precipitation (total amount, rain days), humidity (e.g. vapour pressure), frost days, cloud cover and potential evapotranspiration
- The download example on this page is the nc dataset containing global precipitation data for 2011–2020

## What you can use it for

- Long time-series climate analysis: monthly changes in temperature, precipitation and other variables since 1901
- Regional precipitation mapping: for example, the 2020 annual precipitation map of Sichuan Province made on this page
- Studying the spatial distribution of humidity, frost days, cloud cover, potential evapotranspiration and other variables

## Introduction to the data

CRU TS is one of the most widely used climate datasets, produced by the UK National Centre for Atmospheric Science (NCAS). CRU TS provides monthly data at 0.5° resolution covering the land surface worldwide from 1901 to 2020. The dataset has 10 datasets based on near-surface measurements: temperature (mean, minimum, maximum and diurnal temperature range), precipitation (total amount, rain days), humidity (such as vapour pressure), frost days, cloud cover and potential evapotranspiration.

![](http://pics.landcover100.com/pics//image/20211221211829.png)

If you are interested in how this dataset was made, you can read the paper, DOI：https://doi.org/10.1038/s41597-020-0453-3，发表在Nature's Scientific Data上 (published in Nature's Scientific Data).

## Downloading the data

The data provided on the CRU TS official website includes all versions, and the dataset has now been updated to Version 4. Here we only show how to **download the 2020** precipitation data.

Go to the CRU TS official website（https://crudata.uea.ac.uk/cru/data/hrg/），并点击**local copy** (go to the website and click **local copy**)

![](http://pics.landcover100.com/pics//image/20211221212933.png)

Click Main gridded data to download the data:

![](http://pics.landcover100.com/pics//image/20211221213244.png)

Click pre to download the precipitation data:

![](http://pics.landcover100.com/pics//image/20211221213443.png)

The table below explains what each word on this web page means. If you need to download temperature, cloud cover, frost days and so on, find the corresponding data to download

![](http://pics.landcover100.com/pics//image/20211221214249.png)

After clicking pre, we select the latest nc dataset, which contains global precipitation data for 2011–2020:

![](http://pics.landcover100.com/pics//image/20211221214507.png)

Click download and wait patiently, as the speed is rather slow. The data download is now complete:

![](http://pics.landcover100.com/pics//image/20211221214837.png)

## Using the data

Through the data download, we obtained the global precipitation data for 2011–2020, at a resolution of 0.5°.

Using the precipitation data as an example, we use ArcGIS to make a map of the annual precipitation of Sichuan Province in 2020.

The specific steps are below

**1. Load the image, clip the image, project**

Open the precipitation data with the nc file opening tool built into ArcGIS

![](http://pics.landcover100.com/pics//image/20211221221324.png)

![](http://pics.landcover100.com/pics//image/20211221221517.png)

Load Sichuan Province together with the precipitation data

![](http://pics.landcover100.com/pics//image/20211221221610.png)

Use the clip tool to clip the data within the data frame around Sichuan Province. Because interpolation will be carried out in later steps, **clip a range around Sichuan Province**; you can use the **Export Data** function in the data export tool:

![](http://pics.landcover100.com/pics//image/20211221222320.png)

![](http://pics.landcover100.com/pics//image/20211221222251.png)

Load the exported data into ArcGIS:

![](http://pics.landcover100.com/pics//image/20211221222419.png)

At this point the precipitation data has no projection; add a projection

![](http://pics.landcover100.com/pics//image/20211221222911.png)

Calculated from the central meridian of Sichuan Province, change the projection of the database to WGS_1984_UTM_Zone_48N:

![](http://pics.landcover100.com/pics//image/20211221223303.png)

You can see the display effect after the projection conversion

![](http://pics.landcover100.com/pics//image/20211221223407.png)

Use the raster export tool to give the precipitation data a projection

![](http://pics.landcover100.com/pics//image/20211221223521.png)

Now when we open the raster data, it has an image raster size.

![](http://pics.landcover100.com/pics//image/20211221224330.png)

**2. Obtain the 2020 mean precipitation**

This dataset includes precipitation data for 2011–2020, 10 years in total, with 120 bands. The band sequence for 2020 is 109–120:

![](http://pics.landcover100.com/pics//image/20211221225126.png)

![](http://pics.landcover100.com/pics//image/20211221225408.png)

Load these bands into ArcGIS and use the cell statistics tool to obtain the annual precipitation at each raster point:

![](http://pics.landcover100.com/pics//image/20211221230129.png)

Obtain the annual precipitation based on each raster cell:

![](http://pics.landcover100.com/pics//image/20211221230337.png)



**3. Make grid points from the raster**

This data is precipitation based on a raster. If we want higher-resolution data, we can use interpolation. Before interpolating, use the raster-to-point tool to obtain the pixel points:

![](http://pics.landcover100.com/pics//image/20211221230515.png)

Because interpolation looks at the values of surrounding points, the range of raster data I selected here was actually too small; when you use it, try to extend the raster data outward by several more grid points

![](http://pics.landcover100.com/pics//image/20211221231034.png)

**4. Interpolate the grid points**

Choose the raster resolution as needed; here it is set to 90 m resolution

![](http://pics.landcover100.com/pics//image/20211221230804.png)

The higher the resolution, the slower the speed; please wait patiently

![](http://pics.landcover100.com/pics//image/20211221230919.png)

At this point I have obtained the annual precipitation distribution map of Sichuan Province for 2020

![](http://pics.landcover100.com/pics//image/20211221231249.png)

**5. Map making**

Make the map from your own data as required:

![](http://pics.landcover100.com/pics//image/20211221234653.png)
I only made a video of the map-making process; you can click to watch it:
<iframe height=600 width=98% src="//player.bilibili.com/player.html?aid=507539300&bvid=BV1cu411S7wW&cid=466548676&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>  

## Related datasets

- [NCDC Climate Data](/en/pages/c7c88c/)
- [CHELSA Climate Data](/en/pages/1849d6/)
- [World Climate Data](/en/pages/51e1aa/)
- [China 1 km Monthly Precipitation Dataset (1960–2020)](/en/pages/8675b7/)

## Author

![](http://pics.landcover100.com/pics//image/20211128044430.png)
