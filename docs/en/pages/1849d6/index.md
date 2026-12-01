---
title: "CHELSA Climate Data"
date: 2022-06-08 18:19:38
---

# CHELSA Climate Data

## What this dataset is

CHELSA (Climatologies at high resolution for the earth's land surface areas) is a high-resolution climatology dataset for the earth's land surface areas, developed and maintained by the Swiss Federal Institute for Forest, Snow and Landscape Research (WSL) — a global downscaled climate dataset. Downscaling, in plain terms, means refining coarser climate data onto finer grids.

This page compares CHELSA with WorldClim and ERA5-LAND, introduces how to download it (single downloads or batch downloads with WGET), its file naming rules, the differences between version 1 and version 2, and attaches the list of published data, whose table gives each variable's unit, scale and offset.

## Coverage and time range

- Coverage: global
- Time range: the data layers range from the Last Glacial Maximum to the present, plus several future scenarios
- As noted by the original page's author after browsing: most of the monthly data runs from 1981–2019; climate data such as growing degree days above 0 °C are multi-year means for 1981–2010 rather than a time series

## Resolution and specifications

- Spatial resolution: 30 arc-seconds, about 1 km
- File naming format: CHELSA_[short_name]_[timeperiod]_[Version].tif
- All variables are stored as integers, with the given offset and scale embedded in the GeoTIFF files (see the data table in the main text)

## What you can use it for

- Spatial analysis that needs global climate data at 1 km high resolution
- Research related to plant growth: special variables such as gdd10 (growing degree days above 10 °C)
- Looking up the variable you need by its short_name in the data table in the main text, and checking its unit, scale and offset before use
- Downloading files one by one manually, or in batches with WGET or MOTRIX

CHELSA (Climatologies at high resolution for the earth's land surface areas) is a high-resolution climatology dataset for the earth's land surface areas, at a resolution of 30 arc-seconds, about 1 km. It is a global downscaled climate dataset developed and maintained by the Swiss Federal Institute for Forest, Snow and Landscape Research (WSL).

![](http://pics.landcover100.com/pics/20222208/62a077ee9c178.png)Website homepage

It contains many data layers whose time range runs from the Last Glacial Maximum to the present, as well as several future scenarios.

## Comparison with WorldClim and ERA5-LAND

### Advantages

- High resolution, global 1 km
- It includes some special data related to plant growth, for example the gdd10 data is growing degree days above 10 °C; this is the first time I have seen this kind of growing-degree-day data as a raster

### Disadvantages

- Compared with WordClim and ERA5-LAND data, this dataset's time series is somewhat shorter. I took a rough look at the monthly data: most of it runs from 1981–2019, and it does not update as fast as ERA5-LAND.
- Climate data such as growing degree days above 0 degrees is a multi-year mean for 1981–2010 rather than a time series, so it can only reflect spatial distribution trends.

![](http://pics.landcover100.com/pics/20222208/62a0781f35af7.png)

annual data, climatologies are the means for the corresponding years, daily means day by day, monthly means month by month

## Data download

- Download entry URL: https://chelsa-climate.org/downloads/

The download entry for the data is provided here. There are currently two versions of the data, version 2.1 and version 1.2, and both versions have data documentation. **To download data, click the small button on the left**; **to view the technical documentation of the corresponding version, click the long button on the right**.

![](http://pics.landcover100.com/pics/20222208/62a0782c60452.png)Data download entry

### Download methods

CHELSA data can be downloaded one file at a time, or in batches with WGET.

- Two download methods:

- - Select the data you need on the left and download it manually one by one
  - Select data in bulk on the left and get the WGET download links on the right

![](http://pics.landcover100.com/pics/20222208/62a0783867024.png)Data download interface

- Using WGET: [wget批量下载遥感影像](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247486727&idx=1&sn=5511c8087f637c77aaf1ce5ab682a046&scene=21#wechat_redirect)

However, I looked at the WGET links it gives, and unlike NOAA's, these are direct data download addresses

![](http://pics.landcover100.com/pics/20222208/62a078465d4c2.png)WGET download links

In this case you can actually download without WGET. MOTRIX works too — a graphical interface, more suitable for ordinary users than writing WGET code. Copy the link above, open MOTIRX, and download.

![](http://pics.landcover100.com/pics/20222208/62a0785456899.png)Just paste the WGET link above into MOTRIX

## Data introduction

### Data naming

CHELSA data follows this naming convention:

```
CHELSA_[short_name]_[timeperiod]_[Version].tif
```

- short_name distinguishes the file type
- timeperiod is the time
- Version is the version

![](http://pics.landcover100.com/pics/20222208/62a0786c6567d.png)

Names of several downloaded test datasets

### Differences between the version 1 and version 2 data

- The forcing data changed from ERA-Interim to ERA5;
- Version 2 uses temperature lapse rates at the 950 and 850 hPa pressure levels based on ERA5 reanalysis atmospheric temperatures, instead of estimating a temperature lapse rate for the whole atmosphere.
- Version 2 uses an improved bias correction for precipitation around the dateline. Precipitation was also bias-corrected for systematic measurement errors using (Beck et al. 2020).
- All variables are stored as integers, with the given offset and scale embedded in the GeoTIFF files

### Data already published

Below is the list of data already published; you can find the data you need at the download address by its shot_name.

**Note:**

- unit, scale and offset

- - Software of GDAL version 2.3 and above can read the offset and scale information automatically; for example, what QGIS displays is the real result
  - ArcGIS cannot recognise them; for the data below that has a scale and offset, you must multiply by the scale and add the offset to get the real value.

![](http://pics.landcover100.com/pics/20222208/62a0787f2af17.png)QGIS displays the real values, after scale conversion and offset

![](http://pics.landcover100.com/pics/20222208/62a0789339177.png)The results displayed in ArcGIS have not undergone scale conversion and offset, and need to be converted by yourself to get the real values

| **shortname** | **longname**                                                 | **unit**       | **scale** | **offset** | **explanation**                                              |
| ------------- | ------------------------------------------------------------ | -------------- | --------- | ---------- | ------------------------------------------------------------ |
| bio1          | mean annual air temperature                                  | °C             | 0.1       | -273.15    | mean annual daily mean air temperatures averaged over 1 year |
| bio2          | mean diurnal air temperature range                           | °C             | 0.1       | 0          | mean diurnal range of temperatures averaged over 1 year      |
| bio3          | isothermality                                                | °C             | 0.1       | 0          | ratio of diurnal variation to annual variation in temperatures |
| bio4          | temperature seasonality                                      | °C             | 0.1       | 0          | standard deviation of the monthly mean temperatures          |
| bio5          | mean daily maximum air temperature of the warmest month      | °C             | 0.1       | -273.15    | The highest temperature of any monthly daily mean maximum temperature |
| bio6          | mean daily minimum air temperature of the coldest month      | °C             | 0.1       | -273.15    | The lowest temperature of any monthly daily mean maximum temperature |
| bio7          | annual range of air temperature                              | °C             | 0.1       | 0          | The difference between the Maximum Temperature of Warmest month and the Minimum Temperature of Coldest month |
| bio8          | mean daily mean air temperatures of the wettest quarter      | °C             | 0.1       | -273.15    | The wettest quarter of the year is determined (to the nearest month) |
| bio9          | mean daily mean air temperatures of the driest quarter       | °C             | 0.1       | -273.15    | The driest quarter of the year is determined (to the nearest month) |
| bio10         | mean daily mean air temperatures of the warmest quarter      | °C             | 0.1       | -273.15    | The warmest quarter of the year is determined (to the nearest month) |
| bio11         | mean daily mean air temperatures of the coldest quarter      | °C             | 0.1       | -273.15    | The coldest quarter of the year is determined (to the nearest month) |
| bio12         | annual precipitation amount                                  | kg m-2         | 0.1       | 0          | Accumulated precipitation amount over 1 year                 |
| bio13         | precipitation amount of the wettest month                    | kg m-2         | 0.1       | 0          | The precipitation of the wettest month.                      |
| bio14         | precipitation amount of the driest month                     | kg m-2         | 0.1       | 0          | The precipitation of the driest month.                       |
| bio15         | precipitation seasonality                                    | kg m-2         | 0.1       | 0          | The Coefficient of Variation is the standard deviation of the monthly precipitation estimates expressed as a percentage of the mean of those estimates (i.e. the annual mean) |
| bio16         | mean monthly precipitation amount of the wettest quarter     | kg m-2         | 0.1       | 0          | The wettest quarter of the year is determined (to the nearest month) |
| bio17         | mean monthly precipitation amount of the driest quarter      | kg m-2         | 0.1       | 0          | The driest quarter of the year is determined (to the nearest month) |
| bio18         | mean monthly precipitation amount of the warmest quarter     | kg m-2         | 0.1       | 0          | The warmest quarter of the year is determined (to the nearest month) |
| bio19         | mean monthly precipitation amount of the coldest quarter     | kg m-2         | 0.1       | 0          | The coldest quarter of the year is determined (to the nearest month) |
| gdgfgd0       | First growing degree day above 0°C                           | julian day     | –         | –          | First day of the year above 0°C                              |
| gdgfgd5       | First growing degree day above 5°C                           | julian day     | –         | –          | First day of the year above 5°C                              |
| gdgfgd10      | First growing degree day above 10°C                          | julian day     | –         | –          | First day of the year above 10°C                             |
| fcf           | Frost change frequency                                       | count          | –         | –          | Number of events in which tmin or tmax go above, or below 0°C |
| gdd0          | Growing degree days heat sum above 0°C                       | °C             | 0.1       | 0          | heat sum of all days above the 0°C temperature accumulated over 1 year. |
| gdd5          | Growing degree days heat sum above 5°C                       | °C             | 0.1       | 0          | heat sum of all days above the 5°C temperature accumulated over 1 year. |
| gdd10         | Growing degree days heat sum above 10°C                      | °C             | 0.1       | 0          | heat sum of all days above the 10°C temperature accumulated over 1 year. |
| gddlgd0       | Last growing degree day above 0°C                            | julian day     | –         | –          | Last day of the year above 0°C                               |
| gddlgd5       | Last growing degree day above 5°C                            | julian day     | –         | –          | Last day of the year above 5°C                               |
| gddlgd10      | Last growing degree day above 10°C                           | julian day     | –         | –          | Last day of the year above 10°C                              |
| gsl           | growing season length TREELIM                                | number of days | –         | –          | Length of the growing season                                 |
| gsp           | Accumulated precipiation amount on growing season days TREELIM | kg m-2         | 0.1       | 0          | precipitation sum accumulated on all days during the growing season based on TREELIM (https://doi.org/10.1007/s00035-014-0124-0) |
| gst           | Mean temperature of the growing season TREELIM               | °C             | 0.1       | -273.15    | Mean temperature of all growing season days based on TREELIM (https://doi.org/10.1007/s00035-014-0124-0) |
| lgd           | last day of the growing season TREELIM                       | julian day     | –         | –          | Last day of the growing season according to TREELIM (https://doi.org/10.1007/s00035-014-0124-0) |
| fgd           | first day of the growing season TREELIM                      | julian day     | –         | –          | first day of the growing season according to TREELIM (https://doi.org/10.1007/s00035-014-0124-0) |
| ngd0          | Number of growing degree days                                | number of days | –         | –          | Number of days at which tas > 0°C                            |
| ngd5          | Number of growing degree days                                | number of days | –         | –          | Number of days at which tas > 5°C                            |
| ngd10         | Number of growing degree days                                | number of days | –         | –          | Number of days at which tas > 10°C                           |
| kg0           | Köppen-Geiger climate classification                         | category       | –         | –          | Köppen Geiger Koeppen, W., Geiger, R. (1936): Handbuch der Klimatologie. Gebrüder Borntraeger, Berlin. Wikimedia. |
| kg1           | Köppen-Geiger climate classification                         | category       | –         | –          | Köppen Geiger without As/Aw differentiation Koeppen, W., Geiger, R. (1936): Handbuch der Klimatologie. Gebrüder Borntraeger, Berlin. Wikimedia. |
| kg2           | Köppen-Geiger climate classification                         | category       | –         | –          | Köppen Geiger after Peel et al. 2007 Peel, M. C., Finlayson, B. L., McMahon, T. A. (2007): Updated world map of the Koeppen-Geiger climate classification. Hydrology and earth system sciences discussions, 4(2), 439-473. Free Access. |
| kg3           | Köppen-Geiger climate classification                         | category       | –         | –          | Wissmann 1939 Wissmann, H. (1939): Die Klima-und Vegetationsgebiete Eurasiens: Begleitworte zu einer Karte der Klimagebiete Eurasiens. Z. Ges. Erdk. Berlin, p.81-92. |
| kg4           | Köppen-Geiger climate classification                         | category       | –         | –          | Thornthwaite 1931 Thornthwaite, C. W. (1931): The climates of North America: according to a new classification. Geographical review, 21(4), 633-655. JSTOR. |
| kg5           | Köppen-Geiger climate classification                         | category       | –         | –          | Troll-Pfaffen Troll, C. & Paffen, K.H. (1964): Karte der Jahreszeitenklimate der Erde. Erdkunde 18, p5-28 Free Access. |
| scd           | Snow cover days                                              | count          | –         | –          | Number of days with snowcover calculated using the snowpack model implementation in from TREELIM (https://doi.org/10.1007/s00035-014-0124-0) |
| swe           | Snow water equivalent                                        | kg m-2         | 0.1       | 0          | Amount of luquid water if snow is melted                     |
| npp           | Net primary productivity                                     | g C m−2 yr−1   | 0.1       | 0          | Calculated based on the ‘Miami model’, Lieth, H., 1972. “Modelling the primary productivity of the earth. Nature and resources”, UNESCO, VIII, 2:5-10. |
| pr            | precipitation amount                                         | kg m-2         | 0.1       | 0          | “Amount” means mass per unit area. “Precipitation” in the earth’s atmosphere means precipitation of water in all phases. |
| tasmax        | mean daily maximum 2m air temperature                        | °C             | 0.1       | -273.15    | daily maximum air temperatures at 2 metres from hourly ERA5 data |
| tas           | mean daily air temperature                                   | °C             | 0.1       | -273.15    | daily mean air temperatures at 2 metres from hourly ERA5 data |
| tasmin        | mean daily minimum air temperature                           | °C             | 0.1       | -273.15    | daily minimum air temperatures at 2 metres from hourly ERA5 data |

## References

1. https://chelsa-climate.org/
2. https://envicloud.wsl.ch/#/?prefix=chelsa%2Fchelsa_V2%2FGLOBAL%2F
3. [How to quickly download web resources](https://mp.weixin.qq.com/s?__biz=MzI4OTU3NTY1OA==&mid=2247488208&idx=1&sn=5808715dcb6ecd8b72cd1848163b66e3&scene=21#wechat_redirect)

## Related datasets

- [CRU TS Climate Data](/en/pages/7e385e/)
- [World Climate Data](/en/pages/51e1aa/)
- [Global Köppen Climate Type Spatial Distribution Dataset (1901–2000)](/en/pages/a02512/)
- [China 1 km Monthly Precipitation Dataset (1960–2020)](/en/pages/8675b7/)

## Author

![](https://pics.landcover100.com/pics/image/202201281759734.png)
