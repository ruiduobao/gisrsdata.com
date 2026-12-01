---
title: "Microsoft Planetary Computer"
date: 2021-12-21 01:11:43
---

# Microsoft Planetary Computer

## What this software is

Microsoft Planetary Computer (MPC for short) is a cloud computing platform developed by Microsoft, serving environmental sustainability and Earth science research. It consists of four main parts: petabyte-scale Earth science datasets hosted on Azure and free for users; an API for searching data across space and time; a fully managed computing environment for processing large geospatial datasets; and related applications developed by Microsoft and its partners. When this page was written, the platform was in internal testing, and users could obtain access through a simple application, usually granted after about a day's wait.

MPC supports the three development languages JavaScript, Python and R, and provides virtual development environments based on TensorFlow, PyTorch, QGIS and more; VS Code can be used for local development. The page lists all the datasets the platform had at the time (biodiversity, DEM, fire, imagery, infrastructure, land use/land cover, water, and other categories), walks through the whole registration process — choosing data on the official site, signing in with a Microsoft account, submitting the access request, and entering the platform to write code — and finally compares MPC with GEE, PIE-Engine and ESA-USGS in a table.

## What you can use it for

- Using petabyte-scale Earth science data hosted on Azure, free of charge
- Searching data across space and time through the API
- Processing large geospatial datasets in a fully managed computing environment
- Developing in JavaScript, Python or R, with local setup in VS Code

# 1. Platform introduction

## 1.1 Introduction

Microsoft Planetary Computer (hereinafter referred to as MPC) is a cloud computing platform serving **environmental** sustainability and **Earth science** research. The platform is developed by Microsoft and is currently in the internal testing stage; users can obtain access through a simple application.

![](http://pics.landcover100.com/pics//image/20211220225209.png)

MPC consists of four main parts:

Datasets: petabyte-scale Earth science data, hosted on Azure and provided to users free of charge.

Data search: an API with which users can search relevant data across space and time.

Data processing: a fully managed computing environment that enables scientists to process large amounts of geospatial datasets.

Related applications: applications developed by Microsoft and related partners, which can be called directly.

Information about the platform can be seen in the official promotional video:



## 1.2 Development support

At present MPC supports the three development languages JavaScript, Python and R, and provides a variety of virtual development environments based on TensorFlow, PyTorch, QGIS, etc. VS Code can be used locally for the corresponding development:

![](http://pics.landcover100.com/pics//image/20211220224006.png)

## 1.3 Existing datasets

At present MPC has relatively few data, so I list all the existing data:

**Biodiversity**:

HGB: Harmonized Global Biomass for 2010 (a 2010 biomass density map at 300 m resolution)

MoBI: Map of Biodiversity Importance (the habitats of 2216 endangered species on the American continent)

**DEM**:

ALOS World 3D-30m (a global 30 m resolution DEM obtained by the ALOS satellite)

Copernicus DEM GLO-30 (the Copernicus programme's global 30 m resolution DEM)

Copernicus DEM GLO-90 (the Copernicus programme's global 90 m resolution DEM)

NASADEM HGT v001 (a global 30 m DEM)

USGS 3DEP Seamless DEMs (US DEMs at resolutions from 1 to 60 metres)

**Fire:**

MTBS: Monitoring Trends in Burn Severity (a US fire severity product)

**Imagery**:

ASTER L1T

GOES-R Cloud & Moisture Imagery (cloud and water vapour image products)

Landsat 8 Collection 2 Level-2 (Level-2 products of Landsat)

NAIP: National Agriculture Imagery Program (contains high-resolution aerial images)

Sentinel-2 Level-2A (Level-2 products of the Sentinel satellites)

**Infrastructure**:

HREA: High Resolution Electricity Access (light data; global electricity obtained from VIIRS satellite images)

**Land use/Land cover**:

Esri 10-Meter Land Cover (global 10 m land cover)

USGS Gap Land Cover (land cover within the United States)

**Water**:

JRC Global Surface Water (global water bodies based on Landsat)

# 2. Registration

Enter the official site; the link is: https://planetarycomputer.microsoft.com/

![](http://pics.landcover100.com/pics//image/20211220230340.png)

Click to enter the Explore interface and select the data you are interested in. Here I selected the Sentinel data

![](http://pics.landcover100.com/pics//image/20211220231117.png)

Click to enter an image, select the brackets representing the code, and a piece of calling code will pop up; then click Launch Hub:

![](http://pics.landcover100.com/pics//image/20211220231359.png)

At this point, choose to log in with a Microsoft account (generally the default is the Microsoft account of your computer). If you don't have a Microsoft account, you can register one first:

![](http://pics.landcover100.com/pics//image/20211220231527.png)

At present MPC is in the internal testing stage, and using MPC requires applying for access. Click request access:

![](http://pics.landcover100.com/pics//image/20211220231859.png)

Fill in your personal information; just fill this in with your real information:

![](http://pics.landcover100.com/pics//image/20211220232045.png)

After filling it in, submit it, and the submitted information will be displayed. Generally you can obtain access after waiting about **one day**. If you don't obtain access, you can email the official team to express your wish to use this platform.

![](http://pics.landcover100.com/pics//image/20211220232300.png)

Finally, after the application is approved, you can enter MPC to write code:

![](http://pics.landcover100.com/pics//image/20211220232516.png)

If you are not used to operating online, you can also use VS Code for local configuration (they are all Microsoft products, so the support works well):

![](http://pics.landcover100.com/pics//image/20211220232719.png)

# 3. Platform comparison

Remote sensing cloud computing platforms are now emerging, and have begun to change the way remote sensing data are processed. I have simply organised the following four platforms, as shown below:

| Platform | Google Earth Engine (GEE) | PIE-Engine (PIE) | Microsoft Planetary Computer (MPC) | ESA-USGS |
| ------------ | ------------------------ | ------------------ | --------------------------------- | ---------------------- |
| Vendor | Google | PIESAT | Microsoft | European Space Agency, United States Geological Survey |
| Public testing time | 2015 | 2020 | Internal testing stage, not yet publicly tested | Development stage |
| Official programming languages | JavaScript, Python | JavaScript, Python | JavaScript, Python, R | No information yet |
| Number of datasets | 495 datasets | 143 datasets | 17 datasets | No information yet |
| Network connection | Requires a proxy to access | Direct connection | Direct connection | No information yet |
| Remarks | The industry pioneer of remote sensing cloud computing | Domestically developed, autonomous and controllable | Focuses on climate change and Earth protection | No information yet |

The numbers of datasets come from the official websites, counted by the number of dataset HTML tags (as of 20 December 2021). Among them, the ESA-USGS remote sensing cloud computing platform was news released this year; it is currently in the development stage, and its official launch time is unknown.

# 4. Written at the end

(1) MPC, backed by an international giant, can guarantee a high degree of completeness of this platform. It does not position itself directly against GEE, but has found its own point of strength: global environmental change.

(2) Considering that when GEE first appeared, user applications were easy to pass at the beginning stage, whereas applications are now rather cumbersome, readers who intend to study remote sensing cloud computing should **register for MPC as soon as possible**.

## Related software

- [Implementing the ESA SNAP FUI Water-Colour Algorithm in GEE](/en/pages/554443/)
- [Downloading Landsat 8 Imagery on Remote Sensing Cloud Platforms (GEE and PIE-Engine)](/en/pages/4bf6ad/)
- [Installing and Configuring GDAL in a Cloud (Linux) Environment](/en/pages/bd36ab/)
- [easygeodata: Free Land Cover and DEM Downloads for China](/en/pages/a9a9dc/)
