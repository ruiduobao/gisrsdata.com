---
title: "RCMAP 牧场组分时间序列（1985–2023），v06"
date: 2026-11-03 12:00:00
permalink: /pages/6303ae17/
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

# RCMAP 牧场组分时间序列（1985–2023），v06

<!-- imgpipe:hero -->
![RCMAP 牧场组分时间序列（1985–2023），v06 示例图](/img/datasets/6303ae17.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：RCMAP Rangeland Component Timeseries (1985-2023), v06

## 这是什么数据

RCMAP（牧场状况监测评估与投影）数据集使用 1985–2023 年的 Landsat 影像，量化北美西部牧场组分的覆盖百分比。RCMAP 产品套件由十个分数数组分组成：一年生草本、裸地、草本、枯落物、非山艾灌木、多年生草本、山艾、灌木、树木与灌木高度，外加每个组分的时间趋势。相对于前几代，RCMAP 过程做了若干改进。首先，高分辨率训练使用改进的神经网络分类器与建模方法修订。这些数据是 RCMAP 方法的基础。训练数据库通过纳入额外数据集进一步改进。其次，Landsat 合成方法得到改进，以更好地捕捉每年与整个时段的条件范围。这些合成基于 Collection 2 Landsat 数据，具有改进的地理定位精度与动态范围。最后，纳入了山艾生物群系的加拿大部份，使研究区扩大了 29,199 平方公里。

使用开源软件与 USGS 高性能计算（HPC）资源提高了处理效率。制图区包括八个区域，随后镶嵌在一起。这些数据可用于回答关于气候变化影响与管理实践适宜性的关键问题。组分产品可在 [多分辨率土地特征联盟](https://www.mrlc.gov/data) 下载。

另见：

* Rigge, M., H. Shi, C. Homer, P. Danielson, and B. Granneman. 2019.
  Long-term trajectories of fractional component change in the Northern
  Great Basin, USA. Ecosphere 10(6):e02762.
  [doi:10.1002/ecs2.2762](https://doi.org/10.1002/ecs2.2762)

* Rigge, M., C. Homer, L. Cleeves, D. K. Meyer, B. Bunde, H. Shi, G. Xian,
  S. Schell, and M. Bobo. 2020. Quantifying western U.S. rangelands as
  fractional components with multi-resolution remote sensing and in situ
  data. Remote Sensing 12.
  [doi:10.3390/rs12030412](https://doi.org/10.3390/rs12030412)

* Rigge, M., C. Homer, H. Shi, D. Meyer, B.
  Bunde, B. Granneman, K. Postma, P. Danielson, A. Case, and G. Xian. 2021.
  Rangeland Fractional Components Across the Western United States
  from 1985 to 2018. Remote Sensing 13:813.
  [doi:10.3390/rs13040813](https://doi.org/10.3390/rs13040813).',

## 覆盖范围与时间

- 覆盖范围：空间：北美西部；时间：1985 年至 2023 年；分辨率：30 米。
- 时间范围：1985-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| rangeland_annual_herbaceous | 像元被一年生草本植被覆盖的百分比。 | 30 |  |
| rangeland_bare_ground | 像元被裸地覆盖的百分比。 | 30 |  |
| rangeland_non_sagebrush_shrub | 像元被非山艾灌木覆盖的百分比。 | 30 |  |
| rangeland_herbaceous | 像元被草本植被覆盖的百分比。 | 30 |  |
| rangeland_litter | 像元被枯落物覆盖的百分比。 | 30 |  |
| rangeland_sagebrush | 像元被山艾（*Artemisia* spp）覆盖的百分比。 | 30 |  |
| rangeland_shrub | 像元被灌木覆盖的百分比。 | 30 |  |
| rangeland_shrub_height | 灌木的平均高度（厘米）。 | 30 |  |
| rangeland_perennial_herbaceous | 像元被多年生草本植被覆盖的百分比。 | 30 |  |
| rangeland_tree | 像元被树木覆盖的百分比。 | 30 |  |

## 能拿来做什么

- 做北美西部牧场组分覆盖与趋势分析。
- 评估气候变化对牧场的影响。
- 为牧场管理提供长时序组分数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2023_REL/RCMAP/V6/COVER`
- 提供方：United States Geological Survey and Bureau of Land Management、Google Earth Engine、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_COVER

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

- 波段单位：rangeland_annual_herbaceous = %；rangeland_bare_ground = %；rangeland_non_sagebrush_shrub = %；rangeland_herbaceous = %；rangeland_litter = %；rangeland_sagebrush = %；rangeland_shrub = %；rangeland_shrub_height = cm；rangeland_perennial_herbaceous = %；rangeland_tree = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -128.003° 至 -99.6758°，纬度 26.5157° 至 51.5761°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1985-01-01 至 2023-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Rangeland Annual Herbaceous %（波段 rangeland_annual_herbaceous，拉伸 0 – 100，调色板 101 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v06。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey and Bureau of Land Management（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_RCMAP_V6_COVER.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
