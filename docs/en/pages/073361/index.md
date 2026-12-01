---
title: "Luojia-1 Nighttime Light Satellite"
date: 2021-11-26 00:15:16
---

# Luojia-1 Nighttime Light Satellite

## What this dataset is

This page covers **Luojia-1**, the world's first dedicated nighttime-light remote sensing satellite, developed by a Wuhan University team together with related institutions and launched on 2 June 2018 from the Jiuquan Satellite Launch Center aboard a Long March 2D rocket. Nighttime-light data — images of the Earth's lights taken at night — has unique value for studying GDP, human activity, urban development and light pollution. The page introduces Luojia-1's imaging capability, the steps to register with the Hubei high-resolution data centre and download its data, and how to convert the raw data into radiance values in QGIS.

## Resolution and specifications

- Spatial resolution: 130 m
- Swath width: 260 km
- The satellite weighs 20 kg; under ideal conditions it can map the whole globe's nighttime lights within 15 days

## What you can use it for

- Thematic products such as a GDP index, a carbon emission index and an urban housing vacancy index
- Dynamically monitoring macroeconomic conditions
- Urban development and light pollution research

## About this article

​		Nighttime light data has irreplaceable advantages in studying economic GDP, human activity, urban development, light pollution and so on. This article first introduces the domestic nighttime-light remote sensing satellite data — the "Luojia-1" satellite. The figure below is a national mosaic of Luojia-1 (01) nighttime-light remote sensing imagery.

![National mosaic of Luojia-1 (01) nighttime-light remote sensing imagery](http://pics.landcover100.com/pics///62640bd5d2066.png)

## 1. Introduction to the "Luojia-1" satellite

​		"Luojia-1" is the world's first dedicated nighttime-light remote sensing satellite, developed and built by a Wuhan University team together with related institutions. At 12:13 on 2 June 2018, at the Jiuquan Satellite Launch Center, Wuhan University's "Luojia-1" scientific experiment satellite 01 was carried by a Long March 2D rocket and accurately entered its intended orbit.

​		![Luojia-1 satellite image](http://pics.landcover100.com/pics///62640bf7b17bc.png)

The Luojia-1 satellite weighs 20 kg in total and carries a wide-field, high-sensitivity nighttime-light remote sensing camera with 130 m resolution and a 260 km swath. Under ideal conditions it can complete a global nighttime-light image within 15 days, providing thematic products such as China's and the world's GDP index, carbon emission index and urban housing vacancy rate index, dynamically monitoring the macroeconomic operation of China and the world, and providing an objective basis for government decision-making. At the same time, the satellite can also support research on key technologies such as new-generation navigation signal augmentation for China.

> The introduction to Luojia-1 comes from Baidu Baike and related introductions on the internet.

## 2. Downloading "Luojia-1" data

​		Luojia-1 satellite data does not provide a direct download address; users need to register with the Hubei High-Resolution Data Centre themselves before they can download the data. The official download address is: http://59.175.109.173:8888/app/login.html.

![Luojia-1 registration](http://pics.landcover100.com/pics///62640c18c0bac.png)

Because this system requires registration, just register directly if you do not have an account.

![Luojia-1 registration](http://pics.landcover100.com/pics///62640c2d7da56.png)

The data filtering interface after registering and logging in is as follows:

![Luojia-1 data filtering](http://pics.landcover100.com/pics///62640c44e4335.png)

Generally we only need to draw the specified area to filter out the data we need

![Luojia-1 data filtering](http://pics.landcover100.com/pics///62640c5f4614d.png)

Here we can preview the data or download it directly; the preview looks like this.

![](http://pics.landcover100.com/pics///62640c73a9580.png)

After downloading, the data is a compressed package; the extracted data looks like this:

![](http://pics.landcover100.com/pics///62640c8436b2e.png)

## 3. Processing "Luojia-1" data

For Luojia-1 data processing, we can follow the processing method given on the official website, as follows:

![Brightness conversion](http://pics.landcover100.com/pics///62640c94658fd.png)

By recalculating with the official formula we can obtain the radiance value after absolute radiometric correction. Here we use the `QGSI` software for processing; for batch processing, `python+GDAL` is recommended.

(1) Open the original data

![Luojia-1 opening the original data](http://pics.landcover100.com/pics///62640ca8eb3a4.png)

(2) Find the raster calculator

![Luojia-1 finding the raster calculator](http://pics.landcover100.com/pics///62640cbdd106a.png)

(3) Enter the calculation formula and the export path

![](http://pics.landcover100.com/pics///62640cd1baa8e.png)

(4) Calculation result

![Luojia-1 opening the image](http://pics.landcover100.com/pics///62640ce3a158f.png)

There is a problem with the calculated result: there are black no-data values around it. If you want to remove them perfectly, you can look at the xml file that comes with the data and find the extent information in it, as follows:

![](http://pics.landcover100.com/pics///62640d02229aa.png)

We can use this boundary information to clip the image above and obtain the final result.

## What comes next

This article introduced China's "Luojia-1" satellite data; later articles will introduce how to download and process foreign nighttime-light data.

## Author

![](http://pics.landcover100.com/pics///62640d12127fb.png)

Wuxing de Feng （无形的风， "the invisible wind") majored in mathematics at university, but after graduating entered the software R&D industry instead, and later moved into agricultural remote sensing and GIS. He has worked in software design and development for many years — from KJava to Java development, from Flash AS3 to JavaScript development, from C++ to Objective-C development, from Shell to Python development — and has been "beaten up" by all kinds of programming languages as the industry changed. He currently focuses on the R&D of the domestic PIE software, GEE development and teaching, and learning and development related to Python machine learning.

## Related datasets

- [The MODIS Sensor](/en/pages/fac59b/)
- [Landsat Satellite Series](/en/pages/be84fc/)
- [Himawari Satellites](/en/pages/357bd1/)
- [GK2A — South Korea's New-Generation Weather Satellite](/en/pages/5470fc/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): http://59.175.109.173:8888/app/login.html。 -->
