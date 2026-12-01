---
title: "SPOT Satellites"
date: 2021-11-26 00:15:16
---

# SPOT Satellites

## What this dataset is

This page covers France's **SPOT satellite series**, an Earth observation satellite system developed by the French space agency CNES, of which SPOT 1 to SPOT 7 have been launched. The page gives a launch chronology, band parameter tables for each SPOT generation, and a walkthrough of downloading SPOT 1–5 data for free from the CNES website (covering 1986–2014).

## Coverage and time range

- Coverage: global; scene footprint 60 km × 60 km (120 km in SPOT-5 HRS mode)
- Free data time range: 1986–2014 (SPOT 1–5)

## Resolution and specifications

- SPOT-1 to SPOT-4: 20 m multispectral, 10 m panchromatic
- SPOT-5: 10 m multispectral, 5 m panchromatic, with a super-mode that creates 2.5 m imagery
- SPOT-6 and SPOT-7: 6 m multispectral, 1.5 m panchromatic, with an added blue band
- Temporal resolution 2–3 days, orbit altitude 832 km, repeat cycle 26 days

## What you can use it for

- Looking back in time: long time-series land-cover change analysis from the archive that starts in 1986
- High-resolution mapping and image fusion (needs same-date multispectral and panchromatic imagery)
- High-resolution observation together with the Pléiades constellation (SPOT-6 and SPOT-7)

## 1. Introduction

### 1.1 Basic information

The SPOT satellite series is an Earth observation satellite system developed by the French National Centre for Space Studies (CNES); SPOT satellites 1–7 have been launched. CNES has now opened the data of SPOT 1–5 for free download, covering the time range 1986–2014.

