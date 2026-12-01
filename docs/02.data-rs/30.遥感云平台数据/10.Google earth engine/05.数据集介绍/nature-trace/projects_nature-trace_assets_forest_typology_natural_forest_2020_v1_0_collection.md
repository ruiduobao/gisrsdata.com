---
title: "世界天然林 2020"
date: 2026-11-03 12:00:00
permalink: /pages/ed95a390/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "biodiversity"
  - "climate"
  - "conservation"
  - "deforestation"
  - "eudr"
  - "forest"
  - "forest-biomass"
---

# 世界天然林 2020

<!-- imgpipe:hero -->
![世界天然林 2020 示例图](/img/datasets/ed95a390.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/forest_typology/natural_forest_2020_v1_0_collection），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Natural Forests of the World 2020

## 这是什么数据

《世界天然林 2020》提供 2020 年全球天然林概率图，分辨率 10 米。它被开发以支持欧盟毁林法规（EUDR）等倡议以及森林保护与监测的其他努力。此图表示区域为天然林的可能性，天然林包括原始林、天然更新的次生林与受管理的天然林。它将这些与人工林、树木作物与其他土地覆盖类型区分。数据集使用多模态时空视觉变换器模型创建，该模型分析了季节性多时相 Sentinel-2 卫星影像与地形数据（基于 TanDEM-X 的哥白尼 GLO-30 DEM 的高程、坡度、坡向）。数据以概率图提供，允许用户应用概率阈值创建针对其特定需求的二元天然林图。

局限：虽然此图提供有价值的全球基线，用户应意识到我们图中的几个局限（在 OA 最优概率阈值 0.52 下评估）：

* 模型可能难以区分复杂的农林系统（如带遮荫树木作物的），小农农业镶嵌也可能难以与天然林区分。* 区分人工林与天然更新林可能具有挑战性，特别是在北方与一些温带区，那里天然林物种多样性较低、采伐轮伐时间比热带更长。* 稀疏天然林，如稀树草原，常处于树冠高度与覆盖比的天然林定义阈值处。扰动事件（如火、采伐）后即刻的森林类型指定本身就模糊。从卫星影像可能不清楚森林将天然更新还是土地将转变为另一用途（如种植园、农业）。* 其他潜在混淆区域可能包括城市区内的大型公园，或满足森林定义标准但非天然的种植树带。* 我们天然林图的精度与用于训练标签生成的各种输入数据集的质量与一致性内在相关。这些数据集使用不同的方法、空间分辨率、时间范围与定义创建。一些标签图层是其他模型的产出，因此受这些模型质量的限制。虽然我们的方法旨在协调来源并减轻单个数据集错误的影响，基础数据中的不一致与不准确仍可能影响最终图。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2020 年；分辨率：10 米。
- 时间范围：2020-01-01 至 2020-12-31

## 分辨率与规格

- 空间分辨率：约 10 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B0 | 天然林概率（缩放到 [0-250]）。 | 10 |  |

## 能拿来做什么

- 做全球天然林概率制图。
- 为 EUDR 与森林保护提供基线。
- 区分天然林与人工林。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/nature-trace/assets/forest_typology/natural_forest_2020_v1_0_collection');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/forest_typology/natural_forest_2020_v1_0_collection`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_forest_typology_natural_forest_2020_v1_0_collection

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：biodiversity, climate, conservation, deforestation, eudr, forest, forest-biomass
- 数据引用：Maxim Neumann , Anton Raichuk, Radost Stanimirova, Michelle Sims , Sarah Carter,
Elizabeth Goldman, Melanie Rey, Yuchang Jiang, Keith Anderson, Petra Poklukar,
Katelyn Tarrio, Myroslava Lesiv, Steffen Fritz, Nicholas Clinton,
Charlotte Stanton, Dan Morris, Drew Purves, "Natural forests of the world:
A 2020 baseline for deforestation and degradation monitoring" (in review).
[doi:10.31223/X5ZX6P](https://doi.org/10.31223/X5ZX6P),


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Forest Typology (ForTy) 2020 v1.0](/pages/0dd1f91c/)
- [Species Distribution, Australia Mammals](/pages/5f62c483/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
