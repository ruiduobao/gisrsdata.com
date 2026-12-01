---
title: "GPM Global Precipitation Data: Download and Processing"
date: 2021-12-09 11:49:13
---

# GPM Global Precipitation Data: Download and Processing

## What this dataset is

This page explains how to download and process a global monthly precipitation dataset. GPM (Global Precipitation Measurement) is the successor to TRMM, with higher accuracy. The original page calls the dataset the "GMAPGMP global monthly precipitation data"; the product actually searched for and downloaded is named **GPM_3IMERGM_06**.

The workflow is: register an account on NASA's disc.gsfc.nasa.gov website, search for the product and submit the download; then convert the downloaded data to TIFF, clip it to your study area with ArcGIS ModelBuilder, and finally compute the precipitation month by month (unit: mm). The author notes that this was put together along the way while studying drought, that the tools are a mixed bag, and that the first goal is simply to have the data at all.

## Coverage and time range

- Coverage: global
- Time: monthly data (monthly precipitation computed month by month); the exact start and end years are not stated on the original page

## Resolution and specifications

- Data product: GPM_3IMERGM_06
- Spatial resolution: not stated on the original page

## What you can use it for

- Prepare global monthly precipitation data for studies such as drought research
- Convert downloaded precipitation data to TIFF and clip it to a study area
- Aggregate month by month to obtain the precipitation for each month (unit: mm)

This precipitation dataset is the GMAPGMP global monthly precipitation data.
Note: I put this together along the way while studying drought o(╥﹏╥)o; the tools are a mixed bag — first solve the problem of having the data at all ^
GPM (Global Precipitation Measurement) is the successor data to TRMM, with higher accuracy.

Go to the official website “https://disc.gsfc.nasa.gov/”，需要账号。 (an account is required.)

![](http://pics.landcover100.com/pics//image/202112081610994.png)

Search for **GPM_3IMERGM_06** (a direct route to the data; for other data, please check the information yourself) ![please add an image description](https://img-blog.csdnimg.cn/494bb56461d442cc87e29d20a72c4fe0.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6ZSQ5aSa5a6d55qE5Zyw55CG56m66Ze0,size_20,color_FFFFFF,t_70,g_se,x_16)

Readers who are not familiar with the data should avoid using the raw data as much as possible:
![insert an image description here](https://img-blog.csdnimg.cn/d473d7e466b3402c9d77999bd5170874.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6ZSQ5aSa5a6d55qE5Zyw55CG56m66Ze0,size_20,color_FFFFFF,t_70,g_se,x_16)

Select the data you want to download

![insert an image description here](https://img-blog.csdnimg.cn/97add828fdfd408fa2f37fdfbe234740.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA6ZSQ5aSa5a6d55qE5Zyw55CG56m66Ze0,size_20,color_FFFFFF,t_70,g_se,x_16)
Then just submit it.

During the download there is a detailed introduction. But the key point is that wget downloads always go wrong, and emails get no reply.

![](http://pics.landcover100.com/pics//image/202112081559824.png)

So I used "DownThemAll!", a Google (Chrome) plugin. Note: when using it, scroll the list all the way to the end, otherwise it will not recognise everything.

![](http://pics.landcover100.com/pics//image/202112081614802.png)

Once it is downloaded, the next step is processing. First convert it to TIFF, clip it according to the study area, using **ArcGISModelBuilder**. If you do not know how, please search Baidu yourself ~~~~~~

Convert the format
<!-- The original image was a local file of the author's, not published with the repository, and the old site cannot display it either: ![6](F:\BaiduNetdiskWorkspace\遥感学习与实践\博客\建站\ruiduobao.com\收集的文档\GPM全球降水\图片\6.png) -->

**Clip**
![](http://pics.landcover100.com/pics//image/202112081557693.png)



This data seems to be hourly mean data; calculate it separately according to the 28, 29, 30 or 31 days in each month..... do not forget there are 24 hours in a day
![](http://pics.landcover100.com/pics//image/202112081557863.png)
Then you have the precipitation data for each month, with the unit mm.

## Related datasets

- [GPM: Monthly Global Precipitation Measurement (GPM) v6](/en/pages/0308328b/)
- [CHIRPS Precipitation Daily Near-Real-Time: Climate Hazards Center InfraRed Precipitation With Station Data (Version 3.0, IMERG-based)](/en/pages/09ea3f30/)
- [OpenLandMap Precipitation Monthly](/en/pages/13ce8975/)
- [Oya: 5km Quasi-Global Precipitation Estimates](/en/pages/1f5accf0/)

## Author

![](http://pics.landcover100.com/pics//image/202112081720066.png)
