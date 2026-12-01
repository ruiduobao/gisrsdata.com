---
title: "NCDC Climate Data"
date: 2022-06-08 18:11:48
---

# NCDC Climate Data

## What this dataset is

This page presents a dataset of Chinese surface meteorological data, sourced from NCDC (the National Climatic Data Center), which belongs to NOAA (the National Oceanic and Atmospheric Administration).

The data comes from NCDC's public FTP server and is packaged by station and by year. This page gives the dataset's basic information, a data overview, sample displays and how to obtain it.

## Coverage and time range

- Coverage: China (surface meteorological stations)
- Displayed time range: 1942–2021
- The "How to obtain the data" section below also notes that meteorological data from 1901 to 2022 can be downloaded from NCDC's public FTP server

## Resolution and specifications

- Time precision: mostly data every 3 hours, with a small number of stations providing hourly data
- Number of stations: more than 400 in recent years
- Meteorological elements: air temperature, air pressure, dew point, wind speed and direction, cloud cover, rainfall
- Data format: Excel; the data itself is in ISD-Lite format (a simplified ISD format) with fixed-width columns

## What you can use it for

- Looking up and analysing time series of air temperature, air pressure, dew point, wind speed and direction, cloud cover, rainfall and other elements station by station
- Parsing the fixed-width ISD-Lite data with a program, or using it as a space-separated CSV
- Viewing a station's meteorological data for a whole year with Excel's text-to-columns feature

The data on this page is a download of Chinese surface meteorological data since 1942. The data source is NCDC (the National Climatic Data Center), which belongs to NOAA (the National Oceanic and Atmospheric Administration).

The data comes from NCDC's public FTP server ftp://ftp.ncdc.noaa.gov/pub/data/noaa/isd-lite/.

## **Basic information**

Chinese name: China Meteorological Dataset

Displayed time range: 1942–2021

Data precision: mostly data every 3 hours, with a small number of stations providing hourly data

Number of stations: more than 400 in recent years

Meteorological elements: air temperature, air pressure, dew point, wind speed and direction, cloud cover, rainfall

Data format: Excel

## **Data overview**

The meteorological data is packaged by year from 1942—2021, with file names such as "china_isd_lite_****.zip". After unzipping, you get each station's meteorological data for the whole year. A file name looks like "508440-99999-2013", where the first field "508440" is the station ID and the third field "2013" is the year.

The data format is ISD-Lite, a simplified ISD (Integrated Surface Data) format. Each column has a fixed width, so it is easy to parse programmatically; it can also be used directly as a "space-separated CSV", or viewed using Excel's text-to-columns feature. The meaning and format of each column are explained in detail in isd-lite-format.txt. The times are GMT time.

## **Data display**

![](http://pics.landcover100.com/pics/20222208/62a076b48f7f3.png)

![](http://pics.landcover100.com/pics/20222208/62a076c5dd11b.png)

![](http://pics.landcover100.com/pics/20222208/62a076d51e053.png)

## **How to obtain the data**

**Log in to the official website to download the global data:**

From NCDC's public FTP server: ftp://ftp.ncdc.noaa.gov/pub/data/noaa/isd-lite/. You can download meteorological data from 1901 to 2022.

![](http://pics.landcover100.com/pics/20222208/62a076e9d245d.png)

![](http://pics.landcover100.com/pics/20222208/62a076f7ab33d.png)

Or copy it yourself in a folder on your computer.

![](http://pics.landcover100.com/pics/20222208/62a0771737490.png)

![](http://pics.landcover100.com/pics/20222208/62a0772a0eed0.png)

## Related datasets

- [CRU TS Climate Data](/en/pages/7e385e/)
- [CHELSA Climate Data](/en/pages/1849d6/)
- [Downloading Weather Data for a City (xls, csv)](/en/pages/cc8341/)
- [World Climate Data](/en/pages/51e1aa/)
