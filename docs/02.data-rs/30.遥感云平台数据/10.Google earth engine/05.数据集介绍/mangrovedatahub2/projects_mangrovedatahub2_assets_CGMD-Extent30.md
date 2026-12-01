---
title: "全球年度红树林范围（1984–2023）"
date: 2026-11-03 12:00:00
permalink: /pages/d9b25120/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "annual"
  - "coastal"
  - "forest-biomass"
  - "global"
  - "landsat-derived"
  - "landuse-landcover"
  - "mangrove"
  - "table"
  - "wetland"
---

# 全球年度红树林范围（1984–2023）

<!-- imgpipe:hero -->
![全球年度红树林范围（1984–2023） 示例图](/img/datasets/d9b25120.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/mangrovedatahub2/assets/CGMD-Extent30），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Global Annual Mangrove Extent (1984-2023)

## 这是什么数据

CGMD-Extent30（连续全球红树林动态——30 米分辨率年度红树林范围）数据集提供 1984 至 2023 年全球年度红树林范围。数据集以单个 Earth Engine `FeatureCollection` 分发，每个要素表示特定年份所制图的一个红树林多边形。

数据集在 Google Earth Engine 平台内由长期 Landsat 时间序列观测生成。我们首先为三个基线时段（表示 1980 年代、2010 年与 2023 年）制图红树林范围，使用无云 Landsat 合成、先前全球红树林图、自动导出的训练样本、局地化机器学习分类器与分类后细化。基线时段之间的真实红树林损失与增益随后使用变化检测程序识别，中间年份的年度红树林范围图使用时间一致性算法重建。

数据集使用独立参考样本验证。对静态红树林范围，全球用户精度与生产者精度约 90%。对红树林变化（包括损失与增益），用户精度与生产者精度约 80%。

此数据集旨在支持红树林面积长期动态的大规模分析，包括损失、增益、持续、海岸生态系统监测与蓝碳评估。

由于数据集以年度时间分辨率提供，检测变化的时序应在年度尺度解读。日历年晚期发生的变化可能在下一年度图中检测到，导致高达一年的潜在时间偏移。此外，持续少于三年的短暂红树林损失被视为退化而非持续范围损失；因此，这些区域在年度范围产品中仍分类为红树林。为快速可视化与探索性分析，鼓励用户访问 [CGMD Earth Engine 应用](https://zhenzhang.users.earthengine.app/view/globalmangrovedynamic)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：1984 年至 2023 年（逐年）；格式：多边形矢量。
- 时间范围：1984-01-01 至 2023-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| year | INT | 数据年份，范围 1984 至 2023。 |
| gridcode | INT | 所制图红树林范围的来源标志。值 1 表示源自清晰 Landsat 观测的范围；值 2 表示使用最新可用清晰 Landsat 观测填隙的范围。 |
| area_km2 | DOUBLE | 多边形面积（平方公里），在 Behrmann 等面积投影下计算。 |

## 能拿来做什么

- 做全球红树林动态分析。
- 为蓝碳评估与海岸监测提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('projects/mangrovedatahub2/assets/CGMD-Extent30');
```

- 数据集编号（Earth Engine ID）：`projects/mangrovedatahub2/assets/CGMD-Extent30`
- 提供方：The Mangrove Lab、Dr. Zhen Zhang、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_mangrovedatahub2_assets_CGMD-Extent30

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：annual, coastal, forest-biomass, global, landsat-derived, landuse-landcover, mangrove, table, wetland
- 数据引用：Zhang, Z., Murray, N., Song, X., ... & Friess, D. (2026). Unexpected expansion and regrowth in Earth's mangrove forests over the past four decades. Science. https://doi.org/10.1126/science.aec9773


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Global Annual Mangrove Fractional Canopy Cover (1984-2023)](/pages/1d338cf7/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
