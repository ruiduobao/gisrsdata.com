---
title: "National 1:200,000 Regional Hydrogeological Map Spatial Database"
date: 2022-04-10 12:11:18
---

# National 1:200,000 Regional Hydrogeological Map Spatial Database

## What this dataset is

This page presents the **National 1:200,000 Regional Hydrogeological Map Spatial Database**, openly downloadable through the National Geological Archives of China website (the Geological Science Data Publishing System). In plain terms, it turns the country's 1:200,000-scale hydrogeological maps into a spatial database: the maps contain not only geographic and geological information, but also hydrogeological elements such as boreholes, springs, water source areas and groundwater flow directions.

The original page focuses not only on introducing the data itself, but also demonstrates in full how to use it: how to download it, how to use the download list to customise a "national 1:200,000 hydrogeological map index map" (so you can see at a glance where data exists and where it does not), and — taking Changping District of Beijing as an example — how to convert and merge the MapGIS-format map sheets and read the layers and code tables in them.

## Coverage and time range

- Coverage: the whole country, 1,148 map sheets in total (according to the metadata summary table)
- Time range: not stated on the original page

## Resolution and specifications

- Scale: 1:200,000
- Data format: MapGIS 67 format
- Coordinate system: geographic coordinate system
- The total data volume is about 50 G

## What you can use it for

- Collecting basic hydrogeological data for projects (boreholes, springs, water source areas, water-bearing rock formation zoning, water-abundance zoning, etc.)
- Customising an index map to first find out whether map sheet data is available for a target area
- An important parameter for evaluating whether the environment is good or bad, suitable or not (the original page mentions methods such as the AHP analytic hierarchy process and fuzzy mathematics theory)
- Note the original page's reminder: at the accuracy of this scale, the data cannot be used directly for "finding water"

For a detailed introduction to the database, please refer to the official website's description. This article focuses on the ideas, methods and operation steps for applying the database, and keeps everything else as simple as possible:

