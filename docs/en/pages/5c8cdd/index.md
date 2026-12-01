---
title: "Standard Map Sheet Subdivision and Numbering for Basic-Scale Topographic Maps"
date: 2022-01-21 12:46:04
---

# Standard Map Sheet Subdivision and Numbering for Basic-Scale Topographic Maps

## What this software is

This page is an ArcGIS workflow tutorial: how to produce the standard map sheet subdivision and numbering for China's eight basic-scale topographic maps (1:5,000, 1:10,000, 1:25,000, 1:50,000, 1:100,000, 1:250,000, 1:500,000 and 1:1,000,000). The software used is ArcGIS 10.7 with the CGCS2000 coordinate system, and the tools and methods involved are the Fishnet tool, the Spatial Join tool, field calculation with Python, and the ModelBuilder toolbox.

The text first introduces the old and new sheet subdivision and numbering rules for topographic maps, then demonstrates the workflow step by step with the 1:1,000,000 and 1:500,000 scales as examples — creating the fishnet, computing centroid coordinates, spatial join, and calculating sheet numbers by formula (with the Python field-calculation functions included); the remaining scales follow exactly the same steps. It ends with how to use a model to iterate, filter and export the sheets within China, and the problem the author ran into and its workaround. The page notes that the tutorial was made by the author personally from the subdivision and numbering principles, may differ from the standard data, and is for reference only; the organised data (50 MB in total) can be requested via the email address at the end of the page.

## Coverage and time range

- Coverage: China, within latitude 0°–56° and longitude 72°–138°
- Scales: the eight basic scales from 1:5,000 to 1:1,000,000

## What you can use it for

- Producing standard sheet subdivisions at the eight basic scales for any area
- Batch-calculating the sheet number of every sheet by formula
- Quickly finding which topographic map sheets, and with which numbers, a given area falls on

