---
title: "The ASTER Sensor (Terra)"
date: 2022-02-02 17:50:09
---

# The ASTER Sensor (Terra)

## What this dataset is

This page covers the **ASTER sensor** aboard the Terra satellite. ASTER is a joint project of NASA (USA) and METI (Japan) involving the scientific and industrial communities of both countries — an advanced optical sensor with 14 spectral channels from visible light to thermal infrared (the band table in the text lists 15 rows by spectral region, including the stereo backward-looking band). Terra was launched on 18 December 1999 and carries five sensors: CERES, MODIS, MISR, ASTER and MOPITT. The page gives a Terra parameter table, the ASTER band table, and a walkthrough of downloading ASTER data from USGS EarthExplorer.

## Resolution and specifications

- Visible and near-infrared bands: 15 m; shortwave infrared bands: 30 m; thermal infrared bands: 90 m (in the original band table the resolution of B10 is written as 390 m and is kept as in the original — see the note in the text)
- Scan swath: 60 km
- Terra satellite: orbit altitude 705 km, orbit repeat cycle 16 days

## What you can use it for

- Monitoring active volcanoes, coastline erosion and subsidence, and tropical rainforest vegetation
- Sea surface temperature change, polar snow and ice, and cloud studies
- Crop yield estimation, soil quality surveys, forest fire surveys, land-use classification, urban change monitoring, flood monitoring and geological surveys (as listed on the original page)

Overview
--------

ASTER is a project of NASA (the US space agency) in cooperation with METI (the Ministry of Economy, Trade and Industry) of Japan, with active participation from the scientific and industrial communities of both countries. It is an advanced optical sensor on the Terra satellite, including 14 spectral channels from visible light to thermal infrared, and can provide scientific and practical satellite data for many related fields of Earth environmental resources research.

