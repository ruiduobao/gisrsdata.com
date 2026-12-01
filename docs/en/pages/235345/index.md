---
title: "Sentinel Satellite Series"
date: 2021-12-17 06:46:30
---

# Sentinel Satellite Series

## What this dataset is

This page covers the **Sentinel satellite series** of the EU's Copernicus Programme, the European Union's Earth observation programme. The Sentinels are the core space missions of the programme, dividing the work of observing the Earth among radar, optical, atmosphere and ocean missions. After a launch chronology, the page introduces Sentinel-1 (radar), Sentinel-2 (high-resolution optical), Sentinel-3 (ocean and land), Sentinel-4, Sentinel-5, Sentinel-5P (atmosphere) and Sentinel-6 (ocean topography) one by one — their sensors, product types and how to download the data — and closes with ESA's official processing toolboxes. Sentinel data is free to obtain.

## Coverage and time range

- Coverage: global
- Time span: from the launch of Sentinel-1A in 2014, with the missions entering service one after another

## Resolution and specifications

- Sentinel-1: C-band synthetic aperture radar with four acquisition modes, from 5 m × 5 m (Stripmap) to 20 m × 40 m (Extra-Wide swath)
- Sentinel-2: 13 bands, 290 km swath, spatial resolutions of 10 m / 20 m / 60 m
- Sentinel-5P: TROPOMI images a 2600 km swath, covers the globe daily, at 7 km × 3.5 km resolution

## What you can use it for

- Land cover, agriculture and vegetation monitoring (Sentinel-2 band combinations and vegetation / moisture indices)
- Radar interferometry and surface deformation, sea ice and maritime monitoring (Sentinel-1 SLC / GRD products)
- Sea surface temperature, ocean colour and topography (Sentinel-3 and Sentinel-6)
- Air pollution and trace-gas monitoring (Sentinel-5P products for NO2, O3, SO2, CH4, CO and more)

## Introduction

The Sentinel satellite series is part of the Copernicus Programme, the European Union's Earth observation programme. To understand the Sentinel satellites, we first need to understand the Copernicus Programme.

### The Copernicus Programme

For decades, European countries did a great deal of research and development in Earth observation, but with duplication and a lack of service continuity. In 1998, Europe established the Global Monitoring for Environment and Security (GMES) to coordinate the Earth observation systems of the various countries. In 2012, after the EU became directly involved in financing and development, the system was later renamed **Copernicus**. For the specifics of the Copernicus Programme, please watch this video:

<iframe height=600 width=98% src="//player.bilibili.com/player.html?aid=337413429&bvid=BV13R4y1W7i1&cid=462494893&page=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"> </iframe>  

The Copernicus Programme consists of three parts:

The space part (the **Sentinel series** space missions and other space agency missions);

The measurement part (land-based and airborne data collection networks providing ocean, continental surface and atmosphere information);

The data management and global sharing part;

### Sentinel satellite chronology

| Satellite name      | Launch time (year-month-day)    | End time              | Satellite positioning                                  |
| ----------- | ------------------- | --------------------- | ----------------------------------------- |
| Sentinel-1A | 2014.4.3            | Operating, expected life 7 years   | Radar                                      |
| Sentinel-1B | 2016.4.25           | Operating, expected life 7 years   | Radar                                      |
| Sentinel-2A | 2015.6.23           | Operating, expected life 7 years   | High-resolution optical                              |
| Sentinel-2B | 2017.3.7            | Operating, expected life 7 years   | High-resolution optical                              |
| Sentinel-3A | 2016.2.16           | Operating, expected life 7 years   | Contains 7 types of sensors including radar, optical imaging spectrometer and positioning |
| Sentinel-3B | 2018.4.25           | Operating, expected life 7 years   | Contains 7 types of sensors including radar, optical imaging spectrometer and positioning |
| Sentinel-4  | Expected to launch in 2023      | Expected life 8.5 years         | Meteorological                                      |
| Sentinel-5P | 2017.10.13          | Operating, expected life 7 years   | Air pollution observation                              |
| Sentinel-5  | Expected to launch in 2021–2022 | Expected life 7.5 years         | Atmosphere monitoring                                  |
| Sentinel-6A | 2020.11.21          | Operating, expected life 5.5 years | Global ocean topography observation                          |
| Sentinel-6B | Expected to launch in December 2025  | Expected life 5.5 years         | Global ocean topography observation                          |
| Sentinel-7  | No schedule yet        | None yet                  | Anthropogenic carbon dioxide emission monitoring                      |
| Sentinel-8  | No schedule yet        | None yet                  | High spatio-temporal land surface temperature monitoring                        |
| Sentinel-9  | No schedule yet        | None yet                  | Polar ice and snow topography altimeter                        |
| Sentinel-10 | No schedule yet        | None yet                  | Environmental hyperspectral imaging                            |
| Sentinel-11 | No schedule yet        | None yet                  | Polar imaging microwave radiometer                        |
| Sentinel-12 | No schedule yet        | None yet                  | European radar observation system — L-band SAR                 |

## Sentinel-1

### Introduction

The Sentinel-1 mission consists of a constellation of two polar-orbiting satellites, Sentinel-1A and Sentinel-1B, operating day and night and performing C-band synthetic aperture radar imaging. Level-0, Level-1 and Level-2 data products are available to users.

