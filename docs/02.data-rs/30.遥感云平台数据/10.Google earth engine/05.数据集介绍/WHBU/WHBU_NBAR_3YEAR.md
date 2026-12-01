---
title: "MODIS 3 年期天底 BRDF 校正反射率（NBAR）镶嵌"
date: 2026-11-03 12:00:00
permalink: /pages/8c475714/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "albedo"
  - "annual"
  - "bu"
  - "mcd43a4"
  - "modis-derived"
  - "nbar"
  - "reflectance"
  - "satellite-imagery"
  - "whrc"
---

# MODIS 3 年期天底 BRDF 校正反射率（NBAR）镶嵌

<!-- imgpipe:hero -->
![MODIS 3 年期天底 BRDF 校正反射率（NBAR）镶嵌 示例图](/img/datasets/8c475714.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WHBU/NBAR_3YEAR），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MODIS 3-year Nadir BRDF-Adjusted Reflectance (NBAR) Mosaic

## 这是什么数据

这些镶嵌图使用 MODIS 8 天 500 米 BRDF-反照率质量产品创建。数据质量标志用于从 MODIS 8 天 500 米天底 BRDF 校正反射率影像产品中选择最佳观测。此镶嵌图从 3 年期的 MODIS 数据中挑选三个最高质量类别的观测。

MODIS NBAR 年度镶嵌图已被热带国家的政府机构与 NGO 用作生成地上生物量/碳图的输入。Woods Hole 研究中心一直将此数据集用于热带国家的能力建设与技术培训研讨会。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2002 年至 2017 年；分辨率：463 米。
- 时间范围：2002-01-01 至 2017-01-01

## 分辨率与规格

- 空间分辨率：约 463 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Nadir_Reflectance_Band1 | 波段 1 在当地太阳正午的最佳 NBAR | 463 | 620-670nm |
| Nadir_Reflectance_Band2 | 波段 2 在当地太阳正午的最佳 NBAR | 463 | 841-876nm |
| Nadir_Reflectance_Band3 | 波段 3 在当地太阳正午的最佳 NBAR | 463 | 459-479nm |
| Nadir_Reflectance_Band4 | 波段 4 在当地太阳正午的最佳 NBAR | 463 | 545-565nm |
| Nadir_Reflectance_Band5 | 波段 5 在当地太阳正午的最佳 NBAR | 463 | 1230-1250nm |
| Nadir_Reflectance_Band6 | 波段 6 在当地太阳正午的最佳 NBAR | 463 | 1628-1652nm |
| Nadir_Reflectance_Band7 | 波段 7 在当地太阳正午的最佳 NBAR | 463 | 2105-2155nm |

## 能拿来做什么

- 做年度地表反射率合成。
- 为热带生物量/碳制图提供输入。
- 做长时序植被监测。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WHBU/NBAR_3YEAR');
```

- 数据集编号（Earth Engine ID）：`WHBU/NBAR_3YEAR`
- 提供方：Baccini, A. (Woods Hole Research Center), Sulla-Menashe, D. (Boston University)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WHBU_NBAR_3YEAR

## 许可与引用

- 许可：proprietary
- 关键词：albedo, annual, bu, mcd43a4, modis-derived, nbar, reflectance, satellite-imagery, whrc
- 数据引用：Baccini, A., Laporte, N., Goetz, S. J., Sun, M., & Dong, H. (2008). A first map of tropical Africa's above-ground biomass derived from satellite imagery. Environmental Research Letters, 3(4), 045011. [doi:10.1088/1748-9326/3/4/045011](https://doi.org/10.1088/1748-9326/3/4/045011)

- DOI：10.1088/1748-9326/3/4/045011

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -60.1° 至 60.1°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2002-01-01 至 2017-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：463 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 波段中心波长：Nadir_Reflectance_Band1 0.645 µm；Nadir_Reflectance_Band2 0.8585 µm；Nadir_Reflectance_Band3 0.469 µm；Nadir_Reflectance_Band4 0.555 µm；Nadir_Reflectance_Band5 1.24 µm；Nadir_Reflectance_Band6 1.64 µm；Nadir_Reflectance_Band7 2.13 µm。〔来源：STAC summaries.eo:bands 的 center_wavelength〕
- 官方推荐可视化参数：False Color（波段 Nadir_Reflectance_Band2/Nadir_Reflectance_Band6/Nadir_Reflectance_Band1，拉伸 0,0,0 – 5000,9000,7000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：MODIS data and products acquired through the LP DAAC have no restrictions on subsequent use, sale, or redistribution.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Baccini, A. (Woods Hole Research Center), Sulla-Menashe, D. (Boston University)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WHBU/WHBU_NBAR_3YEAR.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [2000 年格陵兰镶嵌影像——格陵兰冰制图项目（GIMP）](/pages/c8cdeaa2/)
- [ALOS AVNIR-2 正射影像（ORI）](/pages/d4abf354/)
- [ALOS-2 PALSAR-2 条带模式 2.1 级产品（2024 年 1 月能登地震应急观测）](/pages/b836b19e/)
- [ASTER L1T 辐射亮度影像](/pages/b48e6fb4/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
