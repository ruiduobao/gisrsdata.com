---
title: "NEON 冠层氮含量（CNC）"
date: 2026-11-03 12:00:00
permalink: /pages/367cdba3/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "airborne"
  - "canopy"
  - "forest"
  - "highres"
  - "hyperspectral"
  - "neon"
  - "nitrogen"
  - "plant-productivity"
  - "surface-reflectance"
  - "vegetation"
---

# NEON 冠层氮含量（CNC）

<!-- imgpipe:hero -->
![NEON 冠层氮含量（CNC） 示例图](/img/datasets/367cdba3.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/neon-prod-earthengine/assets/CNC/002），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NEON Canopy Nitrogen Content (CNC)

## 这是什么数据

建模的冠层氮浓度，用 NEON 植物叶片化学观测校准，用 L1 地表方向反射率预测，源自 [NEON 成像光谱仪（NIS）](https://www.neonscience.org/data-collection/imaging-spectrometer)。波段包括 1) 冠层氮百分比，2) 冠层氮模型不确定性，3) 针叶与非针叶模型的分类结果，以及 4) 基于 NDVI 阈值的有效像元掩膜。

冠层氮数据产品提供逐像元的冠层氮百分比估计。建模结果通过训练随机森林模型生成，该模型利用方向反射率光谱作为预测变量，野外收集的冠层叶片化学测量用于模型校准与验证。针叶与非针叶氮模型都被使用，因为这些不同植物功能型的最终模型参数差异显著。模型用 NEON 观测站历史上收集的样本训练，并适当滤波数据质量问题。值只在植被样本上训练，因此模型在其他景观类型中可能不准确。虽然所有像元都提供，导出了 NDVI 阈值掩膜以隔离有植被的像元。

GEE 中的可用性可能不代表 NEON 数据门户（下文链接）中的完整可用性。附加站点与年份可应请求添加到 GEE，发送电子邮件至 listaopgee@battelleecology.org。

更多细节见 [NEON 数据产品 DP3.30018.002](https://data.neonscience.org/data-products/DP3.30018.002)。

文档：[冠层氮——镶嵌（DP3.30018.002）快速入门指南](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30018.002v1?inline=true&fallback=html)

从探索 [GEE 中 AOP 数据入门教程系列](https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series) 开始。

在 [NEON AOP GEE 数据查看器应用](https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop) 中浏览 AOP 数据并与之交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国 NEON 站点；时间：2013 年至 2021 年；分辨率：1 米。
- 时间范围：2013-01-01 至 2021-07-18

## 分辨率与规格

- 空间分辨率：约 1 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Nitrogen_Percent | 冠层氮百分比 | 1 |  |
| Nitrogen_Uncertainty | 与 %N 预测关联的不确定性；通过取随机森林模型中每棵决策树的 %N 预测的标准差计算。 | 1 |  |
| Needle_Non-needle_Classification | 使用支持向量机（SVM）分类创建的二元图。非针叶类别包括所有非针叶的植被类型，如阔叶树、灌木、草本覆盖等。为针叶与非针叶植被类型开发了独立的随机森林回归模型预测叶片氮值。 | 1 |  |
| Valid_Pixel_Classification | 基于 NDVI 阈值 0.2 的二元图，NDVI < 0.2 的像元设为 0（无效）。旨在支持排除非植被区域，如道路、水体、建成区等。 | 1 |  |

## 能拿来做什么

- 做 NEON 站点生态遥感分析。
- 为植被与地形研究提供机载观测数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/CNC/002');
```

- 数据集编号（Earth Engine ID）：`projects/neon-prod-earthengine/assets/CNC/002`
- 提供方：NEON、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_CNC_002

## 许可与引用

- 许可：CC0-1.0
- 关键词：airborne, canopy, forest, highres, hyperspectral, neon, nitrogen, plant-productivity, surface-reflectance, vegetation
- 数据引用：See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [NEON Canopy Height Model (CHM)](/pages/99d51ae1/)
- [NEON RGB Camera Imagery](/pages/703789c5/)
- [NEON Surface Bidirectional Reflectance](/pages/5eca6c2f/)
- [NEON Surface Directional Reflectance](/pages/9b88087a/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
