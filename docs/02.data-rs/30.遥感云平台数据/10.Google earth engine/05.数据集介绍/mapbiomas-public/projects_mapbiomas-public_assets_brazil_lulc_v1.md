---
title: "MapBiomas 土地利用与土地覆盖——巴西 V1.0"
date: 2026-11-03 12:00:00
permalink: /pages/38f0ccc8/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "landsat-derived"
  - "landuse-landcover"
---

# MapBiomas 土地利用与土地覆盖——巴西 V1.0

<!-- imgpipe:hero -->
![MapBiomas 土地利用与土地覆盖——巴西 V1.0 示例图](/img/datasets/38f0ccc8.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/mapbiomas-public/assets/brazil/lulc/v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MapBiomas Land Use and Land Cover - Brazil V1.0

## 这是什么数据

MapBiomas 巴西土地利用与土地覆盖（LULC）数据集由 MapBiomas 项目使用 Landsat 卫星影像与机器学习分类技术逐年生产。数据集提供一致的、主题详细的图，分辨率 30 米，覆盖数十年并逐年更新。

集合中每景影像包含年度土地覆盖分类，像元值表示类别土地覆盖类别，如森林、农业、牧场、水体与城市区。分类图例标准化并在所有年份保持一致，支持土地利用变化、毁林、再造林与其他景观动态的多时相分析。

分类基于 Landsat 5（TM）、Landsat 7（ETM+）、Landsat 8 与 9（OLI/TIRS）地表反射率数据，预处理并镶嵌以生成每年的无云合成。分类过程包括以参考样本训练的自动决策树，以及区域专家的人工验证。

每景影像包含一个名为「classification」的波段，表示该特定年份、版本与集合 id 的土地覆盖分类。

更多信息、分类图例、方法与精度评估，访问 [MapBiomas 网站](https://mapbiomas.org/en)。

建议查阅分类图例解读类别值。注意 MapBiomas 提供离散分类图，不是概率。这些图最适合地图转移、时间序列分析与土地政策监测应用。

## 覆盖范围与时间

- 覆盖范围：空间：巴西；时间：1985 年至 2024 年（逐年）；分辨率：30 米。
- 时间范围：1985-01-01 至 2024-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 土地利用与土地覆盖分类，整数值对应 MapBiomas 图例类别。 | 30 |  |

## 能拿来做什么

- 做土地利用与土地覆盖变化分析。
- 监测毁林与景观动态。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/mapbiomas-public/assets/brazil/lulc/v1');
```

- 数据集编号（Earth Engine ID）：`projects/mapbiomas-public/assets/brazil/lulc/v1`
- 提供方：MapBiomas、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_mapbiomas-public_assets_brazil_lulc_v1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：landsat-derived, landuse-landcover
- 数据引用：Souza et al. (2020) – Reconstructing Three Decades of Land Use and Land Cover Changes in Brazilian Biomes with Landsat Archive and Earth Engine – Remote Sensing, 
Volume 12, Issue 17, 10.3390/rs12172735.

[doi:10.3390/rs12172735](https://doi.org/10.3390/rs12172735)


- DOI：10.3390/rs12172735

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MapBiomas Land Use and Land Cover - Bolivia V1.0](/pages/2910108a/)
- [MapBiomas Land Use and Land Cover - Ecuador V1.0](/pages/b15ed4a1/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
