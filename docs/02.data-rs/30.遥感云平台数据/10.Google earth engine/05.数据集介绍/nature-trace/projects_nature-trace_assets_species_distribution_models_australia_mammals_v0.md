---
title: "物种分布：澳大利亚哺乳动物"
date: 2026-11-03 12:00:00
permalink: /pages/5f62c483/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "alphaearth-derived"
  - "biodiversity"
  - "conservation"
  - "ecosystems"
  - "species"
---

# 物种分布：澳大利亚哺乳动物

<!-- imgpipe:hero -->
![物种分布：澳大利亚哺乳动物 示例图](/img/datasets/5f62c483.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/species_distribution_models/australia_mammals/v0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Species Distribution, Australia Mammals

## 这是什么数据

这些物种分布模型产出由 Google 与 [QCIF](https://www.qcif.edu.au/) 和 [EcoCommons](https://www.ecocommons.org.au/) 合作开发，表示物种相对出现可能性的估计（即较高的值指示在给定调查方法与给定调查努力下，物种在某位置被检测到的可能性较高，相对于较低的值）。

它们使用多物种异质图神经网络模型生成，在来自全球生物多样性信息机构（[Global Biodiversity Information Facility](https://www.gbif.org/)）的 2017–2024 年（含）174 种澳大利亚哺乳动物的物种观测数据上联合训练，结合来自 COMBINE 的同一物种的物种[性状](https://figshare.com/articles/dataset/COMBINE_a_Coalesced_Mammal_Database_of_Intrinsic_and_extrinsic_traits/13028255/4)与分类数据，以及由 [AlphaEarth Foundations](https://deepmind.google/discover/blog/alphaearth-foundations-helps-map-our-planet-in-unprecedented-detail/) 嵌入的卫星与环境数据。[此工作的先前阶段与模型架构在此描述](https://ar5iv.labs.arxiv.org/html/2503.11900)。物种地理分布的估计以约 1 公里分辨率（S2 单元 13 级）做出。

这些分布旨在支持 [全球生物多样性框架](https://www.cbd.int/gbf/targets) 等保护倡议，其中包括 [30x30](https://en.wikipedia.org/wiki/30_by_30)。分布很可能可通过用附加物种观测数据（若可用）微调而显著改进。

局限：

* 实验状态：这些结果旨在作为早期研究的演示，尚未经过同行评审。* 聚合与特异验证：论文所述较早运行的模型产出已对照专家生产的栖息地面积图集体评估（所有物种平均 [ROC AUC](https://bookdown.org/pjhanly/fw840hanly/week-4-species-distribution-models.html#area-under-the-curve-auc) = 0.89，每个发布物种 AUC ROC > 0.9），但未由物种专家逐物种审查。* 仅出现数据约束：这些模型主要在仅出现数据上训练。产出表示在当前调查努力下检测的相对可能性，而非真实占据概率。* 输入数据偏差：这些图的精度与输入数据集内在相关。生物多样性观测数据已知包含空间、时间与分类偏差（常反映道路或人口中心附近的可达性而非真实生物分布）。物种观测数据的可用性也被发现[反映社会与政治不平等](https://www.science.org/doi/abs/10.1126/science.adh8874)。这些偏差可能传播到最终模型产出。

此实验预览于 2025 年 11 月 5 日发布。

## 覆盖范围与时间

- 覆盖范围：空间：澳大利亚；时间：2017 年至 2024 年；分辨率：1,000 米。
- 时间范围：2017-01-01 至 2025-01-01

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| AgileAntechinus | Agile Antechinus 出现的可能性（缩放到 [0-250]） | 1000 |  |
| AustralianSwampRat | Australian Swamp Rat 出现的可能性（缩放到 [0-250]） | 1000 |  |
| BlackFlyingFox | Black flying fox 出现的可能性（缩放到 [0-250]） | 1000 |  |
| BrownAntechinus | Brown Antechinus 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Brush-TailedPhascogale | Brush-tailed Phascogale 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Brush-TailedRock-Wallaby | Brush-tailed Rock-wallaby 出现的可能性（缩放到 [0-250]） | 1000 |  |
| BushRat | Bush Rat 出现的可能性（缩放到 [0-250]） | 1000 |  |
| CommonRingtailPossum | Common Ringtail Possum 出现的可能性（缩放到 [0-250]） | 1000 |  |
| CommonWombat | Common Wombat 出现的可能性（缩放到 [0-250]） | 1000 |  |
| EasternGreyKangaroo | Eastern Grey Kangaroo 出现的可能性（缩放到 [0-250]） | 1000 |  |
| GreaterGlider | Greater Glider 出现的可能性（缩放到 [0-250]） | 1000 |  |
| HastingsRiverMouse | Hastings River Mouse 出现的可能性（缩放到 [0-250]） | 1000 |  |
| LeadbeatersPossum | Leadbeater's Possum 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Long-NosedBandicoot | Long-nosed Bandicoot 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Long-NosedPotoroo | Long-nosed Potoroo 出现的可能性（缩放到 [0-250]） | 1000 |  |
| LumholtzsTree-Kangaroo | Lumholtz's Tree-kangaroo 出现的可能性（缩放到 [0-250]） | 1000 |  |
| MountainBrushtailPossum | Mountain Brushtail Possum 出现的可能性（缩放到 [0-250]） | 1000 |  |
| NorthernBrownBandicoot | Northern Brown Bandicoot 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Platypus | Platypus 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Short-EaredPossum | Short-eared Possum 出现的可能性（缩放到 [0-250]） | 1000 |  |
| SouthernBrownBandicoot | Southern Brown Bandicoot 出现的可能性（缩放到 [0-250]） | 1000 |  |
| SquirrelGlider | Squirrel Glider 出现的可能性（缩放到 [0-250]） | 1000 |  |
| SwampWallaby | Swamp Wallaby 出现的可能性（缩放到 [0-250]） | 1000 |  |
| WesternGreyKangaroo | Western Grey Kangaroo 出现的可能性（缩放到 [0-250]） | 1000 |  |
| Yellow-FootedAntechinus | Yellow-footed Antechinus 出现的可能性（缩放到 [0-250]） | 1000 |  |

## 能拿来做什么

- 做澳大利亚哺乳动物分布建模。
- 为保护规划提供物种出现可能性。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/nature-trace/assets/species_distribution_models/australia_mammals/v0');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/species_distribution_models/australia_mammals/v0`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_species_distribution_models_australia_mammals_v0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：alphaearth-derived, biodiversity, conservation, ecosystems, species
- 数据引用：Google LLC, "Australian mammal species distributions" (2025). Available online at https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_species_distribution_models_australia_mammals_v0.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Forest Typology (ForTy) 2020 v1.0](/pages/0dd1f91c/)
- [Natural Forests of the World 2020](/pages/ed95a390/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
