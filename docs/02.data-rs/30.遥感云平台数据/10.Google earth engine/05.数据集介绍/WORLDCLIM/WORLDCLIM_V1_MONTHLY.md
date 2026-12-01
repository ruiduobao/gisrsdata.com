---
title: "WorldClim 气候学 V1"
date: 2026-11-03 12:00:00
permalink: /pages/827e02c7/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "berkeley"
  - "climate"
  - "monthly"
  - "precipitation"
  - "temperature"
  - "weather"
  - "weather-and-climate"
  - "worldclim"
---

# WorldClim 气候学 V1

<!-- imgpipe:hero -->
![WorldClim 气候学 V1 示例图](/img/datasets/827e02c7.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WORLDCLIM/V1/MONTHLY），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WorldClim Climatology V1

## 这是什么数据

WorldClim 第 1 版有最低、平均与最高温度以及降水的月平均全球气候数据。

WorldClim 第 1 版由加州大学伯克利分校脊椎动物学博物馆的 Robert J. Hijmans、Susan Cameron 与 Juan Parra 开发，与 Peter Jones 与 Andrew Jarvis（CIAT）以及 Karen Richardson（Rainforest CRC）合作。

## 覆盖范围与时间

- 覆盖范围：空间：全球陆地；时间：1960 年至 1990 年（月度气候平均）；分辨率：927.67 米。
- 时间范围：1960-01-01 至 1991-01-01

## 分辨率与规格

- 空间分辨率：约 927.67 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| tavg | 平均温度 | 927.67 |  |
| tmin | 最低温度 | 927.67 |  |
| tmax | 最高温度 | 927.67 |  |
| prec | 降水量 | 927.67 |  |

## 能拿来做什么

- 做物种分布建模与生态位分析。
- 为气候影响评估提供生物气候变量。
- 做全球气候格局分析。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WORLDCLIM/V1/MONTHLY');
```

- 数据集编号（Earth Engine ID）：`WORLDCLIM/V1/MONTHLY`
- 提供方：University of California, Berkeley、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WORLDCLIM_V1_MONTHLY

## 许可与引用

- 许可：CC-BY-SA-4.0
- 关键词：berkeley, climate, monthly, precipitation, temperature, weather, weather-and-climate, worldclim
- 数据引用：Hijmans, R.J., S.E. Cameron, J.L. Parra, P.G. Jones and A. Jarvis,
2005. Very High Resolution Interpolated Climate Surfaces for Global Land
Areas. International Journal of Climatology 25: 1965-1978.
[doi:10.1002/joc.1276](https://doi.org/10.1002/joc.1276).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：tavg = °C；tmin = °C；tmax = °C；prec = mm。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1960-01-01 至 1991-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：927.67 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Mean Temperature (C)（波段 tavg，拉伸 -40 – 30，调色板 blue, purple, cyan, green, yellow, red，gain [0.1]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of California, Berkeley（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WORLDCLIM/WORLDCLIM_V1_MONTHLY.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WorldClim BIO Variables V1](/pages/2e6cb25a/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（3.0 版）](/pages/babe4e05/)
- [CHIRPS 降水逐日再分析：气候危害中心带站点的红外降水（3.0 版，基于 ERA5）](/pages/11a19c2e/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
