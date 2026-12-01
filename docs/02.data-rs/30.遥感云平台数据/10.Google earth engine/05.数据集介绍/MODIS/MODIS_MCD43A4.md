---
title: "MCD43A4.005 BRDF 校正反射率 16 天全球 500 米 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/04d0ef96/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "16-day"
  - "brdf"
  - "global"
  - "mcd43a4"
  - "modis"
  - "nbar"
  - "reflectance"
  - "satellite-imagery"
  - "surface-reflectance"
  - "usgs"
---

# MCD43A4.005 BRDF 校正反射率 16 天全球 500 米 [已弃用]

<!-- imgpipe:hero -->
![MCD43A4.005 BRDF 校正反射率 16 天全球 500 米 [已弃用] 示例图](/img/datasets/04d0ef96.jpg)

*示例图来源：Google Earth Engine 官方数据目录（MODIS/MCD43A4），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MCD43A4.005 BRDF-Adjusted Reflectance 16-Day Global 500m [deprecated]

## 这是什么数据

中分辨率成像光谱仪（MODIS）反射率产品 MCD43A4 提供使用双向反射分布函数（BRDF）校正的 500 米反射率数据，以将值建模为如同从天底观测取得。MCD43A4 产品包含 16 天数据，以正弦投影的三级格网数据集提供。

本产品生成时同时使用 Terra 与 Aqua 数据，为高质量输入数据提供最高概率，并将其指定为 MCD（即组合）产品。

版本 5 的 MODIS/Terra+Aqua BRDF/反照率产品为验证阶段 1，意味着精度已使用从选定地点与时段获得的少量独立测量以及地面真值/外业计划工作做了估计。尽管之后可能有改进版本，这些数据已可用于科学出版物。

请访问 [LP DAAC「引用我们的数据」页面](https://lpdaac.usgs.gov/citing_our_data) 了解引用 LP DAAC 数据集的信息。

## 覆盖范围与时间

- 覆盖范围：覆盖范围：全球；时间范围：2000 年至 2017 年；分辨率：500 米。
- 时间范围：2000-02-18 至 2017-03-14

## 分辨率与规格

- 空间分辨率：约 500 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Nadir_Reflectance_Band1 | 波段 1 在当地太阳正午的 NBAR。 | 500 | 620-670nm |
| Nadir_Reflectance_Band2 | 波段 2 在当地太阳正午的 NBAR。 | 500 | 841-876nm |
| Nadir_Reflectance_Band3 | 波段 3 在当地太阳正午的 NBAR。 | 500 | 459-479nm |
| Nadir_Reflectance_Band4 | 波段 4 在当地太阳正午的 NBAR。 | 500 | 545-565nm |
| Nadir_Reflectance_Band5 | 波段 5 在当地太阳正午的 NBAR。 | 500 | 1230-1250nm |
| Nadir_Reflectance_Band6 | 波段 6 在当地太阳正午的 NBAR。 | 500 | 1628-1652nm |
| Nadir_Reflectance_Band7 | 波段 7 在当地太阳正午的 NBAR。 | 500 | 2105-2155nm |

## 能拿来做什么

- BRDF/反照率建模
- 地表反射率校正
- 辐射传输研究

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('MODIS/MCD43A4');
```

- 数据集编号（Earth Engine ID）：`MODIS/MCD43A4`
- 提供方：NASA LP DAAC at the USGS EROS Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/MODIS_MCD43A4

## 许可与引用

- 许可：proprietary
- 关键词：16-day, brdf, global, mcd43a4, modis, nbar, reflectance, satellite-imagery, surface-reflectance, usgs
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ALOS AVNIR-2 正射影像（ORI）](/pages/d4abf354/)
- [ALOS-2 PALSAR-2 条带模式 2.1 级产品（2024 年 1 月能登地震应急观测）](/pages/b836b19e/)
- [ASTER L1T 辐射亮度影像](/pages/b48e6fb4/)
- [Cloud Score+ S2_HARMONIZED V1](/pages/4a61128e/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
