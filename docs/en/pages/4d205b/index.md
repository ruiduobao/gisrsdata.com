---
title: "Air Pollutant Gases (CO2, CO, O3, NO, SO4, etc.)"
date: 2022-01-04 23:50:18
---

# Air Pollutant Gases (CO2, CO, O3, NO, SO4, etc.)

## What this dataset is

The main gases that affect air quality include sulfur dioxide, carbon monoxide, nitrogen dioxide, inhalable particles and ozone. This page explains how to download satellite product data for these air pollutant gases through the **Giovanni** platform. Giovanni is an Earth science visualisation tool run by NASA (the U.S. National Aeronautics and Space Administration): with simple operations you can run statistics on data from NASA satellites, display them and download them.

The platform supports more than air pollutant gases. For the atmosphere it offers aerosol index, air pressure, carbon dioxide, carbon monoxide, nitrogen dioxide, inhalable particles, ozone, atmospheric moisture, sulfur dioxide and more; it also offers soil temperature and soil moisture, plus vegetation indices, phytoplankton amount, wind speed, cloud amount, surface runoff, heat flux, transpiration and more. Using ozone as the example, this page walks through the whole process: logging in, selecting data, mapping online, downloading TIFF imagery, and viewing and clipping the result in ArcGIS.

## Coverage and time range

- Example area: China
- Example period: January–November 2021 (ozone data)
- The global coverage of the platform's data is not stated on the original page

## Resolution and specifications

- The ozone data used in this page's example has an original resolution of 0.5 x 0.625 degrees, each grid cell being roughly 60 kilometres across
- Data is downloaded locally as TIFF imagery; the original page stresses that the resolution is low, so this data is only suitable for large study areas

## What you can use it for

- Online statistics and mapping: summarise and map data for a chosen period and area as time-averaged maps, time-series animations and other plot types
- Download TIFF imagery and view the distribution of a gas in ArcGIS
- Clip the data to obtain a distribution map for your study area (such as the ozone distribution over China)
- Use re-interpolation to shrink the grid pixels and improve how the map looks (note: this does not improve the real resolution)

The main gases affecting air quality are: sulfur dioxide, carbon monoxide, nitrogen dioxide, inhalable particles and ozone, among others. We can download satellite product data for air pollutant gases through the **Giovanni** platform.

![](http://pics.landcover100.com/pics//image/20211231021152.png)

## About the Giovanni platform

Giovanni is an Earth science visualisation tool under NASA. Through simple operations, you can run statistics on data from NASA's satellites, and **display and download** them.

![](http://pics.landcover100.com/pics//image/20211231020633.png)

The supported data include, but are not limited to:

Atmosphere: aerosol index, air pressure, carbon dioxide, carbon monoxide, nitrogen dioxide, inhalable particles, ozone, atmospheric moisture, sulfur dioxide, etc.

Soil: soil temperature, soil moisture, etc.

Others: vegetation index, phytoplankton amount, wind speed, cloud amount, surface runoff, heat flux, transpiration, etc.

## Downloading data

Data download address: https://giovanni.gsfc.nasa.gov，首先打开网页，会出现一个弹窗，点击login登录： (first open the web page; a pop-up will appear — click login to log in:)

![](http://pics.landcover100.com/pics//image/20211231021557.png)

You will then reach a login page; enter your NASA account here.

![](http://pics.landcover100.com/pics//image/20211231021557.png)

![](http://pics.landcover100.com/pics//image/20211231022025.png)

If you do not have a NASA account, you need to register one. If that is too much trouble, you can use the public account I created: (shared account password redacted — please register your own account)

![](http://pics.landcover100.com/pics//image/20211231022341.png)

After logging in you reach the data selection and download interface. There are four places to make selections:

![](http://pics.landcover100.com/pics//image/20211231022915.png)

The first is the **data plotting method**: this is about **which method** is used to summarise and plot the data over your study time range. The options include time-averaged maps, time-series animations and so on. Choose according to your needs; the usual choice is the time-averaged map:

![](http://pics.landcover100.com/pics//image/20211231023153.png)

Choose the time according to your needs; we want to summarise data for the recent months of 2021 over the study area. The study area is selected by drawing on the map:

![](http://pics.landcover100.com/pics//image/20211231023410.png)

The last is the choice of dataset. You can pick a specific dataset by data category, sensor platform, spatial resolution and so on. For example, if I want to use ozone data, I can select it through the search bar or the resource panel on the left:

![](http://pics.landcover100.com/pics//image/20220104221705.png)

Tick the data you want to select it, then click Plot data in the lower-left corner of the window to run the statistics and plotting:

![](http://pics.landcover100.com/pics//image/20220104233118.png)

Wait for the statistics to run; when they finish, the map is plotted on the web page:

![](http://pics.landcover100.com/pics//image/20220104221756.png)

Once the data has loaded, you can make maps online, with several plotting methods to choose from:

![](http://pics.landcover100.com/pics//image/20220104221606.png)

If you need to process the data locally, click download to download the TIFF imagery:

![](http://pics.landcover100.com/pics//image/20220104221838.png)

## Data processing

The data is now downloaded; load it into ArcGIS to view it:

![](http://pics.landcover100.com/pics//image/20220104222458.png)

This gives the distribution map of ozone over China for January–November 2021. The original resolution is 0.5 x 0.625 degrees, each grid cell roughly 60 kilometres across. Given this low resolution, the premise for using this data is a large study area:

![](http://pics.landcover100.com/pics//image/20220104222606.png)

After downloading, if you need to clip the data, use ENVI. If you clip in ArcGIS, you must first save the data as a separate raster, otherwise the clipping will fail:

![](http://pics.landcover100.com/pics//image/20211231030543.png)

After clipping, you get the ozone distribution map within China:

![](http://pics.landcover100.com/pics//image/20220104223630.png)

We can also use **re-interpolation** to reduce the size of the grid pixels (refer to the use of the CRU TS climate data). But note that this does **not improve the real resolution**; it only improves the display:

## Download and preprocessing video

Considering the limitations of text, I made a video on downloading and using air pollution data:

## Final words

NASA's Giovanni platform provides a great deal of gas-related data, and allows online statistics, mapping and downloading.

Limited by the author's level, no further introduction will be given here.

Readers can **try it** online.

## References

https://giovanni.gsfc.nasa.gov/

https://giovanni.gsfc.nasa.gov/giovanni/doc/UsersManualworkingdocument.docx.html#h.765ut7soz9is

## Related datasets

- [Sentinel-5P OFFL L3 Carbon Monoxide (CO)](/en/pages/0bd864c8/)
- [Sentinel-5P NRTI L3 Formaldehyde (HCHO)](/en/pages/0f0df0f8/)
- [TEMPO gridded NO2 tropospheric and stratospheric columns V04](/en/pages/0407e6fe/)
- [MethaneSAT L3 Concentration Public Preview V1.0.0](/en/pages/10eeb031/)
