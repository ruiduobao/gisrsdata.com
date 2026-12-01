---
title: "GPW 年度未校准总初级生产力（uGPP）v1"
date: 2026-11-03 12:00:00
permalink: /pages/49bcd349/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "global"
  - "land"
  - "landcover"
  - "landuse"
  - "plant-productivity"
  - "vegetation"
---

# GPW 年度未校准总初级生产力（uGPP）v1

<!-- imgpipe:hero -->
![GPW 年度未校准总初级生产力（uGPP）v1 示例图](/img/datasets/49bcd349.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/global-pasture-watch/assets/ggpp-30m/v1/ugpp_m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GPW Annual uncalibrated Gross Primary Productivity (uGPP) v1

## 这是什么数据

此数据集提供 2000 年起全球基于 EO 的未校准总初级生产力，空间分辨率 30 米。由陆地与碳实验室全球牧场观察倡议生产，当前数据集在全球以 30 米空间分辨率提供 2000 年起的总初级生产力（GPP）值。GPP 值通过**光利用效率（LUE）**方法建模，其中 [**GLAD Landsat ARD**（collection-2）](https://glad.umd.edu/ard/home) 每两个月聚合一次（[Consoli 等，2024](https://peerj.com/articles/18585/)），并与 1 公里 **MODIS 温度**数据与 1° **CERES 光合有效辐射**（PAR）结合。

为保持数据集灵活，最大光利用效率（LUEmax）对**所有土地覆盖类型**都设为 1 gC/m²/day/MJ，允许用户之后按特定土地覆盖图或区域条件校准 GPP 值。

**双月未校准总初级生产力（uGPP）**值（在 [OpenLandMap STAC](https://stac.openlandmap.org/gpw_ugpp.daily-30m/collection.json) 提供）按年平均并在完整 365 天周期内累加，生产全球年度 uGPP 值，单位为 gC/m²/year。

**草地 GPP** 值使用 [GEE App](https://global-pasture-watch.projects.earthengine.app/view/ggpp-30m) 即时计算。

**局限：**

- **输入数据分辨率不匹配**：数据集以 30 米分辨率提供，但温度（MOD11A1）与光合有效辐射（CERES PAR）的关键输入变量来自粗得多的产品（分别为 1 公里与约 111 公里）。此信息的降尺度可能引入不确定性，且可能无法捕捉影响植物生产力的细尺度小气候条件。

- **数据伪影**：数据集包含已知视觉伪影，包括某些区域的竖直条纹（「条纹效应」），这是 Landsat 7 传感器问题（扫描线校正器故障）与随后用于创建底层反射率存档的填隙过程的结果（[Consoli 等，2024](https://peerj.com/articles/18585/)）。这些伪影在多云与积雪期可能扰乱 GPP 估计的空间连续性。

- **时间分辨率**：数据以双月时间分辨率生产。这一时间框架可能不足以捕捉关键生长期或植物对环境变化的快速响应（强降雨），使准确捕捉生产力峰值与季节变化变得困难。

- **草地校准**：草地 GPP 值对所有全球草地使用单一最大光利用效率（LUEmax）参数（0.86 gC/m²/year/MJ），基于 MOD17 算法。此值未针对特定草地类型或局地条件优化。因此，与地面通量塔测量相比，模型表现出低估 GPP 的倾向。

- **对草地图精度的依赖**：草地 GPP 值的精度取决于底层 [GPW 草地图](https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_ggc-30m_v1_grassland_c) 的精度。源图中任何土地覆盖误分类（如灌木地或农田被识别为草地）都将导致这些位置 GPP 估计的相应错误。

**更多信息见 [Isik 等，2025](https://doi.org/10.7717/peerj.19774)、[Zenodo](https://doi.org/10.5281/zenodo.15675358) 与 [Global Pasture Watch GitHub 站点](https://github.com/wri/global-pasture-watch)**

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2023 年（逐年）；分辨率：30 米。
- 时间范围：2000-01-01 至 2024-01-01

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| gc_m2 | 每平方米每年的碳克数（gC/m²/year） | 30 |  |

## 能拿来做什么

- 做全球总初级生产力估算。
- 分析草地碳吸收。
- 为生产力建模提供未校准基线。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/global-pasture-watch/assets/ggpp-30m/v1/ugpp_m');
```

- 数据集编号（Earth Engine ID）：`projects/global-pasture-watch/assets/ggpp-30m/v1/ugpp_m`
- 提供方：Land and Carbon Lab Global Pasture Watch、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_ggpp-30m_v1_ugpp_m

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：global, land, landcover, landuse, plant-productivity, vegetation
- 数据引用：Isik, M. S., Mesquita, V., Parente, L., & Consoli, D. (2025). 
Global Pasture Watch - Source Code of the Global Uncalibrated EO-based GPP and 
Grassland GPP Maps at 30m. Zenodo.
[Source code]. Zenodo
[doi:https://doi.org/10.5281/zenodo.15675358](https://doi.org/10.5281/zenodo.15675358)

- DOI：10.5281/zenodo.13890401

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [GPW 耕作草地年度概率 v1](/pages/56d5400c/)
- [GPW Annual Dominant Class of Grasslands v1](/pages/2d5999d1/)
- [GPW Annual Probabilities of Natural/Semi-natural Grasslands v1](/pages/a9fff33d/)
- [GPW Annual livestock headcount FAOSTAT-adjusted v1](/pages/8143047b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
