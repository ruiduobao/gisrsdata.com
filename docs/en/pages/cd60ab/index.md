---
title: "Gaofen (GF) Satellite Series"
date: 2021-12-09 22:06:43
---

# Gaofen (GF) Satellite Series

## What this dataset is

This page covers China's **Gaofen (GF) satellite series**. "Gaofen" is the China High-resolution Earth Observation System, one of the 16 major national science and technology projects, set up to build a self-controlled satellite fleet with high temporal, spatial and spectral resolution. From the project's start in 2010 to 2021, dozens of related satellites had been launched.

The page goes through Gaofen-1 to Gaofen-14 and the Gaofen Multimode satellite one by one: a launch chronology, orbit and sensor parameters for each satellite (mostly given as parameter screenshots), where the data can be downloaded and what it costs, plus ENVI processing workflows for Gaofen-5 AHSI hyperspectral data and Gaofen-7 stereo mapping data.

## Resolution and specifications

- Gaofen-1: 2 m panchromatic / 8 m multispectral cameras, plus 16 m multispectral wide-field cameras
- Gaofen-2: nadir spatial resolution down to 0.8 m, with 1 m panchromatic and 4 m multispectral cameras
- Gaofen-3: C-band multi-polarisation synthetic aperture radar (SAR), 1 m resolution
- Gaofen-4: geostationary orbit, 50 m visible / 400 m mid-wave infrared, swath over 400 km
- Gaofen-5: 330 spectral channels (400–2500 nm) at 60 km swath and 30 m spatial resolution
- Gaofen-6: 2 m panchromatic / 8 m multispectral camera with 90 km swath; 16 m wide-field camera with 800 km swath
- Gaofen-7: better than 0.8 m panchromatic stereo imagery and 3.2 m multispectral imagery, 20 km swath

## What you can use it for

- Land surveys, urban planning, land-rights confirmation and road network design
- Crop yield estimation and agricultural monitoring (networked GF-1 + GF-6 revisit is 2 days)
- Disaster prevention, mitigation and emergency observation (GF-4 staring imaging, GF-3 all-weather radar)
- Hyperspectral observation of land and atmosphere (GF-5 greenhouse-gas, trace-gas and aerosol instruments)
- 1:10,000 stereo mapping (GF-7 stereo camera plus laser altimeter)

## 1. Data introduction

### 1.1 Satellite introduction

The Gaofen satellite series all belong to the Gaofen special project. The full name of the project is the Major Special Project of the China High-resolution Earth Observation System, one of the 16 major national science and technology projects established by the *Outline of the National Medium- and Long-term Science and Technology Development Plan (2006–2020)*. The original intention of the project was to build a complete, self-controlled satellite series with high temporal resolution, high spatial resolution and high spectral resolution. From the project's implementation in 2010 to 2021, dozens of related satellites had been launched in total.

