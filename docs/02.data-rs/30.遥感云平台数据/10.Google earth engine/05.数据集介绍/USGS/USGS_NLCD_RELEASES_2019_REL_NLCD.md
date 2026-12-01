---
title: "NLCD 2019：USGS 国家土地覆盖数据库，2019 发布"
date: 2026-11-03 12:00:00
permalink: /pages/c162d55c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "blm"
  - "landcover"
  - "landuse-landcover"
  - "mrlc"
  - "nlcd"
  - "usgs"
---

# NLCD 2019：USGS 国家土地覆盖数据库，2019 发布

<!-- imgpipe:hero -->
![NLCD 2019：USGS 国家土地覆盖数据库，2019 发布 示例图](/img/datasets/c162d55c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2019_REL/NLCD），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NLCD 2019: USGS National Land Cover Database, 2019 release

## 这是什么数据

NLCD（国家土地覆盖数据库）是一个 30 米、基于 Landsat 的土地覆盖数据库，跨越 8 个时期（2001、2004、2006、2008、2011、2013、2016 与 2019）。第 9 个时期 2021 也可[在此](USGS_NLCD_RELEASES_2021_REL_NLCD)获得。这些影像的城市类别依赖不透水数据层、其余依赖决策树分类。

此数据集每个时期都有一景美国大陆影像。阿拉斯加、夏威夷与波多黎各数据见先前的 [2016 NLCD 发布](USGS_NLCD_RELEASES_2016_REL)。

NLCD 产品由多分辨率土地特征（MRLC）联盟创建，该联盟是由 USGS 牵头的联邦机构伙伴关系。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：2001 年至 2019 年（8 个时期）；分辨率：30 米。
- 时间范围：2001-01-01 至 2019-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 所有影像都包括 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description) 中描述的土地覆盖分类方案。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| impervious | 像元被建成不透水面覆盖的百分比。 | 30 |  |
| impervious_descriptor | 定义不透水层哪些像元是道路，并为非道路的不透水像元提供最佳拟合描述。 | 30 |  |

## 能拿来做什么

- 做美国土地覆盖变化分析。
- 为城市规划与生态评估提供土地覆盖数据。
- 分析不透水面与树冠覆盖变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2019_REL/NLCD');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2019_REL/NLCD`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2019_REL_NLCD

## 许可与引用

- 许可：CC0-1.0
- 关键词：blm, landcover, landuse-landcover, mrlc, nlcd, usgs
- 数据引用：Dewitz, J., and U.S. Geological Survey, 2021, National Land Cover Database (NLCD)
2019 Products (ver. 2.0, June 2021): U.S. Geological Survey data release,
[doi:10.5066/P9KZCM54](https://doi.org/10.5066/P9KZCM54)

- DOI：10.5066/P9KZCM54

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：impervious = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -130.24° 至 -63.66°，纬度 21.75° 至 50°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2001-01-01 至 2019-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Landcover（波段 landcover，拉伸 0 – 95，调色板 20 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information is federally created data and therefore reside in the public domain and may be used, transferred, or reproduced without copyright restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/centers/eros/data-citation) is available.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 2019_REL；latest-version: USGS_NLCD_RELEASES_2019_REL_NLCD；predecessor-version: USGS_NLCD_RELEASES_2016_REL。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2019_REL_NLCD.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
