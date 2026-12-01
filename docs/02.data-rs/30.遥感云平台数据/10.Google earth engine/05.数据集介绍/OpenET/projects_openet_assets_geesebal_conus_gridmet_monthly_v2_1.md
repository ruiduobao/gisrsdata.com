---
title: "OpenET geeSEBAL 逐月蒸散发 v2.1"
date: 2026-11-03 12:00:00
permalink: /pages/567adab6/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "evapotranspiration"
  - "gridmet-derived"
  - "landsat-derived"
  - "monthly"
  - "openet"
  - "water"
  - "water-vapor"
---

# OpenET geeSEBAL 逐月蒸散发 v2.1

<!-- imgpipe:hero -->
![OpenET geeSEBAL 逐月蒸散发 v2.1 示例图](/img/datasets/567adab6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/openet/assets/geesebal/conus/gridmet/monthly/v2_1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：OpenET geeSEBAL Monthly Evapotranspiration v2.1

## 这是什么数据

陆地地表能量平衡算法（SEBAL）模型的 Google Earth Engine 实现。

当前 geeSEBAL 版本的概述见 Laipelt 等（2021），其基于 Bastiaanssen 等（1998）开发的原始算法。OpenET geeSEBAL 实现使用 Landsat 第 2 集合的地表温度（LST）数据，以及分别作为瞬时与逐日气象输入的 NLDAS-2 与 gridMET 数据集。

选取冷热端元的自动统计算法基于 Allen 等（2013）提出的极端条件逆建模定标（CIMEC）算法的简化版，其中 LST 与归一化植被指数（NDVI）值的分位数用于在 Landsat 域区内选取端元候选。冷湿端元候选在植被良好区域选取，热干端元候选在植被最少的农田区域选取。基于所选端元，geeSEBAL 假设在冷湿端元所有可用能量都转化为潜热（蒸腾速率高），而在热干端元所有可用能量都转化为感热。最后，逐日蒸散发估算基于蒸发分量从瞬时估算升尺度，假设其在白天恒定，土壤湿度与平流无显著变化。

基于 OpenET 精度评估与互比研究的结果，OpenET geeSEBAL 算法作了如下修改：

1. 使用附加过滤改进 CIMEC 简化版以选取端元，包括使用 USDA 作物数据层（CDL）以及 NDVI、LST 与反照率过滤。2. 基于前期降水对端元 LST 做校正。3. 定义 NLDAS-2 风速阈值以减少大气校正期间的模型不稳定。4. 使用 FAO-56 为参考改进逐日净辐射估算（Allen 等，1998）。

总体而言，geeSEBAL 的性能取决于地形、气候与气象条件，对 CIMEC 自动定标的冷热端元选取敏感性与不确定性较高，对气象输入的敏感性与不确定性较低（Laipelt 等，2021 与 Kayser 等，2022）。为减少复杂地形带来的不确定性，增加了校正地表 LST 与地表总（入射）辐射的改进（包括环境直减率、高程、坡度与坡向），以表征地形特征对模型端元选取算法与 ET 估算的影响。 **OpenET 集合 v2.1**

OpenET 集合 v2.1 是集合 v2.0 的再处理更新版，主要旨在解决 v2.0 的已知问题，同时纳入小的模型改进与输入数据更新。预计两个集合版本之间的 ET 在某些地点与时间会有明显差异。部分更新与变化包括：

* 额外的云筛查与过滤，跳过含未掩膜云和/或大面积积雪的 Landsat 影像。* 重新处理以纳入 NLDAS-2 与 GRIDMET 输入气象数据集的更新。* 对所有需要土地覆盖信息的模型纳入 USGS 年度 NLCD 产品。* 对所有需要作物类型信息的模型纳入最新 USDA CDL。* 更新插值，使逐月 ET 仅当月中所有天都有插值时才生产（减少多云/多雪或低覆盖时期的「count=0」月份）。* 应用发射率校正，解决 Landsat LST 数据的一个已知问题。

[更多信息](https://etdata.org/methods/)

## 覆盖范围与时间

- 覆盖范围：空间：美国本土（CONUS）；时间：2015 年至 2026 年（逐月）；分辨率：30 米。
- 时间范围：2015-10-01 至 2026-09-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| et | 实际蒸散发（ET）总量 | 30 |  |
| count | 当月纳入插值的无云观测数 | 30 |  |

## 能拿来做什么

- 做农田尺度灌溉用水与蒸散发监测。
- 为水资源管理与干旱评估提供逐月 ET 数据。
- 比较多模型集合与单模型 ET 结果的差异。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/openet/assets/geesebal/conus/gridmet/monthly/v2_1');
```

- 数据集编号（Earth Engine ID）：`projects/openet/assets/geesebal/conus/gridmet/monthly/v2_1`
- 提供方：OpenET, Inc.、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_openet_assets_geesebal_conus_gridmet_monthly_v2_1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：evapotranspiration, gridmet-derived, landsat-derived, monthly, openet, water, water-vapor
- 数据引用：Laipelt, L., Kayser, R.H.B., Fleischmann, A.S., Ruhoff, A., Bastiaanssen,
W., Erickson, T.A. and Melton, F., 2021. Long-term monitoring of
evapotranspiration using the SEBAL algorithm and Google Earth Engine cloud
computing. ISPRS Journal of Photogrammetry and Remote Sensing, 178,
pp.81-96.
[doi:10.1016/j.isprsjprs.2021.05.018](https://doi.org/10.1016/j.isprsjprs.2021.05.018)

- DOI：10.1016/j.isprsjprs.2021.05.018

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [OpenET DisALEXI Monthly Evapotranspiration v2.0](/pages/d4a94ba4/)
- [OpenET DisALEXI Monthly Evapotranspiration v2.1](/pages/e41f7d19/)
- [OpenET Ensemble Monthly Evapotranspiration v2.0](/pages/f842a55a/)
- [OpenET Ensemble Monthly Evapotranspiration v2.0 (1985-1999)](/pages/0e0267d6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
