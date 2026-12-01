---
title: "gma: A Python Package for Geographic and Meteorological Data Analysis"
date: 2021-11-21 17:34:58
---

# gma: A Python Package for Geographic and Meteorological Data Analysis

## What this software is

gma (geographic and meteorological data analysis) is a Python package developed by the author, Luo. It wraps commonly used methods and algorithms for remote sensing and meteorological data processing into functions: raster processing (mosaicking, clipping, resampling, reprojection, format conversion, data fusion, etc.), vector processing (clipping, erasing, intersection, merging, reprojection, etc.), missing-value interpolation (e.g. linear interpolation), smoothing (e.g. Savitzky–Golay smoothing), index algorithms (e.g. NDVI, ET0) and system-interaction operations. You simply call the corresponding function and set its parameters, and every function comes with Chinese help text.

Installation: gma has been uploaded to PyPI and can be installed with pip install gma. It requires Python >= 3.8, and Anaconda is recommended for creating the environment. It depends on gdal, numpy, pandas and scipy, of which gdal must be installed manually from a whl package. The page also gives gma's module structure table, function-overview figures for each module, the table of default key parameters, and how to call up the Chinese help with help().

## What you can use it for

- Raster processing: mosaicking, clipping, resampling, reprojection, format conversion and data fusion
- Vector processing: clipping, erasing, intersection, merging and reprojection
- Missing-value interpolation and smoothing: linear interpolation, SG smoothing, etc.
- Index computation: remote sensing and meteorological indices such as NDVI and ET0
- System-interaction operations, with Chinese help for every function via help()

## Preface

&emsp;&emsp;For most scholars in Earth science or meteorology, data processing is a big project, often taking hours or days of data processing time. Without good tools or methods, when facing research involving multi-temporal data analysis (such as time-series remote sensing data) or large scales (such as the whole country), it becomes extremely difficult, because data processing itself is very time-consuming and labour-intensive.

&emsp;&emsp;A few years ago, when I was a graduate student, I came into contact with remote sensing data (and meteorological data) for the first time. As a newcomer to the field, facing huge and complex data, besides being at a loss about the data and the data processing process, I also did not know what to do about the subsequent research. Of course, under the guidance of my teacher, I gradually got started with IDL, and used IDL to complete the processing of all the data and carry out the related research; I also learned tools such as ENVI and ArcGIS, and graduated smoothly.

&emsp;&emsp;Admittedly, my graduate stage benefited me a lot. I also made long-term progress with data and data processing, for example: I can use batch-processing VBA to process meteorological station data; use IDL to process raster data (later all converted to Python implementations); and I learned professional software such as SPSS and Origin (although I used Python for plotting in the early stage, perhaps because I was lazy, or because Origin was too convenient, in the later stage I switched entirely to Origin); and so on. This also laid the foundation for my current idea.

&emsp;&emsp;At some point, the idea sprouted of writing the remote sensing and meteorological data processing methods and algorithms I had come into contact with into a function package and gathering them together. Later practice in my work also proved that this method is very effective for improving work efficiency and for personal growth and progress. That is why there is this Python function package, gma, &lt;geographic and meteorological data analysis&gt;.

&emsp;&emsp;At present, gma can implement **raster data processing (such as mosaicking, clipping, resampling, reprojection, format conversion, data fusion, etc.), vector data processing (such as clipping, erasing, intersection, merging, reprojection, etc.), some missing-value interpolation algorithms (such as linear interpolation), smoothing algorithms (such as SG smoothing), some index algorithms (such as NDVI, ET0, etc.)** and some **system interaction operations**, and is equipped with Chinese function help descriptions. These functional algorithms have been encapsulated: you only need to call the corresponding function and set the corresponding parameters to implement them. More algorithms and functions will be gradually added later.

&emsp;&emsp;I hope to receive the support and trust of all experts, colleagues and friends, and I also hope to receive your recognition and feedback.

@[TOC](Contents)
## 0 Installing gma
### 0.1 Python environment
&emsp;&emsp;It is recommended to install **Anaconda** to create a Python environment. Anaconda refers to an open-source Python distribution, which contains conda, Python and more than 180 scientific packages and their dependencies.
&emsp;&emsp;This page uses the Windows version of Anaconda, whose version is (click to download):

