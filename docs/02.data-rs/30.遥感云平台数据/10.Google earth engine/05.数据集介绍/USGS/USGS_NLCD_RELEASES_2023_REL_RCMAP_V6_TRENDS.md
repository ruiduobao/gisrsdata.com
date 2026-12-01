---
title: "RCMAP 牧场组分时间序列趋势（1985–2023），v06"
date: 2026-11-03 12:00:00
permalink: /pages/3cd62e9c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "climate-change"
  - "disturbance"
  - "landsat-derived"
  - "landuse-landcover"
  - "nlcd"
  - "rangeland"
  - "trends"
---

# RCMAP 牧场组分时间序列趋势（1985–2023），v06

<!-- imgpipe:hero -->
![RCMAP 牧场组分时间序列趋势（1985–2023），v06 示例图](/img/datasets/3cd62e9c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：RCMAP Rangeland Trends for Component Timeseries (1985-2023), v06

## 这是什么数据

RCMAP（牧场状况监测评估与投影）数据集使用 1985–2023 年的 Landsat 影像，量化北美西部牧场组分的覆盖百分比。RCMAP 产品套件由十个分数数组分组成：一年生草本、裸地、草本、枯落物、非山艾灌木、多年生草本、山艾、灌木、树木与灌木高度，外加每个组分的时间趋势。相对于前几代，RCMAP 过程做了若干改进。首先，高分辨率训练使用改进的神经网络分类器与建模方法修订。这些数据是 RCMAP 方法的基础。训练数据库通过纳入额外数据集进一步改进。其次，Landsat 合成方法得到改进，以更好地捕捉每年与整个时段的条件范围。这些合成基于 Collection 2 Landsat 数据，具有改进的地理定位精度与动态范围。最后，纳入了山艾生物群系的加拿大部份，使研究区扩大了 29,199 平方公里。

使用开源软件与 USGS 高性能计算（HPC）资源提高了处理效率。制图区包括八个区域，随后镶嵌在一起。这些数据可用于回答关于气候变化影响与管理实践适宜性的关键问题。组分产品可在 [多分辨率土地特征联盟](https://www.mrlc.gov/data) 下载。

每个 RCMAP 组分的时间模式用两种方法评估：1) 线性趋势；2) 基于像元级结构变化、使用 8 年时间移动窗口的断点与稳定状态方法。线性趋势产品包括由最小二乘线性回归计算的斜率与 p 值。斜率表示时间序列内每年平均覆盖百分比变化，p 值反映每个像元变化的可信度。结构变化方法将时间序列划分为斜率值相似的段，统计显著的断点指示对先前轨迹的扰动。断点趋势分析套件依赖结构断点方法，从而识别时间序列中断点的数量与时间，以及每段的显著性。生产了以下统计：1) 对每个组分、每年，断点的有无；2) 每年发生的段的斜率、p 值与标准误差；3) 总体模型 R2（模型对时间剖面的拟合质量）；4) 一个指数，总变化强度。此指数反映该像元中各组分发生的总变化量。线性与结构变化方法在变化模式上大体一致，但后者更常发现断点，大多数像元至少有一个断点。结构变化模型为具有非单调趋势的显著少数像元提供更稳健的统计，同时去除一些从长期角度看可能多余的年际信号。

## 覆盖范围与时间