![](http://pics.landcover100.com/pics//image/539dbcffaf225c42d0a6ba5eb06e99e.png)

### Sensor

SENTINEL-1 carries a C-SAR sensor operating at a centre frequency of 5.405 GHz. It includes a right-looking active phased-array antenna supporting fast elevation and azimuth scanning. The C-SAR sensor operates in dual polarisation (HH + HV, VV + VH) through one transmit chain (switchable to H or V) and two parallel receive chains for the H and V polarisations. Dual-polarisation data can be used for land cover classification and sea ice applications.

![](http://pics.landcover100.com/pics//image/20211217053343.png)

Sentinel-1 has four acquisition modes:

- Stripmap (SM)
- Interferometric Wide swath (IW)
- Extra-Wide swath (EW)
- Wave mode (WV).

#### **Stripmap (SM) mode**:

![](http://pics.landcover100.com/pics//image/20211217054305.png)

 This mode has a narrow swath width of 80 km and provides imagery at 5 m x 5 m resolution. By changing the beam incidence angle and the elevation beam width, Sentinel-1 users can choose one of six imaging strips.

#### **Interferometric Wide swath (IW) mode**:

 This mode is Sentinel-1's default acquisition mode over land, with a narrow swath width of 250 km, providing imagery at 5 m x 20 m resolution.

![](http://pics.landcover100.com/pics//image/20211217054102.png)

In this mode, Sentinel-1 uses TOPSAR technology. In addition to steering the beam in range as in SCANSAR, the beam can also be steered electronically from back to front in the azimuth direction of each burst, avoiding scalloping and producing higher-quality images. The sufficient overlap of the Doppler spectrum (in the azimuth domain) and the wavenumber spectrum (in the elevation domain) ensures interferometry.

#### **Extra-Wide swath (EW) mode**:

This mode is mainly used for operational services over seas and polar regions, meeting the requirements of wide coverage and short revisit time.

![](http://pics.landcover100.com/pics//image/20211217054722.png)

The EW mode works in a similar way to the IW mode, using TOPSAR technology with five sub-swaths instead of three, resulting in a lower resolution (20 m x 40 m). Like the IW mode, the EW mode can also be used for interferometry.

#### **Wave (WV) mode**

The WV mode of SENTINEL-1 is combined with global ocean wave models to determine the direction, wavelength and height of waves on the ocean.

![](http://pics.landcover100.com/pics//image/20211217055257.png)

The wave mode consists of strip images of 20 km x 20 km, acquired alternately at two different incidence angles of the sensor. A wave image is acquired every 100 km, and images at the same incidence angle are 200 km apart.

### Product introduction

At present, ESA's official website provides 4 kinds of product data for download: the raw data RAW, SLC, GRD and OCN.

![](http://pics.landcover100.com/pics//image/20211217063516.png)

The processing steps involved in generating the Level-1 data products include preprocessing, Doppler centroid estimation, single-look complex focusing, generating SLC products, generating GRD products, image post-processing and mode-specific processing for assembling multiple sub-swaths. The specific generation process is shown below:

![](http://pics.landcover100.com/pics//image/20211217063408.png)

Level-1 data can be processed into single look complex (SLC) and/or ground range detected (GRD) products.

SLC products keep the phase information and are processed at the natural pixel spacing.

GRD products contain the detected amplitude and are multi-looked to reduce the influence of speckle.

OCN is a Level-2 product launched for the Wave Mode.

### Data download

As far as I know at present, there are four methods to download:

- ESA official website (https://scihub.copernicus.eu/)  
- Geospatial Data Cloud (http://www.gscloud.cn/)
- Google Earth Engine (https://code.earthengine.google.com/)
- PIE Engine (https://engine.piesat.cn/engine/home)

![](http://pics.landcover100.com/pics//image/20211217061344.png)

I recommend that you use the **Geospatial Data Cloud** for downloading, mainly for two reasons: the data is updated in time, and the download **speed is fast** in China.

The Geospatial Data Cloud is relatively simple to operate and will not be introduced here. Here is the download tutorial for the official website:

Enter the ESA official website (https://scihub.copernicus.eu/):

![](http://pics.landcover100.com/pics//image/20211217061614.png)

Click to enter Open Hub; if you have an account, log in directly; if not, click Sign up:

![](http://pics.landcover100.com/pics//image/20211217061707.png)

Fill in your personal information as required and click Register when finished:

![](http://pics.landcover100.com/pics//image/20211217061954.png)

A window will then pop up; you need to go to your email to activate the account — enter your email and follow the activation link:

![](http://pics.landcover100.com/pics//image/20211217062023.png)

After the account is activated, log in to the main page and tick the imagery of the area to be downloaded with the left mouse button:

![](http://pics.landcover100.com/pics//image/20211217064352.png)

Click the data bar to filter the data:

![](http://pics.landcover100.com/pics//image/20211217062319.png)

In the data filter bar, select the time (there are two times, sensing period and ingestion period — my personal understanding is the sampling time and the archiving time; I found no related information, and generally selecting sensing period is fine), the polarisation mode, the satellite, the product type and so on:

![](http://pics.landcover100.com/pics//image/20211217064444.png)

Click the search button and the corresponding imagery will pop up; click to download it:

![](http://pics.landcover100.com/pics//image/20211217064530.png)

## Sentinel-2

The Sentinel-2 mission consists of two polar-orbiting satellites, Sentinel-2A (launched on 23 June 2015) and Sentinel-2B (launched on 7 March 2017), distributed on the same sun-synchronous orbit, 180° out of phase with each other, with a swath of 290 km.

![](http://pics.landcover100.com/pics//image/20211217022257.png)

### Band introduction

Each Sentinel-2 satellite carries a multispectral instrument (MSI) with 13 bands in total in the visible, near-infrared and shortwave infrared spectral ranges.

|           Band            | Central wavelength (µm) | Spatial resolution (m) |
| :-----------------------: | :-----------: | :------------: |
|    Band 1 — Coastal aerosol     |     0.443     |       60       |
|        Band 2 – Blue         |     0.490     |       10       |
|        Band 3 – Green         |     0.560     |       10       |
|        Band 4 – Red         |     0.665     |       10       |
|     Band 5 – Vegetation red edge      |     0.705     |       20       |
|      Band 6 — Vegetation red edge      |     0.740     |       20       |
|      Band 7 — Vegetation red edge      |     0.783     |       20       |
|      Band 8 – Near infrared       |     0.842     |       10       |
|     Band 8A — Vegetation red edge      |     0.865     |       20       |
|      Band 9 – Water vapour       |     0.945     |       60       |
|    Band 10 — Cirrus     |     1.3735     |       60       |
|    Band 11 — Shortwave infrared     |     1.610     |       20       |
|    Band 12 — Shortwave infrared     |     2.190     |       20       |

![Sentinel-2 band spectral response function](http://pics.landcover100.com/pics/20222220/62b034296b23f.jpg)

### Band combinations

We use band combinations to better interpret the features in an image; the purpose is to rearrange the available bands in a creative way.

By using band combinations, we can extract specific information from an image. For example, certain band combinations can highlight geological, agricultural or vegetation features in an image. If you want to see Sentinel band combinations yourself, you can look at Sentinel Playground, which can display more band combination situations.

#### **Natural colour (B4, B3, B2)**

![](http://pics.landcover100.com/pics/20222224/62b5358059496.png)

The natural colour band combination presents in the three ways of red (B4), green (B3) and blue (B2); its purpose is to display the image in the way our eyes see the world. As we can see, healthy vegetation is green, cities are usually shown in white and grey, and water is dark blue, although this depends on how clean it is.

The natural colour band combination uses the red (B4), green (B3) and blue (B2) bands. Its purpose is to display the image in the way our eyes see the world. As we can see, healthy vegetation is green and cities are usually shown in white and grey. Water is dark blue, although this depends on how clean it is.

#### **Colour infrared (B8, B4, B3)**

![](http://pics.landcover100.com/pics/20222224/62b535a7b0929.png)

The colour infrared band combination is designed to emphasise healthy and unhealthy vegetation. It usually uses the near-infrared (B8) band, especially its particular strength in reflecting chlorophyll. That is why, in colour infrared images, denser vegetation is red and urban areas are white.

#### **Shortwave infrared (B12, B8A, B4)**

![](http://pics.landcover100.com/pics/20222224/62b535e2885b4.png)

The shortwave infrared band combination uses the three bands SWIR (B12), NIR (B8A) and red (B4). This composite shows vegetation in various shades of green. In general, darker green indicates denser vegetation, and brown indicates bare soil and built-up areas.

#### **Agriculture (B11, B8, B2)**

![](http://pics.landcover100.com/pics/20222224/62b5364b76ce9.png)

The agriculture band combination uses the three bands SWIR-1 (B11), near infrared (B8) and blue (B2). It is mainly used to monitor crop health; it uses shortwave and near infrared, both of which are particularly good at highlighting dense, dark-green vegetation areas.

#### **Geology bands (B12, B11, B2)**

![](http://pics.landcover100.com/pics/20222224/62b53669e0be6.png)

The geology band combination is a clever application for finding geological features, including faults, lithology and geological structures. Geologists tend to work with the features of the SWIR-2 (B12), SWIR-1 (B11) and blue (B2) bands, although they tend to prefer using Sentinel band combinations for analysis.

#### **Bathymetry (B4, B3, B1)**

![](http://pics.landcover100.com/pics/20222224/62b5367e2aa4e.png)

As the name suggests, the bathymetry band combination is beneficial for coastal research. The bathymetry band combination uses red (B4), green (B3) and the coastal band (B1); likewise, the use of the coastal aerosol band is beneficial for estimating the suspended sediment situation in the water.

#### **Vegetation index (B8-B4)/(B8+B4)**

![](http://pics.landcover100.com/pics/20222224/62b53690e5a7c.png)

Near infrared indicates strong reflection by vegetation, and red light indicates absorption by vegetation. The vegetation index is useful for quantifying the amount of vegetation. The formula of the normalised vegetation index is (B8-B4)/(B8+B4). High values indicate a dense canopy; low or negative values indicate urban and water scenery.

Because of the characteristics of near infrared (strong reflection by vegetation) and red light (absorption by vegetation), the vegetation index is useful for quantifying the amount of vegetation. The formula of the normalised difference vegetation index is (B8-B4)/(B8+B4), where high values indicate a dense canopy and low or negative values indicate urban and water areas.

#### **Moisture index (B8A-B11)/(B8A+B11)**

![](http://pics.landcover100.com/pics/20222224/62b536afc9948.png)

The moisture index is an ideal way to find plant water stress. It uses shortwave and near infrared to generate a moisture content index; in general, moister vegetation has higher values, while lower moisture index values indicate the stress on plants from insufficient water.

### Product introduction

At present, Sentinel-2 mainly provides two kinds of product data: L1C and L2A.

**L1C**: this product has undergone orthorectification and sub-pixel geometric refinement and is top-of-atmosphere reflectance data; each image is 100 km x 100 km and about 500 MB in size.

**L2A**: this product is surface reflectance data obtained by using Sen2cor, the tool officially provided by ESA, to atmospherically correct L1C. Data for all of Europe has been provided since October 2016, and global data since January 2017.

### Data download

#### Ways to download data

According to the information the author found, there are currently 5 websites that can download Sentinel-2 imagery:

|             Website             | URL                                    | Remarks                               |
| :--------------------------: | --------------------------------------- | ---------------------------------- |
|          ESA official website          | https://scihub.copernicus.eu            | Official website                               |
|        Geospatial Data Cloud        | http://www.gscloud.cn                   | Updated one week later                       |
|     Google Earth Engine      | https://earthengine.google.com          | The most reliable cloud computing platform; data is timely and complete |
|          PIE Engine          | https://engine.piesat.cn/engine/home    | Data before 2017 is missing                 |
| Microsoft Planetary Computer | https://planetarycomputer.microsoft.com | Only L2A-level data                    |

#### Official website download method

We use the official website method to download data:

Referring to the Sentinel-1 satellite data download method, after registering an account, enter the main page, tick the study area and select the time:

![](http://pics.landcover100.com/pics//image/image-20211218002349889.png)

Sentinel-2 has 4 parameters to select in total: the satellite, the product category, the relative orbit and the cloud coverage. Generally, only the product level and the cloud coverage are selected. Note that the cloud coverage is selected with square brackets plus a condition — for example, [0 TO 10] means selecting only imagery with a cloud coverage of 0–10%:

![](http://pics.landcover100.com/pics//image/20211218002448.png)

After the filtering is completed, click to download:

![](http://pics.landcover100.com/pics//image/20211218002948.png)

If you are downloading imagery from several years ago, the imagery may have been taken offline; you need to submit an application, and it can be downloaded about a day later. For example, I want to download the Sentinel-2 L2A data of the Beijing area in 2019,

![](http://pics.landcover100.com/pics//image/20211218003257.png)

At this point it shows that the data has been taken offline; you need to add it to the shopping cart, and clicking download will pop up that the data will be put back online — at the latest within a week, at the shortest in 1 day, the data can be downloaded.

![](http://pics.landcover100.com/pics//image/20211218003356.png)

#### Downloading data with GEE

The official website download method also requires band compositing, clipping and mosaicking locally, and you may even run into data that has been taken offline. So the author generally does not like downloading from the official website.

If you just want to download the Sentinel data of a certain area and are not doing research, you can consider downloading directly with GEE — convenient and fast. Here I list a simple data download script, for reference only:

```javascript
//研究区可视化
Map.addLayer(roi)
Map.centerObject(roi,9)

//时间
var startDate = ee.Date('2021-5-27'); 
var endDate = ee.Date('2021-8-31');  

var collection = SENTINEL
                  .filterDate(startDate, endDate)//时间过滤
                  .filterBounds(roi)//位置过滤
                  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE',10))//云量过滤,
                  .sort('CLOUDY_PIXEL_PERCENTAGE')//云量排序
                  .first()                  ;//选择云量最小的影像
//裁剪研究区
var image=collection.clip(roi);
//选择导出的波段
image=image.select([ "B2", "B3", "B4", "B8"]);
//加载假彩色影像
Map.addLayer(image, imageVisParam, "image-假彩色");
//加载真彩色影像
Map.addLayer(image, imageVisParam2, "image-真彩色");
//导出
Export.image.toDrive({
  image: image,
  description: 'ROI',
  scale: 10,
  region: roi,
  maxPixels:1e13
});
```

The runnable link of the complete code:

```html
https://code.earthengine.google.com/2af1e4b4d6ce7eeb6a2e029c29266748
```

## Sentinel-3

As of December 2021, Sentinel-3 consists of 2 satellites: Sentinel-3A and Sentinel-3B. ESA plans to launch the Sentinel-3C and Sentinel-3D satellites in 2024 and 2028 respectively, to ensure the continuity of the Sentinel-3 mission. Sentinel-3 is also the satellite carrying the **most sensors** at present, with 7 types of sensors in total.

![](http://pics.landcover100.com/pics//image/20211218011005.png)

### Sensors

The seven sensors of Sentinel-3 are introduced separately here:

- Sea and Land Surface Temperature Radiometer (SLSTR): used to determine the global sea surface temperature. It measures in nine spectral channels and two additional bands to optimise fire monitoring. The first six spectral bands cover visible light, near-infrared and shortwave infrared; VNIR applies to bands 1 to 3 and SWIR to bands 4 to 6. The spatial resolution of these 6 bands is 500 m, and that of bands 7 to 9 and the two additional bands is 1 km.

![](http://pics.landcover100.com/pics//image/20211218012111.png)

- Ocean and Land Colour Instrument (OLCI): a medium-resolution imaging spectrometer that uses five cameras to provide a wide field of view. OLCI has 21 spectral bands, with wavelengths ranging from optical to near infrared. The band widths range from 400 nm to 1020 nm and can be used to measure water vapour absorption, aerosol levels and chlorophyll absorption. SLSTR and OLCI are optical instruments with overlapping paths, allowing new combined applications. Because of climate change factors, inland coastal areas have become an area of increasing concern; from 2002 to 2012, the Medium Resolution Imaging Spectrometer (MERIS) provided high-quality observations for analysis. OLCI improves on MERIS because it adds six spectral bands, a higher signal-to-noise ratio (SNR), reduced solar glare, a spatial resolution of up to 300 m and increased ground coverage; it is currently the **only sensor in space able to detect cyanobacteria**.

![](http://pics.landcover100.com/pics//image/20211218012152.png)

- Synthetic Aperture Radar Altimeter (SRAL): a topography instrument that can provide accurate topographic measurements over sea ice, ice sheets, rivers and lakes. It uses dual-frequency Ku and C bands and is supported by a microwave radiometer (MWR) for atmospheric correction and a DORIS receiver for orbit positioning.

- Doppler Orbitography and Radiopositioning Integrated by Satellite (DORIS): a receiver used for orbit positioning.
- Microwave Radiometer (MWR): measures water vapour, the water content in clouds and the thermal radiation emitted by the Earth. The radiometric accuracy of the MWR sensor is 3.0 K.
- Laser Retro-Reflector (LRR): used to accurately locate the satellite in orbit using a laser ranging system. When used together with SRAL, DORIS and MWR, they will obtain detailed topographic measurements of the oceans and inland waters.
- Global Navigation Satellite System (GNSS): provides precise orbit determination and can track multiple satellites simultaneously.

### Product type introduction

**SLSTR**:

 Level-1 has undergone quality control, orthorectified positioning (latitude and longitude coordinates, altitude), landmarks and preliminary pixel classification (for example land/water/cloud masks).

Level-2 derives geophysical quantities from the measurement data provided by the Level-1 products, specifically for the ocean and land application fields.

**OLCI**:

 Level-1 includes top-of-atmosphere (TOA) radiation measurements, radiometric correction, calibration and spectral characterisation.

Level-2 derives geophysical quantities from the measurement data provided by the Level-1 products.

**Synergy**:

SYN Level-1 processes the OLCI and SLSTR radiances and brightness temperatures with the same calculation for their associated annotations. It also calculates the corresponding grids between the OLCI reference channel and all other OLCI and SLSTR channels.
SYN Level-2 processes information from the OLCI and SLSTR instruments to provide improved data for surface analysis.

**Altimetry**:

Level-1 is the Level-0 data after instrument correction.
Level-2 is the Level-1 data after geophysical correction.

### Data download method

According to the information the author found, at present the **only** website that can download all Sentinel-3 imagery is the **ESA official website** (https://scihub.copernicus.eu); GEE can only download OLCI EFR imagery, so the official website download method is used:

Referring to the Sentinel-1 satellite data download method, after registering an account, enter the main page, tick the study area and select the time:

![](http://pics.landcover100.com/pics//image/20211218014923.png)

Select the corresponding Sentinel-3 product data (because the product type options are unrelated to the sensor and level data, it is only recommended to tick conditions in the product type or the corresponding sensor):

![](http://pics.landcover100.com/pics//image/20211218014806.png)

Select suitable data and download it:

![](http://pics.landcover100.com/pics//image/20211218015138.png)

## Sentinel-4

Sentinel-4 has **not yet been launched**. The main objective of this satellite is to monitor air quality and aerosols over **Europe**, supporting the Copernicus Atmosphere Monitoring Service (CAMS) with high spatial resolution and fast revisit time. The satellite will be jointly operated by the EU, the European Space Agency (ESA) and the European Environment Agency (EEA).

![](http://pics.landcover100.com/pics//image/20211218015620.png)

## Sentinel-5

This satellite has **not yet been launched** and is expected to launch in 2021–2022. Sentinel-5 will focus on air quality and composition–climate interaction; its main data products are O<sub>3</sub>, NO<sub>2</sub>, SO<sub>2</sub>, HCHO and aerosols. In addition, Sentinel-5 will also provide quality parameters for CO, CH<sub>4</sub> and stratospheric O<sub>3</sub>, covering global climate, air quality, ozone and surface ultraviolet imagery every day.

![](http://pics.landcover100.com/pics//image/20211218023647.png)

## Sentinel-5P

Sentinel-5P was successfully launched on 13 October 2017 from the Plesetsk Cosmodrome in Russia. It carries the Tropospheric Monitoring Instrument (TROPOMI) sensor; its main objective is to perform atmospheric measurements with high spatio-temporal resolution for air quality, ozone and ultraviolet radiation, and climate monitoring and forecasting.

![](http://pics.landcover100.com/pics//image/image-20211218023923296.png)

### Sensor

Tropomi (TROPOspheric Monitoring Instrument) can sense ultraviolet (UV), visible light (VIS), near (NIR) and shortwave infrared (SWIR) to monitor ozone, methane, formaldehyde, aerosols, carbon monoxide, NO<sub>2</sub> and SO<sub>2</sub> in the atmosphere.

Tropomi takes a measurement every second, covering an area about 2600 km wide and 7 km long, at a resolution of 7 x 7 km. The sensor uses a grating spectrometer to separate the light into different wavelengths, and then four different detectors measure the respective spectral bands. The spectral range of the UV spectrometer is 270–320 nm, that of the visible spectrometer is 310–500 nm, that of NIR is 675–775 nm, and that of SWIR is 2305–2385 nm.

### Data download

Use GEE and PIE to download the data.

![](http://pics.landcover100.com/pics//image/20211218024501.png)

### Data introduction and processing

Sentinel-5P is a global air-pollution monitoring satellite launched by ESA on 13 October 2017. The satellite carries the Tropospheric Monitoring Instrument (TROPOMI), which can effectively observe the trace gas components in the atmosphere around the world, including important indicators closely related to human activities such as NO2, O3, SO2, HCHO, CH4 and CO, and strengthens the observation of aerosols and clouds.

This article consists of three main parts:

- Introduction to TROPOMI data

- Data download

- Data processing and visualisation

- - Panoply visualisation
  - The S5Processor package converts NC to TIFF

### Introduction to TROPOMI data

TROPOMI is currently the most technologically advanced atmospheric monitoring spectrometer with the highest spatial resolution in the world. **Its imaging swath reaches 2600 km**, it covers the whole world **daily**, and its **imaging resolution reaches 7 km × 3.5 km**. ESA provides two levels of data for download, L1B and L2. The L1B data is introduced in Table 1, and L2 in Table 2.

#### L1B product introduction

Table 1. Introduction to the L1B data products and the corresponding user documents

| **File type** | **Spectrometer**            | **Spectral range [nm]** | **Comment**                    | **User Documentation** |
| ------------- | --------------------------- | ----------------------- | ------------------------------ | ---------------------- |
| L1B_RA_BD1    | UV                          | 270 - 300               | Radiance product band 1        |                        |
| L1B_RA_BD2    | 300 - 320                   | Radiance product band 2 |                                |                        |
| L1B_RA_BD3    | UVIS (UV–visible transition region) | 320 - 405               | Radiance product band 3        | ATBD                   |
| L1B_RA_BD4    | 405 - 500                   | Radiance product band 4 |                                |                        |
| L1B_RA_BD5    | NIR                         | 675 - 725               | Radiance product band 5        |                        |
| L1B_RA_BD6    | 725 - 775                   | Radiance product band 6 | PRF                            |                        |
| L1B_RA_BD7    | SWIR                        | 2305-2345               | Radiance product band 7        |                        |
| L1B_RA_BD8    | 2345-2385                   | Radiance product band 8 |                                |                        |
| IR_UVN        | UVN                         | 270-775                 | Irradiance product UVN module  | Other                  |
| IR_SIR        | SWIR                        | 2305-2385               | Irradiance product SWIR module | documents              |

- **IODS (Input Output Data Specification)**: description of the products that are the result from the Level 0 to Level 1b processing — introduces the processing from L0 to L1B data;
- **ATBD (Algorithm Theoretical Basis Document)**: high level description of the algorithms used in the Level-0 to 1b data processing — introduces the algorithm principles of the L0 to L1B data processing
- **PRF (Product Readme File)**: description of changes between different product versions and overall quality information (available a few months after launch) — introduces the differences between different versions of the data and the overall quality information.

#### L2 product introduction

Table 2. Introduction to the L2 data products and data documents

| **Product type**        | **Parameter**                                                | **User Documents**                                   |
| ----------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| L2__O3____              | Ozone (O3) total column                              | PRF-O3-NRTI, PRF-03-OFFL, PUM-O3, ATBD-O3, IODD-UPAS |
| L2__O3_TCL              | Ozone (O3) tropospheric column                  | PRF-03-T, PUM-O3_T, ATBD-O3_T, IODD-UPAS             |
| L2__O3__PR              | Ozone (O3) profile                                 | PUM-PR , ATBD-O3_PR , IODD-NL                        |
| L2__O3_TPR              | Ozone (O3) tropospheric profile               | PUM-PR , ATBD-O3_PR , IODD-NL                        |
| L2__NO2___              | Nitrogen Dioxide (NO2), total and tropospheric columns | PRF-NO2, PUM-NO2, ATBD-NO2, IODD-NL                  |
| L2__SO2___              | Sulfur Dioxide (SO2) total column                   | PRF-SO2, PUM-SO2, ATBD-SO2, IODD-UPAS                |
| L2__CO____              | Carbon Monoxide (CO) total column                    | PRF-CO, PUM-CO, ATBD-CO, IODD-NL                     |
| L2__CH4___              | Methane (CH4) total column                           | PRF-CH4, PUM-CH4, ATBD-CH4, IODD-NL                  |
| L2__HCHO__              | Formaldehyde (HCHO) total column                     | PRF-HCHO, PUM-HCHO , ATBD-HCHO , IODD-UPAS           |
| L2__CLOUD_              | Cloud fraction, albedo, top pressure | PRF-CL, PUM-CL, ATBD-CL, IODD-UPAS                   |
| L2__AER_AI              | UV Aerosol Index                           | PRF-AI, PUM-AI, ATBD-AI, IODD-NL                     |
| L2__AER_LH              | Aerosol Layer Height (mid-level pressure) | PRF-LH, PUM-LH , ATBD-LH , IODD-NL                   |
| UV product1             | Surface Irradiance/erythemal dose                            | -                                                    |
| L2__NP_BDx, x=3, 6, 7 2 | Suomi-NPP VIIRS Clouds auxiliary data                         | PRF-NPP, PUM-NPP, ATBD-NPP                           |

- PUM (Product User Information): information on the technical characteristics of the S5P/TROPOMI Level 2 products — introduces the technical characteristics of the L2 data products
- ATBD (Algorithm Theoretical Basis Document): detailed information on the retrieval algorithms — the theoretical algorithm documentation
- IODD (Input Output Data definition): description of the input and output data of the S5P/TROPOMI Level 2 processing — introduces the input and output data of the L2 data products and the processing
- PRF (Product Readme File): description of changes between different product versions and overall quality information (available a few months after launch) — introduces the differences between different versions of the data and the overall quality information.

#### The three data streams of L2 data

The L2 data products are further divided into three data streams:

1. Near-real-time stream (near-real-time, NRTI): available 3 hours after satellite imaging; the data may be incomplete or have quality defects;
2. Offline stream (Offline, OFFL): generally available a few days after imaging;
3. Reprocessing stream (Reprocessing, RPRO): some data may have been processed multiple times, giving the latest version with the best quality.

In general, long-term time-series change studies must not mix data streams of different levels; using the latest RPRO data is recommended to guarantee data quality.

### Data download

Sentinel-5P data is publicly downloadable: search for and download the imagery directly from the following website, with no need to register or to circumvent any firewall — just use the guest account provided by ESA. log in with the guest account provided by ESA (the credentials themselves are no longer reproduced here)

Data download website: https://s5phub.copernicus.eu/dhus/#/home

Open the S5P download address and log in with the guest account, operating as shown in the figure below:

1. Switch to the rectangle selection tool to locate
2. Draw the extent of the study area to determine the image download location
3. Select the search method — here it is Sensing Date, i.e. the imaging date, used to filter imagery by imaging date
4. Start time: imagery from this time point on will be added to the selection
5. End time: select imagery before this time point
6. Select the image product type; for a specific explanation of the image product types, see Table 1 and Table 2 above
7. Processing level, optional; specifying 6 and 7 also determines this
8. Data stream: for real-time dynamic monitoring, select the NRTI real-time dynamic data stream; for general research select OFFL; RPRO imagery is processed and reliable in quality but small in quantity
9. Start the query and search for imagery

![](http://pics.landcover100.com/pics//image/202201281823411.png)

Next you can view the search results, as shown in the figure below:

1. Data download link — you can copy the link directly and download in IDM (using the IDM downloader is recommended for Sentinel data downloads)
2. View the detailed information of the imagery — here you can view the specific coverage, imaging time and other details of the imagery
3. Image download button — click it to download directly

![](http://pics.landcover100.com/pics//image/202201281824335.png)

![](http://pics.landcover100.com/pics//image/202201281824803.png) The detailed information after clicking button 2 in the figure above

### Data processing and visualisation

Two methods for processing and visualising S5P data are provided here: NASA's Panoply software package and the R language package S5Processor.

#### NASA Panoply

Panoply is a JAVA-based netCDF/HDF/GRIB data viewer developed by NASA. Download address: https://www.giss.nasa.gov/tools/panoply/

![](http://pics.landcover100.com/pics//image/202201281825019.png) It needs a JAVA environment to run; after installing the JAVA environment, extract the program package and double-click Panoply.exe to run it

After loading the imagery, select the data product in it to visualise:

![](http://pics.landcover100.com/pics//image/202201281825637.png)

![](http://pics.landcover100.com/pics//image/202201281825912.png) Visualising qa_value

Panoply is very convenient for viewing S5P data, but it cannot be used to convert formats and cannot output S5P data into GIS software.

#### S5PROCESSOR

To convert S5P NC data into TIFF data, I tried many methods and finally found an R package on GITHUB: S5Processor

R package address: https://github.com/MBalthasar/S5Processor

#### Installing S5PROCESSOR

Many students have reported that they do not know how to install the S5Processor package.

First, this package needs Rtools; download an Rtools, choose a suitable version according to your running environment, and install it.

https://cran.r-project.org/bin/windows/Rtools/

![](http://pics.landcover100.com/pics//image/202201281826409.png) It says there is no devtools — no problem, just install this package directly

![](http://pics.landcover100.com/pics//image/202201281826168.png) Installing devtools

![](http://pics.landcover100.com/pics//image/202201281827868.png) Update the R packages? You can update them, or skip

![](http://pics.landcover100.com/pics//image/202201281827917.png) Installation complete

#### S5PROCESSOR data conversion

I mainly want to convert the format of S5P data; after conversion to TIFF format it is convenient to analyse in GIS. A code example is as follows:

```
devtools::install_github("MBalthasar/S5Processor")
library(S5Processor)
library(ncdf4)
library(ggplot2)
library(dismo)
library(maptools)
library(raster)
library(geosphere)
library(rgdal)
library(rgeos)
library(sp)
BeijingNO2 <- S5P_process(input = "S5P_OFFL_L2__NO2____20200118T035729_20200118T053859_11730_01_010302_20200121T230957.nc",
                          product = 39)
writeRaster(BeijingNO2, "BeijingNO2", format = 'GTiff', overwrite = TRUE)
```

For an introduction to the NO2 data product and its units, see the product documentation (reference 7)

![](http://pics.landcover100.com/pics//image/202201281828705.png)

The converted data can then be opened in ArcGIS; the coordinate system is recognised correctly, and the unit of the NO2 vertical column density is:

## Sentinel-6

The first satellite of Sentinel-6 was launched on 21 November 2020 and is mainly used for global ocean monitoring. In addition, the satellite is equipped with sensors to collect atmospheric data for improving weather forecasting and hurricane tracking.

![](http://pics.landcover100.com/pics//image/20211218025134.png)

### Sensors

The Sentinel-6 satellite carries three sensors:

Poseidon-4: a Ku/C-band nadir-pointing synthetic aperture radar (SAR, Ku band only) altimeter;

AMR-C: an advanced multi-frequency microwave radiometer for climate;

HRMR: an experimental high-resolution microwave radiometer for enhancing atmospheric parameter measurements in coastal areas

### Data download

Although the satellite has been launched, the author has **not found a way to download the related data**.

You can try the 27 scenes of Sentinel-6 **sample data** published by NASA; the download address is: https://podaac.jpl.nasa.gov/Sentinel-6?sections=data.

![](http://pics.landcover100.com/pics//image/20211218025523.png)

## Sentinel-7 to Sentinel-12

At present ESA has not revealed more details; when the follow-up satellites make progress, updates will be posted on the "地信遥感数据汇" (Geoinformation and Remote Sensing Data Hub) website (www.gisrsdata.com):

![](http://pics.landcover100.com/pics//image/20211217030800.png)

## Sentinel tools

For the processing and use of Sentinel series data, ESA, together with a series of institutions, has developed many toolboxes, specifically:

### SNAP

SNAP is the common architecture applicable to all Sentinel toolboxes and is currently the most widely used Sentinel tool.

![](http://pics.landcover100.com/pics//image/20211217033656.png)

SNAP is very suitable for Earth observation processing and analysis.

The download address is: http://step.esa.int/main/download/snap-download/

### S1TBX

S1TBX is a toolbox for processing Sentinel-1 data, used for calibration, speckle filtering, coregistration, orthorectification, mosaicking, data conversion, polarimetry and interferometry.

The download address is: http://step.esa.int/main/download/

### Atmospheric Toolbox

The Atmospheric Toolbox is a toolbox for ingesting, processing and analysing atmospheric remote sensing data. This toolbox consists of four parts: CODA, HARP, VISAN and QDOAS.

![](http://pics.landcover100.com/pics//image/20211217032306.png)

The download address is: https://atmospherictoolbox.org/

### Broadview 

 Broadview is an open-source altimetry tool jointly developed by ESA and CNES.

![](http://pics.landcover100.com/pics//image/20211217032820.png)

This tool can read all altimetry data from the official data centres (ERS-1, ERS-12, Topex/Poseidon, Geosat Follow-on, Jason-1, Envisat, Jason-2, CryoSat and Sentinel-3) and perform altimetry data processing and visualisation.

### PolSARpro

PolSARpro is used to develop polarimetric SAR data.

![](http://pics.landcover100.com/pics//image/20211217032939.png)

The download address is: https://step.esa.int/main/toolboxes/polsarpro-v6-0-biomass-edition-toolbox/

### CFI 

The Earth Observation CFI software is a set of pre-compiled C libraries for timing, coordinate conversion, orbit propagation, satellite pointing calculation and target visibility calculation.

The download address is: https://eop-cfi.esa.int/index.php/mission-cfi-software/eocfi-software/branch-4-x

### ESOV NG

This tool serves as a visualisation tool for the swaths of all ESA satellite instruments and helps users understand when and where satellite measurements are taken.

https://earth.esa.int/eogateway/tools/esov-software-tools-esov-ng-

There are many other official and third-party tools related to Sentinel data, which will not be described in detail here; those interested can Google them.

## References

https://scihub.copernicus.eu/

https://docs.sentinel-hub.com/

https://www.mdpi.com/2072-4292/11/17/1969/htm

https://en.wikipedia.org/wiki/Copernicus_Programme

https://sentinels.copernicus.eu/web/sentinel/missions/sentinel-1/instrument-payload

Open-source Jisi （开源集思）. https://mp.weixin.qq.com/s/XrFctLqditU12zHuaq5x8A

## Written at the end

1. The Sentinel satellite data products are very rich — from the widely recognised Sentinel-2 to the still-planned Sentinel-12, I can smell ESA's wealthy style.

![](http://pics.landcover100.com/pics//image/3333.gif)

2. Almost all the information listed in the article comes from ESA's official website and Wikipedia, ensuring the reliability of the information.

![](http://pics.landcover100.com/pics//image/20211218030941.png)

3. Limited by the author's knowledge level and English ability, the tutorial may not be completely accurate. If you have questions, it is recommended to look for answers in the reference websites I listed. Try not to believe information on the Chinese internet, including this tutorial of mine, because translation will inevitably cause information inaccuracy.

![](http://pics.landcover100.com/pics//image/20211218031204.png)

## Author

![](http://pics.landcover100.com/pics//image/20211117231958.png)

## Related datasets

- [Landsat Satellite Series](/en/pages/be84fc/)
- [Downloading Sentinel-1 SLC Data with ASF Vertex](/en/pages/27ef23/)
- [Sentinel-5P and TROPOMI Data](/en/pages/b6b03f/)
- [Gaofen (GF) Satellite Series](/en/pages/cd60ab/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://scihub.copernicus.eu/）： https://scihub.copernicus.eu），GEE只能下载OLCI https://podaac.jpl.nasa.gov/Sentinel-6?sections=data。 -->
