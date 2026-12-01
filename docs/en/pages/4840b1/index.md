---
title: "Peach Groce Store (PGS): POI, the Mars Coordinate System and Coordinate Conversion"
date: 2022-02-22 22:23:57
---

# Peach Groce Store (PGS): POI, the Mars Coordinate System and Coordinate Conversion

## What this software is

This page introduces a small program the author wrote herself, Peach Groce Store (PGS) v1.3, nicknamed “桃屁屁” (Tao Pi Pi). She spent more than 20 days conceiving, designing and coding it. The program needs no installation — just double-click “桃屁屁.exe” to run it. At present its only function is a coordinate tool, covering the commonly used conversions between degrees-minutes-seconds and decimal degrees, and between WGS84 and the Mars coordinate system.

Data are stored in tables: the program reads *.xlsx files, the coordinate tool works on columns ordered as longitude and latitude, the converted data are written into the third and fourth columns, and anything can be stored after the fourth column. A “Help” button is built into the program. Before introducing the software, the text first explains how to obtain POI (point of interest) data, and what the Mars coordinate system (GCJ-02, the encrypted coordinate system defined by the national surveying and mapping authority) is, how Baidu's coordinate system and Tianditu's CGCS2000 differ from it, and why coordinate correction is needed.

## What you can use it for

- Batch conversion between degrees-minutes-seconds and decimal degrees
- Batch conversion between WGS84 and the Mars coordinate system (GCJ-02)
- Converting the longitude/latitude columns of an xlsx table directly

## -1- POI

Today, let's talk about the business of "points"

