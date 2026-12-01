---
title: "WorldClim 生物气候变量 V1"
date: 2026-11-03 12:00:00
permalink: /pages/2e6cb25a/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "berkeley"
  - "bioclim"
  - "climate"
  - "coldest"
  - "diurnal"
  - "driest"
  - "isothermality"
  - "monthly"
  - "precipitation"
  - "seasonality"
  - "temperature"
  - "warmest"
---

# WorldClim 生物气候变量 V1

<!-- imgpipe:hero -->
![WorldClim 生物气候变量 V1 示例图](/img/datasets/2e6cb25a.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WORLDCLIM/V1/BIO），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WorldClim BIO Variables V1

## 这是什么数据

WorldClim V1 Bioclim 提供由月温度与降雨导出的生物气候变量，以生成更有生物学意义的值。

生物气候变量表示年度趋势（如年平均温度、年降水量）、季节性（如温度与降水的年较差），以及极端或限制性环境因子（如最冷与最暖月的温度、最湿与最干季的降水）。

波段方案遵循 ANUCLIM，但温度季节性使用标准差，因为变异系数对 −1 与 1 之间的温度没有意义。

WorldClim 第 1 版由加州大学伯克利分校脊椎动物学博物馆的 Robert J. Hijmans、Susan Cameron 与 Juan Parra 开发，与 Peter Jones 与 Andrew Jarvis（CIAT）以及 Karen Richardson（Rainforest CRC）合作。

## 覆盖范围与时间

- 覆盖范围：空间：全球陆地；时间：1960 年至 1990 年；分辨率：927.67 米。
- 时间范围：1960-01-01 至 1991-01-01

## 分辨率与规格

- 空间分辨率：约 927.67 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| bio01 | 年平均温度 | 927.67 |  |
| bio02 | 平均昼夜温差（月（最高温 − 最低温）的平均） | 927.67 |  |
| bio03 | 等温性（bio02/bio07 × 100） | 927.67 |  |
| bio04 | 温度季节性（标准差 × 100） | 927.67 |  |
| bio05 | 最暖月最高温 | 927.67 |  |
| bio06 | 最冷月最低温 | 927.67 |  |
| bio07 | 温度年较差（bio05−bio06） | 927.67 |  |
| bio08 | 最湿季平均温度 | 927.67 |  |
| bio09 | 最干季平均温度 | 927.67 |  |
| bio10 | 最暖季平均温度 | 927.67 |  |
| bio11 | 最冷季平均温度 | 927.67 |  |
| bio12 | 年降水量 | 927.67 |  |
| bio13 | 最湿月降水量 | 927.67 |  |
| bio14 | 最干月降水量 | 927.67 |  |
| bio15 | 降水季节性 | 927.67 |  |
| bio16 | 最湿季降水量 | 927.67 |  |
| bio17 | 最干季降水量 | 927.67 |  |
| bio18 | 最暖季降水量 | 927.67 |  |
| bio19 | 最冷季降水量 | 927.67 |  |

## 能拿来做什么

- 做物种分布建模与生态位分析。
- 为气候影响评估提供生物气候变量。
- 做全球气候格局分析。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('WORLDCLIM/V1/BIO');
```

- 数据集编号（Earth Engine ID）：`WORLDCLIM/V1/BIO`
- 提供方：University of California, Berkeley、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WORLDCLIM_V1_BIO

## 许可与引用

- 许可：CC-BY-SA-4.0
- 关键词：berkeley, bioclim, climate, coldest, diurnal, driest, isothermality, monthly, precipitation, seasonality, temperature, warmest, weather, weather-and-climate, wettest, worldclim
- 数据引用：Hijmans, R.J., S.E. Cameron, J.L. Parra, P.G. Jones and A. Jarvis,
2005. Very High Resolution Interpolated Climate Surfaces for Global Land
Areas. International Journal of Climatology 25: 1965-1978.
[doi:10.1002/joc.1276](https://doi.org/10.1002/joc.1276).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：°C：bio01, bio02, bio04, bio05, bio06, bio07, bio08, bio09, bio10, bio11；%：bio03；mm：bio12, bio13, bio14, bio16, bio17, bio18, bio19；Coefficient of Variation：bio15。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1960-01-01 至 1991-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：927.67 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Annual Mean Temperature (C)（波段 bio01，拉伸 -23 – 30，调色板 blue, purple, cyan, green, yellow, red，gain [0.1]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of California, Berkeley（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WORLDCLIM/WORLDCLIM_V1_BIO.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WorldClim Climatology V1](/pages/827e02c7/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（3.0 版）](/pages/babe4e05/)
- [CHIRPS 降水逐日再分析：气候危害中心带站点的红外降水（3.0 版，基于 ERA5）](/pages/11a19c2e/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
