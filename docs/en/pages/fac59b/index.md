---
title: "The MODIS Sensor"
date: 2022-02-02 18:11:57
---

# The MODIS Sensor

## What this dataset is

This page covers the **MODIS sensor** (Moderate Resolution Imaging Spectroradiometer), carried on the Terra and Aqua satellites. Working together, the two satellites can observe the whole Earth's surface every 1–2 days, in 36 bands in total. The page introduces MODIS product levels, a table of all 36 bands with wavelengths, resolutions and main applications, and a walkthrough of downloading data from NASA's LAADS website.

## Resolution and specifications

- Bands 1–2: 250 m; bands 3–7: 500 m; bands 8–36: 1000 m
- Spectral range: 0.4–14.4 µm across 36 bands
- Terra passes in the morning and Aqua in the afternoon, giving at least 2 daytime and 2 nighttime updates per day

## What you can use it for

- Land surface conditions, vegetation and chlorophyll, and land-cover change monitoring
- Cloud boundaries and properties, ocean colour and phytoplankton observation
- Retrieving atmospheric water vapour, aerosols, surface and cloud-top temperature, ozone and more
- Emergency monitoring such as forest and grassland fires (the use case on the original page is MODIS fire-spot identification)

## Overview

MODIS is one of the main sensors carried on the Terra and Aqua satellites. Working together, the two satellites can repeatedly observe the whole Earth's surface every 1–2 days, obtaining observation data in 36 bands.

