---
title: "ALOS AW3D30 DSM: Download and Use Guide"
date: 2022-04-06 13:16:40
---

# ALOS AW3D30 DSM: Download and Use Guide

## What this dataset is

This page introduces the **ALOS Global Digital Surface Model "ALOS World 3D - 30m" (AW3D30)**: a high-precision global digital surface model (DSM) provided free of charge by the Japan Aerospace Exploration Agency (JAXA) in May 2015. The difference between a DSM and a DEM is that a DEM contains only terrain elevation information, while a DSM additionally covers the heights of other surface features such as buildings, bridges and trees. This page first explains the conceptual differences between the four product types DEM, DSM, DOM and DTM, then introduces how to register for and download AW3D30, the official script for converting GeoTIFF to the SRTM .hgt format, and cites research comparing global elevation products such as SRTM, ASTER GDEM and AW3D30.

(Note: the original page's heading says "National AW3D30 DSM", but the text makes clear that this is a global DSM dataset; the heading and the text are inconsistent, and the original wording is preserved as-is — see the list of doubtful items in the group report.)

## Coverage and time range

- Coverage: all land areas of the world (according to the data interpretation section of the original page)
- Release: provided free of charge by JAXA in May 2015

## Resolution and specifications

- Horizontal resolution: 30 m (1 arc-second); elevation accuracy: 5 m
- Downloaded files are tar.gz archives; the DSM data files are in GeoTIFF format (height above sea level, signed 16 bit), downloadable by 1×1 degree or 5×5 degree tiles; mask information files, stacked number files, quality assurance information and header files are also included (see the text below)

## What you can use it for

- Terrain analysis for climate, meteorology, landforms, geological hazards, soils, hydrology and other fields (according to the introduction of the original page)
- Converting AW3D30 GeoTIFF files to the SRTM .hgt format (the official example script is attached in the text below)
- Comparing with products such as SRTM and ASTER GDEM, then choosing a suitable elevation data source according to your needs

## National AW3D30 DSM (Digital Surface Model) data

## Introduction

Terrain refers to the undulating form of the Earth's surface, and elevation is the most basic geometric quantity describing the undulation of the surface (Li Zhenhong et al., 2018). Digital elevation data are the digital expression of terrain elevation information, and are widely used in climate, meteorology, landforms, geological hazards, soils, hydrology and other fields. The most commonly used product models covering digital elevation information are DEM, DTM and DSM.



## The differences between DEM, DSM, DOM and DTM

**Digital Elevation Model**

Abbreviated as DEM, it is the digital simulation of ground terrain (i.e. the digital expression of terrain surface form) through limited terrain elevation data.

**Digital Surface Model**

Abbreviated as DSM, it refers to a ground elevation model that includes the heights of surface buildings, bridges and trees. Compared with a DEM, a DEM only contains terrain elevation information and does not include other surface information; a DSM, on the basis of a DEM, further covers the elevation of other surface information besides the ground.

**Digital Orthophoto Map**

Abbreviated as DOM, it is image data produced by using a DEM to perform radiometric correction, differential rectification and mosaicking pixel by pixel on digitised aerial photographs or remote sensing images (monochrome or colour) obtained by scanning, and cropping them according to the prescribed sheet extent, with kilometre grids, map frame (inner and outer) decoration and annotation — a planimetric map.

**Digital Terrain Model**

Abbreviated as DTM, it is a database representing the spatial distribution of ground features, generally formed into a data array from a series of ground point coordinates (x, y, z) and surface attributes (object categories, characteristics, etc.), thus forming a digital terrain model. Sometimes, when the terrain feature points referred to are only the elevation of ground points, this kind of digital terrain description is called a digital elevation model (DEM).

For the differences and connections between the 4D products, you can read the blog post by teacher Gao Mengxu and the article by Haoyu 3D (浩宇三维), which explain them well; the links are at the end of this article.

## Data interpretation

![Differences between types of terrain data](http://pics.landcover100.com/pics///624d2404e751d.jpg)

The ALOS Global Digital Surface Model "ALOS World 3D - 30m" (AW3D30) is a high-precision global digital surface model (DSM) data provided free of charge by the Japan Aerospace Exploration Agency (JAXA) in May 2015, with a horizontal resolution of 30 m (1 arc-second) and an elevation accuracy of 5 m. It is currently the most precise 3D map in the world, covering all land scales of the globe.

## ALOS DSM data download

#Most of the following operations require a "scientific" Internet connection#

1. Open the registration page and fill in the relevant information.

http://www.eorc.jaxa.jp/ALOS/en/aw3d30/registration.htm

![Registration page](http://pics.landcover100.com/pics///624d24051a405.png)

2. A confirmation letter will be sent to your email. After confirming the registration, you will receive another email providing a login name and password

![Account activation](http://pics.landcover100.com/pics///624d240432094.png)

![Filling in ALOS DSM information](http://pics.landcover100.com/pics///624d2404716cc.png)

3. Open the download URL and log in

http://www.eorc.jaxa.jp/ALOS/en/aw3d30/data/index.htm

![DSM homepage](http://pics.landcover100.com/pics///624d24055745b.png)

1. After logging in to the download page, click the location of the data you need on the map to download data files of 1×1 degree or 5×5 degrees. The downloaded file format is a tar.gz archive.

2. The DSM data file format is GeoTIFF.

3. If you want to convert the AW3D30 DSM.tiff format to the SRTM.hgt format, you can refer to the following example script. The official website thoughtfully attached a conversion script

```shell
#update:2019/3/15
#!/usr/bin/env bash

INPUT_DIR=./input
OUTPUT_DIR=./output
vrtfile=./input.vrt

[ -d "$OUTPUT_DIR" ] || mkdir -p $OUTPUT_DIR || { echo "error: $OUTPUT_DIR " 1>&2; exit 1; }

gdalbuildvrt -overwrite -srcnodata -9999 -vrtnodata -9999 ${vrtfile} ${INPUT_DIR}/*_DSM.tif

res=`echo 1/3600/2 |bc -l`
for aw3d30 in  ${INPUT_DIR}/*_DSM.tif
do
   [ -f "${aw3d30}" ] || continue
   srtm=`echo ${aw3d30} | awk -F / '{print substr($NF,1,1)substr($NF,3,6)".hgt"}'`

   [ -f "${OUTPUT_DIR}/${srtm}" ] && { echo "skip ${srtm}" 1>&2; continue; }
   xmin=`echo ${aw3d30} | awk -F / 'substr($NF,5,1)=="E"{print substr($NF,6,3)*1} substr($NF,5,1)=="W"{print substr($NF,6,3)*(-1)}'`
   ymin=`echo ${aw3d30} | awk -F / 'substr($NF,1,1)=="N"{print substr($NF,2,3)*1} substr($NF,1,1)=="S"{print substr($NF,2,3)*(-1)}'`
   xmax=`echo ${xmin}+1 | bc`
   ymax=`echo ${ymin}+1 | bc`
   xmin=`echo ${xmin}-${res} | bc`
   ymin=`echo ${ymin}-${res} | bc`
   xmax=`echo ${xmax}+${res} | bc`
   ymax=`echo ${ymax}+${res} | bc`
   gdalwarp   -te ${xmin} ${ymin} ${xmax} ${ymax} -ts 3601 3601 -r bilinear ${vrtfile} ${OUTPUT_DIR}/${srtm}.tif
   gdal_translate -of SRTMHGT ${OUTPUT_DIR}/${srtm}.tif ${OUTPUT_DIR}/${srtm}
   rm -f ${OUTPUT_DIR}/${srtm}.tif

done

rm $vrtfile
```

![Original GeoTIFF](http://pics.landcover100.com/pics///624d2404e4ed2.png)

**File data composition**

**DSM**

> (Height above sea level, signed 16bit GeoTIFF) The calculated elevation value by average (AVE) and median (MED) when resampling from 5-meter mesh version. The nearest neighbor (NN) is considered in next version)
>
> Mask information file
>
> 8bit GeoTIFF, DN=0: Valid; 1: Clouds, snow and ice (invalid); 2: Land water and low correlation (valid); and 3: Sea
>
> Stacked number file (8bit GeoTIFF, DN=number of stacking)
>
> Quality assurance Information
>
> ASCII text, add information for 1 arcsec product to original 5-m mesh DSM information
>
> Header file
>
> ASCII text
>

![hgt file](http://pics.landcover100.com/pics///624d2405121e9.png)

The example script uses GDAL for format conversion. Please prepare an environment in which GDAL can be used. For how to use it, please refer to "readme-en/jp.txt" in the zip file.

![Format conversion with GDAL](http://pics.landcover100.com/pics///624d2404e330e.png)

## ALOS DEM data download

The ALOS World 3D 30m DEM is global 30 m data distributed free of charge by JAXA. SARscape 5.4.1 provides a tool for automatically downloading ALOS World 3D 30m DEM data and generates the mosaicked result.

![ENVI mosaicking](http://pics.landcover100.com/pics///624d240549468.jpg)

For the specific download method, click the link below:

Downloading the ALOS World 3D 30m DEM in SARscape

http://blog.sina.com.cn/s/blog_764b1e9d0102zhy6.html

## Data comparison

In order to more intuitively compare and analyse the effects of different global digital elevation products, Tang Xinming et al. (Overview of global digital elevation products [J]. Journal of Remote Sensing, 2021, 25(01): 167-181) took a mountain range in Wuzhong City, Ningxia Hui Autonomous Region as an example for a horizontal qualitative comparison and analysis, and unified them to the same horizontal and vertical datums for quantitative analysis.

37.17°N—37.43°N, 106.15°E—106.41°E, with an elevation range of about 1250—2650 m. Below, commonly used elevation data products at 1″ and 3″ resolutions are compared respectively, so that users can select suitable data according to different needs, and select suitable data sources according to different needs.

![DSM comparison](http://pics.landcover100.com/pics///624d2405a2050.jpg)

The original digital elevation data at 1″ resolution include SRTM, ASTER GDEM and AW3D30. The data sources were mosaicked, fused and clipped, and Global Mapper was used for map hillshading. The comparison of the different products in the same figure is shown in Figure 1: all three high-resolution data products express the terrain well. However, through careful comparison of the area marked by the red box, it can be found that in displaying the detailed information of landforms, AW3D30 and ASTER GDEM are slightly richer than SRTM. However, ASTER GDEM has an obvious grain effect, especially in relatively flat areas, where some main terrain details are masked by the grain effect and it is difficult to express the terrain undulation in detail.

Because SRTM is a data product from 2003, although it has been continuously updated since, it mainly uses existing data sources to fill void data and has not changed the main data sources, so compared with ASTER GDEM and AW3D30 it lacks a certain timeliness. Although the data sources obtained by ASTER GDEM are newer, there is an obvious grain effect in hilly and plain areas, which to a certain extent masks the real terrain information. The data sources obtained by AW3D30 are the newest, but its 1″ resolution elevation data are obtained from higher-resolution digital elevation products by mean resampling, so there may be a slight smoothing phenomenon, but overall it is better than the former two.

![DSM comparison](http://pics.landcover100.com/pics///624d2405d59fd.jpg)

Compared with the 1″ resolution products, the 3″ resolution data have an obvious loss of detail. From the perspective of 3″ resolution digital elevation data, AW3D30 and ASTER GDEM are also relatively rich in landform detail information such as gullies, slightly better than SRTM3 v2 and TanDEM-X DEM data, while the TanDEM-X DEM data are smoother overall, and the grain effect of ASTER GDEM is still very obvious. In terms of data timeliness, the TanDEM-X DEM and AW3D30 data are the newest, and the free products published by both have a common characteristic: they are both obtained from higher-resolution products by resampling. From the elevation accuracy analysis under the unified accuracy indicators shown, the data accuracy of TanDEM-X DEM is obviously better than the other products, and the data accuracy of ASTER GDEM is relatively the worst.

## Author

![geo地理数据研究所](http://pics.landcover100.com/pics///624d240524b01.jpg)

*References*

*1. The differences between DTM/DEM/DSM and others.*

*2. Haoyu 3D (浩宇三维). The 4D products in surveying and mapping*

*3. Lin Hui, Wang Renli. Digital Photogrammetry [M]. China University of Mining and Technology Press, 2015.*

*4. Yuan Xiaoqi, Li Guoyuan, Gao Xiaoming, et al. Quality analysis of AW3D 30 m DSM data and accuracy verification in some typical areas [J]. Geomatics & Spatial Information Technology, 2018, 41(04): 108-111+115.*

*5. Guan Liyi, Chen Siyang, Zou Siyuan, et al. Comparative analysis of several global open DEM datasets [J]. Geomatics & Spatial Information Technology, 2020(10).*

*6. Tang Xinming, Li Shijin, Li Tao, Gao Yandong, Zhang Shubi, Chen Qianfu, Zhang Xiang. Overview of global digital elevation products [J]. Journal of Remote Sensing, 2021, 25(01): 167-181.*

*7. Li Zhenhong, Li Peng, Ding Dong, Wang Houjie. 2018. Research progress and prospects of global high-resolution digital elevation models. Journal of Wuhan University (Information Science Edition), 43(12): 1927-1942*

*8. Blog of ENVI-IDL技术殿堂: Downloading the ALOS World 3D 30m DEM in SARscape*

*9. AW3D30 DSM data download*

## Related datasets

- [ALOS 12.5 m DEM](/en/pages/996ba7/)
- [ASTER Global DEM Download Guide](/en/pages/7306f8/)
- [Copernicus DEM GLO-30 (2024_1)](/en/pages/3bdccac6/)
- [NASA SRTM Digital Elevation 30 m](/en/pages/1d3261d4/)