![](http://pics.landcover100.com/pics//image/20220222220137.png)



First, we need some points

All right, then let's use POI

What is POI? Please look here

↓

[今天我们来谈谈POI (Let's talk about POI today)](http://mp.weixin.qq.com/s?__biz=MzU1NDk2NDEwOA==&mid=2247487633&idx=1&sn=03bf4265e80c4d8539d55ee738d29b90&chksm=fbdad572ccad5c645fb5945ecb6ac345e9537919a7554ce49505d90bc2dbaa47e85e9bc0933a&scene=21#wechat_redirect)

↑

(Today's word count is quite large, so there is no need to pad it out with explanations of terms ⸮ᵔᴥᵔ?)

![](http://pics.landcover100.com/pics//image/20220222220613.png)



OK, we know the meaning now. How to obtain it? Please look here

↓

[POI数据获取脚本分享 (Sharing a POI data acquisition script)](http://mp.weixin.qq.com/s?__biz=MzA4MzA5NTgzMw==&mid=2247486044&idx=1&sn=f3c22039dbf1a53aeb419ab5d680986c&chksm=9ffaf22aa88d7b3ccfce1eea978f6b90d923139bd2a00a87286676bca056ff5f391ebea141bd&scene=21#wechat_redirect)

↑

Of course there are also many ready-made routines that you can get at once

For example: [06长三角2021年POI分享（18类）(Yangtze River Delta integration series: 06 — Sharing the 2021 POI of the Yangtze River Delta (18 categories))](http://mp.weixin.qq.com/s?__biz=MzIzMjU3MjYyNQ==&mid=2247496711&idx=1&sn=a1a79d1d652c2afebeaaec58c570fb57&chksm=e89067b9dfe7eeafe92525fc2f13da9fa635cf6d5e3ef18038f7960c9b62d89d9cf557362405&scene=21#wechat_redirect)



## ***-2-*** The Mars coordinate system



All right, the cook has obtained the rice; after that comes another coordinate system problem. This coordinate system is not that coordinate system: it is the GCJ-02 coordinate system customised by the National Administration of Surveying, Mapping and Geoinformation, known as the "Mars coordinate system", which is essentially an encryption of the real position that makes it shift non-linearly



The Amap (Gaode), Google China and Tencent Maps that we commonly use are all in the GCJ-02 coordinate system. Baidu is rather special: it says "I am different from you; I want encryption as well — not only the longitude and latitude, but the Mercator metre coordinates too!", and so there came bd09ll: Baidu longitude-latitude coordinates, and bd09mc: Baidu Mercator metre coordinates



Question: Why convert?

Answer: Strictly speaking it is not called conversion; it is an encryption and decryption process. If you don't correct the offset, the bank might be in the river — wouldn't you panic?

![](http://pics.landcover100.com/pics//image/20220222220631.png)



Compared with the above coordinate systems, Tianditu is much more considerate. Why? Because what it provides is the CGCS2000 coordinate system. Although the CGCS2000 coordinate system has a tiny difference from the WGS84 reference ellipsoid, Cheng Pengfei, president of the Chinese Academy of Surveying and Mapping, said: for the same point, the longitude is the same under the CGCS2000 ellipsoid and the WGS84 ellipsoid, and the maximum difference in latitude is about 0.11 mm (not an actual distance). There are differences in small areas, but they can be ignored in large areas

## ***-3-*** Tao Pi Pi

After searching high and low, I couldn't find a program that matched my senior sister's aesthetics

Forget it, I'll write one myself

My goal is: to write software from the user's point of view

![](http://pics.landcover100.com/pics//image/20220222220647.png)

So my senior sister spent more than 20 days conceiving, designing and coding it

Yes, the very person who was still typing code on New Year's Eve

Finally (Peach Groce Store PGS v1.3) is online~
![](http://pics.landcover100.com/pics//image/20220222220702.png)



Nicknamed "桃屁屁" (Tao Pi Pi) (I refuse this nickname ⎝>෴<⎠)

You will get a compressed package; download and unzip it (obviously)



![](http://pics.landcover100.com/pics//image/20220222220715.png)



Double-click this "桃屁屁.exe" (Tao Pi Pi.exe). No installation is needed. At present the functions are only the coordinate tools, including the commonly used conversion between degrees-minutes-seconds and decimal degrees, and between WGS84 and the Mars coordinate system

![](http://pics.landcover100.com/pics//image/20220222220728.png)



How to use it? Super simple. The data are stored in a table, which can read "*.xlsx" format files. At present the coordinate tools all sort by the two columns of longitude and latitude; the third and fourth columns will store the converted data, and data can be stored arbitrarily after the fourth column

![](http://pics.landcover100.com/pics//image/20220222220739.png)



The degrees-minutes-seconds and degrees conversion software can recognise automatically~

![](https://img-blog.csdnimg.cn/4fbe6f9a208e425f9cd52dfe92db40e0.gif)

***Degrees --> degrees-minutes-seconds***

![](https://img-blog.csdnimg.cn/4fbe6f9a208e425f9cd52dfe92db40e0.gif)

**Degrees-minutes-seconds --> degrees**

The format for the WGS84 and Mars coordinate conversion is "°"


![](https://img-blog.csdnimg.cn/4fbe6f9a208e425f9cd52dfe92db40e0.gif)



Remember to have a header row. If you can't remember the details, it doesn't matter: my senior sister has very considerately written a "**Help document**" button

![](http://pics.landcover100.com/pics//image/4.gif)

As for this little program, I plan to keep writing it. If you fellows have any needs, you can contact me. When there are more needs, I will write them into "Tao Pi Pi" and provide them to everyone for free use~.

![](http://pics.landcover100.com/pics///62494d811e734.jpg)

## Related software

- [Standard Map Sheet Subdivision and Numbering for Basic-Scale Topographic Maps](/en/pages/5c8cdd/)
- [SAS Planet: Browsing and Downloading Online Maps](/en/pages/64ac44/)
- [easygeodata: Free Land Cover and DEM Downloads for China](/en/pages/a9a9dc/)
- [Administrative Boundary Data: Sources and Download Guide](/en/pages/7d3e40/)
