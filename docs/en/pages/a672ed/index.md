---
title: "The AVHRR Sensor (NOAA)"
date: 2022-02-02 17:52:28
---

# The AVHRR Sensor (NOAA)

## What this dataset is

This page covers the **AVHRR sensor** (Advanced Very High Resolution Radiometer) carried on the NOAA series of meteorological satellites. AVHRR has been observing the Earth continuously since the launch of TIROS-N in 1979, giving it a very long archive. The page gives a chronology of NOAA-11 to NOAA-18, a table of AVHRR's six bands with wavelengths and uses, and a walkthrough of downloading the data from USGS EarthExplorer.

## Resolution and specifications

- Nadir resolution: 1.1 km (written as 1.09 km in the band table)
- Scan angle ±55.4°, sensing a strip about 2800 km wide on the ground

## What you can use it for

- Daytime imagery, vegetation and snow/ice monitoring, climate research
- Land/water boundary detection, crop yield estimation and land-use surveys
- Sea and land surface temperature, soil moisture, forest fire and volcanic activity monitoring (per the band-use table on the original page)

## Overview

AVHRR, the Advanced Very High Resolution Radiometer, is a sensor carried on the NOAA series of meteorological satellites. Since the launch of the TIROS-N satellite in 1979, the AVHRR sensors of the NOAA satellite series have continuously carried out Earth observation missions.

![](http://pics.landcover100.com/pics//image/202202021758633.png)

The AVHRR sensor has a scan angle of ±55.4°, equivalent to sensing a strip of ground 2800 km wide; two orbits can cover most of China's territory, and three orbits can completely cover all of it. The nadir resolution of AVHRR is 1.1 km. Because the scan angle is large, the edges of the image are greatly distorted; in practice the most useful part is within ±15° (at 15° the ground resolution is 1.5 km), and the imaging cycle of this range is 6 days.

## NOAA satellite chronology

| Satellite        | Launch time       | Start of formal operation   | Orbit altitude | Orbit inclination | Orbital period  |
| ----------- | -------------- | -------------- | -------- | -------- | --------- |
| NOAA-11 | 24 September 1988  | 8 November 1988  | 841 km  | 98.9°   | 101.8 min |
| NOAA-12 | 14 May 1991  | 17 September 1991  | 804 km  | 98.6°   | 101.1 min |
| NOAA-14 | 30 December 1994 | 10 April 1995  | 845 km  | 99.1°   | 101.9 min |
| NOAA-15 | 13 May 1998  | 15 December 1998 | 808 km  | 98.6°   | 101.2 min |
| NOAA-16 | 12 September 2000  | 20 March 2001  | 850 km  | 98.9°   | 102.1 min |
| NOAA-17 | 24 June 2002  | 15 October 2002 | 811 km  | 98.7°   | 101.2 min |
| NOAA-18 | 11 May 2005  | 26 June 2005  | 854 km  | 99.0°   | 102 min   |

## Band introduction

| Band number | Resolution (nadir) | Wavelength (um)      | Main uses                                          |
| ------ | -------------- | ------------- | ------------------------------------------------- |
| 1      | 1.09 km        | 0.58 - 0.68   | Daytime imagery, vegetation, snow and ice, climate                        |
| 2      | 1.09 km        | 0.725 - 1.00  | Daytime imagery, vegetation, water/land boundaries, crop yield estimation, land-use surveys |
| 3A     | 1.09 km        | 1.58 - 1.64   | Daytime imagery, soil moisture, cloud/snow discrimination, drought monitoring, cloud phase distinction  |
| 3B     | 1.09 km        | 3.55 - 3.93   | High-temperature points on the surface, nighttime cloud imagery, forest fires, volcanic activity        |
| 4      | 1.09 km        | 10.30 - 11.30 | Day and night imagery, sea and land surface temperature, soil moisture                |
| 5      | 1.09 km        | 11.50 - 12.50 | Day and night imagery, sea and land surface temperature, soil moisture                |

## How to download

There are mainly three websites to download from:

- [USUS EarthExplorer](https://earthexplorer.usgs.gov/)
- [USGS Global Visualization Viewer(GloVis)](https://glovis.usgs.gov/)
- [Geospatial Data Cloud](http://www.gscloud.cn/)

This document introduces the method of downloading data from USGS:

Open the USUS EarthExplorer website: [https://earthexplorer.usgs.gov](https://earthexplorer.usgs.gov/); you need to register or log in at the top right

![EarthExplorer.png](http://pics.landcover100.com/pics/20222218/628516724353d.png)

Click "Search Criteria" in the left tab bar and select a suitable image extent and time; you can choose the extent by searching for a place or entering coordinates

![Select.png](http://pics.landcover100.com/pics/20222218/6285168c96460.png)

After the image time and extent are set, click "DataSet" to enter the dataset selection menu; in the data list that appears, select "Landsat" and tick the datasets you want to download

![DataSet.png](http://pics.landcover100.com/pics/20222218/6285169855e03.png)

After the dataset is chosen, click "Result" to view the search results; if you want to filter the imagery further by cloud cover and so on, click "Additional Criteria" to set the filter conditions

![Result.png](http://pics.landcover100.com/pics/20222218/628516a45462d.png)

The search results are shown in the figure; click the yellow symbol under each image to add the image to your order; if you are not satisfied with the results, click the tab bar at the upper left to go back and modify the search conditions

![SearchResult.png](http://pics.landcover100.com/pics/20222218/628516ac91797.png)

Then click "View Item Basket"–>"Proceed To Checkout"–>"Submit Order" to complete the submission and download

## Data processing

ENVI software can open the data directly for processing.

## Use cases

None yet — you are welcome to [help improve this document](https://github.com/ruiduobao/gisrsdata.com)

## License and citation

This page is excerpted from the website below, following that website's declared non-commercial use terms:

RS Free Data Source. https://rs-freedatasource.readthedocs.io/

## Related datasets

- [The MODIS Sensor](/en/pages/fac59b/)
- [The ASTER Sensor (Terra)](/en/pages/da7fa1/)
- [Himawari Satellites](/en/pages/357bd1/)
- [GK2A — South Korea's New-Generation Weather Satellite](/en/pages/5470fc/)
