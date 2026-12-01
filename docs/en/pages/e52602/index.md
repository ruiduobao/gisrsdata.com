---
title: "Global GLIMS Glacier Database"
date: 2022-04-06 13:40:57
---

# Global GLIMS Glacier Database

## What this dataset is

This page presents the **GLIMS Glacier Database**, distributed by the U.S. National Snow and Ice Data Center (NSIDC DAAC). GLIMS (Global Land Ice Measurements from Space) is an international project established in 1999 by the U.S./Japan ASTER science team, designed to inventory the world's glaciers and create a comprehensive global land ice database through repeat surveys; more than 60 institutions in 28 countries around the world have contributed to it.

The database stores information on the extent and rate of change of the world's mountain glaciers and ice caps, including measurements of glacier attributes such as glacier geometry, glacier area, snowline, supraglacial lakes and rock debris, as well as browse images. It currently contains data for about 70% of the world's roughly 200,000 glaciers. Because glacier advance and retreat respond to environmental cues, they are powerful indicators of climate change, and this database is a basic tool for studying glacier change.

## Coverage and time range

- Spatial coverage: N:90°, S:-90°, E:180°, W:-180° (global)
- Time coverage: 1850.01 to now

## Resolution and specifications

- Data formats: WMS/WFS/GML/ASCII/Shapefile/KML
- Data sources: LANDSAT-7, Terra; sensors: ASTER, ETM+
- Data version: V1.0 (20210914); geographic coordinate system WGS84, EPSG code 4326

## What you can use it for

- Mapping glacier change over time and studying climate change
- Assessing the impacts of glacier change on water resources, downstream hazards, ecosystems and global sea level rise
- Glacier inventory and queries of glacier attributes (area, snowline, supraglacial lakes, etc.)

## **1. Data product overview**

The NSIDC DAAC GLIMS data collection includes data from the Global Land Ice Measurements from Space (GLIMS) initiative. GLIMS is an international project designed to inventory the world's glaciers and create a comprehensive global land ice database through repeat surveys.

The GLIMS initiative was established in 1999 by the U.S./Japan ASTER science team. It is a collection of a worldwide collaborative network (regional centres) that map and analyse glacier fluctuations within their geographic areas of expertise. Since its founding, more than 60 institutions in 28 countries around the world have contributed to the GLIMS Glacier Database.

The GLIMS initiative has created a unique glacier inventory storing information about the extent and rate of change of all the world's mountain glaciers and ice caps. The main data product of this dataset is the GLIMS Glacier Database. The glacier database includes measurements of glacier attributes such as glacier geometry, glacier area, snowline, supraglacial lakes and rock debris, as well as browse images.