> [**Anaconda3 2021.05 (Python 3.8.8 64-bit)**](https://repo.anaconda.com/archive/Anaconda3-2021.05-Windows-x86_64.exe)

&emsp;&emsp;The **Python version required by gma should be >= 3.8**.

### 0.2 Dependency libraries

&emsp;&emsp;The construction of gma depends on libraries such as gdal, numpy, pandas and scipy, which are the basis for gma to implement its functions. Because gdal is not a pure Python library, you need to download the whl package and install it manually. The download address is:

> [**https://www.lfd.uci.edu/~gohlke/pythonlibs/**](https://www.lfd.uci.edu/~gohlke/pythonlibs/)

> Download the WHL package of the corresponding version of GDAL from this website. For Python 3.8 you can download the < **GDAL-3.3.3-cp38-cp38-win_amd64.whl** > version.

&emsp;&emsp;For example, if it is downloaded to the root directory of drive D, the file path is **D:\GDAL-3.3.3-cp38-cp38-win_amd64.whl**.

&emsp;&emsp;Open the conda window (generally **Start - All Programs - Anaconda3 (64-bit) - Anaconda Powershell Prompt**), and use the following command to install gdal (**this page uses the default environment throughout**):
```python
pip install "D:\GDAL-3.3.3-cp38-cp38-win_amd64.whl"
```

### 0.3 Installing gma
&emsp;&emsp;**gma has been uploaded to PyPI**, and can be installed directly by entering the following command in conda or the Windows terminal:

```python
pip install gma
```
&emsp;&emsp;When installing gma, the dependent numpy, pandas and scipy will be installed automatically if they do not exist (an internet connection is required).
&emsp;&emsp;Check the gma version or whether the installation succeeded:

```bash
(base) PS C:\Users\xxxx> conda list gma
# packages in environment at C:\Users\xxxx\anaconda3:
#
# Name                    Version                   Build  Channel
gma                       1.0.0                    pypi_0    pypi
```
&emsp;&emsp;If the detailed information of gma appears, it means that gma has been installed successfully.
## 1 How gma is organised
&emsp;&emsp;The table below lists the organisational structure of the gma library.

> **gma**   
> - **algorithm**  &emsp;&emsp; &emsp;&emsp; || The **basic algorithms** for raster and vector operations
> 	 * raster &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— Raster processing, the **algorithms** called by rasp
> 	 * vector &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— Vector processing, the **algorithms** called by vesp
> - **Relation**&emsp;&emsp; &emsp;&emsp; || Key **associated parameter** settings
>   * error &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— Input **parameter checking**, error prompts.
>   * key &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— Higher-level parameter settings for raster/vector processing, such as **compression**, **extra-large TIFF support**, etc.
>   * palmer &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— The original algorithms of the Palmer drought index and its related indices (not yet integrated, temporarily unavailable).
>   * utils &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; —— The dependency package of palmer.
> - **index**&emsp;&emsp; &emsp;&emsp; || Remote sensing and meteorological **index** algorithms.
> - **math**&emsp;&emsp; &emsp;&emsp; || Some **mathematical** methods.
> - **osf**&emsp;&emsp; &emsp;&emsp; || **System interaction** operations.
> - **rasp**&emsp;&emsp; &emsp;&emsp; || The **raster processing** function package.
> - **vesp**&emsp;&emsp; &emsp;&emsp; || The **vector processing** function package.
## 2 Brief introduction to gma functions

### 2.1 index index operations

<div align="center">Table 2.1 Brief introduction to the main functions of index operations (based on arrays)</div>

![](http://pics.landcover100.com/pics//image/index.png)

​     
​     
​     

### 2.2 math mathematical operations

![](http://pics.landcover100.com/pics//image/MATH.png)

 ### 2.3 osf system interaction
![](http://pics.landcover100.com/pics//image/20211116214400.png)

 ### 2.4 rasp raster processing
![](http://pics.landcover100.com/pics//image/RASP.png)

 ### 2.5 vesp vector processing
![](http://pics.landcover100.com/pics//image/vesp.png)

## 3 Default key parameters

> **The default parameters are already built in. The table below only lists the parameters defined by gma, which may be modified later.**

<div align="center">Table 3 Brief introduction to the default key parameter settings</div>

|Variable|Type|Description|Detailed introduction|
|:----- |:----- |:----- |:----- |
|RasterFormat|Dictionary|Supported raster data drivers|'AAIGrid', 'BT', 'CALS', 'COG', 'DTED', 'EHdr', 'ENVI', 'ERS', 'EXR', 'FIT', 'GIF', 'GPKG', 'GRIB', 'GS7BG', 'GSAG', 'GSBG', 'GTiff', 'HDF4Image','HF2', 'HFA', 'ISCE', 'ISIS2', 'ISIS3', 'JP2OpenJPEG', 'JPEG', 'LAN', 'MBTiles', 'XPM', 'XYZ', 'netCDF', 'MFF2', 'MRF', 'NITF', 'PAux', 'PCIDSK', 'PCRaster', 'PNG', 'RST', 'Rasterlite', 'SIGDEM', 'USGSDEM', 'VICAR', 'VRT'|
|VectorFormat|Dictionary|Supported vector data drivers|'ESRI Shapefile', 'PCIDSK', 'PDS4', 'PDF', 'MBTiles',  'MapInfo File', 'Memory', 'CSV', 'GML', 'LIBKML', 'KML', 'GeoJSON', 'OGR_GMT', 'GPKG', 'SQLite', 'WAsP',  'FlatGeobuf', 'Geoconcept', 'GeoRSS', 'ODS', 'XLSX', 'JML', 'VDV', 'MVT', 'MapML'|
|DataType|Dictionary|Data types|'Unknown type': 0, '8-bit unsigned integer': 1, '16-bit unsigned integer': 2, '16-bit integer': 3, '32-bit unsigned integer': 4,'32-bit integer': 5, '32-bit floating point': 6, '64-bit floating point': 7, '16-bit complex integer': 8, '32-bit complex integer': 9,'32-bit complex floating point': 10, '64-bit complex floating point': 11|
|ResampleMethod|Dictionary|Resampling methods|0: 'Nearest Neighbour', 1: 'Bilinear', 2: 'Cubic', 3: 'CubicSpline',4: 'Lanczos', 5: 'Average', 6: 'RMS', 7: 'Mode'|
|FeatureType|Dictionary|Vector feature types|'Unknown':0,'Point':1, 'Line':2, 'Polygon':3, 'Multi-point':4, 'Multi-line':5, 'Multi-polygon':6|
|GetGTiffOptions|Function|GTiff creation parameters|1. Do not generate an ESRI world file (.tfw).<br> 2. Do not generate a (.RPB) file to describe the RPC (rational polynomial coefficients).<br> 3.  Do not set the data bit depth (NBITS).<br> 4. 'LZW' compression by default.<br> 5.  By default, determine whether to generate a BIGTIFF file by estimating the file size.|
|GenRCOptions|Function|Generate creation options from the raster driver||
|GetRasterEXTFromDriver|Function|Return the extension from the raster driver format||
|GetSHPOptions|Function|ESRI Shapefile creation parameters|1. The field encoding of the created vector file is 'UTF-8' by default.<br> 2. Automatically adjust the field size. <br> 3. Do not force the removal of the 2 GB size limit of '.SHP' and '.DBF' files. <br> 4. Do not generate a spatial index file (.qix).|
|GenVCOptions|Function|Generate creation options from the vector driver||
|GetVectorEXTFromDriver|Function|Return the extension from the vector driver format||




## 4 gma function help
&emsp;&emsp;In order to make gma simpler and more intuitive to use, the help of all functions in gma is provided in Chinese. For example:

```python
import gma
help(gma.rasp.Clip)
```
&emsp;&emsp;The Chinese help is as follows:
```python
Help on function Clip in module gma.rasp:

Clip(InFile, OutFile, CutLineFile, InNoData=None, OutNoData=None, MaskBoundary=True, OutFormat='GTiff')
    简介
    ----------
    按矢量裁剪栅格。
    
    参数
    ----------
    InFile: str。输入栅格路径。
    
    OutFile: str。输出栅格路径。
    
    CutLineFile: str。裁剪矢量文件路径。
    
    **可选参数
    ----------
    InNoData = number。输入栅格的无效值。默认不指定（None）无效值。
    
    OutNoData = number。输出栅格的无效值。默认不指定（None）无效值。
    
    MaskBoundary = bool。是否掩膜边界外数据。默认掩膜（True）。
    
    OutFormat = str。输出文件格式，默认为 'GTiff'。其他格式详见 ToOtherFormat 函数。
```
&emsp;&emsp;Other content will be introduced and explained one by one later. Thank you for your understanding. The detailed function help can be seen at: [Self-built | Detailed help of gma functions](https://blog.csdn.net/weixin_42155937/article/details/121257796), or by using help to call up the relevant help; this page will not explain it in detail.


## Written at the end
&emsp;&emsp;Due to the limitations of time and energy, the functions currently available are not yet complete. Some functions were modified for the construction of gma and have not yet been fully tested. If there are problems, I will fix them in time.  
&emsp;&emsp;The construction of a library is a long and continuous process. Later, gma will add more function methods, in order to make the geographic processing process simpler and more convenient.  
&emsp;&emsp;The recent plan for improving gma is as follows:  
![](http://pics.landcover100.com/pics//image/886b2f31ee98a5a617ba70085267b2d.jpg)



## About the author

​	![](http://pics.landcover100.com/pics//image/202111151837694.png)

​	Luo, who graduated from the Chinese Academy of Agricultural Sciences, is an obscure little algorithm engineer. His hometown is Luoyang, Henan, and he currently works a passable job in Beijing. At present he is committed to completing a Chinese open-source system of remote sensing, meteorological and related algorithms (simply put, gathering other excellent Python libraries and encapsulating the commonly used functions), so as to simplify all kinds of commonly used processes.

​		He looks forward to making progress together with all classmates, colleagues and friends. If you have needs or questions, you can contact him on WeChat: Luo_Suppe.

## Related software

- [Installing and Configuring GDAL in a Cloud (Linux) Environment](/en/pages/bd36ab/)
- [ArcGIS Engine: Loading Elements, Drawing Thematic Maps and Printing](/en/pages/829d35/)
- [easygeodata: Free Land Cover and DEM Downloads for China](/en/pages/a9a9dc/)
- [Microsoft Planetary Computer](/en/pages/8e8533/)
