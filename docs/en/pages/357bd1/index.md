---
title: "Himawari Satellites"
date: 2021-12-02 02:35:41
---

# Himawari Satellites

## What this dataset is

This page covers Japan's **Himawari ("sunflower") meteorological satellite series** — geostationary weather satellites used by many countries for weather monitoring and forecasting. The page gives a chronology of Himawari 1 to 9, a 16-band parameter table for the currently serving Himawari-8, and a full walkthrough of registering on the JAXA website and downloading Himawari-8/9 data with the FTP tool FileZilla, plus the address of a gridded version that needs no registration.

## Resolution and specifications

- Himawari-8 has 16 bands: 0.5–1 km in the visible and 2 km in the infrared (see the band table in the text)
- Geostationary meteorological satellites providing continuous observation from a fixed point

## What you can use it for

- Weather monitoring and forecasting (in operational use by many countries)
- Continuous observation of typhoons, cloud systems and other weather processes

## 1. Data introduction

### 1.1 Satellite introduction

The Himawari satellite series are geostationary-orbit meteorological satellites launched by Japan; many countries use this satellite series for their own weather monitoring and weather forecasting.

![](http://pics.landcover100.com/pics//image/20211202020535.png)

### 1.2 Satellite chronology

The satellite currently in service is Himawari-8; Himawari-9 has been launched but is idle, and is expected to take over the work of Himawari-8 in 2022.

|  Satellite name  |      Launch date      |      End of work      |
| :------: | :----------------: | :----------------: |
| Himawari 1 | 14 July 1977 |    June 1989    |
| Himawari 2 | 11 August 1981 |   November 1987    |
| Himawari 3 | 3 August 1984  |    June 1995    |
| Himawari 4 | 6 September 1989  |    February 2000    |
| Himawari 5 | 18 March 1995 |    July 2005    |
| Himawari 6 | 26 February 2005 | 4 December 2015 |
| Himawari 7 | 18 February 2006 | 10 March 2017 |
| Himawari 8 | 7 October 2014 |        To date        |
| Himawari 9 | 2 November 2016 |        To date        |

### 1.3 Band parameters

Considering that Himawari-8 is currently in service, only the band information of this satellite is introduced:

Himawari-8 band information

| Wavelength (µm) | Band number | Spatial resolution (km) | Central wavelength (µm) |
| :----------: | :------: | :----------------: | :--------------: |
|     0.47     |    1     |         1          |     0.47063      |
|     0.51     |    2     |         1          |     0.51000      |
|     0.64     |    3     |        0.5         |     0.63914      |
|     0.86     |    4     |         1          |     0.85670      |
|     1.6      |    5     |         2          |      1.6101      |
|     2.3      |    6     |         2          |      2.2568      |
|     3.9      |    7     |         2          |      3.8853      |
|     6.2      |    8     |         2          |      6.2429      |
|     6.9      |    9     |         2          |      6.9410      |
|     7.3      |    10    |         2          |      7.3467      |
|     8.6      |    11    |         2          |      8.5926      |
|     9.6      |    12    |         2          |      9.6372      |
|     10.4     |    13    |         2          |     10.4073      |
|     11.2     |    14    |         2          |     11.2395      |
|     12.4     |    15    |         2          |     12.3806      |
|     13.3     |    16    |         2          |     13.2807      |

## 2. How to download the data

### 2.1 User registration

Enter the official website address of Himawari-8 and Himawari-9: https://www.eorc.jaxa.jp/ptree/index.html, and click register:

![](http://pics.landcover100.com/pics//image/20211202013031.png)

Enter your email twice and click confirm to submit (use a foreign email such as Gmail if possible):

![](http://pics.landcover100.com/pics//image/20211202013120.png)

Your email will contain an activation link; click to enter:

![](http://pics.landcover100.com/pics//image/20211202013554.png)

On the page you are taken to, scroll to the very bottom; there is a confirmation — click agree:

![](http://pics.landcover100.com/pics//image/20211202013621.png)

You will then enter the account information page; fill in your personal information:

<!-- The original image was a local file of the author and was not published with the repository; the old site cannot display it either: ![image-20211202013753900](C:\Users\CR\AppData\Roaming\Typora\typora-user-images\image-20211202013753900.png) -->

After filling it in, you will receive a confirmation email with the FTP address and the account and password,

![](http://pics.landcover100.com/pics//image/20211202014353.png)

At this point, the account registration is complete.

### 2.2 Data download

Now we need to download an FTP tool: FileZilla, whose download address is: filezilla-project.org:

![](http://pics.landcover100.com/pics//image/20211202014633.png)

Click to download the software and install it; after installation, open the software:

![](http://pics.landcover100.com/pics//image/20211202014723.png)

Click the position indicated by my arrow and fill in the protocol (FTP), the host address, the account name and the password,

![](http://pics.landcover100.com/pics//image/image-20211202014809132.png)

Click confirm to connect, and the download file directory appears on the right side of the window:

![](http://pics.landcover100.com/pics//image/20211202014933.png)

Select the time you need to download:

![](http://pics.landcover100.com/pics//image/20211202015152.png)

After selecting the time, drag the data on the right to the left to download it.

![](http://pics.landcover100.com/pics//image/20211202015240.png)

### 2.3 Data loading

After the data is downloaded, the NC data needs to be processed. Here I only display the NC data: drag the downloaded data into GIS software:

![](http://pics.landcover100.com/pics//image/20211202015545.png)

Select the band you need to display and the data can be displayed:

![](http://pics.landcover100.com/pics//image/20211202015618.png)

### 2.4 Other addresses

The above is the download of the original data. There is also the Himawari-8 gridded (latitude/longitude coordinated and geometrically corrected) version 02 (V20190123) dataset, which does not require registration and can be downloaded directly

Download addresses:

[ftp://hmwr829gr.cr.chiba-u.ac.jp/](ftp://hmwr829gr.cr.chiba-u.ac.jp/)

 [ftp://hmwr829gr.cr.chiba-u.ac.jp/gridded/FD/V20190123/](ftp://hmwr829gr.cr.chiba-u.ac.jp/gridded/FD/V20190123/)

This dataset provides the ext (extension), vis (visible), tir (thermal infrared) and sir (shortwave infrared) bands

![](http://pics.landcover100.com/pics//image/20211117231958.png)

## Related datasets

- [GK2A — South Korea's New-Generation Weather Satellite](/en/pages/5470fc/)
- [The AVHRR Sensor (NOAA)](/en/pages/a672ed/)
- [The MODIS Sensor](/en/pages/fac59b/)
- [China–Brazil Earth Resources Satellite (CBERS)](/en/pages/f0ee44/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://www.eorc.jaxa.jp/ptree/index.html，点击注册： -->
