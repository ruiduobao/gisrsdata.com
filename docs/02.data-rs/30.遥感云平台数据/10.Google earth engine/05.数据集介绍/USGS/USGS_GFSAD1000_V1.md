---
title: "GFSAD1000：农田范围 1 公里多研究作物掩膜，全球粮食支持分析数据"
date: 2026-11-03 12:00:00
permalink: /pages/c8c720f3/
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

# GFSAD1000：农田范围 1 公里多研究作物掩膜，全球粮食支持分析数据

<!-- imgpipe:hero -->
![GFSAD1000：农田范围 1 公里多研究作物掩膜，全球粮食支持分析数据 示例图](/img/datasets/c8c720f3.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GFSAD1000_V1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GFSAD1000: Cropland Extent 1km Multi-Study Crop Mask, Global Food-Support Analysis Data

## 这是什么数据

GFSAD 是 NASA 资助的项目，旨在提供高分辨率全球农田数据及其用水，为二十一世纪的全球粮食安全做贡献。GFSAD 产品通过多传感器遥感数据（如 Landsat、MODIS、AVHRR）、二手数据与外业样地数据导出，旨在记录农田动态。

在名义 1 公里尺度上，V0.1（原文如此）提供一个分解的五类全球农田范围图的空间分布，该图源自四项主要研究：Thenkabail 等（2009a，2011）、Pittman 等（2010）、Yu 等（2013）与 Friedl 等（2010）。V1.0 是一个 5 类产品，提供全球农田范围与灌溉与雨养种植信息。没有作物类型或作物类型优势信息。种植强度（单季、双季、三季与连续作物）可使用时间序列遥感数据为每个像元获得。GFSAD1000 名义 2010 产品使用 2007 至 2012 年的数据创建。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2010 年（名义）；分辨率：1,000 米。
- 时间范围：2010-01-01 至 2010-01-01

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 作物掩膜类别描述 | 1000 |  |

## 能拿来做什么

- 做全球农田范围与作物优势制图。
- 评估灌溉与雨养农业分布。
- 为粮食安全分析提供农田数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/GFSAD1000_V1');
```

- 数据集编号（Earth Engine ID）：`USGS/GFSAD1000_V1`
- 提供方：Global Food Security-support Analysis Data at 30m Project (GFSAD30)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GFSAD1000_V1

## 许可与引用

- 许可：proprietary
- 关键词：agriculture, crop, gfsad, landcover, usgs
- 数据引用：[Teluguntla, P., Thenkabail, P.S., Xiong, J., Gumma, M.K., Giri, C., Milesi,
C., Ozdogan, M., Congalton, R., Tilton, J., Sankey, T.R., Massey, R.,
Phalke, A., and Yadav, K. 2014. Global Cropland Area Database (GCAD)
derived from Remote Sensing in Support of Food Security in the Twenty-first
Century: Current Achievements and Future Possibilities. Chapter 7, Vol. II.
Land Resources: Monitoring, Modelling, and Mapping, Remote Sensing Handbook
edited by Prasad S. Thenkabail. In Press.](https://lpdaac.usgs.gov/documents/173/GFSAD1K_ATBD.pdf)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2010-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：1000 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Crop Mask（波段 landcover，拉伸 0 – 5，调色板 black, orange, brown, darkseagreen, green, yellow）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/acknowledging-or-crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1.0；latest-version: USGS_GFSAD1000_V1；predecessor-version: USGS_GFSAD1000_V0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Global Food Security-support Analysis Data at 30m Project (GFSAD30)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GFSAD1000_V1.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)
- [Dynamic World V1（动态世界）](/pages/a78539ca/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
