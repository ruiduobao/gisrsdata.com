---
title: "GTOPO30：全球 30 角秒高程"
date: 2026-11-03 12:00:00
permalink: /pages/5a3bec59/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "geophysical"
  - "gtopo30"
  - "nasa"
  - "topography"
  - "usgs"
---

# GTOPO30：全球 30 角秒高程

<!-- imgpipe:hero -->
![GTOPO30：全球 30 角秒高程 示例图](/img/datasets/5a3bec59.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GTOPO30），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GTOPO30: Global 30 Arc-Second Elevation

## 这是什么数据

GTOPO30 是一个水平格网间距 30 角秒（约 1 公里）的全球数字高程模型（DEM）。该 DEM 源自多个栅格与矢量地形信息来源。GTOPO30 于 1996 年末完成，由美国地质调查局地球资源观测与科学中心（EROS）牵头、历时三年合作开发。以下组织通过提供资金或源数据参与：美国国家航空航天局（NASA）、联合国环境规划署/全球资源信息数据库（UNEP/GRID）、美国国际开发署（USAID）、墨西哥国家统计地理与信息研究所（INEGI）、日本地理测绘院（GSI）、新西兰 Manaaki Whenua 土地保护研究所，以及南极研究科学委员会（SCAR）。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：1996 年；分辨率：927.67 米（30 角秒）。
- 时间范围：1996-01-01 至 1996-01-01

## 分辨率与规格

- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程 | 927.67 |  |

## 能拿来做什么

- 做全球地形分析与地貌研究。
- 为水文与气候模型提供高程数据。
- 做地形可视化与地貌制图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/GTOPO30');
```

- 数据集编号（Earth Engine ID）：`USGS/GTOPO30`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GTOPO30

## 许可与引用

- 许可：proprietary
- 关键词：dem, elevation, elevation-topography, geophysical, gtopo30, nasa, topography, usgs
- 数据引用：GTOPO30 DEM courtesy of the U.S. Geological Survey

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1996-01-01 至 1996-01-01。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 -10 – 8000，gamma [1.6]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：There are no restrictions on the use of data received from the U.S. Geological Survey's Earth Resources Observation and Science (EROS) Center. For more information, visit the USGS' [Data Use and Citation](https://www.usgs.gov/centers/eros/science/usgs-eros-archive-data-use-and-citation) page.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GTOPO30.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [CryoSat-2 南极 1 公里高程模型](/pages/a0390601/)
- [GHSL：全球建筑体积 1975–2030（P2023A）](/pages/a37f30e2/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
