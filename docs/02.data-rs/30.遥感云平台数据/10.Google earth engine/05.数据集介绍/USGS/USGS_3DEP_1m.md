---
title: "USGS 3DEP 1 米国家地图"
date: 2026-11-03 12:00:00
permalink: /pages/794cb1ab/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "3dep"
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "geophysical"
  - "topography"
  - "usgs"
---

# USGS 3DEP 1 米国家地图

<!-- imgpipe:hero -->
![USGS 3DEP 1 米国家地图 示例图](/img/datasets/794cb1ab.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/3DEP/1m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USGS 3DEP 1m National Map

## 这是什么数据

这是来自三维高程计划（3DEP）的 1 米像元大小影像的分幅集合。3DEP 数据藏品是国家地图的高程图层，为美国的地球科学研究与制图应用提供基础高程信息。

此 DEM 中的高程表示地形裸地表面。USGS 标准 1 米像元 DEM 完全由 1 米像元或更高分辨率影像的高分辨率激光雷达（lidar）源数据生产。1 米像元 DEM 表面在采集项目内无缝，但跨项目不一定无缝。美国本土（CONUS）内 1 米像元 DEM 分幅使用的空间参考是以米为单位、符合北美基准 1983（NAD83）的通用横轴墨卡托（UTM）。所有裸地高程值以米计，参考北美垂直基准 1988（NAVD88）。每个分幅按其所在的 UTM 带分发。若一个分幅跨两个 UTM 带，则在两个带中都交付。在此及其他影像重叠情况下，覆盖同一区域的不同影像的高程值可能略有不同。

1 米像元 DEM 是 3DEP 产品套件中提供的最高分辨率标准 DEM。10 米 3DEP 数据集见 [USGS_3DEP_10m_collection](USGS_3DEP_10m_collection)。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2003 年至 2025 年；分辨率：1 米。
- 时间范围：2003-07-23 至 2025-04-08

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程（NAVD88） | 1 |  |

## 能拿来做什么

- 做美国地形分析与水文建模。
- 为制图与工程应用提供标准 DEM。
- 查询激光雷达数据可用性与项目元数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/3DEP/1m');
```

- 数据集编号（Earth Engine ID）：`USGS/3DEP/1m`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_1m

## 许可与引用

- 许可：proprietary
- 关键词：3dep, dem, elevation, elevation-topography, geophysical, topography, usgs
- 数据引用：U.S. Geological Survey, 3D Elevation Program 1-Meter Resolution Digital
Elevation Model.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -171° 至 164°，纬度 -16.6° 至 76.9°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2003-07-23 至 2025-04-08。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 0 – 3000，调色板 21 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_3DEP_1m.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second)](/pages/c6a15fd9/)
- [USGS 3DEP National Map Spatial Metadata 1/3 Arc-Second (10m)](/pages/6e165cb1/)
- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]](/pages/c31e8291/)
- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