- 覆盖范围：空间：北美西部；时间：1985 年至 2023 年；分辨率：30 米。
- 时间范围：1985-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| annual_herbaceous_break_point | 一年生草本时间序列中观测到的结构断点数量 | 30 |  |
| bare_ground_break_point | 裸地时间序列中观测到的结构断点数量 | 30 |  |
| herbaceous_break_point | 草本时间序列中观测到的结构断点数量 | 30 |  |
| litter_break_point | 枯落物时间序列中观测到的结构断点数量 | 30 |  |
| sagebrush_break_point | 山艾时间序列中观测到的结构断点数量 | 30 |  |
| shrub_break_point | 灌木时间序列中观测到的结构断点数量 | 30 |  |
| shrub_height_break_point | 灌木高度时间序列中观测到的结构断点数量 | 30 |  |
| non_sagebrush_shrub_break_point | 非山艾灌木时间序列中观测到的结构断点数量 | 30 |  |
| perennial_herbaceous_break_point | 多年生草本时间序列中观测到的结构断点数量 | 30 |  |
| tree_break_point | 树木时间序列中观测到的结构断点数量 | 30 |  |
| annual_herbaceous_linear_model_pvalue | 一年生草本时间序列线性趋势模型的 P 值 | 30 |  |
| bare_ground_linear_model_pvalue | 裸地时间序列线性趋势模型的 P 值 | 30 |  |
| herbaceous_linear_model_pvalue | 草本时间序列线性趋势模型的 P 值 | 30 |  |
| litter_linear_model_pvalue | 枯落物时间序列线性趋势模型的 P 值 | 30 |  |
| sagebrush_linear_model_pvalue | 山艾时间序列线性趋势模型的 P 值 | 30 |  |
| shrub_linear_model_pvalue | 灌木时间序列线性趋势模型的 P 值 | 30 |  |
| shrub_height_linear_model_pvalue | 灌木高度时间序列线性趋势模型的 P 值 | 30 |  |
| non_sagebrush_shrub_linear_model_pvalue | 非山艾灌木时间序列线性趋势模型的 P 值 | 30 |  |
| perennial_herbaceous_linear_model_pvalue | 多年生草本时间序列线性趋势模型的 P 值 | 30 |  |
| tree_linear_model_pvalue | 树木时间序列线性趋势模型的 P 值 | 30 |  |
| annual_herbaceous_linear_model_slope | 一年生草本时间序列线性趋势模型的斜率 | 30 |  |
| bare_ground_linear_model_slope | 裸地时间序列线性趋势模型的斜率 | 30 |  |
| herbaceous_linear_model_slope | 草本时间序列线性趋势模型的斜率 | 30 |  |
| litter_linear_model_slope | 枯落物时间序列线性趋势模型的斜率 | 30 |  |
| sagebrush_linear_model_slope | 山艾时间序列线性趋势模型的斜率 | 30 |  |
| shrub_linear_model_slope | 灌木时间序列线性趋势模型的斜率 | 30 |  |
| shrub_height_linear_model_slope | 灌木高度时间序列线性趋势模型的斜率 | 30 |  |
| non_sagebrush_shrub_linear_model_slope | 非山艾灌木时间序列线性趋势模型的斜率 | 30 |  |
| perennial_herbaceous_linear_model_slope | 多年生草本时间序列线性趋势模型的斜率 | 30 |  |
| tree_linear_model_slope | 树木时间序列线性趋势模型的斜率 | 30 |  |
| annual_herbaceous_most_recent_break_point | 一年生草本时间序列中最近断点的年份 | 30 |  |
| bare_ground_most_recent_break_point | 裸地时间序列中最近断点的年份 | 30 |  |
| herbaceous_most_recent_break_point | 草本时间序列中最近断点的年份 | 30 |  |
| litter_most_recent_break_point | 枯落物时间序列中最近断点的年份 | 30 |  |
| sagebrush_most_recent_break_point | 山艾时间序列中最近断点的年份 | 30 |  |
| shrub_most_recent_break_point | 灌木时间序列中最近断点的年份 | 30 |  |
| shrub_height_most_recent_break_point | 灌木高度时间序列中最近断点的年份 | 30 |  |
| non_sagebrush_shrub_most_recent_break_point | 非山艾灌木时间序列中最近断点的年份 | 30 |  |
| perennial_herbaceous_most_recent_break_point | 多年生草本时间序列中最近断点的年份 | 30 |  |
| tree_most_recent_break_point | 树木时间序列中最近断点的年份 | 30 |  |
| total_change_intensity_index | 总变化强度是一个派生指数，旨在突出主要组分（灌木、裸地、枯落物与草本）的总变化量。变化指示结构变化分析的斜率值。值的构造使 100 表示所有组分中观测到的最大变化，0 表示无变化。 | 30 |  |

## 能拿来做什么

- 做北美西部牧场组分覆盖与趋势分析。
- 评估气候变化对牧场的影响。
- 为牧场管理提供长时序组分数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/TRENDS`
- 提供方：United States Geological Survey and Bureau of Land Management、Google Earth Engine、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS

## 许可与引用

- 许可：CC0-1.0
- 关键词：climate-change, disturbance, landsat-derived, landuse-landcover, nlcd, rangeland, trends
- 数据引用：Rigge, M.B., Bunde, B., Postma, K., and Shi, H., 2024,
Rangeland Condition Monitoring Assessment and Projection (RCMAP)
Fractional Component Time-Series Across the Western U.S. 1985-2023:
U.S. Geological Survey data release,
[doi:10.5066/P9SJXUI1](https://doi.org/10.5066/P9SJXUI1).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：count：annual_herbaceous_break_point, bare_ground_break_point, herbaceous_break_point, litter_break_point, sagebrush_break_point, shrub_break_point, shrub_height_break_point, non_sagebrush_shrub_break_point, perennial_herbaceous_break_point, tree_break_point；P-value：annual_herbaceous_linear_model_pvalue, bare_ground_linear_model_pvalue, herbaceous_linear_model_pvalue, litter_linear_model_pvalue, sagebrush_linear_model_pvalue, shrub_linear_model_pvalue, shrub_height_linear_model_pvalue, non_sagebrush_shrub_linear_model_pvalue, perennial_herbaceous_linear_model_pvalue, tree_linear_model_pvalue；% change/y：annual_herbaceous_linear_model_slope, bare_ground_linear_model_slope, herbaceous_linear_model_slope, litter_linear_model_slope, sagebrush_linear_model_slope, shrub_linear_model_slope, shrub_height_linear_model_slope, non_sagebrush_shrub_linear_model_slope, perennial_herbaceous_linear_model_slope, tree_linear_model_slope；y：annual_herbaceous_most_recent_break_point, bare_ground_most_recent_break_point, herbaceous_most_recent_break_point, litter_most_recent_break_point, sagebrush_most_recent_break_point, shrub_most_recent_break_point, shrub_height_most_recent_break_point, non_sagebrush_shrub_most_recent_break_point, perennial_herbaceous_most_recent_break_point, tree_most_recent_break_point；Dimensionless：total_change_intensity_index。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -128.003° 至 -99.6758°，纬度 26.5157° 至 51.5761°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1985-01-01 至 2023-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：annual herbaceous breakpoint in integer（波段 annual_herbaceous_break_point，拉伸 0 – 5，调色板 101 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v06。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey and Bureau of Land Management（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_TRENDS.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
