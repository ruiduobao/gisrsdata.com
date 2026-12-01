---
title: "LST 白天：疟疾地图项目填隙白天地表温度（8 日 1km）"
date: 2026-11-03 12:00:00
permalink: /pages/bb1a48c6/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "lst"
  - "map"
  - "surface-temperature"
  - "weather-and-climate"
---

# LST 白天：疟疾地图项目填隙白天地表温度（8 日 1km）

<!-- imgpipe:hero -->
![LST 白天：疟疾地图项目填隙白天地表温度（8 日 1km） 示例图](/img/datasets/bb1a48c6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/malariaatlasproject/assets/LST_Day_v061/1km/8-Daily），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：LST Day: Malaria Atlas Project Gap-Filled Daytime Land Surface Temperature (8-Daily 1km)

## 这是什么数据

白天地表温度（LST）源自约 1 公里 MODIS [MOD11A2 v6.1](https://lpdaac.usgs.gov/products/mod11a2v061/) 产品。8 日合成转换为摄氏度，然后使用 [Weiss 等 (2014)](https://doi.org/10.1016/j.isprsjprs.2014.10.001) 概述的方法填隙，以消除云覆盖等因素造成的缺失数据。填隙后数据被裁剪到 [-100, 100] 阈值以确保有效值。

填隙后的 8 日约 1 公里产出随后在时间上聚合，生产月度与年度产品。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2001 年 3 月至 2024 年 12 月；分辨率：5,000 米（标称 1 公里）。
- 时间范围：2001-03-01 至 2024-12-26

## 分辨率与规格

- 空间分辨率：约 5,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Mean | 每个聚合像元的白天地表温度均值。 | 5000 |  |

## 能拿来做什么

- 做疟疾风险环境协变量制图。
- 为流行病学建模提供填隙地表变量。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/malariaatlasproject/assets/LST_Day_v061/1km/8-Daily');
```

- 数据集编号（Earth Engine ID）：`projects/malariaatlasproject/assets/LST_Day_v061/1km/8-Daily`
- 提供方：The Malaria Atlas Project、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_LST_Day_v061_1km_8-Daily

## 许可与引用

- 许可：CC-BY-NC-SA-4.0
- 关键词：lst, map, surface-temperature, weather-and-climate
- 数据引用：Weiss, D.J., P.M. Atkinson, S. Bhatt, B. Mappin, S.I. Hay & P.W. Gething
(2014) An effective approach for gap-filling continental scale remotely
sensed time-series. ISPRS Journal of Photogrammetry and Remote Sensing,
98, 106-118. 
[doi:10.1016/j.isprsjprs.2014.10.001](https://doi.org/10.1016/j.isprsjprs.2014.10.001)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [LST Day: Malaria Atlas Project Gap-Filled Daytime Land Surface Temperature (Annual 1km)](/pages/1750d633/)
- [LST Day: Malaria Atlas Project Gap-Filled Daytime Land Surface Temperature (Monthly 1km)](/pages/db8aafb0/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（3.0 版）](/pages/babe4e05/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