![National 200k hydrogeological database](http://pics.landcover100.com/pics///62525972348d3.png)

## **1. Data introduction**

Refer to the official website's description

http://dcc.ngac.org.cn/cn//geologicalData/details/doi/10.35080/data.C.2021.P23

### (1) Metadata summary table

![Metadata of the national 200k hydrogeological database](http://pics.landcover100.com/pics///625259b36a547.png)

Key point: **1,148 map sheets**. The dataset has geographic, geological, hydrological and other elements, in MapGIS 67 format.

Geographic coordinate system; the total data volume is 50 G. Let me first post the attributes of a few layers to give a feel for how rich this database is:

| ![](http://pics.landcover100.com/pics///625259f87b63b.png) | ![](http://pics.landcover100.com/pics///62525a09f35cc.png) |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| ![](http://pics.landcover100.com/pics///62525a212b0dc.png) | ![](http://pics.landcover100.com/pics///62525a3b6b3cc.png) |

In the past, data like this was classified material: you had to apply in the name of your organisation at the geological archives of each province, a very troublesome process. Now it can be downloaded directly online, which shows how strongly the China Geological Survey shares data.

### (2) Analysis and application

1. First, the metadata introduces that there are 1,148 map sheets in total.

From this information, we can customise a data product of the national 1:200,000 hydrogeological map index map. In the future, when collecting hydrogeological maps for projects, we can use it directly — where data exists and where it does not is clear at a glance.

2. The dataset introduction includes various hydrological elements. The hydrogeological feature point elements include boreholes, springs, water source areas, groundwater flow directions, volcanic craters, etc.; the hydrogeological feature line elements include water-bearing rock formation zoning and burial depth boundaries, water-abundance zoning boundaries, transmissivity, permeability coefficient, watershed divides, groundwater flow fields, water-conducting faults, etc. These hydrogeological features can provide basic data for specific project applications.

## **2. Download method**

Official website download:

http://dcc.ngac.org.cn/cn//geologicalData/details/doi/10.35080/data.C.2021.P23

Step 1: Copy the URL above

Step 2: Log in to the National Geological Archives of China (Figure 1)

Step 3: Select the national 200k hydrogeological database (Figure 2)

At the end of his article there is a download link (Figure 3)

Click to download it locally (Figure 4)

| ![National Geological Archives of China](http://pics.landcover100.com/pics///625297958108e.png) | ![Select the national 200k hydrogeological database](http://pics.landcover100.com/pics///625297b149ef2.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Log in to the National Geological Archives of China | 2 Select the 200k hydrogeological database |
| ![There is a download link at the end of his article](http://pics.landcover100.com/pics///625297e50408a.png) | ![Click to download locally](http://pics.landcover100.com/pics///625297ff1be51.png) |
| 3 Download the database | 4 Download locally |

## **3.** Customising an index map data product

A preliminary analysis was made in the data introduction part.

First, we can customise a national 200k hydrogeological map index map.

Making this index map is very simple.

It only needs two things:

One is the national 200k standard map sheet index map;

The other is the download list of the 200k hydrogeological database provided by the Geological Archives.

Let us obtain them separately below.

Demonstration of the operations

### (1) Preparing the national 200k index map resources

I have also written a comprehensive article about index maps before.

The article link is as follows

[《Teach you to make index maps for the national 250k, 200k, 100k and each province's 50k](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652095472&idx=1&sn=c99f48c8a2fac0c07710be11182ee896&chksm=bd76aba98a0122bf6a6d8cb6b158d1dd04d0de627a5d021e3d40c81d5657b2266a3f221cc67f&scene=21#wechat_redirect)[》](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652095472&idx=1&sn=c99f48c8a2fac0c07710be11182ee896&chksm=bd76aba98a0122bf6a6d8cb6b158d1dd04d0de627a5d021e3d40c81d5657b2266a3f221cc67f&scene=21#wechat_redirect)

This article introduces four more commonly used methods.

#### **(1) Find it online yourself**

Baidu-search for index maps at all national scales (Figure 1)

There are many to choose from.

There are some on the Geoxin website and some on CSDN; either is fine.

Some data on the Geoxin website can be downloaded without logging in.

CSDN requires logging in, and some data also requires C-coins, which is inconvenient.

Download them yourselves.

Taking the Geoxin website as an example (Figure 2)

After downloading and opening it, I found it has no spatial coordinates (Figure 3)

It is still not very convenient to use.

I have also made index maps at all national scales in ArcGIS format myself.

Reply "接图表" (index map) in the WeChat public account dialog to obtain them (Figure 4)

| ![Baidu-search for index maps at all national scales](http://pics.landcover100.com/pics///62525d18a41f6.png) | ![Geoxin website](http://pics.landcover100.com/pics///6252984150e28.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Search online | 2 Download from Geoxin |
| ![National scale index maps](http://pics.landcover100.com/pics///6252985b4638c.png) | ![Address Tomb Raider](http://pics.landcover100.com/pics///625298911a3ae.png) |
| 3 MapGIS format | 4 Download provided |

#### **(2) Generate it with ArcGIS**

If you have time, you can make index maps at all national scales yourself.

This mainly uses ArcGIS's fishnet tool.

I have made a global 1:1,000,000 index map.

Those who are interested can try making one themselves.

This part is not demonstrated.

Those who are interested can read the article.

The link is as follows:

[《Using ArcGIS to make an index map for the global 90 m DEM data](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652099856&idx=1&sn=d5619bb12ebb3d30f526b7fe3bf85866&chksm=bd76bd498a01345f09b09fb51d38aa7c271e6157ee25961f1bfcade27664677d2ef21a28ed2d&scene=21#wechat_redirect)[》](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652099856&idx=1&sn=d5619bb12ebb3d30f526b7fe3bf85866&chksm=bd76bd498a01345f09b09fb51d38aa7c271e6157ee25961f1bfcade27664677d2ef21a28ed2d&scene=21#wechat_redirect)

#### **(3) Make it with a plugin**

There are also many plugins for index maps online.

They are also one-click operations.

For example, Teacher Yan Lei's ArcGIS China Tools.

The plugin's instructions for use are shown in Figure 1.

To respect intellectual property rights,

I have obtained Teacher Yan's authorisation,

and can share it with everyone.

Reply "地图打印工具" (map printing tool) in the WeChat public account dialog

to obtain the plugin. There is not much to operate in his plugin either (Figure 2)

| ![1649580360718.png](http://pics.landcover100.com/pics///6252994ac3d0f.png) | ![1649580381691.png](http://pics.landcover100.com/pics///6252996305376.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Plugin instructions | 2 Map printing tool |

#### **(4) Use existing data**

Actually, the software we commonly use,

such as the DGSS system, comes with index maps at various scales (Figure 1),

and they have attributes.

Just convert them to ArcGIS format.

The data is in DGSS format, similar to MapGIS (Figure 2).

Pay attention to the parameter selection during the conversion process.

You can refer to the article below

[《Converting MapGIS 67-type files to ArcGIS](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652101737&idx=1&sn=090dca7a4736a051dcc06a4fb67f324f&chksm=bd76b4308a013d261dcb881cd8731e4c2c612bb64eb362436f628374e62bea8e5ab7f51432c2&scene=21#wechat_redirect)[》](http://mp.weixin.qq.com/s?__biz=MjM5Mzc4NDExOA==&mid=2652101737&idx=1&sn=090dca7a4736a051dcc06a4fb67f324f&chksm=bd76b4308a013d261dcb881cd8731e4c2c612bb64eb362436f628374e62bea8e5ab7f51432c2&scene=21#wechat_redirect)

| ![DGSS system comes with index maps at various scales](http://pics.landcover100.com/pics///62529982b4ce4.png) | ![Data is in DGSS format](http://pics.landcover100.com/pics///62529999968cb.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 DGSS system | 2 DGSS data format |

This example uses the 200k index map in DGSS for the operation.

Open DGSS's "Data Conversion Tool"

Select DGSGIS-SHP, vector to shp format

Select the 20w.pM file in the directory D:\Program Files (x86)\Digital Geological Survey\data\RgGrid for conversion

Then add it to ArcMap

Note that the shp at this time lacks a .prj coordinate system file

and needs its projection defined

Select a geographic coordinate system (such as WGS84)

Finally open the attribute table

No problem — the conversion is complete; see the animated image below for the detailed operation

![Converting the 20w.pM file](http://pics.landcover100.com/pics///625299bbda271.png)

### (2) Making the downloadable data list

Two methods. Method 1: copy the data from the browser;

Step 1: first copy the URL above into the browser;

Open the web page and copy the downloadable map sheet numbers into Excel; see the animated image below for the detailed operation.

![Making the downloadable data list](http://pics.landcover100.com/pics///625299dce9b10.png)

Copy E4901 into cell B1 (Figure 1), press Ctrl+E at the same time (flash fill); Chinese characters may appear in the flash fill — delete one Chinese character and Excel will automatically delete all Chinese characters (Figure 2)

| ![Excel flash fill](http://pics.landcover100.com/pics///625299fc12c30.png) | ![Deleting unsuitable content](http://pics.landcover100.com/pics///62529a1173727.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Excel flash fill | 2 Delete unsuitable content |

Because some map sheets span provinces, duplicate content also needs to be deleted. The method for deleting identical items is shown in Figure 1; there is also one extra list row to delete (Figure 2). After the whole operation, the downloadable map sheet list is obtained, with 341 sheets in total.

| ![Excel deleting identical items](http://pics.landcover100.com/pics///62529a23ed438.png) | ![Deleting a list row](http://pics.landcover100.com/pics///62529a397fe3e.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Excel deletes identical items | 2 Delete a list row |

Method 2: Download the list file

Just find LIST.TXT and download it directly (Figure 1) — also simple, except it wastes one download quota. Opening it, there are 353 lines in total (Figure 2); after organising, there are also 341 downloadable data sheets, which does not match the 1,148 sheets stated on the official website.

| ![Downloading the list file](http://pics.landcover100.com/pics///62529a570e901.png) | ![](http://pics.landcover100.com/pics///62529a6b2a5bd.png) |
| ------------------------------------------------------------ | ---------------------------------------------------------- |
| 1 Download the list file | 2 List content |

### (3) VLOOKUP of the downloadable data list for the national 200k database

This step is mainly about matching data: select all the attribute table content, copy it into Excel, then copy the organised downloadable list — that is, the 341 rows of data — into a new auxiliary column; see the animated image below for the detailed operation:

![VLOOKUP downloadable data list](http://pics.landcover100.com/pics///62529a7eacb86.png)

Create a new auxiliary column "是否可下载" (downloadable or not) (Figure 1), and enter the formula =VLOOKUP(I2,$Q$1:$Q$341,1,0). Purpose of the formula: match the 200k index map codes with the downloadable list. Explanation of the formula: I2 means look up the I2 value against the $Q$1:$Q$341 column, where $ denotes an absolute address, "1" means starting from the first column of the region in VLOOKUP's third parameter, and "0" means exact match. If there is data, the result returns the map sheet number; if there is no data it returns #N/A (Figure 2).

| ![1 VLOOKUP function](http://pics.landcover100.com/pics///62529a9001a74.png) | ![2 Explanation of the returned results](http://pics.landcover100.com/pics///62529aa12b546.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 VLOOKUP function | 2 Explanation of returned results |

### (4) Joining the downloadable data list to the national 200k database

Add the previous step's worksheet sheet3 to ArcMap and join with the two IDs; see the animated image below for the detailed operation

![sheet3 into ArcMap](http://pics.landcover100.com/pics///62529abc692fb.png)

Extract the downloadable map sheet numbers: open the attribute table, select by attributes, and enter the formula: 是否可下载<>'#N/A' (Figure 1); finally, the effect of the finished index map data product (Figure 2)

| ![Extracting downloadable data](http://pics.landcover100.com/pics///62529ad569957.png) | ![Final effect](http://pics.landcover100.com/pics///62529ae700e3e.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 Extract downloadable data | 2 Final effect |

## **4. Application of the hydrogeological spatial database**

To better introduce this database to everyone, we select a certain county for application analysis.

### (1) Selecting the study area

Use ArcMap animated-image projection to overlay several layers, adding China's county areas, the downloadable 200k hydrogeological index map, and Tianditu imagery.

![Changping District, Beijing](http://pics.landcover100.com/pics///62529b0127c15.png)

Choose a place that has both mountains and plains, so the hydrogeological elements should be richer; it is also best if it spans map sheets, so that operations such as merging and clipping across sheets can be considered. In summary, Changping District of Beijing is chosen.

### (2) Download and conversion

The two map sheets to download are K5032 and K5033 (Figure 1). Downloaded locally, they are in MapGIS 67 format; open them with Section2021 (Figure 2)

| ![The two downloaded map sheets](http://pics.landcover100.com/pics///62529b173d62c.png) | ![](http://pics.landcover100.com/pics///62529b2e798cb.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1 The two downloaded map sheets | 2 Opened with Section |

Why use Section2021? Because Section2021 is the best MapGIS-to-shp conversion software I have found so far; the latest version directly provides a save-as-shp function, with almost lossless conversion (attributes and spatial data are both there), and the operation is very simple — see the animated image below:

![Section2021](http://pics.landcover100.com/pics///62529b44b021b.png)

Now we have the original data, but there is still a lot to do before real analysis: for example, we need to clarify the meaning of the downloaded files and attribute fields, and overcome several technical difficulties, such as how to batch-merge and clip.

### (3) Studying the meaning of the files

To clarify what the downloaded file layers are, it is very simple: where the data came from is where we look. Look at the metadata introduction or check the paper.

Paper link: http://geodb.ngac.org.cn/cn/manuscript/details/doi/10.12029/gc2021Z212

The metadata does not say, and the paper does not introduce it either, so we can only look at the attributes of each layer one by one. The preliminary analysis results are shown in the following group of figures:

| ![S21 water abundance file](http://pics.landcover100.com/pics///62529b7fc330b.png) | ![S11 groundwater type file](http://pics.landcover100.com/pics///62529b7fc330b.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| S21 water abundance file | S11 groundwater type file |
| ![L23 reservoir and river file](http://pics.landcover100.com/pics///62529bbb8d090.png) | ![D21 geological body file](http://pics.landcover100.com/pics///62529bd20846e.png) |
| L23 reservoir and river file | D21 geological body file |
| ![T21 work area attribute file](http://pics.landcover100.com/pics///62529beae7fe7.png) | ![S61 some boundary lines](http://pics.landcover100.com/pics///62529bfb25cab.png) |
| T21 work area attribute file | S61 some boundary lines |
| ![L21 reservoir and river file](http://pics.landcover100.com/pics///62529c1771ae6.png) | ![D29 structural line file](http://pics.landcover100.com/pics///62529c37e9284.png) |
| L21 reservoir and river file | D29 structural line file |
| ![D23 geological boundaries](http://pics.landcover100.com/pics///62529c54006a1.png) | ![S51 boreholes and springs](http://pics.landcover100.com/pics///62529c695200f.png) |
| D23 geological boundaries | S51 boreholes and springs |
| ![L69 geographic location](http://pics.landcover100.com/pics///62529c837b8f2.png) | ![D31 structural points](http://pics.landcover100.com/pics///62529c97304e2.png) |
| L69 geographic location | D31 structural points |

### (4) Finding out the attribute information

The files are roughly clear; next, study each layer's field attributes. This part should be the content of the database dictionary, and the database construction standard needs to be consulted. First, a few commonly used ones: the hydrogeology database codes — from the first two or three codes, everyone can know the hydrogeological category stored in the element fields.

For example: SW means hydrogeology

SWA hydrogeology basics

SWB hydrogeological survey

SWC hydrogeological drilling

SWD field hydrogeological tests, etc.

We open two polygon files as examples: open the attribute table of K50Z033S21_WP.shp

![Opening the attribute table of K50Z033S21_WP.shp](http://pics.landcover100.com/pics///62529d4f5d7fd.png)

In it, SWBFF represents the aquifer water-abundance grade; its code table is as follows:

| SWBFF | Aquifer water-abundance grade |                                  |
| ----- | ---------------- | -------------------------------- |
| Code  | Meaning             | English                             |
| 1     | Extremely abundant water quantity       | Great abundant of water quantity |
| 2     | Abundant water quantity         | Abundant of water quantity       |
| 3     | Medium water quantity         | Middle of water quantity         |
| 4     | Poor water quantity         | Poor of water quantity           |

SWBBDX represents the average specific yield (unit water yield), SWBBDX unit water yield, and SWAG represents the aquifer type; its code table is as follows:

| SWAG | Aquifer type     |                                          |
| ---- | ---------------- | ---------------------------------------- |
| Code | Meaning             | English                                     |
| 1    | Bedded aquifer       | Bedded aquifer                           |
| 2    | Porous aquifer       | Porous aquifer                           |
| 3    | Pore-fissure aquifer   | Pore。fissure aquifer                    |
| 4    | Fissure aquifer       | Fissure aquifer                          |
| 5    | Fissure-karst aquifer | Fissure-karst aquifer                    |
| 6    | Karst aquifer       | Karst aquifer                            |
| 7    | Pore aquifer of volcanic rock | Pore aquifer of volcanic rock            |
| 8    | Fissure-clay aquifer   | Fissure-clay aquifer                     |
| 10   | Bedrock aquifer       | Bedrock aquifer                          |
| 1l   | Loose deposit aquifer       | Loose deposit aquifer                    |
| 20   | Unconfined aquifer       | Unconfined aquifer                       |
| 2l   | Interlayers aquifer       | Interlayers aquifer                      |
| 22   | Confined aquifer       | Confined aquifer                         |
| 30   | Water-bearing fissure zone in bedrock       | Water-bearing fissure zone in bedrock    |
| 31   | Water-bearing fissure zone of interlayer   | Water-bearing fissure zone of interlayer |
| 32   | Water-bearing fault zone       | Water-bearing fault zone                 |
| 33   | Water-bearing vein zone       | Water-bearing vein zone                  |
| 34   | Water-bearing contact zone       | Water-bearing contact zone               |
| 35   | Water-bearing zone of anticlinal axis   | Water-bearing zone of anticlinal axis    |
| 36   | Water-bearing zone of anticline pitching | Water-bearing zone of anticline pitching |
| 37   | Water-bearing zone of syncline       | Water-bearing zone of syncline           |
| 38   | Water-bearing zone of weathering fissure   | Water-bearing zone of weathering fissure |
| 39   | Pore space aquifer       | Pore space aquifer                       |
| 40   | Water-bearing zone           | Water-bearing zone                       |
| 41   | Unconfined aquifer       | Unconfined aquifer                       |
| 42   | Water-bearing formation         | Water-bearing formation                  |
| 43   | Interlayers aquifer         | Interlayers aquifer                      |
| 44   | Karst water-bearing system       | Karst water-bearing system               |
| 45   | Water-storing structure         | Water-storing structure                  |

As another example, open the attribute table of K50Z033S11_WP.shp

![Attribute table of K50Z033S11_WP.shp](http://pics.landcover100.com/pics///62529da482144.png)

SWAF: SWAF represents the aquifer water-abundance grade. Its code table is as follows:

| SWAF | Groundwater type |                               |
| ---- | ------------ | ----------------------------- |
| Code | Meaning         | English                          |
| 10   | Ground water in aeration zone     | Ground water in aeration zone |
| 11   | Perched ground water     | Perched ground water          |
| 12   | Phreatic water         | Phreatic water                |
| 13   | Interlayer water       | Interlayer water              |
| 14   | Confined water       | Confined water                |
| 15   | Artesian water       | Artesian water                |
| 16   | Unconfined-confined water   | Unconfined-confined water     |
| 20   | Pore water       | Pore water                    |
| 21   | Porous phreatic water     | Porous phreatie water         |
| 22   | Porous semi-confined water | Porous semkeonfined water     |
| 23   | Porous confined water   | Porous confined water         |
| 30   | Pore-fissure water | Pore-fissure water            |
| 40   | Fissure water       | Fissure water                 |
| 04l  | Weathering fissure water   | Weathering fissure water      |
| 42   | Lithogenesis fissure water   | Lithogenesis fissure water    |
| 43   | Structure fissure water   | Structure fissure water       |
| 44   | Bedded fissure water   | Bedded fissure water          |
| 45   | Vein fissure water   | Vein fissure water            |
| 46   | Fissure phreatic water     | Fissure phreatic water        |
| 47   | Fissure confined water   | Fissure confined water        |
| 48   | Interlayer fissure water   | Interlayer fissure water      |
| 50   | Fissure-karst water | Fissure-karst water           |
| 60   | Karst water       | Karst water                   |
| 61   | Karst phreatic water     | Karst phreatic water          |
| ...  | ...          | ...                           |

There are 132 in total; I will not type them out one by one — too much effort. Those who are interested can study them yourselves; if you cannot figure it out, contact me backstage. If you do not want to use codes, you can use VLOOKUP to match and then join to the attribute table; for the method, refer to the production of the 200k hydrogeological database index map introduced above.

### (5) Solving a technical difficulty

Merging across map sheets: points and lines are easy — the fields are consistent, so just batch-merge with the merge tool (merge as many of the same type as there are). Both MapGIS and ArcGIS work. The main issue is merging polygons: if the data was made by the same organisation, or is data from the same province, it can be merged directly; if it was not made by one organisation, there will be big problems at the sheet edges, and many polygons will not line up, as shown below:

![1649581502335.png](http://pics.landcover100.com/pics///62529dc26ccdf.png)

The traditional method is to redo it with MapGIS, vectorise all the lines, and build polygons topologically. That kind of operation is a big project, equivalent to remaking the map: not only are the attributes lost, the parameters are lost too. Although there are tricks for assigning attributes later — such as first uniformly modifying the parameters and then assigning attributes according to the parameters — it is still quite troublesome. When writing this article I was also thinking about it, and thought of a way combining MapGIS and ArcGIS functions to batch-solve the map sheet edge-joining problem. Let everyone think about it first. Space is limited, so this part is not demonstrated; later I will write an article on the download and application of the national 1:200,000 geological map spatial database, with a detailed tutorial.

Finally, a few more words: the hydrogeological database introduced in this text is really particularly useful. In terms of scale accuracy, this 200k data cannot be used for finding water, but it can serve as an important parameter for evaluating whether the environment is good or bad, suitable or not; as for methods, the AHP analytic hierarchy process and fuzzy mathematics theory, etc., can be used. There are also related papers online; those who are interested can study further.

## Related datasets

- [National Mineral Deposit Database — Download and Application](/en/pages/60cf59/)
- [World Mountain Ranges and Hierarchical Inventory Dataset](/en/pages/64acf2/)
- [Global GLIMS Glacier Database](/en/pages/e52602/)
- [Global Salinity Dataset (Surface Water and Groundwater, 1980–2019)](/en/pages/07e513/)

## Author information

![WeChat public account Geological Tomb Raider](http://pics.landcover100.com/pics///62529f37ee60e.png)