## I. Introduction to topographic map sheet subdivision and numbering
* First, China's basic-scale topographic maps have two kinds of sheet subdivision and numbering, old and new, and both are based on the internationally prescribed 1:1,000,000 topographic map. According to the prescribed longitude and latitude differences, the successive densification division method is used to divide the sheets, so that the longitude/latitude differences, the numbers of rows and columns and the numbers of sheets of adjacent-scale maps form simple multiples. Taking the new sheet numbering as an example, China's topographic maps contain 8 basic scales, namely: 1:5,000, 1:10,000, 1:25,000, 1:50,000, 1:100,000, 1:250,000, 1:500,000 and 1:1,000,000. In the old standard numbering there is no 1:250,000, but 1:200,000 instead.
* The subdivision and numbering of 1:1,000,000 maps: each 1:1,000,000 map has a latitude difference of 4° and a longitude difference of 6°. Starting from the equator of the Earth, every 4° of latitude towards the two poles is a row, denoted in turn by the letters A, B, C, …, V; starting from 180° west longitude, every 6° eastward is a column, denoted in turn by the numbers 1, 2, 3, …, 60. The number of each map consists of the row number (character code) and column number (number code) of the sheet, with the column number first and the row number after, and a short dash drawn between the two. For example, Beijing is in column J, row 50 on the 1:1,000,000 map, so its number is J-50, which can also be abbreviated as J50.
* The numbering of 1:500,000–1:5,000 maps is based on the 1:1,000,000 map number, using the row-and-column numbering method: that is, the 1:1,000,000 topographic map is divided into a number of rows and columns according to the longitude and latitude differences of the topographic maps of each scale it contains, with the horizontal rows numbered from top to bottom and the vertical columns from left to right in order with Arabic numerals (number codes).
* For the specific provisions and explanations, please refer to the following blog posts; this page will not describe them in detail, and only explains the method of using ArcGIS to make the sheet subdivision and numbering of the 8 basic-scale topographic maps.
    * [地图分幅概述 (Overview of map sheet subdivision)](https://www.cnblogs.com/wicked-fly/p/4736911.html)
    * [地图的分幅与编号简单介绍 (A brief introduction to map sheet subdivision and numbering)](https://zhuanlan.zhihu.com/p/155744489)
    * [1:500，1:50000？常见的地形图比例尺竟然这么有内涵 (1:500, 1:50,000? The common topographic map scales are so meaningful)](https://mp.weixin.qq.com/s/V9AdPjqWZVAMETRrek4Rnw)
    * [地图标准分幅与编号计算（一）旧图幅号 (Standard map sheet subdivision and numbering calculation (I): the old sheet number)](https://www.jianshu.com/p/344e1693bb9e)
    * [地图标准分幅与编号计算（二）新图幅号 (Standard map sheet subdivision and numbering calculation (II): the new sheet number)](https://www.jianshu.com/p/d11c7f7e6613)
    * [地图标准分幅与编号计算-新图幅号旧图幅号对比 (Standard map sheet subdivision and numbering calculation — comparison of new and old sheet numbers)](https://www.ogis.com.cn/archives/map_subdivision_number_calculation.html)
    * [使用ArcMap做一个1:5000标准分幅图并编号 (Making a 1:5,000 standard sheet subdivision map and numbering it with ArcMap)](https://www.cnblogs.com/yzhyingcool/tag/ArcGis/)

## II. Basic-scale sheet subdivision and numbering
* Software used: ArcGIS 10.7
* Coordinate system: CGCS2000
* Basic tools and knowledge to be understood: the Fishnet tool, the Spatial Join tool, field calculation using Python, and the Model toolbox

### (I) 1:1,000,000 scale sheet subdivision and numbering
#### 1. Template data
The template data come from the boundaries extracted from the 1:1,000,000 national basic geographic database sheet data of the [National Catalogue Service for Geographic Information Resources](https://www.webmap.cn/main.do?method=index). That website publishes the 1:1,000,000 geographic database, divided into 77 sheets according to the standard sheets, which can only be downloaded individually. After splicing the BOUA layer of this data, a new field "country" was created, set entirely to China, and this field was used to dissolve all the discrete polygons. The result is as shown in the figure below:

![](http://pics.landcover100.com/pics///62640f1e6e981.png)

#### 2. Production process
First, use the Fishnet tool to make the 1:1,000,000 basic-scale sheets for the China area. The extent of the China area: latitude 0° ~ 56°, longitude 72° ~ 138. Each 1:1,000,000 sheet has a latitude difference of 4° and a longitude difference of 6°. As shown in the figure below, the cell width is the longitude difference of each sheet, so it is 6, giving a calculated column count of 11; the cell height is the latitude difference of each sheet, so it is 4, giving a calculated row count of 14. Click to cancel the label points, select the output geometry type as polygon, and name the output feature class A, corresponding to the 1:1,000,000 scale code. So fill in the parameters as follows:

![](http://pics.landcover100.com/pics///62640f2b4b706.png)

As shown in the figure below, open the generated attribute table, create new double-precision fields lat_center and lon_center, and use "Calculate Geometry" to obtain the centroid longitude and latitude of each sheet.
![](http://pics.landcover100.com/pics///62640f39052a4.png)

But a deviation was found; I am not quite sure of the specific reason, so I could only choose to use the above template data as the template extent to generate the 1:1,000,000 sheets. After viewing its attribute table, I found that its result is correct.

![](http://pics.landcover100.com/pics///62640f46e07bf.png)
![](http://pics.landcover100.com/pics///62640f564ac9d.png)

Next, through the "Spatial Join" tool, join the "country" field to the "A layer" (in order to filter the sheets of the China area later; of course you can also directly uncheck "Keep All Target Features" in the figure below). The specific parameters are as shown in the figure below:

![](http://pics.landcover100.com/pics///62640f64b6f9f.png)

After the "country" field join is completed, delete the "A" layer, and rename the "A_SpatialJoin" layer to the "A" layer.
The figure below is the attribute table of this layer after the "spatial join"; it has the "country" field, and the centroid coordinates are correct.
![](http://pics.landcover100.com/pics///62640f781d6e8.png)

Proceed to the next step: add a text-type field of length 10, named "图幅编号A" (Sheet Number A), and then use the field calculator to calculate the sheet number of each sheet from the centroid longitude and latitude of the sheet. The calculation formula, the result and the Python script function are as follows:
* * *
**The calculation formulas for the row and column numbers of a 1:1,000,000 sheet**
1:1,000,000 row number = [latitude/4] + 1    [] means rounding down; 1 is A, 2 is B......
1:1,000,000 column number = [longitude/6] + 31        [] means rounding down
```python
"""
执行：Atfbh( !lat_center! , !lon_center! )
"""	
def Atfbh(lat_center,lon_center):
  car = "ABCDEFGHIJKLMNOPQRSTUV"
  num = int(math.floor( int(lat_center) / 4 )+1)
  oid_lat = car[num-1]
  oid_lon = int( math.floor( int(lon_center) / 6 )+31)
  tfbh = oid_lat + str(oid_lon)
  return  tfbh
```
![](http://pics.landcover100.com/pics///62640f87cd631.png)

Label the layer with the "图幅编号A" (Sheet Number A) field; the result is as follows:
![](http://pics.landcover100.com/pics///62640f97be3d4.png)

### (II) 1:500,000 scale sheet subdivision and numbering
#### 1. The subdivision process
Create a fishnet. The 1:500,000 sheet has a latitude difference of 2 and a longitude difference of 3, and the numbers of rows and columns are doubled compared with 1:1,000,000. Name the output feature class B, corresponding to the 1:500,000 scale code. The specific parameters are as follows:
![](http://pics.landcover100.com/pics///62640fa4daeb6.png)

#### 2. The numbering process
Carry out the "Spatial Join" operation. Let me talk about the meaning of this operation: for example, for the J50 sheet, its sheet number is assigned to the corresponding 4 sheets of 1:500,000, and at the same time the centroid longitude and latitude and the "country" field are retained, so there is no need to create them again later and they can be used directly. Fill in the parameters as shown in the figure below (note the match option):
![](http://pics.landcover100.com/pics///626410f0a0144.png)

![](http://pics.landcover100.com/pics///62640fc6470f4.png)
As shown in the figure above, open the attribute table of the "B" layer after its name has been modified, delete and turn off the fields that are not needed, ==update the centroid longitude and latitude==, add a text-type field of length 10, named "图幅编号B" (Sheet Number B), and then use the field calculator to calculate the sheet number of each sheet from the centroid longitude and latitude of the sheet. The calculation formula, the result and the Python script function are as follows:

* * *
**The calculation formulas for the row and column numbers of non-1:1,000,000 sheets**
Row number = 4°/latitude difference − [(latitude/4°)/latitude difference]    [] means rounding down, () means taking the remainder
Column number = [(longitude/4°)/longitude difference] + 1       [] means rounding down, () means taking the remainder
**For a 1:500,000 sheet, the longitude difference is 3° and the latitude difference is 2°**

```python
"""
输出为1:100万比例尺图幅编,非1:100w各分幅质心经纬度
还有比例尺级别，在此为了方便，用2345678代替BCDEFGH
执行：tfbh( !图幅编号A! , !lat_center! , !lon_center! ,2)
"""
from fractions import Fraction
def tfbh(Atfbh,lat_center,lon_center,level):
  list_level = "ABCDEFGH"
  list_lat = [4 , 2 , 1 ,Fraction(1,3) ,Fraction(1,6)  , Fraction(1,12) ,
                  Fraction(1,24)  ,Fraction(1,48) ]
  list_lon = [6 , 3 , 1.5 ,0.5 ,0.25 , 0.125 ,0.0625 ,0.03125]
  lat_level = list_lat[level-1]
  lon_level = list_lon[level-1]
  level_letter = list_level[level-1]
  lat_center = float(lat_center)
  lon_center = float(lon_center)
  num_lat =str(1000 + int(4 / lat_level - math.floor(( lat_center%4)/ lat_level )))
  num_lon = str(1000 + int(math.floor((lon_center%6)/ lon_level) + 1))
  tfbh = Atfbh +  level_letter + num_lat[-3:] + num_lon[-3:]
  return  tfbh
```
![](http://pics.landcover100.com/pics///62640fd7d07e1.png)

Label the layer with the "图幅编号B" (Sheet Number B) field, and overlay the 1:1,000,000 sheets; the result is as follows:
![](http://pics.landcover100.com/pics///62640fe7e24e6.png)

### (III) Sheet subdivision and numbering of the remaining basic scales
The subdivision and numbering steps of the remaining basic scales are exactly the same as those of 1:500,000 above
![](http://pics.landcover100.com/pics///62640ff63c89c.png)

Make the sheets of the remaining scales according to the longitude and latitude differences in the table above. Some of the process data are shown below
* * *
As shown in the figure below: the "Create Fishnet" parameter settings for the 1:250,000 basic-scale sheets
![](http://pics.landcover100.com/pics///6264100b40405.png)

As shown in the figure below: the 1:50,000 and 1:25,000 sheets and numbering inside the J50D012012 sheet
![](http://pics.landcover100.com/pics///6264101ec9ba6.png)

As shown in the figure below: the output result of the 1:25,000 sheets; under J50 there are a total of 48*48 = 2304 sheets of 1:25,000.
![](http://pics.landcover100.com/pics///6264102cb32a7.png)

As shown in the figure below: the 1:10,000 and 1:5,000 sheets and numbering inside the J50F048048 sheet
![](http://pics.landcover100.com/pics///6264103a63901.png)

### (IV) Display of the sheet subdivision and numbering results
Below are the sheets and numbers of the 1:10,000 scale topographic maps occupied by a small watershed. The reason I wrote this article is that I wanted to quickly know which scale topographic maps some areas are located on, what their numbers are, and specifically which ones there are; that is my purpose.
The figure below is a point in the upper left area of this small watershed that I clicked and extracted, with its longitude and latitude in degrees-minutes-seconds format, and I used the sheet number tool in my personally made Android tool set to calculate the 1:10,000 topographic map number of this location. The result is the same, with no error.
![](http://pics.landcover100.com/pics///626410482f390.png)

## III. Data organisation and summary
### (I) Data organisation
Through the above process, we have obtained, under the CGCS2000 geodetic coordinate system and within the four-extreme coordinate range of the China area, the sheet subdivision maps and their numbers for the eight basic scales from 1:5,000 to 1:1,000,000, uniformly named by their scale level: for example, 1:1,000,000 is named A, and 1:10,000 is named G.
However, the above data are within the four-extreme range and are rectangular data. In order to streamline the data, we can filter the sheet data within the China area. The "country" field joined spatially before is used for filtering. Here I use the ArcGIS model tools to iterate, filter and export; the process is as follows:
![](http://pics.landcover100.com/pics///6264105539f67.png)

The above model process iterates over the feature classes of a geodatabase, and filters and then exports the 8 feature classes. The process and results are as follows:
![1650724963702.png](http://pics.landcover100.com/pics///626410641975d.png)
![](http://pics.landcover100.com/pics///626410795a740.png)

It does not end here. When I opened the attribute tables of the eight layers, I found that except for layer A, the sheet number fields of the other layers were all gone......
After quite a search, I found that this is the reason, as follows:
After selecting the workspace, the "field mapping" is directly determined, and it does not change with the iterated features, so in the end the 8 feature classes all have only these fields.
![](http://pics.landcover100.com/pics///6264109a5fed7.png)

In the end I really couldn't find a solution, and writing a Python script was unnecessary, so I just did batch processing, browsing and filling in one go; the speed was not slow either, as follows:
![](http://pics.landcover100.com/pics///626410a9ae1a1.png)
![](http://pics.landcover100.com/pics///626410c596d4e.png)
![](http://pics.landcover100.com/pics///626410d3803cd.png)

### (II) Summary (data acquisition)
The above is the main process of this blog post.
At the same time, I declare that this tutorial was made by me personally based on the principles of sheet subdivision and numbering; it may differ from the standard data, and is for reference only.
In addition, all the data have been organised and compressed (50 MB in total). If you need the data, you can use "基本比例尺标准分幅编号数据" (Basic-scale standard sheet subdivision and numbering data) as the title, briefly state the reason for use, and send it to my email: lzws335@163.com.

## Related software

- [Making a 2020 Annual 1 km Precipitation Map of the United States](/en/pages/71520b/)
- [ArcGIS Engine: Loading Elements, Drawing Thematic Maps and Printing](/en/pages/829d35/)
- [SAS Planet: Browsing and Downloading Online Maps](/en/pages/64ac44/)
- [Administrative Boundary Data: Sources and Download Guide](/en/pages/7d3e40/)
