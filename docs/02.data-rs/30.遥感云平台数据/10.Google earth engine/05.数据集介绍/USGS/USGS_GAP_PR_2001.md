---
title: "USGS GAP 波多黎各 2001"
date: 2026-11-03 12:00:00
permalink: /pages/38065de9/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "ecosystems"
  - "gap"
  - "landcover"
  - "landfire"
  - "usgs"
  - "vegetation"
---

# USGS GAP 波多黎各 2001

<!-- imgpipe:hero -->
![USGS GAP 波多黎各 2001 示例图](/img/datasets/38065de9.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GAP/PR/2001），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USGS GAP Puerto Rico 2001

## 这是什么数据

GAP/LANDFIRE 国家陆地生态系统数据是美国本土、阿拉斯加、夏威夷与波多黎各的详细植被与土地覆盖分类。美国本土的 GAP/LF 2011 生态系统是国家差距分析计划土地覆盖数据 2.2 版的更新。阿拉斯加生态系统已由 LANDFIRE 更新到 2012 年条件（LANDFIRE 2012）。夏威夷与波多黎各数据表示 2001 年时间框架（Gon 等 2006，Gould 等 2008）。阿拉斯加与本土 48 州使用的分类方案基于 NatureServe 的生态系统分类（Comer 等 2003），而波多黎各与夏威夷的图例基于岛屿特定的分类系统（Gon 等 2006，Gould 等 2008）。

## 覆盖范围与时间

- 覆盖范围：空间：波多黎各；时间：2001 年；分辨率：30 米。
- 时间范围：2001-01-01 至 2002-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 土地覆盖类别描述 | 30 |  |

## 能拿来做什么

- 做生态系统与植被制图。
- 为生物多样性保护规划提供土地覆盖。
- 分析物种栖息地分布。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/GAP/PR/2001');
```

- 数据集编号（Earth Engine ID）：`USGS/GAP/PR/2001`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GAP_PR_2001

## 许可与引用

- 许可：proprietary
- 关键词：ecosystems, gap, landcover, landfire, usgs, vegetation
- 数据引用：Gould, W. A. C. Alarcon, B. Fevold, M.E. Jimenez, S. Martinuzzi, G. Potts, M. Quinones,
M. Solorzona, E. Ventosa.  2008.  The Puerto Rico Gap Analysis Project. Volume 1: Land cover,
vertebrate species distribution, and land stewardship.  Gen. Tech. Rep. IITF-GRT-39. Rio
Piedras, Pr.  USDA, Forest Service, International Institute of Tropical Forestery.  165. p.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -67.96° 至 -65.22°，纬度 17.87° 至 18.53°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2001-01-01 至 2002-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：15 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：GAP Purto Rico（波段 landcover，拉伸 1 – 70）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 2001。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GAP_PR_2001.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USGS GAP Alaska 2001](/pages/9142dddd/)
- [USGS GAP CONUS 2011](/pages/907bae80/)
- [USGS GAP Hawaii 2001](/pages/28a481ca/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
