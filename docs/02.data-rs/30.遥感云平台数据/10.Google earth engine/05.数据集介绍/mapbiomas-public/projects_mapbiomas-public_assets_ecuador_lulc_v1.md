---
title: "MapBiomas 土地利用与土地覆盖——厄瓜多尔 V1.0"
date: 2026-11-03 12:00:00
permalink: /pages/b15ed4a1/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "landsat-derived"
  - "landuse-landcover"
---

# MapBiomas 土地利用与土地覆盖——厄瓜多尔 V1.0

<!-- imgpipe:hero -->
![MapBiomas 土地利用与土地覆盖——厄瓜多尔 V1.0 示例图](/img/datasets/b15ed4a1.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/mapbiomas-public/assets/ecuador/lulc/v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MapBiomas Land Use and Land Cover - Ecuador V1.0

## 这是什么数据

MapBiomas 厄瓜多尔土地利用与土地覆盖（LULC）数据集由 MapBiomas 项目使用 Landsat 卫星影像与机器学习分类技术逐年生产。数据集提供 1985 至 2024 年期间一致的年度土地覆盖图，分辨率 30 米。

厄瓜多尔领土包括四个不同的自然区：亚马逊（Oriente）、安第斯高地（Sierra）、太平洋海岸（Costa）与加拉帕戈斯群岛。此地理多样性反映在分类图例中，包括厄瓜多尔生态系统特有的类别，如安第斯草本与灌木植被、洪泛安第斯草本、红树林与香蕉种植园。

集合中每景影像包含一个名为「classification」的波段，整数值表示该年的类别土地覆盖类别。分类基于 Landsat 5（TM）、Landsat 7（ETM+）、Landsat 8 与 9（OLI/TIRS）地表反射率数据，预处理以生成年度无云合成。分类过程使用以参考样本训练的自动决策树，并由区域专家验证。

更多信息、分类图例、方法与精度评估，访问 [MapBiomas 网站](https://mapbiomas.org/en)。

## 覆盖范围与时间

- 覆盖范围：空间：厄瓜多尔；时间：1985 年至 2024 年（逐年）；分辨率：30 米。
- 时间范围：1985-01-01 至 2024-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 土地利用与土地覆盖分类，整数值对应 MapBiomas Ecuador图例类别。 | 30 |  |

## 能拿来做什么

- 做土地利用与土地覆盖变化分析。
- 监测毁林与景观动态。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/mapbiomas-public/assets/ecuador/lulc/v1');
```

- 数据集编号（Earth Engine ID）：`projects/mapbiomas-public/assets/ecuador/lulc/v1`
- 提供方：MapBiomas、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_mapbiomas-public_assets_ecuador_lulc_v1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：landsat-derived, landuse-landcover
- 数据引用：Souza et al. (2020) - Reconstructing Three Decades of Land Use and Land Cover
Changes in Brazilian Biomes with Landsat Archive and Earth Engine - Remote Sensing,
Volume 12, Issue 17, 10.3390/rs12172735.

[doi:10.3390/rs12172735](https://doi.org/10.3390/rs12172735)

- DOI：10.3390/rs12172735

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MapBiomas Land Use and Land Cover - Bolivia V1.0](/pages/2910108a/)
- [MapBiomas Land Use and Land Cover - Brazil V1.0](/pages/38f0ccc8/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