![](http://pics.landcover100.com/pics//image/20211209231437.png)

Advantages: self-controlled, high resolution of all kinds (temporal, spatial, etc.), and a complete satellite system;

Disadvantages: relatively low image quality, no multi-level products, and a low degree of data sharing.

### 1.2 Satellite chronology

The Gaofen satellite series has many satellites, and the same satellite series may consist of several satellites. Here the launch times of the Gaofen satellite series launched so far are compiled.

|   Satellite name   | Launch date (timed by the first satellite) | End of work | Satellite positioning                 |
| :--------: | :----------------------: | :------: | ------------------------ |
|  Gaofen-1  |      26 April 2013       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-2  |      19 August 2014       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-3  |      10 August 2016       |   To date   | Ordinary radar satellite             |
|  Gaofen-4  |      29 December 2015       |   To date   | Optical remote sensing satellite in synchronous orbit   |
|  Gaofen-5  |      9 May 2018       |   To date   | Optical remote sensing satellite for land and atmosphere |
|  Gaofen-6  |       2 June 2018       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-7  |      3 November 2019       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-8  |      26 June 2015       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-9  |      14 September 2015       |   To date   | Ordinary optical remote sensing satellite         |
|  Gaofen-10  |      5 October 2019       |   To date   | Ordinary radar satellite             |
| Gaofen-11 |      31 July 2018       |   To date   | Ordinary optical remote sensing satellite         |
| Gaofen-12 |      28 November 2019      |   To date   | Ordinary radar satellite             |
| Gaofen-13 |      12 October 2020      |   To date   | Ordinary optical remote sensing satellite         |
| Gaofen-14 |      6 December 2020       |   To date   | Optical stereo mapping satellite         |
|  Gaofen Multimode  |       3 July 2020       |   To date   | Ordinary optical remote sensing satellite         |

## 2. Gaofen-1

![](http://pics.landcover100.com/pics//image/20211210010221.png)
The Gaofen-1 satellite series contains four satellites. The first satellite of the series was launched in 2013, and afterwards, in 2018, the same-model Gaofen-1 02, 03 and 04 satellites were launched in a "one rocket, three satellites" manner. This satellite series carries two 2 m resolution panchromatic and 8 m resolution multispectral cameras, and four 16 m resolution multispectral cameras.
![Jingpo Lake in Heilongjiang photographed by Gaofen-1](http://pics.landcover100.com/pics/20222208/62a0bf7a31dbe.jpg)
(The figure above is Jingpo Lake in Heilongjiang photographed by Gaofen-1)
![The Sanjiang Plain photographed by Gaofen-1](http://pics.landcover100.com/pics/20222208/62a0bff8c5796.webp)
(The figure above is the Sanjiang Plain photographed by Gaofen-1)

### 2.1 Detailed information

#### 2.1.1 Orbit parameters

![](http://pics.landcover100.com/pics//image/20211209233044.png)

#### 2.1.2 Sensor parameters

![](http://pics.landcover100.com/pics//image/20211209233121.png)

### 2.2 Data download

#### 2.2.1 Data query

Natural Resources Satellite Remote Sensing Cloud Service Platform (http://www.sasclouds.com/chinese/home/)

China Centre for Resources Satellite Data and Application (http://www.cresda.com/CN/)

Land Observation Satellite Data Service Platform (http://36.112.130.153:7777/DSSPlatform/productSearch.html)

![](http://pics.landcover100.com/pics//image/20211209235327.png)

#### 2.2.2 Data download

The 2 m resolution Gaofen-1 data is generally not provided for free download.

But research institutes and universities can contact the authorities to apply for data, and can generally obtain it after signing a confidentiality agreement.

Commercial use requires purchase; prices vary from place to place — generally each scene costs from 440 yuan (tax included), and you can look for an agent.

What can currently be used for free is the imagery taken by the 16 m wide-field camera WFV; the application address is: http://36.112.130.153:7777/DSSPlatform/index.html.

![](http://pics.landcover100.com/pics//image/20211209235903.png)

First enter the official website and find the register button:

![](http://pics.landcover100.com/pics//image/20211210000559.png)

Fill in the relevant information and wait for review.

![](http://pics.landcover100.com/pics//image/20211210000659.png)

If your account is not reviewed within a week, you can consider contacting the authorities by phone or email:

![](http://pics.landcover100.com/pics//image/20211210001450.png)

After the account review is passed, log in to enter the download interface:

![](http://pics.landcover100.com/pics//image/20211210001612.png)

Note that before downloading imagery you must choose a browser that supports Adobe Flash; do not use the Chrome browser. In the data source interface, select the WFV 16 m data of the Gaofen-1 satellite and filter by time and study area.

![](http://pics.landcover100.com/pics//image/20211210001840.png)

After the conditions are filtered, click query; after a few seconds the browser will show the corresponding results. Select the data you need, then "Order now":

![](http://pics.landcover100.com/pics//image/20211210002126.png)

Enter the shopping cart and you will see your ordered data,

![](http://pics.landcover100.com/pics//image/20211210002431.png)

Select the corresponding data, move the mouse wheel to the bottom of the shopping cart, and click Generate Order:

![](http://pics.landcover100.com/pics//image/20211210002530.png)

Then fill in the order name and click Submit Order:

![](http://pics.landcover100.com/pics//image/20211210002623.png)

After the order is approved, enter "Order Management" and wait for the download link:

![](http://pics.landcover100.com/pics//image/20211210002704.png)

![](http://pics.landcover100.com/pics//image/20211210002809.png)

After the data processing is completed, an FTP download link will appear:

![](http://pics.landcover100.com/pics//image/20211210002909.png)

Copy the download link and download. Using the IDM downloader is recommended:

![](http://pics.landcover100.com/pics//image/20211209235257.png)

After the imagery is downloaded, extract it and you can see the 16 m resolution imagery:

![](http://pics.landcover100.com/pics//image/20211210003131.png)

#### 2.2.3 Data preprocessing

If you downloaded the 16 m resolution WFV data, the preprocessing workflow is:

![](http://pics.landcover100.com/pics//image/20211210003532.png)

WFV preprocessing reference video address: https://www.bilibili.com/video/BV1bf4y1i7qS?from=search&seid=4604478389721358871&spm_id_from=333.337.0.0

If you downloaded the 2 m/8 m resolution PMS data, the preprocessing steps are:

![](http://pics.landcover100.com/pics//image/20211210003826.png)

PMS preprocessing reference video address: https://www.bilibili.com/video/BV1kz4y1U7Mn?from=search&seid=4604478389721358871&spm_id_from=333.337.0.0

## 3. Gaofen-2

The Gaofen-2 satellite (GF-2) was successfully launched on 19 August 2014; it is the first civil optical remote sensing satellite independently developed by China with a spatial resolution better than 1 metre. The satellite carries a 4-metre multispectral camera and two high-resolution 1-metre panchromatic cameras.

![](http://pics.landcover100.com/pics//image/20211210004441.png)

Therefore, the nadir spatial resolution of Gaofen-2 can reach 0.8 metres

![Yongshu Reef in Hainan photographed by Gaofen-2](http://pics.landcover100.com/pics/20222209/62a0c7eaed73c.webp)

(The figure above is Yongshu Reef in Hainan photographed by Gaofen-2)

![Dishui Lake in Shanghai photographed by Gaofen-2](http://pics.landcover100.com/pics/20222209/62a0c82223f93.webp)

(The figure above is Dishui Lake in Shanghai photographed by Gaofen-2)

### 3.1 Orbit parameters

![](http://pics.landcover100.com/pics//image/20211210004555.png)

### 3.2 Sensor parameters

![](http://pics.landcover100.com/pics//image/20211210004645.png)

The Gaofen-2 satellite has no free data; the price of each scene of imagery on the market is roughly 660–880 yuan (tax included, for reference only).

If you want to try out GF-2 imagery, you can go to the National Science and Technology Resource Sharing Service Platform to download 4 scenes of free data.

Website: https://data.tpdc.ac.cn/en/data/1b2ebe66-8389-4c9f-9756-1b29d83f851f/?q=GF-2

![](http://pics.landcover100.com/pics//image/20211210005242.png)

## 4. Gaofen-3

![](http://pics.landcover100.com/pics//image/20211210010106.png)

The Gaofen-3 satellite (GF-3) was successfully launched on 10 August 2016; it is China's first C-band multi-polarisation synthetic aperture radar (SAR) satellite with a resolution of 1 metre. Gaofen-3 is the first large-scale, large-wingspan satellite of China in low Earth orbit: the satellite's antenna is 15 metres long, and with the two solar wings unfolded, the satellite's wingspan reaches 18 metres.

![The Antarctic sea area photographed by Gaofen-3](http://pics.landcover100.com/pics/20222209/62a0c89166584.webp)

(The figure above is the Antarctic sea area photographed by Gaofen-3)

![The Kashgar region of Xinjiang photographed by Gaofen-3](http://pics.landcover100.com/pics/20222209/62a0c95443eda.webp)

(The figure above is the Kashgar region of Xinjiang photographed by Gaofen-3)

The detailed parameters of the Gaofen-3 satellite are as follows:

![](http://pics.landcover100.com/pics//image/20211210005611.png)

This satellite also provides no free data or sample data.

![](http://pics.landcover100.com/pics//image/20211210011239.png)

If this satellite is updated later and its data can be downloaded, I will add it on this website (gisrsdata.com)

![](http://pics.landcover100.com/pics//image/fc53527ee9a79dbc1ce5851deec2931.png)

## 5. Gaofen-4

![](http://pics.landcover100.com/pics//image/20211210010401.png)

The Gaofen-4 satellite (GF-4) was successfully launched on 29 December 2015 at the Xichang Satellite Launch Center; it is China's first geostationary-orbit remote sensing satellite, carrying a staring camera with visible 50 m / mid-wave infrared 400 m resolution and a swath of more than 400 km. It images in an area-array staring manner and has visible, multispectral and infrared imaging capability, with a design life of 8 years. Through pointing control, it observes China and its surrounding regions.

![Typhoon "Bavi" photographed by Gaofen-4](http://pics.landcover100.com/pics/20222209/62a0cb4de0b81.webp)

(The figure above is Typhoon "Bavi" photographed by Gaofen-4)

![The forest fire in Qinyuan County, Shaanxi, photographed by Gaofen-4](http://pics.landcover100.com/pics/20222209/62a0cc5c263ac.webp)

(The figure above is the forest fire in Qinyuan County, Shaanxi, photographed by Gaofen-4)

### 5.1 Orbit parameters

![](http://pics.landcover100.com/pics//image/20211210010432.png)

### 5.2 Sensor parameters

![](http://pics.landcover100.com/pics//image/20211210010457.png)

### 5.3 Data download

Gaofen-4 data can be downloaded for free. It is also on the Land Observation Satellite Data Service Platform (http://36.112.130.153:7777/DSSPlatform/productSearch.html); for downloading the data, please refer to section 2.2, the Gaofen-1 data download.

![](http://pics.landcover100.com/pics//image/20211210011047.png)

## 6. Gaofen-5

![](http://pics.landcover100.com/pics//image/20211210011436.png)

The Gaofen-5 satellite (GF-5) was successfully launched on 9 May 2018; it is the world's first satellite to carry out comprehensive observation of both land and atmosphere at the same time. At a 60 km swath and 30 m spatial resolution, it can acquire 330 spectral channels in the spectral range from visible light to shortwave infrared (400–2500 nm) — a colour range nearly 9 times wider than that of an ordinary camera and nearly a hundred times more colour channels. The satellite carries 6 payloads for the first time: the Advanced HyperSpectral Imager (AHSI), the Visual and Infrared Multispectral Sensor (VIMS), the Greenhouse gas Monitoring Instrument (GMI), the Environment Monitoring Instrument (EMI), the Directional Polarization Camera (DPC) and the Atmospheric Infrared Ultraspectral Sounder (AIUS).

![The west coast of Australia photographed by Gaofen-5](http://pics.landcover100.com/pics/20222209/62a0ccd6ae2e3.webp)

(The figure above is the west coast of Australia photographed by Gaofen-5)

![Guangzhou photographed by Gaofen-5](http://pics.landcover100.com/pics/20222209/62a0cd1c644e9.webp)

(The figure above is Guangzhou photographed by Gaofen-5)

### 6.1 Related parameters

#### Orbit parameters

| **Parameter**     | **Value**         |
| ------------ | ---------------- |
| Orbit type     | Sun-synchronous regression orbit |
| Orbit altitude     | 705km            |
| Inclination         | 98.203°          |
| Orbital period     | 98.723           |
| Descending node local time | 13:30            |
| Regression cycle     | 51 days             |
| Eccentricity       | 0.001            |

#### Spectral parameters

![](http://pics.landcover100.com/pics//image/20211210011636.png)

### 6.2 Data download

At present, the commonly used download addresses are mainly the following two:

High Resolution Earth Observation System grid platform:

https://www.cheosgrid.org.cn/app/search/search.htm

Land Observation Satellite Data Service:

http://data.cresda.com:90/#/home

### 6.3 Data processing

#### Data organisation

The Gaofen-5 ground processing system routinely produces L1-level product data. The L1-level product of the AHSI payload is radiance data obtained by preprocessing and radiometric correction of the L0-level data. The main file of the AHSI L1-level product is in GeoTiff format, and the product data package includes the GeoTiff data file, an xml description file, an RPC parameter file, a browse image file, a coverage vector file, an observation geometry angle file and a calibration coefficient file.

#### Naming rules

The names of all files in the GF-5 satellite AHSI product data package for the Earth observation payloads have the same main part and differ only in suffix. The fields of the main part of the file name are separated by underscores, for example:

GF5_AHSI_E121.9_N42.9_20191017_000001_L10000100881

![Table: AHSI product file name field description table](http://pics.landcover100.com/pics///6256cd44f17eb.png)

#### Processing workflow

Taking a scene of L1-level Gaofen-5 AHSI data acquired on 23 April 2019 as an example, its processing workflow in ENVI is introduced, including data opening, radiometric calibration, FLAASH atmospheric correction and orthorectification.

![Gaofen-5 workflow](http://pics.landcover100.com/pics///6256cdcf04188.png)

AHSI L1-level data preprocessing workflow

Workflow notes:

1. The AHSI L1-level data has undergone radiometric correction, bad-pixel repair, spectral correction and other processing, but no systematic geometric correction; however, with its own RPC and other observation geometry parameters and with terrain-corrected Landsat 8 data as the reference image, orthorectification can be completed;
2. In general, hyperspectral data is widely used for quantitative remote sensing applications, for which radiometric calibration and atmospheric correction are necessary steps. For some non-quantitative remote sensing applications, such as land-use type classification and visual interpretation, the radiometric calibration (not radiometric calibration in the true sense) and atmospheric correction steps can also be skipped. That is to say, for this kind of application the AHSI data can be used directly without preprocessing.

Detailed processing

##### **Opening the data**

There are two commonly used ways to open data. One is for sensor types natively supported by ENVI, which can be opened by dragging the corresponding file into the view window; the other is to open it using the menu bar or toolbar. Below we use the second method.

1) Start ENVI, and at the same time extract the GF5 AHSI raw data file in the material package;

2) Through the menu bar File -> Open As -> China Satellites -> GF-5, in the dialog box that pops up, select the file GF5_AHSI_E125.88_N47.06_20190423_005092_L10000041791.xml to open the data.

Note: opening the data uses the **Chinese domestic satellite support tool**, which can be installed in the ENVI App Store; please refer to:

www.enviidl.com/appstore

##### **Radiometric calibration**

1) In the Toolbox, select Radiometric Correction -> Radiometric Calibration; in the Data Selection dialog box that pops up, select the AHSI hyperspectral data and click OK;

2) In the Radiometric Calibration parameter settings panel, directly click the Apply FLAASH Settings button; the other parameters will be automatically adjusted to the data input format required by the FLAASH atmospheric correction;

3) Set the output path and file name of the radiometric calibration result;

4) Click OK to start execution; after the calibration ends, the result is automatically loaded into the Data Manager.

![Radiometric calibration](http://pics.landcover100.com/pics///6256ce58b6813.png)

Figure 2 The Radiometric Calibration parameter settings panel

##### **Atmospheric correction**

**Step 1: FLAASH atmospheric correction**

1) In the Toolbox, open /Radiometric Correction/Atmospheric Correction Module/FLAASH Atmospheric Correction; the FLAASH Atmospheric Correction Model Input Parameters panel pops up.

2) In the basic parameter settings panel, the upper part is mainly used to set the data input and output:

- Input Radiance Image: select the result of the radiometric calibration in the previous step;
- Radiance Scale Factors: select Use single scale factor for all bands and keep the default value 1

Note: the unit of the original radiometric calibration result is W·m-2·sr-1·μm-1, while FLAASH requires the input radiance data unit to be μW·cm-2·sr-1·nm-1 — the two differ by exactly a factor of 10, and we already did the Scale Factor unit conversion during radiometric calibration, so keep the default;

- Output Reflectance File: set the output path and file name of the surface reflectance data after atmospheric correction;
- Output Directory for FLAASH Files: the storage path of other files generated during the correction; by default it is under the current user's system temporary folder — if that folder has no permission or the disk space is insufficient, it is recommended to change it to another disk, otherwise an error with code 102 will occur;
- Rootname for FLAASH Files: the prefix of the output file names; it can be left blank.

So far the upper part of the parameters has been set. The middle part is mainly used to set parameters related to the image and the sensor:

- Scene Center Location: the latitude and longitude of the image centre;
- Sensor Type: the sensor type; keep the default UNKNOWN-HSI;
- Sensor Altitude (km): the sensor altitude, 705 km (ENVI does not fill it in by default; enter it manually);
- Ground Elevation (km): the average ground elevation of the area corresponding to the image. Enter 0.194 here; note that the unit is km;
- Pixel Size (m): the pixel size, 30 m;
- Flight Date: the image acquisition time, obtained automatically.

The middle part has been set. The lowest part contains the atmospheric model and aerosol retrieval parameters:

- Atmospheric Model: the atmospheric model, generally determined by the image centre latitude and the acquisition month with the help of the help documentation. Here select Sub-Arctic Summer;
- Water Retrieval: whether to perform water vapour retrieval; select Yes, and the Water Absorption Feature option below is activated, with three options of 1135/940/820 nm to choose from; 1135 nm is recommended. Keep the default here;
- Aerosol Model: the aerosol model, with four options: Rural, Urban, Maritime and Tropospheric. Observing the image, it can be found that the image is located in a suburb; select Rural here;
- Aerosol Retrieval: the aerosol retrieval method, which estimates the image aerosol content and average visibility using the dark-pixel reflectance ratio model, with three options: None, 2-Band (K-T) and 2-Band Over Water. Select 2-Band (K-T) here;
- Initial Visibility (km): the initial visibility. Set it according to the atmospheric conditions when the image was acquired; if the aerosol cannot be retrieved, this value will be used as the initial value in the atmospheric correction. Keep the default here;
- Spectral Polishing: spectral smoothing. Keep the default Yes;
- Width (number of bands): the size of the spectral smoothing window. The larger the value, the smoother the spectrum of the output reflectance data; odd values are slightly more computationally efficient than even values. Keep the default here.
- Wavelength Recalibration: input wavelength calibration. ENVI automatically calibrates the AVIRIS, HYDICE, HyMap, HYPERION, CASI and AISA sensors; other hyperspectral sensors need an additional spectrometer definition file. Keep the default No here.

So far the basic parameter panel has been fully set; the settings are shown in the figure:

![FLAASH atmospheric correction basic parameter settings panel](http://pics.landcover100.com/pics///6256cf9bdd00b.png)

3) The hyperspectral parameter settings panel, used to set the water vapour and aerosol retrieval channels:

- At the bottom of the basic parameter settings panel, click Hyperspectral Settings… to open the hyperspectral parameter settings panel;
- Select Channel Definitions by: the source of the channel parameters. Keep the default setting Automatic Selection here; FLAASH automatically selects the channel definitions, which are automatically assigned by FLAASH according to the spectral characteristics of the data.

4) The advanced parameter settings panel:

- In the basic parameter settings panel, click Advanced settings… at the lower right to open the advanced parameter settings panel; the parameters in the left parameter box are generally kept at their defaults. For the parameters in the right parameter box:

- Use Tiled Processing: whether to use tiled processing. The default is Yes; tiling is recommended, and the tile size (Tile Size) can be determined by the computer's memory, can be set to 75% of the installed memory, and defaults to 100 M or larger than the cache size (Cache Size) set in Classic. For images containing many 0 values, the tile size should not be set too small, to avoid errors caused by all pixel values in a tile being 0. Select No here — no tiling (the computer's physical memory is 16 G);
- Keep the other parameters at their defaults; after setting the parameters, click OK.

So far the advanced parameter settings panel has been set, as shown in the figure below:

![FLAASH atmospheric correction advanced parameter settings panel](http://pics.landcover100.com/pics///6256cfc6ba1cc.png)

5) In the basic parameter settings panel, click the Apply button at the lower left; the FLAASH Atmospheric Correction panel pops up showing the processing progress. After the processing ends, a simple statistics panel pops up, indicating that the atmospheric correction is finished.

![Figure 5 FLAASH atmospheric correction result panel](http://pics.landcover100.com/pics///6256cfe20b850.png)

So far the atmospheric correction is finished. The surface reflectance data after correction is stored in the set Output Reflectance File path, and the other result files are stored in the set Output Directory for FLAASH Files path.

**Step 2: Viewing the results**

Whether the atmospheric correction result is correct can be checked by viewing the spectral curves of typical ground objects; generally the vegetation spectral curve is chosen. The specific operations are as follows:

1) In the Data Manager, select the FLAASH atmospheric correction result, right-click and select Load CIR to load and display it in standard false-colour composite;

2) In the toolbar, click the icon below or use the shortcut Alt + Z; the Spectral Profile panel pops up, showing the spectral curve of the centre pixel of the view;

![](http://pics.landcover100.com/pics///6256d006b2615.png)

3) In the Layer Manager, select the radiometric calibration data layer, click the icon above the toolbar again, and open another Spectral Profile panel;

4) Move the positioning box in the view window and select a pixel with dense vegetation cover to view the spectral curves at that pixel before and after atmospheric correction. For example, when the pixel coordinates 614,751 are entered in Go To in the toolbar, the vegetation spectral curves before and after at the positioned pixel are as shown in the figure below; it can be seen that the FLAASH atmospheric correction basically eliminated the influence of the atmosphere;

5) Similarly, view the spectral curves before and after atmospheric correction for several vegetation pixels in different areas to make sure the results are correct.

![Comparison of vegetation spectral curves before and after FLAASH atmospheric correction](http://pics.landcover100.com/pics///6256d02ba940d.png)

##### **Orthorectification**

The AHSI L1 level of Gaofen-5 includes an RPC file. After radiometric calibration, atmospheric correction and other processing, ENVI can still keep the metadata information to the greatest extent and will automatically embed the RPC into the processing result (in the hdr header file). In the Layer Manager, right-click the atmospheric correction result file and select View Metadata to open the metadata viewing panel, where the RPC information can be seen. Below, the RPC orthorectification of the atmospheric correction result is carried out.

Note: if you are not doing quantitative applications, you can skip radiometric calibration and atmospheric correction and directly orthorectify the opened raw data.

![Image RPC information viewing tab](http://pics.landcover100.com/pics///6256d045a8822.png)

The orthorectification in this topic uses the RPC orthorectification tool based on automatic point finding from a reference image; learn how to use this tool. The reference image used is 30 m Landsat 8 multispectral data (clipped from 1 scene), and the DEM uses 30 m Aster GDEM V2 data.

1) Open the reference image LC81180272018111LGN00_mul.dat and the DEM data ASTGTM2_N47E126_dem.tif in the folder "……\ 103-Processing topic: satellite hyperspectral data processing\ 02-Gaofen-5 AHSI data processing\2-Orthorectification" respectively;

2) Click /Geometric Correction/Orthorectification/RPC Orthorectification Using Reference Image to open the RPC orthorectification tool based on a reference image; set the data reading/writing and parameters on the panel:

- Input Raster: the image to be corrected that has RPC information. Select the atmospheric correction result obtained in the previous step;
- Input Reference Raster: the reference image with accurate geographic position information. Select LC81180272018111LGN00_mul.dat;
- Input DEM Raster: the DEM data covering the area of the image to be corrected. Select ASTGTM2_N47E126_dem.tif;
- DEM Is Height Above Ellipsoid: whether the DEM data is ellipsoidal height. Aster_DEM is ellipsoidal height, so select Yes;

Note: if the global 900 m resolution DEM that comes with ENVI is used here, follow the default No.

- Requested Number of GCPs: 100, the maximum number of control points to be collected;
- Search Windows Size: 351, the search window size; in theory the larger the window, the higher the point-finding accuracy and the longer the time.
- Output Coordinate System: optional; if not set, the orthorectification result output is in the UTM WGS84 coordinate system;
- Output Pixel Size: X: 30, Y: 30.

Note: the output pixel size is optional; if not set, the output pixel size is the average pixel size automatically calculated from the RPC. Manually setting the resolution of the output data is recommended.

- Image Resampling: the resampling method, defaulting to bilinear interpolation (Bilinear); using Cubic Convolution with higher precision is recommended;
- Grid Spacing: the pixel grid spacing. Keep the default 10; the larger this value, the faster the correction speed and the lower the precision.
- Output Raster: the output path and file name of the orthorectification result. The software sets it automatically; it can be modified manually;
- Output GCPs: the output path and file name of the control point file. The software sets it automatically; it can be modified manually;

3) After setting the parameters, click OK to start execution.

![RPC Orthorectification Using Reference Image parameter settings panel](http://pics.landcover100.com/pics///6256d0604633f.png)

Display the orthorectified result and the reference image respectively, open the see-through window, and compare them.

![Comparing the registration of the orthorectified image and the reference image](http://pics.landcover100.com/pics///6256d088c8470.png)

In the Toolbox, open the /Geometric Correction/Orthorectification/RPC Orthorectification Workflow tool; you can import the automatically generated control point file from before and view the accuracy of the automatically found control points — in this example the GCP error is CE95 = 26.88 metres, less than one pixel. The GCP points can also be modified manually.

![RPC Orthorectification Workflow tool](http://pics.landcover100.com/pics///6256d0a39a27d.png)

## 7. Gaofen-6

![](http://pics.landcover100.com/pics//image/20211210012850.png)

The Gaofen-6 satellite (GF-6) was successfully launched on 2 June 2018. It is configured with a 2 m panchromatic / 8 m multispectral high-resolution camera and a 16 m multispectral medium-resolution wide-field camera; the 2 m panchromatic / 8 m multispectral camera has an observation swath of 90 km, and the 16 m multispectral camera has an observation swath of 800 km. After the GF-6 satellite and the GF-1 satellite operate as a network, the temporal resolution of remote sensing data acquisition will be shortened from 4 days to 2 days.

![The Hong Kong–Zhuhai–Macao Bridge photographed by Gaofen-6](http://pics.landcover100.com/pics/20222209/62a0cd7352a97.webp)

(The figure above is the Hong Kong–Zhuhai–Macao Bridge photographed by Gaofen-6)

![Cangshan and Erhai in Yunnan photographed by Gaofen-6](http://pics.landcover100.com/pics/20222209/62a0cdcf4984d.webp)

(The figure above is Cangshan and Erhai in Yunnan photographed by Gaofen-6)

### 7.1 Satellite parameters

![](http://pics.landcover100.com/pics//image/20211210013230.png)

### 7.2 Data download

The 2 m/8 m data does not support downloading for the time being; the 16 m wide-field camera supports downloading — please refer to **section 2.2, the Gaofen-1 data download method**.

## 8. Gaofen-7

![](http://pics.landcover100.com/pics//image/20211210013535.png)

The Gaofen-7 satellite (GF-7) was successfully launched on 3 November 2019 and officially put into use in August 2020. Gaofen-7 is China's first civil sub-metre high-resolution optical transmission-type stereo mapping satellite, realising three-dimensional observation of the Earth's surface.

The satellite operates in a sun-synchronous orbit with a design life of 8 years. Its two-line-array stereo camera can effectively acquire panchromatic stereo imagery with a 20 km swath and a resolution better than 0.8 m, and multispectral imagery with 3.2 m resolution. Its two-beam laser altimeter observes the ground at a frequency of 3 Hz, with a ground footprint diameter of less than 30 m, and acquires full-waveform data at a sampling frequency higher than 1 GHz. Through the composite mapping mode of the stereo camera and the laser altimeter, the satellite realises 1:10,000 scale stereo mapping.

![Three-dimensional stereo scene of Mount Everest by Gaofen-7](http://pics.landcover100.com/pics/20222209/62a0ce5504ce5.webp)

(The figure above is the three-dimensional stereo scene of Mount Everest by Gaofen-7)

### 8.1 Orbit parameters

![](http://pics.landcover100.com/pics//image/20211210013612.png)

### 8.2 Sensor parameters

![](http://pics.landcover100.com/pics//image/20211210013651.png)

This data **is not provided for free download**.

### 8.3 Processing workflow

The preprocessing of Gaofen-7 L1A-level data includes orthorectification and image fusion processing, as shown in the flowchart below

![Gaofen-7 processing workflow](http://pics.landcover100.com/pics///6256ca232ee6f.png)

#### Opening the data

Gaofen-7 L1A-level data has two formats: forward-view panchromatic / backward-view panchromatic-multispectral in one compressed package (lacking calibration parameters); and forward-view panchromatic / backward-view panchromatic / backward-view multispectral in separate compressed packages (providing calibration parameters). The files in the compressed packages also differ; the processing methods of the two formats are basically similar.

Below is the file composition of an extracted backward-view multispectral package.

![Files after extraction](http://pics.landcover100.com/pics///6256ca9778248.png)

Below is the file composition after extracting a package containing forward-view panchromatic / backward-view panchromatic / backward-view multispectral.

Note: the mosaic part is the latitude and longitude information in the file name.

We take the latter format as an example to introduce the processing workflow.

(1) Select Open As -> China Satellites -> GF-7. Select the corresponding *-BWDMUX.xml and *-BWDPAN.xml files to open.

(2) In the ENVI layer manager, right-click and select ViewMeta to open the metadata information. You can see that metadata information including the rpc file, central wavelength and imaging time is automatically opened.

Note: for the first format, select and open the xml file without "Check".

#### **Panchromatic/multispectral orthorectification**

The L1A level of Gaofen-7 includes an RPC file, and the /Geometric Correction/Orthorectification/RPC Orthorectification Workflow tool can be used directly for orthorectification. Because control point data is lacking, below is the orthorectification without control points of the multispectral/panchromatic data results.

##### **Gaofen-7 multispectral image orthorectification**

(1) In the Toolbox, start the /Geometric Correction/Orthorectification/RPC Orthorectification Workflow tool.

(2) In the File Selection panel:

- Input File: select the multispectral data;
- DEM File: by default select the DEM file that comes with ENVI (900 m); click Browse to select a higher-precision DEM file.

(3) Click Next; in the RPC Refinement step, open the Advanced panel and set the parameters.

- Output Projection: UTM Zone 49N (the default output projection information is UTM; click the Browse button to change it)
- Output Piexl Size: 2.6 m;

Note: the default calculated average resolution is 2.5 metres; the officially published processing effect figure of 2.6 metres is used as reference.

- Image Resampling: Cubic Convolution;
- Grid Spacing: 10. The grid size of the orthorectification; the larger the grid, the faster the data processing and the lower the corresponding precision.

(4) In the Exports panel, select the output path and file name (by default the suffix _rpcortho is added to the output file name).

(5) Click Finish to execute the processing.

##### **Gaofen-7 panchromatic image orthorectification**

Use the same method to orthorectify the Gaofen-2 panchromatic data (as written in the original).

(1) In the Toolbox, start the /Geometric Correction/Orthorectification/RPC Orthorectification Workflow tool.

(2) In the File Selection panel:

- Input File: select the panchromatic data;
- DEM File: by default select the DEM file that comes with ENVI (900 m); click Browse to select a higher-precision DEM file.

(3) Click Next; in the RPC Refinement step, open the Advanced panel and set the parameters.

- Output Projection: UTM Zone 49N (the default output projection information is UTM; click the Browse button to change it)
- Output Piexl Size: 0.65 m;

Note: the default calculated average resolution is 0.63 metres; the officially published processing effect figure of 0.65 metres is used as reference.

- Image Resampling: Cubic Convolution;
- Grid Spacing: 10. The grid size of the orthorectification; the larger the grid, the faster the data processing and the lower the corresponding precision.

(4) In the Exports panel, select the output path and file name (by default the suffix _rpcortho is added to the output file name).

(5) Click Finish to execute the processing.

#### **Image fusion**

(1) In the Toolbox, start /Image Sharpening/Gram-Schmidt Pan Sharpening Classic and select the orthorectified Gaofen-7 multispectral and panchromatic images respectively;

(2) Set the Data Ignore Value to 0, select the output path and file name, and keep the rest at their defaults;

(3) Click OK to execute.

![Gram-Schmidt Pan Sharpening Classic panel](http://pics.landcover100.com/pics///6256cb5f343ba.png)

#### Browsing the results

Open the image fusion result and you can see that the building textures of the Gaofen-7 fused image are very clear, and the true-colour composite effect of the multispectral data is very realistic.

![Fusion effect comparison](http://pics.landcover100.com/pics///6256cb9b570f6.png)!![Fusion effect comparison](http://pics.landcover100.com/pics///6256cc232e4e3.png)

![Gaofen-7 fusion effect comparison](http://pics.landcover100.com/pics///6256cbbf13e80.png)

Figure: left — multispectral true-colour composite, right — fused image true-colour composite

As in the figure below, a standard false-colour composite image: it can be seen that the spectral curves of the same point are very close.

![Gaofen-7 fusion effect comparison](http://pics.landcover100.com/pics///6256cbe492e0f.png)

Figure: left — multispectral standard false-colour composite, right — fused image standard false-colour composite

## 9. Gaofen-8 to Gaofen-14

No detailed parameters of this satellite series were found on Chinese websites or in the literature; if found, this section will be updated. Here only a brief introduction to these satellites is given:

### 9.1 Gaofen-8

The Gaofen-8 satellite is an optical remote sensing satellite arranged by the National Science and Technology Major Project of the High-resolution Earth Observation System, mainly used in fields such as land surveys, urban planning, land-rights confirmation, road network design, crop yield estimation and disaster prevention and mitigation [1], and can provide information support for the implementation of the "Belt and Road" strategy. At 14:22 on 26 June 2015, the Gaofen-8 satellite was successfully launched at the Taiyuan Satellite Launch Center in China and the satellite smoothly entered its intended orbit.

### 9.2 Gaofen-9

The Gaofen-9 satellite is an optical remote sensing satellite arranged by the Major Science and Technology Project of China's High-resolution Earth Observation System, with a ground pixel resolution of up to sub-metre level, developed by the China Academy of Space Technology under the China Aerospace Science and Technology Corporation. It was successfully launched at 12:42 on 14 September 2015, and is mainly used in fields such as land surveys, urban planning, land-rights confirmation, road network design, crop yield estimation and disaster prevention and mitigation, and can provide information support for the implementation of major national strategies such as the "Belt and Road" and for national defence modernisation.

### 9.3 Gaofen-10

The Gaofen-10 satellite is a microwave remote sensing satellite arranged by the National Science and Technology Major Project of the High-resolution Earth Observation System, with a ground pixel resolution of up to sub-metre level, mainly used in fields such as land surveys, urban planning, land-rights confirmation, road network design, crop yield estimation and disaster prevention and mitigation. At 2:51 on 5 October 2019, China successfully launched the Gaofen-10 satellite at the Taiyuan Satellite Launch Center with a Long March 4C rocket, and the satellite smoothly entered its intended orbit.

### 9.4 Gaofen-11

The Gaofen-11 satellite, developed under the general responsibility of the Fifth Academy of Aerospace, is an optical remote sensing satellite arranged by the National Science and Technology Major Project of the High-resolution Earth Observation System, with a ground pixel resolution of up to sub-metre level. It will be mainly used in fields such as land surveys, urban planning, land-rights confirmation, road network design, crop yield estimation and disaster prevention and mitigation, providing information support for the implementation of major national plans such as the "Belt and Road". At 11:00 on 31 July 2018, the Gaofen-11 satellite was successfully launched at the Taiyuan Satellite Launch Center with a Long March 4B rocket, and the satellite entered its intended orbit. At present there are 3 Gaofen-11 satellites in total.

### 9.5 Gaofen-12

The Gaofen-12 satellite is a microwave remote sensing satellite arranged by the National Science and Technology Major Project of the High-resolution Earth Observation System, with a ground pixel resolution of up to sub-metre level. At 7:52 on 28 November 2019, China successfully launched the Gaofen-12 satellite at the Taiyuan Satellite Launch Center with a Long March 4C rocket; the satellite smoothly entered its intended orbit and the mission was a complete success. At present there are 2 Gaofen-12 satellites in total.

### 9.6 Gaofen-13

The "Gaofen-13" satellite is a high-orbit optical remote sensing satellite developed by the Fifth Academy of the China Aerospace Science and Technology Corporation, aiming to provide information services for China's national economic development. On 12 October 2020, the "Gaofen-13" satellite was successfully launched at the Xichang Satellite Launch Center, and the satellite smoothly entered its intended orbit. It is mainly used in fields such as land surveys, crop yield estimation, environmental governance, meteorological early warning and forecasting, and comprehensive disaster prevention and mitigation, and can provide information services for national economic development.

### 9.7 Gaofen-14

The Gaofen-14 satellite is an optical stereo mapping satellite arranged by the National Science and Technology Major Project of China's High-resolution Earth Observation System. It can efficiently acquire high-precision stereo imagery worldwide, map large-scale digital topographic maps, and produce products such as digital elevation models, digital surface models and digital orthophoto maps, providing basic geographic information support for the construction of the "Belt and Road" and more. At 11:58 on 6 December 2020, China successfully sent the Gaofen-14 satellite into its intended orbit at the Xichang Satellite Launch Center with a Long March 3B rocket, and the launch was a complete success.

## 10. Gaofen Multimode satellite

The High-resolution Multimode Integrated Imaging Satellite is the optical remote sensing satellite with the **highest resolution** in the *National Civil Space Infrastructure Medium- and Long-term Development Plan (2015–2025)*, and also China's first 0.5-metre resolution agile intelligent remote sensing satellite. It was initiated in 2018, built and implemented in a public-private partnership (PPP) model, and successfully launched at 11:10 on 3 July 2020.

![](http://pics.landcover100.com/pics//image/20211210014929.png)

### 10.1 Orbit parameters

![](http://pics.landcover100.com/pics//image/20211210015058.png)

## Written at the end

For Gaofen satellite data, the related parameter information on Chinese websites is currently incomplete; only Gaofen-1, Gaofen-4 and Gaofen-6 can be downloaded for free. And for some data, even if you pay, you may not necessarily find a purchase channel.

If you are a student, it is recommended to apply for data directly.

Considering that data preprocessing is rather troublesome, if it is an engineering project, buying a commercial satellite of the same level is recommended.

## References

Natural Resources Satellite Remote Sensing Cloud Service Platform. http://www.sasclouds.com

Baidu Baike. https://baike.baidu.com/

WeChat official account "ENVI技术殿堂" (ENVI Technology Hall)

## Author

![](http://pics.landcover100.com/pics//image/20211117231958.png)

## Related datasets

- [Landsat Satellite Series](/en/pages/be84fc/)
- [Sentinel Satellite Series](/en/pages/235345/)
- [SPOT Satellites](/en/pages/f56fb8/)
- [Parameters of 60 Common Satellites](/en/pages/changjian60/)

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): http://www.sasclouds.com/chinese/home/） http://www.cresda.com/CN/） http://36.112.130.153:7777/DSSPlatform/productSearch.html） http://36.112.130.153:7777/DSSPlatform/index.html。 http://36.112.130.153:7777/DSSPlatform/productSearch.html），进行数据下载，请参考 -->