![](http://pics.landcover100.com/pics//image/20211123020037.png)

### 1.2 Satellite chronology

| Name   | Information              |
| :----- | ----------------- |
| SPOT-1 | Launched 22 February 1986 |
| SPOT-2 | Launched 22 January 1990 |
| SPOT-3 | Launched 26 September 1993 |
| SPOT-4 | Launched 24 March 1998 |
| SPOT-5 | Launched 4 May 2002  |
| SPOT-6 | Launched 9 September 2012  |
| SPOT-7 | Launched 30 June 2014 |

### 1.3 Satellite parameters

#### 1.3.1 General specifications

- Temporal resolution: 2–3 days
- Orbit: quasi-polar orbit
- Local time at the equator: 10:30 am
- Orbit altitude: 832 km
- Rotation period: 101 minutes
- Cycle time: 26 days (369 revolutions can cover the whole Earth)
- Scene footprint: 60 km x 60 km (120 km in SPOT-5 HRS mode)

#### 1.3.2 SPOT-1, 2, 3 parameters

Each of SPOT-1, 2 and 3 carries two instruments, HRV-1 and HRV-2; the detailed parameters of each band are shown below:

| Name         | Band       | Wavelength range    | Resolution |
| :----------- | ---------- | ----------- | ------ |
| band 1       | Green band   | 0.50–0.59um | 20 m   |
| band 2       | Red band   | 0.61–0.68um | 20 m   |
| band 3       | Near-infrared band | 0.78–0.89um | 20 m   |
| band 4       | Mid-infrared band | 1.58–1.75um | 20 m   |
| panchromatic | Panchromatic band   | 0.50-0.73um | 10 m   |

#### 1.3.3 SPOT-4 parameters

SPOT-4 carries two instruments, HRVIR-1 and HRVIR-2; the detailed parameters of each band are shown below:

| Name         | Band       | Wavelength range / μm | Resolution |
| ------------ | ---------- | ----------- | ------ |
| band 1       | Green band   | 0.50–0.59um | 20 m   |
| band 2       | Red band   | 0.61–0.68um | 20 m   |
| band 3       | Near-infrared band | 0.78–0.89um | 20 m   |
| band 4       | Mid-infrared band | 1.58–1.75um | 20 m   |
| panchromatic | Panchromatic band   | 0.51-0.73um | 10 m   |

#### 1.3.4 SPOT-5 parameters

SPOT-5 carries two instruments for stereo viewing: HRG1 and HRG2. It innovatively introduced the THR super-mode, which can create 2.5 m resolution imagery from two 5 m resolution images. The detailed band parameters of this satellite are shown below:

| Name                    | Band       | Wavelength range / μm | Resolution |
| ----------------------- | ---------- | ----------- | ------ |
| band 1                  | Green band   | 0.50–0.59um | 10 m   |
| band 2                  | Red band   | 0.61–0.68um | 10 m   |
| band 3                  | Near-infrared band | 0.78–0.89um | 10 m   |
| band 4                  | Mid-infrared band | 1.58–1.75um | 10 m   |
| panchromatic            | Panchromatic band   | 0.48-0.71um | 5m     |
| panchromatic super-mode | Super-panchromatic band | 0.48-0.71um | 2.5m   |

#### 1.3.5 SPOT-6 and SPOT-7 parameters

SPOT-6 / -7 are the successors of SPOT-5, with improved resolution and an added blue band. In addition, these two satellites form a constellation with the Pléiades-1 and Pléiades-2 satellites (0.5 m resolution): four satellites on the same orbit, 90° apart.

| Name         | Band       | Wavelength range / μm   | Resolution |
| ------------ | ---------- | ------------- | ------ |
| band 1       | Blue band   | 0.455–0.525um | 6m     |
| band 2       | Green band   | 0.53–0.59um   | 6m     |
| band 3       | Red band   | 0.625–0.695um | 6m     |
| band 4       | Near-infrared band | 0.76-0.89     | 6m     |
| panchromatic | Panchromatic band   | 0.45-0.75um   | 1.5m   |

## 2. Data download

CNES has now opened the data of SPOT 1 to SPOT 5 for free download, covering the time range 1986–2014.

### 2.1 Data download links

The download link for the free SPOT 1–5 satellite data is: https://regards.cnes.fr/user/swh/modules/60

The download link for paid SPOT-6 data is: https://earth.esa.int/eogateway/missions/spot-6

The download link for paid SPOT-7 data is: https://earth.esa.int/eogateway/missions/spot-7

### 2.2 How to download the free data

#### 2.2.1 Registration

Open the website (https://regards.cnes.fr/user/swh/modules/60), click login and register:

![](http://pics.landcover100.com/pics//image/image-20211123012531890.png)

Click New user:

![](http://pics.landcover100.com/pics//image/20211123012830.png)

Fill in your personal information (fill in real information as far as possible, for official statistics):

![](http://pics.landcover100.com/pics//image/20211123012859.png)

Your email will then receive an activation email; click to activate. Then go back to the main page and log in. After logging in, click the globe icon to download data:

![](http://pics.landcover100.com/pics//image/20211123013039.png)

#### 2.2.2 Data filtering

After entering the download interface, select a study area on the map:

![](http://pics.landcover100.com/pics//image/20211123013311.png)

Select the box selection tool and draw a box:

![](http://pics.landcover100.com/pics//image/20211123013434.png)

After the box is drawn, all freely downloadable imagery of that place pops up automatically:

![](http://pics.landcover100.com/pics//image/20211123013619.png)

Click the table tool at the upper left to sort the image results:

![](http://pics.landcover100.com/pics//image/20211123013756.png)

Select COLUMNS to set the conditions:

![](http://pics.landcover100.com/pics//image/20211123013821.png)

Click the arrow icon to sort the image data by conditions; it is recommended that you use the order I set for the first three conditions to make images easy to find:

![](http://pics.landcover100.com/pics//image/20211123014002.png)

Click the small arrow next to the time to sort, and click the download button to download the imagery:

![](http://pics.landcover100.com/pics//image/20211123015419.png)

After the data is downloaded, extract it and drag the image files into the software to display them:

![](http://pics.landcover100.com/pics//image/20211123015822.png)

Note: if you need to fuse the data, you need to download the multispectral imagery and the panchromatic imagery of the same date.

## References:

CNES. https://regards.cnes.fr/

https://en.wikipedia.org/wiki/SPOT_(satellite)

## Author

![](http://pics.landcover100.com/pics//image/20211117231958.png)

## Related datasets

- [Gaofen (GF) Satellite Series](/en/pages/cd60ab/)
- [Landsat Satellite Series](/en/pages/be84fc/)
- [Keyhole (KH) Reconnaissance Satellites](/en/pages/34946d/)
- [ALOS Satellite Series](/en/pages/1e387f/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://regards.cnes.fr/user/swh/modules/60），点击login，进行注册： -->
