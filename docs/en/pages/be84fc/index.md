---
title: "Landsat Satellite Series"
date: 2022-02-02 17:59:18
---

# Landsat Satellite Series

## What this dataset is

This page covers the US **Landsat satellite series**. The Landsat programme is the longest-running Earth observation programme: the first satellite was launched on 23 July 1972, and the latest, Landsat 9, on 27 September 2021. The page compiles a chronology of Landsat 1–9, a parameter summary table, band tables for the MSS, TM, ETM+, OLI and TIRS sensors, common band combinations, and a complete walkthrough of downloading data from USGS EarthExplorer.

## Coverage and time range

- Coverage: global, with a 185 km swath
- Time span: 1972 to present; each of Landsat 8 and 9 has a 16-day coverage cycle, and the two together give an 8-day temporal resolution

## Resolution and specifications

- MSS sensor: 60 m; TM / ETM+ / OLI multispectral bands: 30 m, panchromatic band 15 m
- Thermal infrared: 120 m for TM, 60 m for ETM+, 100 m for TIRS

## What you can use it for

- Land-cover and land-use change monitoring (a continuous archive of nearly 50 years)
- Long time-series analysis of vegetation, water bodies and urban expansion
- Natural colour, false colour, agriculture and vegetation-analysis composites using the band combination table on this page

## Overview

The Landsat programme is the longest-running Earth observation programme. On 23 July 1972 the Earth Resources Technology Satellite was launched; this satellite was later renamed Landsat. The newest Landsat is Landsat 9, launched on 27 September 2021.

## Satellite chronology

