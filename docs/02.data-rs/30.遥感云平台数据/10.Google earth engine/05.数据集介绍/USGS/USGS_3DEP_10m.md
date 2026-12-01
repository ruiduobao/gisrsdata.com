---
title: "USGS 3DEP 10 米国家地图无缝（1/3 角秒）[已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/c31e8291/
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

# USGS 3DEP 10 米国家地图无缝（1/3 角秒）[已弃用]

<!-- imgpipe:hero -->
![USGS 3DEP 10 米国家地图无缝（1/3 角秒）[已弃用] 示例图](/img/datasets/c31e8291.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/3DEP/10m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USGS 3DEP 10m National Map Seamless (1/3 Arc-Second) [deprecated]

## 这是什么数据

这是美国的无缝 3DEP DEM 数据集，完整覆盖本土 48 州、夏威夷与美国领地。阿拉斯加覆盖目前部分可用，并作为阿拉斯加制图倡议的一部分扩展到全州覆盖。地面间距南北向约 10 米，但东西向因经线随纬度汇聚而变化。

空间元数据数据集作为单独资产 [USGS_3DEP_10m_metadata](USGS_3DEP_10m_metadata) 摄入。

1 米数据集作为 [USGS_3DEP_1m](USGS_3DEP_1m) 摄入。

数据集由 [Farmers Business Network](https://fbn.com) 上传。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：1998 年至 2020 年；分辨率：约 10 米（1/3 角秒）。
- 时间范围：1998-08-16 至 2020-05-06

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
var dataset = ee.Image('USGS/3DEP/10m');
```

- 数据集编号（Earth Engine ID）：`USGS/3DEP/10m`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m

## 许可与引用

- 许可：proprietary
- 关键词：3dep, dem, elevation, elevation-topography, geophysical, topography, usgs
- 数据引用：U.S. Geological Survey, 3D Elevation Program 10-Meter Resolution Digital Elevation Model.

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -171° 至 164°，纬度 -16.6° 至 76.9°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1998-08-16 至 2020-05-06。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 0 – 4000，gamma [1.6]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = 1.0；latest-version: USGS_3DEP_10m_collection；predecessor-version: USGS_NED；successor-version: USGS_3DEP_10m_collection。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_3DEP_10m.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USGS 3DEP 10m National Map Seamless (1/3 Arc-Second)](/pages/c6a15fd9/)
- [USGS 3DEP 1m National Map](/pages/794cb1ab/)
- [USGS 3DEP National Map Spatial Metadata 1/3 Arc-Second (10m)](/pages/6e165cb1/)
- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
