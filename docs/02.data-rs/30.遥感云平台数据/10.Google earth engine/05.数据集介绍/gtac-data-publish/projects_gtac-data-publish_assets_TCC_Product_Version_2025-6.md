---
title: "USFS 树冠覆盖 v2025-6（CONUS 与 OCONUS）"
date: 2026-11-03 12:00:00
permalink: /pages/cc82fb8c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "forest"
  - "fsic-go"
  - "gtac"
  - "landuse-landcover"
  - "redcastle-resources"
  - "tree-cover"
  - "usda"
  - "usfs"
  - "usgs"
---

# USFS 树冠覆盖 v2025-6（CONUS 与 OCONUS）

<!-- imgpipe:hero -->
![USFS 树冠覆盖 v2025-6（CONUS 与 OCONUS） 示例图](/img/datasets/cc82fb8c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gtac-data-publish/assets/TCC/Product_Version/2025-6），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS Tree Canopy Cover v2025-6 (CONUS and OCONUS)

## 这是什么数据

树冠覆盖（TCC）数据套件由美国农业部林务局（USFS）生产，是跨越 1985–2025 年的年度遥感图产出。这些数据支持国家土地覆盖数据库（NLCD）项目，该项目由美国地质调查局（USGS）作为多分辨率土地特征（MRLC）联盟的一部分管理。项目旨在使用最新技术创建一致的「最佳可用」树冠覆盖图。方法详见 Heyer 等（2025）。地理范围包括美国本土（CONUS）与 OCONUS 地区（阿拉斯加东南部（SEAK）、夏威夷（HI）、波多黎各与美属维尔京群岛（PRUSVI））。

**产品**

TCC 数据套件包括三个产品：

* **科学 TCC：** 模型的原始直接产出。

* **科学标准误（SE）：** 所有回归树预测值的模型标准差。

* **NLCD TCC：** 源自年度科学 TCC 影像的细化产品。它经过后处理以减少年际噪声、突出长期趋势，并掩膜特定要素（如水与非树农业）。

每景影像包括一个数据掩膜波段，有三个值，分别表示无数据区（0）、所制图的树冠覆盖区（1）与非处理区（2）。非处理区是研究区内没有无云或无云影数据的像元。无数据与非处理区的像元在 TCC 与 SE 影像中被掩膜。

**数据与方法**

我们使用 USFS 森林清查与分析（FIA）照片解译 TCC 作为参考数据，为 CONUS、SEAK、PRUSVI 与 HI 开发了训练数据与随机森林模型。我们利用 Google Earth Engine（GEE）（Gorelick 等，2017）处理 LandTrendr 与地形预测变量。来自三维高程计划（3DEP）（U.S. Geological Survey，2019）的地形数据包括高程、坡度、坡向正弦与坡向余弦。对 CONUS，我们还纳入了作物数据层（CDL）作为预测变量（Lin 等，2022）。

我们使用 USGS Collection 2 Landsat Tier 1 与 Sentinel 2A/2B Level-1C 大气顶反射率影像生产年度中值合成。为确保数据质量，我们应用了各种算法掩膜云与阴影，包括 cFmask（Foga 等，2017；Zhu 与 Woodcock，2012）、cloudScore（Chastain 等，2019）、s2cloudless（Sentinel-Hub，2021）、Cloud Score+（Pasquarella 等，2023）与 TDOM（Chastain 等，2019）。掩膜后，我们计算年度中值，为每年创建一个无云合成。最后，合成时间序列使用 LandTrendr 做时间分割（Kennedy 等，2010，2018；Cohen 等，2018）。

对 CONUS，我们使用 70% 的参考数据做校准、30% 做独立误差评估。鉴于 CONUS 的生态多样性，我们将建模区分为 54 个瓦片（480 km × 480 km）。在本地计算机上，我们为每个瓦片构建了唯一的随机森林模型，用与中心瓦片周围 5×5 窗口相交的参考数据训练。模型随后部署到 GEE 预测满覆盖 TCC。对 OCONUS 地区，我们使用 80/20 划分，并为每个地区开发单个随机森林模型。

完整的 TCC 方法见 Heyer 等（2025）。

**附加资源**

* 关于方法与精度评估的详细信息，请见 [TCC 方法简报](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/docs/TCC_v2025-6_Methods.pdf) 或 [《遥感科学》期刊文章](https://www.sciencedirect.com/science/article/pii/S2666017225001075)。

* 请见 [TCC 地理数据交换站](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/) 下载数据、元数据与支持文档。

有任何问题或具体数据请求，请联系 [SM.FS.TCC@usda.gov] (mailto:SM.FS.TCC@usda.gov)。

## 覆盖范围与时间

- 覆盖范围：空间：美国（CONUS 与 OCONUS）；时间：1985 年至 2025 年（逐年）；分辨率：30 米。
- 时间范围：1985-06-01 至 2025-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Science_Percent_Tree_Canopy_Cover | 原始的直接模型产出。每个像元有每年的平均预测树冠覆盖值。 | 30 |  |
| Science_Percent_Tree_Canopy_Cover_Standard_Error | 所有回归树预测值的标准差，我们称之为标准误。每个像元有每年的标准误。 | 30 |  |
| NLCD_Percent_Tree_Canopy_Cover | 为生产 NLCD 树冠覆盖，对直接模型产出应用后处理工作流，识别非树像元值并将其设为零百分比树冠覆盖。 | 30 |  |
| data_mask | 三个值，分别表示无数据区、所制图的树冠覆盖区与非处理区。非处理区是研究区内没有无云或无云影数据可用于生产产出的像元。 | 30 |  |

## 能拿来做什么

- 做美国树冠覆盖制图。
- 为 NLCD 提供树冠覆盖数据。
- 分析树冠覆盖长期趋势。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/gtac-data-publish/assets/TCC/Product_Version/2025-6');
```

- 数据集编号（Earth Engine ID）：`projects/gtac-data-publish/assets/TCC/Product_Version/2025-6`
- 提供方：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gtac-data-publish_assets_TCC_Product_Version_2025-6

## 许可与引用

- 许可：proprietary
- 关键词：forest, fsic-go, gtac, landuse-landcover, redcastle-resources, tree-cover, usda, usfs, usgs
- 数据引用：USDA Forest Service. 2025. USFS Tree Canopy Cover v2025.6
(Conterminous United States and Outer Conterminous United States).
Salt Lake City, Utah.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [USFS Landscape Change Monitoring System  v2025-11 (CONUS and OCONUS)](/pages/29c30f03/)
- [USFS TreeMap 2023-1](/pages/0e92aeb8/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
