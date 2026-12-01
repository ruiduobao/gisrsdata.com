---
title: "USFS 树冠覆盖 v2023-5（CONUS 与 OCONUS）[已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/51bbe693/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "forest"
  - "gtac"
  - "landuse-landcover"
  - "redcastle-resources"
  - "usda"
  - "usfs"
  - "usgs"
---

# USFS 树冠覆盖 v2023-5（CONUS 与 OCONUS）[已弃用]

<!-- imgpipe:hero -->
![USFS 树冠覆盖 v2023-5（CONUS 与 OCONUS）[已弃用] 示例图](/img/datasets/51bbe693.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS Tree Canopy Cover v2023-5 (CONUS and OCONUS) [deprecated]

## 这是什么数据

**概述**

由美国农业部林务局（USFS）生产的树冠覆盖（TCC）数据套件是年度的基于遥感的地图产出，跨越 1985–2023 年。这些数据支持国家土地覆盖数据库（NLCD）项目，该项目由美国地质调查局（USGS）作为多分辨率土地特征（MRLC）联盟的一部分管理。该项目旨在使用最新技术创建树冠覆盖的一致「最佳可用」图。地理范围包括美国本土（CONUS）与 OCONUS 地区（阿拉斯加东南部（SEAK）、夏威夷、波多黎各与美属维尔京群岛（PRUSVI））。

**产品**

TCC 数据套件包括三个产品：

* **科学 TCC：** 模型的原始直接产出。

* **科学标准误差（SE）：** 所有回归树预测值的模型标准差。

* **NLCD TCC：** 由年度科学 TCC 影像导出的精化产品。它经后处理以减少年际噪声、突出长期趋势，并掩膜特定要素（如水与非树木农业）。

每景影像包括一个数据掩膜波段，有三个值，分别表示无数据区域（0）、已制图的树冠覆盖（1）与非处理区域（2）。非处理区域是研究区内没有无云或无云影数据的像元。无数据与非处理区域像元在 TCC 与 SE 影像中被掩膜。

**数据与方法**

我们使用 USFS 森林清查与分析（FIA）的照片解译 TCC 作为参考数据，为 CONUS、SEAK、PRUSVI 与 HAWAII 开发了训练数据与随机森林模型。我们利用 Google Earth Engine（GEE）（Gorelick 等，2017）处理拟合的 LandTrendr 与地形预测器。来自三维高程计划（3DEP）（U.S. Geological Survey，2019）的地形数据包括高程、坡度、坡向正弦与坡向余弦。对 CONUS，我们还纳入了作物数据层（CDL）作为预测器（Lin 等，2022）。

我们使用 USGS Collection 2 Landsat Tier 1 与 Sentinel-2A/2B 的 1C 级大气顶反射率影像生产年度中值合成。为确保数据质量，我们应用了多种算法掩膜云与阴影，包括 cFmask（Foga 等，2017；Zhu 与 Woodcock，2012）、cloudScore（Chastain 等，2019）、s2cloudless（Sentinel-Hub，2021）、Cloud Score+（Pasquarella 等，2023）与 TDOM（Chastain 等，2019）。掩膜后，我们计算年度中值，创建每年的单个无云合成。最后，合成时间序列使用 LandTrendr 做时间分割（Kennedy 等，2010、2018；Cohen 等，2018）。

对 CONUS，我们使用 70% 的参考数据做校准、30% 做独立误差评估。鉴于 CONUS 的生态多样性，我们将建模区分为 54 个分幅（480 公里 × 480 公里）。我们在本地计算机上为每个分幅构建一个独特的随机森林模型（Breiman，2001），用与中心分幅周围 5×5 窗口相交的参考数据训练。然后将模型部署在 GEE 中预测全覆盖 TCC。对 OCONUS 地区，我们使用 80/20 划分，为每个地区开发一个随机森林模型。

**其他资源**

* 方法与精度评估的详细信息见 [TCC 方法简报](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/docs/TCC_v2023-5_Methods.pdf) 或 [Science of Remote Sensing 期刊文章](https://www.sciencedirect.com/science/article/pii/S2666017225001075)。

* 数据下载、元数据与支持文档见 [TCC 地理数据交换站](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/)。

* 字符串 HAWAII 将在即将发布的 v2025.6 数据中更新为 HI。

有任何问题或具体数据请求，请联系 [sm.fs.tcc@usda.gov]。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土与本土以外地区；时间：1985 年至 2023 年（逐年）；分辨率：30 米。
- 时间范围：1985-06-01 至 2023-09-30

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Science_Percent_Tree_Canopy_Cover | 原始的直接模型产出。每个像元有每年的平均预测树冠覆盖值。 | 30 |  |
| Science_Percent_Tree_Canopy_Cover_Standard_Error | 所有回归树预测值的标准差，我们称之为标准误差。每个像元有每年的标准误差。 | 30 |  |
| NLCD_Percent_Tree_Canopy_Cover | 为生产 NLCD 树冠覆盖，对直接模型产出应用后处理工作流，识别非树木像元值并将其设为百分之零的树冠覆盖。 | 30 |  |
| data_mask | 三个值，分别表示无数据区域、已制图的树冠覆盖与非处理区域。非处理区域是研究区内像元没有可用的无云或无云影数据来生产产出之处。 | 30 |  |

## 能拿来做什么

- 做树冠覆盖制图与变化分析。
- 为森林监测提供 TCC 与不确定性。
- 评估森林冠层长期趋势。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2023_REL/TCC/v2023-5`
- 提供方：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5

## 许可与引用

- 许可：proprietary
- 关键词：forest, gtac, landuse-landcover, redcastle-resources, usda, usfs, usgs
- 数据引用：USDA Forest Service. 2025. USFS Tree Canopy Cover v2023.5
(Conterminous United States and Outer Conterminous United States).
Salt Lake City, Utah.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：Science_Percent_Tree_Canopy_Cover = %；Science_Percent_Tree_Canopy_Cover_Standard_Error = %；NLCD_Percent_Tree_Canopy_Cover = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -135.286° 至 -56.4463°，纬度 20.3838° 至 52.4594°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1985-06-01 至 2023-09-30。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：tccViz（波段 Science_Percent_Tree_Canopy_Cover，拉伸 0 – 100，调色板 14 色）；seViz（波段 Science_Percent_Tree_Canopy_Cover_Standard_Error，拉伸 0 – 4000，调色板 000000, FFFFFF）；nlcdViz（波段 NLCD_Percent_Tree_Canopy_Cover，拉伸 0 – 100，调色板 14 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service. 2025. USFS Tree Canopy Cover v2023.5 (Conterminous United States and Outer Conterminous United States). Salt Lake City, Utah.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = v2023-5；latest-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6；predecessor-version: USGS_NLCD_RELEASES_2021_REL_TCC_v2021-4；successor-version: projects_gtac-data-publish_assets_TCC_Product_Version_2025-6。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2023_REL_TCC_v2023-5.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
