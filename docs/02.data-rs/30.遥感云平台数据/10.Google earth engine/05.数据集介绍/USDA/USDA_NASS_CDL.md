---
title: "USDA NASS 农田数据层"
date: 2026-11-03 12:00:00
permalink: /pages/913a0028/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "cdl"
  - "crop"
  - "landcover"
  - "nass"
  - "usda"
---

# USDA NASS 农田数据层

<!-- imgpipe:hero -->
![USDA NASS 农田数据层 示例图](/img/datasets/913a0028.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USDA/NASS/CDL），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USDA NASS Cropland Data Layers

## 这是什么数据

农田数据层（CDL）是使用中等分辨率卫星影像与广泛农业地面真值、为美国本土逐年创建的作物特定土地覆盖数据层。CDL 由美国农业部（USDA）国家农业统计局（NASS）研究与发展部地理空间信息处空间分析研究科创建。

详细 FAQ 请访问 [CropScape 与农田数据层常见问题](https://www.nass.usda.gov/Research_and_Science/Cropland/sarsfaqs2.php)。

要探索分类精度与数据效用的细节，见[按作物类型与年份的州级遗漏与多余误差](https://www.nass.usda.gov/Research_and_Science/Cropland/metadata/meta.php)。

资产日期与收获的日历年对齐。对大多数作物，播种年与收获年相同。一些例外：冬小麦独特，它在前一年播种。苜蓿等干草作物可能在数年前播种。

对冬小麦，数据还有一个名为「双季作物冬小麦/大豆」的类别。美国一些中纬度地区条件允许在冬小麦收获后立即播种第二季作物（通常是大豆），且仍能在同一年内收获。因此制图冬小麦区域时两个类别都要用（同时使用值 24 与 26）。

虽然 CDL 日期与收获年对齐，但图本身更能代表播种的情况。换言之，给定年份的一小部分田块将不会被收获。

一些非农业类别因[方法学的两个非常不同的时期](https://www.google.com/url?sa=D&q=https%3A%2F%2Fwww.nass.usda.gov%2FResearch_and_Science%2FCropland%2F)而重复。

非农业代码 63–65 与 81–88 是旧方法的遗留，只会出现在 2007 年及更早的 CDL 中。111–195 的非农业代码来自现行方法（使用 USGS NLCD 作为非农业训练），只会出现在 2007 年及更新的 CDL 中。

2007 年是过渡年，因此 2007 年全国产品中可能两套类别都有，但不会出现在同一个州内。

注意：2024 年 CDL 只有数据波段。耕作与置信度波段尚未由提供方发布。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：1997 年至 2025 年（逐年）；分辨率：30 米。
- 时间范围：1997-01-01 至 2025-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| cropland | 主要的作物特定土地覆盖分类。 | 30 |  |
| cultivated | 用于识别耕作与非耕作土地覆盖的分类层。2013 至 2023 年可用。 | 30 |  |
| confidence | 给定分类的逐像元预测置信度，0 为最不自信、100 为最自信。2008 至 2023 年可用（注：佛罗里达与华盛顿特区 2010 年的置信度不可用）。 | 30 |  |

## 能拿来做什么

- 做美国作物种植结构统计与估产。
- 分析作物轮作与土地利用变化。
- 为农业政策与保险提供作物分布数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USDA/NASS/CDL');
```

- 数据集编号（Earth Engine ID）：`USDA/NASS/CDL`
- 提供方：USDA National Agricultural Statistics Service、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USDA_NASS_CDL

## 许可与引用

- 许可：proprietary
- 关键词：agriculture, cdl, crop, landcover, nass, usda
- 数据引用：USDA National Agricultural Statistics Service Cropland Data Layer. {YEAR}.
Published crop-specific data layer [Online]. Available at
[https://nassgeodata.gmu.edu/CropScape/](https://nassgeodata.gmu.edu/CropScape/)
(accessed {DATE}; verified {DATE}). USDA-NASS, Washington, DC.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -127° 至 -65°，纬度 24° 至 51°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1997-01-01 至 2025-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Crop Landcover（波段 cropland，拉伸 11 – 95，调色板 133 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The NASS Cropland Data Layer has no copyright restrictions. The CDL is considered public domain and free to redistribute. However, NASS would appreciate acknowledgment for the usage of our CDL product.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA National Agricultural Statistics Service（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_NASS_CDL.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)
- [Dynamic World V1（动态世界）](/pages/a78539ca/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
