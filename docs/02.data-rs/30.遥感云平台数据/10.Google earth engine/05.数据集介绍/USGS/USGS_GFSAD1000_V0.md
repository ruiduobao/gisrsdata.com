---
title: "GFSAD1000：农田范围 1 公里作物优势，全球粮食支持分析数据 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/88d8c7e9/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "crop"
  - "gfsad"
  - "landcover"
  - "usgs"
---

# GFSAD1000：农田范围 1 公里作物优势，全球粮食支持分析数据 [已弃用]

<!-- imgpipe:hero -->
![GFSAD1000：农田范围 1 公里作物优势，全球粮食支持分析数据 [已弃用] 示例图](/img/datasets/88d8c7e9.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GFSAD1000_V0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GFSAD1000: Cropland Extent 1km Crop Dominance, Global Food-Support Analysis Data [deprecated]

## 这是什么数据

GFSAD 是 NASA 资助的项目，旨在提供高分辨率全球农田数据及其用水，为二十一世纪的全球粮食安全做贡献。GFSAD 产品通过多传感器遥感数据（如 Landsat、MODIS、AVHRR）、二手数据与外业样地数据导出，旨在记录农田动态。

在名义 1 公里尺度上，V0.0 提供五种主要全球农田类型（小麦、水稻、玉米、大麦与大豆）的空间分布，它们占全部全球农田面积的 60%。该图通过将这些作物叠加在国际水管理研究所的遥感派生全球灌溉与雨养农田面积图上生产。V0.0 是一个 8 类产品，提供全球以下信息：农田范围、作物优势、灌溉与雨养种植，以及种植强度（单季、双季、三季与连续作物）。GFSAD1000 名义 2010 产品使用 2007 至 2012 年的数据创建。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2010 年（名义）；分辨率：1,000 米。
- 时间范围：2010-01-01 至 2011-01-01

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 作物优势类别描述 | 1000 |  |

## 能拿来做什么

- 做全球农田范围与作物优势制图。
- 评估灌溉与雨养农业分布。
- 为粮食安全分析提供农田数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/GFSAD1000_V0');
```

- 数据集编号（Earth Engine ID）：`USGS/GFSAD1000_V0`
- 提供方：Global Food Security-support Analysis Data at 30m Project (GFSAD30)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GFSAD1000_V0

## 许可与引用

- 许可：proprietary
- 关键词：agriculture, crop, gfsad, landcover, usgs
- 数据引用：Thenkabail P.S., Knox J.W., Ozdogan, M., Gumma, M.K., Congalton, R.G., Wu,
Z., Milesi, C., Finkral, A., Marshall, M., Mariotto, I., You, S. Giri, C.
and Nagler, P. 2012. Assessing future risks to agricultural productivity,
water resources and food security: how can remote sensing help?.
Photogrammetric Engineering and Remote Sensing, August 2012 Special Issue
on Global Croplands: Highlight Article. 78(8): 773-782.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2011-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：1000 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Crop Dominance（波段 landcover，拉伸 0 – 9，调色板 black, white, green, yellow, brown, orange, forestgreen, darkgreen, darkseagreen, purple）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = 0.0；latest-version: USGS_GFSAD1000_V1；successor-version: USGS_GFSAD1000_V1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Global Food Security-support Analysis Data at 30m Project (GFSAD30)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GFSAD1000_V0.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)
- [Dynamic World V1（动态世界）](/pages/a78539ca/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