![](http://pics.landcover100.com/pics//image/202202021809255.png)

| Satellite | Related information |
| ----------- | ------------------------------------------------------------ |
| Landsat 1 | Launched 23 July 1972; operations ended 6 January 1978. |
| Landsat 2 | Launched 22 January 1975; ended 22 January 1981. |
| Landsat 3 | Launched 5 March 1978; ended 31 March 1983. |
| Landsat 4 | Launched 16 July 1982, ended in 1993. |
| Landsat 5 | Launched 1 March 1984; a failure occurred in November 2011. Image acquisition has stopped. |
| Landsat 6 | Launched 5 October 1993; failed to reach orbit. |
| Landsat 7 | Launched 15 April 1999, but the scan line corrector is defective; retired on 6 April 2022. |
| Landsat 8 | Launched 11 February 2013. |
| Landsat 9 | Launched 27 September 2021. |

Landsat 1 was launched on 23 July 1972, carrying two sensors, RBV and MSS, with green, red and two near-infrared bands. It operated until January 1978, five years beyond its design life.

Landsat 2 was launched on 22 January 1975. During its time in orbit it collected 240,000 scenes in total.

Landsat 3 was launched on 5 March 1978 and served for 5 years, collecting 140,000 scenes in total. Landsat 3 added a thermal infrared band, but it failed shortly after launch.

Landsat 4 was launched on 16 July 1982 and collected 217,650 scenes in total. The Landsat 4 satellite has 7 bands — blue, green, red, two near-infrared, mid-infrared and thermal infrared — and its ground resolution improved to 30 m, with the thermal infrared band at 120 m resolution.

Landsat 5 was launched on 1 March 1984 with a design life of 3 years, but it kept working for nearly 29 years, making it the longest-lived Earth observation satellite in the world.

Landsat 6 failed to launch.

Landsat 7 was launched on 15 April 1999, but in May 2003 the scan line corrector (SLC) of Landsat 7 suffered a mechanical failure, causing data gaps in stripes in the satellite's imagery; it retired on 6 April 2022.

 Landsat 8 was launched on 11 February 2013. It carries the OLI and TIRS sensors and can achieve global coverage once every 16 days.

 Landsat 9 was launched on 27 September 2021. Compared with Landsat 8, its radiometric resolution is improved, and its thermal infrared band performs better than that of Landsat 8.

## Parameter summary table

| Satellite | Landsat1   | Landsat2                           | Landsat3    | Landsat4                 | Landsat5                             | Landsat6 | Landsat7         | Landsat8  | Landsat9  |
| -------------- | ---------- | ---------------------------------- | ----------- | ------------------------ | ------------------------------------ | -------- | ---------------- | --------- | --------- |
| Launch time       | 1972.7.23  | 1975.1.12                          | 1978.3.5    | 1982.7.16                | 1984.3                               | 1993.1   | 1999.4.15        | 2013.2.11 | 2021.9.27 |
| Satellite altitude       | 920km      | 920km                              | 920km       | 705km                    | 705km                                | Launch failure | 705km            | 705km     | 705km     |
| Semi-major axis         | 7285.438km | 7285.989 km                        | 7285.776 km | 7285.465 km              | 7285.438 km                          |          | 7285.438km       |           |           |
| Inclination           | 103.143    | 103.155                            | 103.115     | 98.9                     | 98.2                                 |          | 98.2             | 98.2      |           |
| Equator crossing time | 8:50am     | 9:03am                             | 6:31am      | 9:45am                   | 9:30am                               |          | 10:00am          | 10:00am   |           |
| Coverage cycle       | 18 days       | 18 days                               | 18 days        | 16 days                     | 16 days                                 |          | 16 days             | 16 days      | 16 days      |
| Swath width       | 185km      | 185km                              | 185km                    | 185km                    | 185km                                |          | 185km            | 185km     |           |
| Number of bands         | 4          | 4                                  | 4           | 7                        | 7                                    |          | 8                | 9         | 9         |
| Onboard sensors     | MSS        | MSS                                | MSS         | MSS, TM                  | MSS, TM                              |          | ETM+             | OLI, TIRS |           |
| Operational status       | Retired 1978   | Failed in 1976, repaired in 1980, retired 1982 | Retired 1983  | TM sensor failed in 1983, retired | Served nearly 29 years beyond design life, stopped acquiring data in 2011 |          | Failure in May 2003 | In service  |           |

## Band introduction

- ### MSS sensor

| Landsat-1～3 | Landsat-4～5 | Wavelength range / μm | Resolution / m |
| ------------ | ------------ | ----------- | --------- |
| MSS-4        | MSS-1        | 0.5～0.6    | 60 m      |
| MSS-5        | MSS-2        | 0.6～0.7    | 60 m      |
| MSS-6        | MSS-3        | 0.7～0.8    | 60 m      |
| MSS-7        | MSS-4        | 0.8～1.1    | 60 m      |

- ### TM sensor

| Band | Wavelength range (μm) | Resolution / m |
| ---- | ------------ | --------- |
| 1    | 0.45～0.52   | 30 m      |
| 2    | 0.52～0.60   | 30 m      |
| 3    | 0.63～0.69   | 30 m      |
| 4    | 0.76～0.90   | 30 m      |
| 5    | 1.55～1.75   | 30 m      |
| 6    | 10.40～12.50 | 120 m     |
| 7    | 2.08～2.35   | 30 m      |

- ### ETM+ sensor

| Band | Wavelength range (μm) | Resolution (m) |
| ---- | ------------ | --------- |
| 1    | 0.450～0.515 | 30 m      |
| 2    | 0.525～0.605 | 30 m      |
| 3    | 0.630～0.690 | 30 m      |
| 4    | 0.775～0.900 | 30 m      |
| 5    | 1.550～1.750 | 30 m      |
| 6    | 10.40～12.50 | 60 m      |
| 7    | 2.090～2.350 | 30 m      |
| 8    | 0.520～0.900 | 15 m      |

- ### OLI sensor

| Band number | Type         | landsat8 (μm) | landsat9 (μm) | Resolution (m) |
| ------ | ------------ | ------------ | ------------ | --------- |
| Band1  | Blue band     | 0.433–0.453  | 0.43-0.45    | 30        |
| Band2  | Blue-green band     | 0.450–0.515  | 0.45-0.51    | 30        |
| Band3  | Green band       | 0.525–0.600  | 0.53-0.59    | 30        |
| Band4  | Red band       | 0.630–0.680  | 0.64-0.67    | 30        |
| Band5  | Near infrared       | 0.845–0.885  | 0.85-0.88    | 30        |
| Band6  | Shortwave infrared     | 1.560–1.660  | 1.57-1.65    | 30        |
| Band7  | Shortwave infrared     | 2.100–2.300  | 2.11- 2.29   | 30        |
| Band8  | Panchromatic (micrometre)     | 0.500–0.680  | 2.11- 2.29   | 15        |
| Band9  | Shortwave infrared band | 1.360–1.390  | 1.36-1.38    | 30        |

Both Landsat 8 and Landsat 9 have a temporal resolution of 16 days, but Landsat 8 and Landsat 9 can be analysed jointly, so the combined Landsat 8/9 imagery has a temporal resolution of **8 days**.

- ### TIRS

| Landsat 8 band number | Central wavelength (μm) | Wavelength range (μm) | Resolution (m) |
| -------------- | ------------ | ------------ | --------- |
| Band10         | 10.9         | 10.6-11.2    | 100       |
| Band11         | 12.0         | 11.5-12.5    | 100       |

## Common application fields

- Common Landsat 8/9 band combinations

| Use                                         | Band combination |
| -------------------------------------------- | -------- |
| Natural Color                      | 4 3 2    |
| False Color (urban)                 | 7 6 4    |
| Color Infrared (vegetation)      | 5 4 3    |
| Agriculture                          | 6 5 2    |
| Atmospheric Penetration          | 7 6 5    |
| Healthy Vegetation          | 5 6 2    |
| Land/Water                      | 5 6 4    |
| Natural With Atmospheric Removal | 7 5 3    |
| Shortwave Infrared               | 7 5 4    |
| Vegetation Analysis              | 6 5 4    |

## How to download

There are mainly five websites to download from:

- [USUS EarthExplorer](https://earthexplorer.usgs.gov/)
- [USGS Global Visualization Viewer(GloVis)](https://glovis.usgs.gov/)
- [Geospatial Data Cloud](http://www.gscloud.cn/)
- [Google earth engine](https://code.earthengine.google.com/)
- [PIE Engine](https://engine.piesat.cn/)

This document introduces the method of downloading data from USGS:

1. Open the USUS EarthExplorer website: [https://earthexplorer.usgs.gov](https://earthexplorer.usgs.gov/); you need to register or log in at the top right

![EarthExplorer.png](http://pics.landcover100.com/pics/20222218/628516724353d.png)

Click "Search Criteria" in the left tab bar and select a suitable image extent and time; you can choose the extent by searching for a place or entering coordinates

![Select.png](http://pics.landcover100.com/pics/20222218/6285168c96460.png)

After the image time and extent are set, click "DataSet" to enter the dataset selection menu; in the data list that appears, select "Landsat" and tick the datasets you want to download

![DataSet.png](http://pics.landcover100.com/pics/20222218/62851702ca8c1.png)

After the dataset is chosen, click "Result" to view the search results; if you want to filter the imagery further by cloud cover and so on, click "Additional Criteria" to set the filter conditions

![Result.png](http://pics.landcover100.com/pics/20222218/6285170ac053a.png)

The search results are shown in the figure. Under each image, click the "**shopping cart**" symbol to add the image to your order, or click the download button under each image to download directly; if you are not satisfied with the results, click the tab bar at the upper left to go back and modify the search conditions

![SearchResult.png](http://pics.landcover100.com/pics/20222218/628517139909d.png)

Then click **"View Item Basket"–>"Proceed To Checkout"–>"Submit Order"** to complete the submission

![ViewItemBasket.png](http://pics.landcover100.com/pics/20222218/628516b31a227.png)

After the order is submitted, wait for the data to be processed (this may take a few days) and watch your registered email. USGS usually attaches the download link in the third email; the link expires, so download in time. (If you do not want to wait too long, you can go to the [Geospatial Data Cloud](http://www.gscloud.cn/) and download directly according to the path and row numbers found in the search.)

## Data processing

ENVI software can open the data directly for processing.

## Use cases

None yet — you are welcome to [help improve this document](https://github.com/ruiduobao/gisrsdata.com)

## References

[Wikipedia — Landsat programme](https://zh.wikipedia.org/zh-cn/陸地衛星計畫)

## License and citation

This page is excerpted from the website below, following that website's declared non-commercial use terms:

RS Free Data Source. https://rs-freedatasource.readthedocs.io/

## Related datasets

- [Gaofen (GF) Satellite Series](/en/pages/cd60ab/)
- [Sentinel Satellite Series](/en/pages/235345/)
- [SPOT Satellites](/en/pages/f56fb8/)
- [The MODIS Sensor](/en/pages/fac59b/)