![](http://pics.landcover100.com/pics//image/202202021747224.png)

The Terra satellite (also called the EOS-AM1 satellite) was launched on 18 December 1999 and is the first satellite of the EOS programme. The satellite carries five sensors in total, which can simultaneously collect information on the Earth's atmosphere, land, oceans and solar energy balance:

-   Clouds and the Earth's Radiant Energy System, CERES
-   Moderate Resolution Imaging Spectroradiometer, MODIS
-   Multi-angle Imaging SpectroRadiometer, MISR
-   Advanced Spaceborne Thermal Emission and Reflection Radiometer, ASTER
-   Measurements of Pollution in the Troposphere, MOPITT

### TERRA satellite parameters

| Owning countries           | USA, Japan, Canada |
| ------------------ | ------------------ |
| Design life (years)     | 5                  |
| Launch time           | 1999-12-18         |
| End-of-life time           | In orbit               |
| Satellite weight (kg)   | 5190               |
| Orbit type           | Near-polar sun-synchronous orbit |
| Orbit altitude (km)   | 705                |
| Orbit inclination (°)      | 98.2               |
| Orbital period (minutes)   | 98.1               |
| Revolutions around the Earth per day     | 15                 |
| Descending node local time       | 10:30              |
| Orbit repeat cycle (days) | 16                 |
| Number of sensors         | 5                  |
| Downlink rate (Mbps)   | 18.5               |

## Band introduction

The ASTER sensor has three spectral regions: the visible and near-infrared region, the shortwave infrared region and the thermal infrared region. There are 4 visible and near-infrared bands, 6 shortwave infrared bands and 5 thermal infrared bands — 15 bands in total. ASTER data resolution is 15 to 90 metres, and the scan swath is 60 kilometres.

| Satellite and sensor | Number of bands   |      |        |        |          |        |      | Resolution (m) |      | Scan swath (km) |
| ------------ | ---------- | ---- | ------ | ------ | -------- | ------ | ---- | ------------ | ---- | ---------------- |
| Satellite         | Sensor     | Panchromatic | Visible | Near-infrared | Shortwave infrared | Thermal infrared | Radar | Highest         | Lowest | Across-track direction     |
| Terra        | ASTER VNIR | －   | 2      | 2      | －       | －     | －   | 15           | 15   | 60               |
|              | ASTER SWIR | －   | －     | －     | 6        | －     | －   | 30           | 30   | 60               |
|              | ASTER TIR  | －   | －     | －     | －       | 5      | －   | 90           | 90   | 60               |

### ASTER sensor bands

| Band number | Band type         | Wavelength range (µm) | Off-nadir angle (°) | Resolution (m) |
| -------- | ---------------- | -------------- | ----------- | ------------ |
| B1       | Visible and near-infrared band | 0.52～0.60     | +/-24       | 15           |
| B2       | Visible and near-infrared band | 0.63～0.69     | +/-24       | 15           |
| B3       | Visible and near-infrared band | 0.76～0.86     | +/-24       | 15           |
| Stereo backward-looking | Visible and near-infrared band | 0.76～0.86     | +/-24       | 15           |
| B4       | Shortwave infrared         | 1.60～1.70     | +/-8.55     | 30           |
| B5       | Shortwave infrared         | 2.145～2.185   | +/-8.55     | 30           |
| B6       | Shortwave infrared         | 2.185～2.225   | +/-8.55     | 30           |
| B7       | Shortwave infrared         | 2.235～2.285   | +/-8.55     | 30           |
| B8       | Shortwave infrared         | 2.295～2.365   | +/-8.55     | 30           |
| B9       | Shortwave infrared         | 2.360～2.430   | +/-8.55     | 30           |
| B10      | Thermal infrared           | 8.125～8.475   | +/-8.55     | 390          |
| B11      | Thermal infrared           | 8.475～8.825   | +/-8.55     | 90           |
| B12      | Thermal infrared           | 8.925～9.275   | +/-8.55     | 90           |
| B13      | Thermal infrared           | 10.25～10.95   | +/-8.55     | 90           |
| B14      | Thermal infrared           | 10.95～11.65   | +/-8.55     | 90           |

## Common application fields

-   In research, ASTER data can be used to monitor the activity patterns of active volcanoes, monitor coastline erosion and subsidence, monitor vegetation in tropical rainforest regions, measure ocean corals and reef maps, analyse sea surface temperature changes in coastal zones, and study polar snowfields, glaciers and cloud cover
-   In applications, ASTER data can be used for crop yield estimation, soil quality surveys, forest and plain fire surveys, wildlife habitat surveys, topographic map production, land-use classification, urban development dynamic monitoring, transport route surveys, flood monitoring in coastal and riverside areas, geological features and their classification, petrography, rock and soil delineation, volcano distribution surveys, water resources surveys, oil spills and other pollution surveys, atmospheric environment monitoring, water pollution monitoring and soil pollution distribution surveys.

How to download
--------

The [AsterWeb](https://asterweb.jpl.nasa.gov/data.asp) website lists several download sources; this document introduces the method of downloading data from USGS EarthExplorer:

1.  Open the USUS EarthExplorer website: https://earthexplorer.usgs.gov; you need to register or log in at the top right (register with a Gmail or school email address and the emails may arrive faster).
    ![](http://pics.landcover100.com/pics//image/202202021741368.png)

2.  Click "Search Criteria" in the left tab bar and select a suitable image extent and time; you can choose the extent by searching for a place or entering coordinates

![](http://pics.landcover100.com/pics//image/202202021741144.png)

3.  After the image time and extent are set, click "DataSet" to enter the dataset selection menu; in the data list that appears, select "Landsat" and tick the datasets you want to download

![](http://pics.landcover100.com/pics//image/202202021741369.png)

4.  After the dataset is chosen, click "Result" to view the search results; if you want to filter the imagery further by cloud cover and so on, click "Additional Criteria" to set the filter conditions

![](http://pics.landcover100.com/pics//image/202202021742222.png)

5.  The search results are shown in the figure; click the download symbol under each image to download

![](http://pics.landcover100.com/pics//image/202202021742346.png)

Data processing
--------

ASTER data is mainly in HDF format and can be opened with ENVI software

Use cases
--------

None yet — you are welcome to help [improve this document](https://github.com/ruiduobao/gisrsdata.com).

## License and citation

This page is excerpted from the website below, following that website's declared non-commercial use terms:

RS Free Data Source. https://rs-freedatasource.readthedocs.io/

## Related datasets

- [CryoSat-2 Antarctica 1 km DEM](/en/pages/a0390601/)
- [SRTM Digital Elevation Data Version 4](/en/pages/81d193ff/)
- [Copernicus DEM GLO-30 (2024_1)](/en/pages/3bdccac6/)
- [Australian 5 m DEM (from LiDAR)](/en/pages/eb3acc3a/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://earthexplorer.usgs.gov，需要在右上角进行用户注册或登录（使用gmail或学校邮箱邮箱进行注册，收邮件可能会快一些）。 -->