![Glacier database](http://pics.landcover100.com/pics///624d28607f842.png)

Alaska glacier image through the GLIMS glacier viewer

Because glacier advance and retreat are responses to environmental cues, including changes in temperature and precipitation, they are powerful indicators of climate change. The GLIMS Glacier Database enables scientists to map glacier change over time, allowing them to better understand the impacts these changes will have on water resources, downstream hazards, ecosystem change and global sea level rise.

## **2. Data acquisition and processing**

This collection includes data for approximately 70% of the world's 200,000 glaciers, and new glaciers are constantly being added. The data comes mainly from the Advanced Spaceborne Thermal Emission and Reflection Radiometer (ASTER) instrument on the Terra satellite and Landsat Enhanced Thematic Mapper Plus (ETM+), but other sources are also used. These additional sources include other satellite observations, such as observations from Satellite Pour l'Observation de la Terre (SPOT) and EMI+, as well as maps, aerial photographs and historical observations dating back to 1850.

![Glaciers in China](http://pics.landcover100.com/pics///624d28c6e3027.png)

![Glaciers in Tibet](http://pics.landcover100.com/pics///624d28f34f4d6.png)

![Glaciers in China](http://pics.landcover100.com/pics///624d2918a926c.png)

## **3. Data description**

![Global glacier distribution](http://pics.landcover100.com/pics///624d294bdcc0b.png)

> Spatial coverage: N:90°, S:-90°, E:180°, W:-180°
>
> Time coverage: 1850.01~Now
>
> Data formats: WMS/WFS/GML/ASCII/Shapefile/KML
>
> Data sources: LANDSAT-7, Terra
>
> Sensors: ASTER, ETM+
>
> Data version: V1.0 (20210914)
>
> Data contributor: GLIMS team
>
> Geographic coordinate system: WGS84 coordinates
>
> EPSG code: 4326
>
> Reference: https://epsg.io/4326

## **4. Data attribute field description**

![Glacier field attributes](http://pics.landcover100.com/pics///624d2972d21df.png)

## **5. Data processing and quality**

Data processing is constantly being revised and corrected. Most processing involves image classification using band ratio methods, and usually editing the vector data to correct small errors, and dealing with debris cover when satellite images are converted from raster data to vector. The above includes the results of manual digitisation.

![](http://pics.landcover100.com/pics///624d29a04498c.png)

For details on quality, errors and limitations, please refer to

*Kargel, J.S., G.J. Leonard, M.P. Bishop, A. Kaab, B. Raup (Eds), 2014, Global Land Ice Measurements from Space (Springer-Praxis). 33 chapters, 876 pages. ISBN: 978-3-540-79817-0. Chapter 7*

The uncertainty parameters in the data come mainly from loc_unc_x, loc_unc_y, glob_unc_x and glob_unc_y.

## **6. Data content description**

All compressed files contain a README.txt and a CITATIONS.txt file, as well as several different data files (depending on the data format chosen). Depending on the chosen data format, there are also some different data files. A description of all file contents is given below.

![Data content description](http://pics.landcover100.com/pics///624d29cf6eeaa.png)

> **README.txt**
>
> An overview of the contents of the downloaded compressed file
>
> **CITATIONS.txt**
>
> Information about the data sources, and how to cite the data in your own work.
>
> **glims_hypsometry_\*.csv**
>
> Hypsometry (area–elevation histogram) data for the various glaciers/analyses in the search. The data is provided in histogram form, with a different file for each bin size present in the database. The CSV files contain columns for glacier ID and analysis ID, as well as a column for each elevation bin. Each bin's column header shows the centre elevation of that bin. These bins represent metres of elevation, and the data represents the glacier area (in square kilometres) within that elevation bin. If no file exists, no selected glacier has hypsometry data.
>
> **glims_images.\***
>
> These files contain information about the images linked to the selected glaciers. Attributes include glacier ID, analysis ID, instrument short name, original ID, acquisition time, and a flag named "est_loc". If this flag is 0, the listed coordinates are the coordinates stored in the database. If the flag is 1, no coordinates were given, so the listed coordinates are estimated as the average of the coordinates of other images in the package. If this file does not exist, there are no images corresponding to the selected glaciers.
>
> **glims_lines.\***
>
> This data represents line features associated with the selected glaciers. These line features will be the glaciers' "snowlines" or "centerlines". If this file does not exist, the selected glaciers have no line data.
>
> **glims_points.\***
>
> This data is the representative points of the selected glaciers.
>
> **glims_polygons.\***
>
> This data is usually glacier outlines, but also includes glacier lake areas, debris cover, rocks within glaciers (nunataks) and other polygon features.

## **7. Paper and data access**

**Article citation format:**

*Raup, B.H., A. Racoviteanu, S.S. Khalsa, C. Helm, R. Armstrong, and Y. Arnaud. 2007. The GLIMS geospatial glacier database: A new tool for studying glacier change, Global and Planetary Change. 56. 101-110. https://doi.org/10.1016/j.gloplacha.2006.07.018*

**Data citation format:**

*GLIMS Consortium, 2005. GLIMS Glacier Database, Version 1. [Indicate subset used]. Boulder, Colorado USA. NASA National Snow and Ice Data Center Distributed Active Archive Center. Doi: https://doi.org/10.7265/N5V98602.[Date Accessed].*

**Data access/download link:**

https://nsidc.org/glims/data-sets

![Download interface](http://pics.landcover100.com/pics///624d2bde08d57.png)

## License and citation

Data citation format: *GLIMS Consortium, 2005. GLIMS Glacier Database, Version 1. [Indicate subset used]. Boulder, Colorado USA. NASA National Snow and Ice Data Center Distributed Active Archive Center. Doi: https://doi.org/10.7265/N5V98602.[Date Accessed].*

## Related datasets

- [Global Salinity Dataset (Surface Water and Groundwater, 1980–2019)](/en/pages/07e513/)
- [National 1:200,000 Regional Hydrogeological Map Spatial Database](/en/pages/0e8ad4/)
- [World Mountain Ranges and Hierarchical Inventory Dataset](/en/pages/64acf2/)
- [Global 30 m Forest Cover and Change Dataset](/en/pages/00800e/)

## Author

![](http://pics.landcover100.com/pics///624d240524b01.jpg)
