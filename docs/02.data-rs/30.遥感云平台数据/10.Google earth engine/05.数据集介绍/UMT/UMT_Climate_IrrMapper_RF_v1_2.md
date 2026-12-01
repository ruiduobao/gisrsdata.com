---
title: "IrrMapper 灌溉土地 1.2 版"
date: 2026-11-03 12:00:00
permalink: /pages/9b77de6e/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "landsat-derived"
---

# IrrMapper 灌溉土地 1.2 版

<!-- imgpipe:hero -->
![IrrMapper 灌溉土地 1.2 版 示例图](/img/datasets/9b77de6e.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UMT/Climate/IrrMapper_RF/v1_2），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：IrrMapper Irrigated Lands, Version 1.2

## 这是什么数据

IrrMapper 是对美国西部 11 个州灌溉状态的年度分类，使用随机森林算法在 Landsat 尺度（即 30 米）制作，覆盖 1986 年至今。

虽然 [IrrMapper 论文](https://www.mdpi.com/2072-4292/12/14/2328) 描述了四类分类（即灌溉、旱地、未耕作、湿地），但数据集被转换为灌溉与非灌溉的二值分类。

「灌溉」指年内探测到任何灌溉。IrrMapper 随机森林模型使用一个广泛的土地覆盖地理空间数据库训练，涵盖灌溉与非灌溉四个类别，包括 50,000 多块人工核实的灌溉田、38,000 块旱地田与 500,000 多平方公里未耕作土地。

1.2 版大幅扩展了原始训练数据、为每个州构建了随机森林模型，并做了更彻底的验证与不确定性分析。见我们关于灌溉对径流影响的[论文](https://www.nature.com/articles/s43247-023-01152-2)的[补充材料](https://static-content.springer.com/esm/art%3A10.1038%2Fs43247-023-01152-2/MediaObjects/43247_2023_1152_MOESM3_ESM.docx)。

## 覆盖范围与时间

- 覆盖范围：空间：美国西部 11 州；时间：1986 年至今（逐年）；分辨率：30 米。
- 时间范围：1986-01-01 至 2025-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 灌溉像元值为 1，其他像元被掩膜。 | 30 |  |

## 能拿来做什么

- 做美国西部灌溉农业制图与用水分析。
- 研究灌溉对径流与水资源的影响。
- 为农业管理提供长时序灌溉范围。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('UMT/Climate/IrrMapper_RF/v1_2');
```

- 数据集编号（Earth Engine ID）：`UMT/Climate/IrrMapper_RF/v1_2`
- 提供方：University of Montana / Montana Climate Office、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UMT_Climate_IrrMapper_RF_v1_2

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：agriculture, landsat-derived
- 数据引用：
Ketchum, D.; Jencso, K.; Maneta, M.P.; Melton, F.; Jones, M.O.; Huntington, J.
IrrMapper: A Machine Learning Approach for High Resolution Mapping of
Irrigated Agriculture Across the Western U.S.,
Remote Sens. 2020, 12, 2328. [doi:10.3390/rs12142328](https://doi.org/10.3390/rs12142328)

Ketchum, D., Hoylman, Z.H., Huntington, J. et al. Irrigation intensification impacts sustainability
of streamflow in the Western United States. Commun Earth Environ 4, 479 (2023). [doi:10.1038/s43247-023-01152-2](https://doi.org/10.1038/s43247-023-01152-2)



> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -124.5° 至 -99°，纬度 31.3° 至 49°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1986-01-01 至 2025-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：IrrMapper Irrigated Lands (1986 - present)（波段 classification，拉伸 0 – 1，调色板 blue）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1.2；latest-version: UMT_Climate_IrrMapper_RF_v1_2；predecessor-version: UMT_Climate_IrrMapper_RF_v1_1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of Montana / Montana Climate Office（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UMT/UMT_Climate_IrrMapper_RF_v1_2.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [IrrMapper Irrigated Lands, Version 1.1 [deprecated]](/pages/f8e57c67/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
