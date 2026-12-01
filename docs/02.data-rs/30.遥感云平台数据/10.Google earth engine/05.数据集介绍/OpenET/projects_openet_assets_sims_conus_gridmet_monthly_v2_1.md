---
title: "OpenET SIMS 逐月蒸散发 v2.1"
date: 2026-11-03 12:00:00
permalink: /pages/c1a25a5b/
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

# OpenET SIMS 逐月蒸散发 v2.1

<!-- imgpipe:hero -->
![OpenET SIMS 逐月蒸散发 v2.1 示例图](/img/datasets/c1a25a5b.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/openet/assets/sims/conus/gridmet/monthly/v2_1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：OpenET SIMS Monthly Evapotranspiration v2.1

## 这是什么数据

卫星灌溉管理支持（SIMS）。

NASA 卫星灌溉管理支持（SIMS）模型最初开发用于支持从灌溉土地卫星制图作物系数与蒸散发（ET），并增加这类数据的可及性，以支持灌溉调度与农业用水需求的区域评估（Melton 等，2012）。SIMS 使用基于反射率的方法，并纳入 Allen 与 Pereira（2009）与 Pereira 等（2020）描述的密度系数，为每个 30 × 30 米像元计算基础作物系数。相对 SIMS 出版物（Pereira 等，2020），在 OpenET 中实现的主要变化是整合了一个格网土壤水分平衡模型，以考虑降水事件后的土壤蒸发。

OpenET 第一阶段互比与精度评估（Melton 等，2022）的结果显示，SIMS 在生长季对农田站点总体表现良好，但在冬季月份或降水频繁的其他时段有持续的低估偏差。这一结果在预料之中，因为 SIMS 使用的基于反射率的方法对土壤蒸发不敏感。为校正这一低估，在 Google Earth Engine 上实现了一个基于 FAO-56（Allen 等，1998）的土壤水分平衡模型，由 gridMET 格网降水数据驱动来估算土壤蒸发系数。这些系数随后与 SIMS 计算的基础作物系数结合，使用双作物系数方法计算总作物蒸散发。此外，在植被覆盖低或稀疏的时段，SIMS 数据有适度的正偏差。为校正这一偏差，更新了计算最小基础作物系数的方程，使其能达到更低的最小基础作物系数值。SIMS 模型的完整文档、当前算法以及土壤水分平衡模型所用的细节与方程见 SIMS 用户手册。

SIMS 模型按卫星数据测得的当前作物生长阶段与状况计算充分供水条件下的 ET，SIMS 对亏水灌溉作物与短期或间歇性作物水分胁迫的农田一般预期有正偏差。目前 SIMS 仅针对农田实现，非农业土地在本数据集合中被掩膜。未来研究将把 SIMS 使用的植被密度-作物系数方法扩展到其他土地覆盖类型。 **OpenET 集合 v2.1**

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
var dataset = ee.ImageCollection('projects/openet/assets/sims/conus/gridmet/monthly/v2_1');
```

- 数据集编号（Earth Engine ID）：`projects/openet/assets/sims/conus/gridmet/monthly/v2_1`
- 提供方：OpenET, Inc.、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_openet_assets_sims_conus_gridmet_monthly_v2_1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：evapotranspiration, gridmet-derived, landsat-derived, monthly, openet, water, water-vapor
- 数据引用：Melton, F., Huntington, J., Grimm, R., Herring, J., Hall, M., Rollison, D.,
Erickson, T., Allen, R., Anderson, M., Fisher, J., Kilic, A., Senay, G.,
volk, J., Hain, C., Johnson, L., Ruhoff, A., Blanenau, P., Bromley, M.,
Carrara, W., Daudert, B., Doherty, C., Dunkerly, C., Friedrichs, M., Guzman,
A., Halverson, G., Hansen, J., Harding, J., Kang, Y., Ketchum, D., Minor,
B., Morton, C., Revelle, P., Ortega-Salazar, S., Ott, T., Ozdogon, M.,
Schull, M., Wang, T., Yang, Y., Anderson, R., 2021. "OpenET: Filling a
Critical Data Gap in Water Management for the Western United
States. "Journal of the American Water Resources Association, 58(6),
pp.971-994.
[doi:10.1111/1752-1688.12956](https://doi.org/10.1111/1752-1688.12956)

- DOI：10.1111/1752-1688.12956

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [OpenET DisALEXI Monthly Evapotranspiration v2.0](/pages/d4a94ba4/)
- [OpenET DisALEXI Monthly Evapotranspiration v2.1](/pages/e41f7d19/)
- [OpenET Ensemble Monthly Evapotranspiration v2.0](/pages/f842a55a/)
- [OpenET Ensemble Monthly Evapotranspiration v2.0 (1985-1999)](/pages/0e0267d6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
