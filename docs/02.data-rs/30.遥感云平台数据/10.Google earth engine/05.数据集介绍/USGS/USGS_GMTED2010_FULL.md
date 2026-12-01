---
title: "GMTED2010：全球多分辨率地形高程数据 2010"
date: 2026-11-03 12:00:00
permalink: /pages/6ee1de03/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "geophysical"
  - "srtm"
  - "topography"
  - "usgs"
---

# GMTED2010：全球多分辨率地形高程数据 2010

<!-- imgpipe:hero -->
![GMTED2010：全球多分辨率地形高程数据 2010 示例图](/img/datasets/6ee1de03.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GMTED2010_FULL），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GMTED2010: Global Multi-resolution Terrain Elevation Data 2010

## 这是什么数据

全球多分辨率地形高程数据 2010（GMTED2010）数据集包含从各种来源收集的全球高程数据，分辨率 7.5 角秒。更多细节见数据集[报告](https://pubs.usgs.gov/of/2011/1073/pdf/of2011-1073.pdf)。

GMTED2010 的主要源数据集是 NGA 的 SRTM 数字地形高程数据（DTED®，[https://www2.jpl.nasa.gov/srtm/](https://science.jpl.nasa.gov/projects/srtm/)）（空洞填补）1 角秒数据。对 SRTM 覆盖范围之外的地理区域并填补 SRTM 数据中剩余的空洞，使用了以下来源：非 SRTM DTED®、两种分辨率的加拿大数字高程数据（CDED）、Satellite Pour l'Observation de la Terre (SPOT 5) Reference3D、美国本土与阿拉斯加的国家高程数据集（NED）、澳大利亚的 GEODATA 9 秒数字高程模型（DEM）、一个南极洲卫星雷达与激光测高 DEM，以及一个格陵兰卫星雷达测高 DEM。

此数据集取代 GTOPO30 高程模型。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2010 年；分辨率：231.92 米（7.5 角秒）。
- 时间范围：2010-01-01 至 2010-01-01

## 分辨率与规格

- 空间分辨率：约 231.92 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| std | 标准差 | 231.92 |  |
| min | 最小值 | 231.92 |  |
| med | 中位数 | 231.92 |  |
| mea | 平均值 | 231.92 |  |
| max | 最大值 | 231.92 |  |
| dsc | 样本 | 231.92 |  |
| be75 | 断线强调通过保持在指定分析窗口内通过的断线上的任何最小或最大高程值，保持景观内的关键地形特征（溪流或山脊）。 | 231.92 |  |

## 能拿来做什么

- 做全球地形分析与地貌研究。
- 为水文与气候模型提供高程数据。
- 做地形可视化与地貌制图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/GMTED2010_FULL');
```

- 数据集编号（Earth Engine ID）：`USGS/GMTED2010_FULL`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GMTED2010_FULL

## 许可与引用

- 许可：proprietary
- 关键词：dem, elevation, elevation-topography, geophysical, srtm, topography, usgs
- 数据引用：Global Multi-resolution Terrain Elevation Data 2010 courtesy of
the U.S. Geological Survey

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：std = m；min = m；med = m；mea = m；max = m；dsc = m；be75 = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -56° 至 84°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2010-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：231.92 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Minimum Elevation（波段 min，拉伸 -100 – 6500，gamma [3.5]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1.1；latest-version: USGS_GMTED2010_FULL；predecessor-version: USGS_GMTED2010。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GMTED2010_FULL.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [CryoSat-2 南极 1 公里高程模型](/pages/a0390601/)
- [GHSL：全球建筑体积 1975–2030（P2023A）](/pages/a37f30e2/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
