---
title: "NAIP：国家农业影像计划"
date: 2026-11-03 12:00:00
permalink: /pages/52a70103/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "aerial"
  - "agriculture"
  - "fpac"
  - "highres"
  - "imagery"
  - "naip"
  - "orthophotos"
  - "usda"
---

# NAIP：国家农业影像计划

<!-- imgpipe:hero -->
![NAIP：国家农业影像计划 示例图](/img/datasets/52a70103.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USDA/NAIP/DOQQ），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NAIP: National Agriculture Imagery Program

## 这是什么数据

国家农业影像计划（NAIP）在美国本土的农业生长季获取航空影像。

NAIP 项目每年根据可用资金与影像获取周期签约。自 2003 年起，NAIP 按 5 年周期获取。2008 年是过渡年，3 年周期自 2009 年开始。

NAIP 影像以 1 米地面采样距离（GSD）获取，水平精度与影像检查时使用的可照片识别地面控制点在 6 米内匹配。

较老的影像使用 3 个波段（红、绿、蓝：RGB）采集，但较新的影像通常多采集一个近红外波段（RGBN）。RGB 资产 id 以「n_」开头，NRG 资产 id 以「c_」开头，RGBN 资产 id 以「m_」开头。

一些较老的影像 GSD 为 2 米。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：2002 年至 2023 年；分辨率：0.6 米。
- 时间范围：2002-06-15 至 2023-11-17

## 分辨率与规格

- 空间分辨率：约 0.6 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| R | 红 | 0.6 |  |
| G | 绿 | 0.6 |  |
| B | 蓝 | 0.6 |  |
| N | 近红外 | 0.6 |  |

## 能拿来做什么

- 做高分辨率农业与土地利用制图。
- 为变化检测提供亚米级航空影像基线。
- 辅助农田核查与灾害评估。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USDA/NAIP/DOQQ');
```

- 数据集编号（Earth Engine ID）：`USDA/NAIP/DOQQ`
- 提供方：USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USDA_NAIP_DOQQ

## 许可与引用

- 许可：proprietary
- 关键词：aerial, agriculture, fpac, highres, imagery, naip, orthophotos, usda
- 数据引用：USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：R = dn；G = dn；B = dn；N = dn。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -124.84° 至 -64.82°，纬度 24.42° 至 49.72°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2002-06-15 至 2023-11-17。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：0.6 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：True Color（波段 R/G/B，拉伸 0 – 255）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most information presented on the FSA Web site is considered public domain information. Public domain information may be freely distributed or copied, but use of appropriate byline/photo/image credits is requested. For more information visit the [FSA Policies and Links](https://www.fsa.usda.gov/help/policies-and-links) website. Users should acknowledge USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations when using or distributing this data set.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Farm Production and Conservation - Business Center, Geospatial Enterprise Operations（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_NAIP_DOQQ.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
