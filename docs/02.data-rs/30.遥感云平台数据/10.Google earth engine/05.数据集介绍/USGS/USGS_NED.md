---
title: "USGS 国家高程数据集 1/3 角秒 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/74957af4/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "geophysical"
  - "ned"
  - "topography"
  - "usgs"
---

# USGS 国家高程数据集 1/3 角秒 [已弃用]

<!-- imgpipe:hero -->
![USGS 国家高程数据集 1/3 角秒 [已弃用] 示例图](/img/datasets/74957af4.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NED），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USGS National Elevation Dataset 1/3 Arc-Second [deprecated]

## 这是什么数据

国家高程数据集（NED）曾经是 USGS 的主要高程数据产品。NED 是一个无缝数据集，包含美国本土、阿拉斯加部分地区、夏威夷与一些领地岛屿的最佳可用栅格高程数据。NED 源自多种源数据，处理到统一的坐标系与垂直度量单位。NED 数据按北美基准 1983（NAD 83）分发。所有高程值以米计，在美国本土参考北美垂直基准 1988（NAVD 88）。其他地区的垂直参考将不同。

*15 多年来，NED 一直是 USGS 国家地图的主要高程数据产品。但在三维高程计划投入运行后，它已被更名，现在被视为国家地图高程的一个组成部分。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2012 年；分辨率：约 10 米（1/3 角秒）。
- 时间范围：2012-02-07 至 2012-02-07

## 分辨率与规格

- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程 | 10.2 |  |

## 能拿来做什么

- 做美国地形分析与水文建模。
- 为制图与工程应用提供标准 DEM。
- 查询激光雷达数据可用性与项目元数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/NED');
```

- 数据集编号（Earth Engine ID）：`USGS/NED`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NED

## 许可与引用

- 许可：proprietary
- 关键词：dem, elevation, elevation-topography, geophysical, ned, topography, usgs
- 数据引用：USGS National Elevation Dataset courtesy of the U.S. Geological Survey

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -171° 至 164°，纬度 -15° 至 70°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2012-02-07 至 2012-02-07。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 0 – 4000，gamma [1.6]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = Unknown；latest-version: USGS_3DEP_10m_collection；successor-version: USGS_3DEP_10m。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NED.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [CryoSat-2 南极 1 公里高程模型](/pages/a0390601/)
- [GHSL：全球建筑体积 1975–2030（P2023A）](/pages/a37f30e2/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
