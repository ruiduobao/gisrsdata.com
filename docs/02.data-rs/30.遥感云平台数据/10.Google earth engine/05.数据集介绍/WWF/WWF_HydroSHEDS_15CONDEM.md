---
title: "WWF HydroSHEDS 水文条件 DEM，15 角秒"
date: 2026-11-03 12:00:00
permalink: /pages/9f6e3c04/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "conditioned"
  - "dem"
  - "elevation"
  - "geophysical"
  - "hydrography"
  - "hydrology"
  - "hydrosheds"
  - "srtm"
  - "surface-ground-water"
  - "topography"
  - "water"
  - "wwf"
---

# WWF HydroSHEDS 水文条件 DEM，15 角秒

<!-- imgpipe:hero -->
![WWF HydroSHEDS 水文条件 DEM，15 角秒 示例图](/img/datasets/9f6e3c04.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WWF/HydroSHEDS/15CONDEM），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WWF HydroSHEDS Hydrologically Conditioned DEM, 15 Arc-Seconds

## 这是什么数据

HydroSHEDS 是一个制图产品，以一致格式为区域与全球尺度应用提供水文地理信息。它提供各种尺度的地理参考数据集套件（矢量与栅格），包括河流网络、流域边界、排水方向与汇流累积。HydroSHEDS 基于 NASA 航天飞机雷达地形测绘任务（SRTM）于 2000 年获得的高程数据。

此水文条件处理高程数据集是迭代条件处理与校正过程的结果。注意，条件处理过程改变了原始 DEM，可能使其对推导排水方向以外的应用不正确。内流流域（内陆汇）在其最低点用一个无数据像元「播种」，以终止流动。基础数字高程模型的完整细节见 HydroSHEDS 网站与文档。

此数据集为 15 角秒分辨率。15 角秒可用的数据集有水文条件 DEM、排水（流）方向与汇流累积。

注意，北纬 60 度以北地区的 HydroSHEDS 数据质量显著较低，因为没有可用的基础 SRTM 高程数据，因此使用了较粗分辨率的 DEM（USGS 提供的 HYDRO1k；原文句子残缺）。

HydroSHEDS 由世界自然基金会（WWF）保护科学计划与美国地质调查局、国际热带农业中心、大自然保护协会与德国卡塞尔大学环境系统研究中心合作开发。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年；分辨率：463.83 米（15 角秒）。
- 时间范围：2000-02-11 至 2000-02-22

## 分辨率与规格

- 空间分辨率：约 463.83 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| b1 | 高程 | 463.83 |  |

## 能拿来做什么

- 做全球水文分析与流域划定。
- 推导排水方向与汇流累积。
- 为水文模型提供 DEM 与流域数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('WWF/HydroSHEDS/15CONDEM');
```

- 数据集编号（Earth Engine ID）：`WWF/HydroSHEDS/15CONDEM`
- 提供方：WWF、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_15CONDEM

## 许可与引用

- 许可：proprietary
- 关键词：conditioned, dem, elevation, geophysical, hydrography, hydrology, hydrosheds, srtm, surface-ground-water, topography, water, wwf
- 数据引用：Lehner, B., Verdin, K., Jarvis, A. (2008): New global hydrography
derived from spaceborne elevation data. Eos, Transactions, AGU,
89(10): 93-94.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：b1 = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -67.3° 至 60°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2000-02-11 至 2000-02-22。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：463.83 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Elevation（波段 b1，拉伸 -50 – 3000，gamma [2]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：HydroSHEDS data are free for non-commercial and commercial use. For more information, please refer to the [License Agreement](https://www.hydrosheds.org/page/license).（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WWF（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroSHEDS_15CONDEM.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WWF HydroSHEDS Hydrologically Conditioned DEM, 3 Arc-Seconds](/pages/7c0d9cbb/)
- [WWF HydroSHEDS Hydrologically Conditioned DEM, 30 Arc-Seconds](/pages/9c87f349/)
- [WWF HydroSHEDS Void-Filled DEM, 3 Arc-Seconds](/pages/3df06780/)
- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