![](http://pics.landcover100.com/pics//image/202202021815338.png)

By processing level, MODIS data products can be divided into the following 5 types:

- Level 0 products: also called raw data;
- Level 1 products: L1A data, already assigned calibration parameters;
- Level 2 products: data after calibration and geolocation; the products of this system are in the international standard EOS-HDF format. They contain data of all bands and are a widely used class of data;
- Level 3 products: based on the 1B data, the edge distortion produced by the imaging process of the sensor (the bowtie effect) is corrected to produce L3 products;
- Level 4 products: using the parameters provided by the parameter files, the images are geometrically and radiometrically corrected so that every point of the image has precise geocoding, reflectance and radiance. When MODIS images of the L4 products are matched across different times, the error is less than 1 pixel. This level of product is an indispensable basis for application-level products;
- Level 5 and above products: L5 products developed according to various application models.

## Band introduction

The main features of MODIS data are:

1. Free worldwide;
2. A wide spectral range, with 36 bands in total, covering 0.4 um–14.4 um;
3. A short revisit cycle: both TERRA and AQUA are sun-synchronous polar-orbit satellites; TERRA passes in the local morning and AQUA in the local afternoon. The MODIS data of TERRA and AQUA complement each other in update frequency; together with the nighttime passes, at least 2 daytime and 2 nighttime data updates per day can be obtained for receiving MODIS data. Such a data update frequency has great practical value for real-time Earth observation and emergency handling (for example, forest and grassland fire monitoring and disaster relief).

| Band number | Main application          | Resolution (m) | Band range (μm)  | Signal-to-noise ratio |
| ------ | ----------------- | --------- | ------------- | ------ |
| 1      | Vegetation chlorophyll absorption    | 250       | 0.620-0.670   | 128    |
| 2      | Cloud and vegetation cover change  | 250       | 0.841-0.876   | 201    |
| 3      | Soil–vegetation difference     | 500       | 0.459-0.479   | 243    |
| 4      | Green vegetation          | 500       | 0.545-0.565   | 228    |
| 5      | Leaf/canopy difference     | 500       | 1.230-0-1.250 | 74     |
| 6      | Snow/cloud difference         | 500       | 1.628-1.652   | 275    |
| 7      | Land and cloud properties    | 500       | 2.105-2.155   | 110    |
| 8      | Chlorophyll            | 1000      | 0.405-0.420   | 880    |
| 9      | Chlorophyll            | 1000      | 0.438-0.448   | 838    |
| 10     | Chlorophyll            | 1000      | 0.483-0.493   | 802    |
| 11     | Chlorophyll            | 1000      | 0.526-0.536   | 754    |
| 12     | Sediment            | 1000      | 0.546-0.556   | 750    |
| 13     | Sediment, atmosphere    | 1000      | 0.662-0.672   | 910    |
| 14     | Chlorophyll fluorescence        | 1000      | 0.673-0.683   | 1087   |
| 15     | Aerosol properties        | 1000      | 0.743-0.753   | 586    |
| 16     | Aerosol/atmosphere properties | 1000      | 0.862-0.877   | 516    |
| 17     | Cloud/atmosphere properties     | 1000      | 0.890-0.920   | 167    |
| 18     | Cloud/atmosphere properties     | 1000      | 0.931-0.941   | 57     |
| 19     | Cloud/atmosphere properties     | 1000      | 0.915-0.965   | 250    |
| 20     | Ocean surface temperature          | 1000      | 3.660-3.840   | 0.05   |
| 21     | Forest fires/volcanoes     | 1000      | 3.929-3.989   | 2      |
| 22     | Cloud/surface temperature       | 1000      | 3.929-3.989   | 0.07   |
| 23     | Cloud/surface temperature       | 1000      | 4.020-4.080   | 0.07   |
| 24     | Tropospheric temperature/cloud fragments   | 1000      | 4.433-4.498   | 0.25   |
| 25     | Tropospheric temperature/cloud fragments   | 1000      | 4.482-4.549   | 0.25   |
| 26     | Infrared cloud detection        | 1000      | 1.360-1.390   | 150    |
| 27     | Mid-troposphere humidity    | 1000      | 6.535-6.895   | 0.25   |
| 28     | Mid-troposphere humidity    | 1000      | 7.175-7.475   | 0.25   |
| 29     | Surface temperature          | 1000      | 8.400-8.700   | 0.05   |
| 30     | Total ozone          | 1000      | 9.580-9.880   | 0.25   |
| 31     | Cloud/surface temperature       | 1000      | 10.780-11.280 | 0.05   |
| 32     | Cloud height and surface temperature    | 1000      | 11.770-12.270 | 0.05   |
| 33     | Cloud height and cloud fragments        | 1000      | 13.185-13.485 | 0.25   |
| 34     | Cloud height and cloud fragments        | 1000      | 13.485-13.785 | 0.25   |
| 35     | Cloud height and cloud fragments        | 1000      | 13.785-14.085 | 0.25   |
| 36     | Cloud height and cloud fragments        | 1000      | 14.085-14.385 | 0.35   |

## Common application fields

MODIS multi-band data can simultaneously provide information reflecting land surface conditions, cloud boundaries, cloud properties, ocean colour, phytoplankton, biogeography, chemistry, atmospheric water vapour, aerosols, surface temperature, cloud-top temperature, atmospheric temperature, ozone and cloud-top height. For the uses of each band, see [Band introduction](https://rs-freedatasource.readthedocs.io/zh_CN/latest/MODIS.html#id2)

## How to download

This document introduces the method of downloading data from [NASA](https://ladsweb.modaps.eosdis.nasa.gov/):

1. Open the LAADS website: https://ladsweb.modaps.eosdis.nasa.gov/

![1.png](http://pics.landcover100.com/pics/20222218/6285172c18778.png)

1. Enter **"Data DISCOVERY/Find Data"**

![2.png](http://pics.landcover100.com/pics/20222218/6285173a039b6.png)

1. In Product/Select a Sensor, you can select the sensor you need to download, for example: **Aqua/MYD021KM**

![3.png](http://pics.landcover100.com/pics/20222218/6285173fbcbc2.png)

1. Click "TIME" in the top bar and add the time range for filtering

![4.png](http://pics.landcover100.com/pics/20222218/62851745b1463.png)

1. Next select "LOCATION"; on the right there are several methods to choose the extent

![5.png](http://pics.landcover100.com/pics/20222218/628517510eccf.png)  
1. Click "FILES" to see the list of data found; click "Download" to download directly

![6.png](http://pics.landcover100.com/pics/20222218/6285174b2b54e.png)

## Data processing

In ENVI, use **"File/open external file/Generic Formats/HDF"** to open the external file format.

## Use cases

[`Using MODIS data for fire-spot identification.pdf`](https://rs-freedatasource.readthedocs.io/zh_CN/latest/_downloads/使用MODIS数据进行火点识别.pdf)

You are welcome to help [improve this document](https://github.com/ruiduobao/gisrsdata.com).

## License and citation

This page is excerpted from the website below, following that website's declared non-commercial use terms:

RS Free Data Source. https://rs-freedatasource.readthedocs.io/

## Related datasets

- [The ASTER Sensor (Terra)](/en/pages/da7fa1/)
- [The AVHRR Sensor (NOAA)](/en/pages/a672ed/)
- [Landsat Satellite Series](/en/pages/be84fc/)
- [Sentinel-5P and TROPOMI Data](/en/pages/b6b03f/)
