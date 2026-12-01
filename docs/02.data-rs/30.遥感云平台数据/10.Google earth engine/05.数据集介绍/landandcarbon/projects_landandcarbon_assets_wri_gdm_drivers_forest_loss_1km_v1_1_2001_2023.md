---
title: "WRI/Google DeepMind 全球森林损失驱动 2001–2023 v1.1"
date: 2026-11-03 12:00:00
permalink: /pages/2abda7d3/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "deforestation"
  - "forest"
  - "forest-biomass"
  - "google"
  - "landuse"
  - "wri"
---

# WRI/Google DeepMind 全球森林损失驱动 2001–2023 v1.1

<!-- imgpipe:hero -->
![WRI/Google DeepMind 全球森林损失驱动 2001–2023 v1.1 示例图](/img/datasets/2abda7d3.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/landandcarbon/assets/wri_gdm_drivers_forest_loss_1km/v1_1_2001_2023），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WRI/Google DeepMind Global Drivers of Forest Loss 2001-2023 v1.1

## 这是什么数据

此数据集在全球以 1 公里分辨率制图 2001–2023 年树冠损失的主导驱动。数据由世界资源研究所（WRI）与 Google DeepMind 生产，使用全球神经网络模型（ResNet）开发，该模型在一组通过甚高分辨率卫星影像视觉解译收集的样本上训练。模型使用卫星影像（Landsat 7 与 8、Sentinel-2）与辅助数据将七个驱动类别分类：永久农业、硬商品、轮垦、采伐、野火、定居点与基础设施以及其他自然扰动。通过甚高分辨率卫星影像解译收集的独立分层随机样本用于估计图的精度。

「驱动」定义为树冠损失的直接原因，可包括临时扰动（自然或人为）或因转变为非森林土地利用导致的树冠永久损失（如毁林）。「主导」驱动定义为在该时段内造成每个 1 公里单元内大部分树冠损失的直接驱动。类别定义如下：

* 永久农业：为小到大规模农业的长期、永久树冠损失。包括多年生树木作物，以及牧场与季节性作物和种植系统，可能包括休耕期。若农业活动有可见证据表明在树冠损失事件后持续且不属于临时种植周期的一部分，则视为「永久」。* 硬商品：因采矿或能源基础设施的建立或扩张导致的损失。* 轮垦：为临时种植的小到中规模清理，之后被遗弃，随后次生林或植被再生长。* 采伐：在受管理的、天然或半天然森林与人工林中发生的森林经营与采伐活动，常有随后年份森林再生长或种植的证据。包括皆伐与择伐、采伐道路的建立、森林疏伐以及抢救或卫生采伐。* 野火：火灾导致的树冠损失，之后无可见的人类转变或农业活动。火灾可能由自然原因（如闪电）引发，也可能与人类活动相关（意外或故意）。* 定居点与基础设施：因道路、定居点、城市区或建成基础设施的扩张与集约化导致的树冠损失（不与其他类别关联）。* 其他自然扰动：因其他非火自然扰动（如滑坡、虫灾、河流改道）导致的树冠损失。若自然原因导致的损失之后有抢救或卫生采伐，则分类为采伐。

**局限**：此产品不区分*天然林*与*种植树木*（如人工林、树木作物或农林系统）的损失。虽然与*永久农业*、*硬商品*以及*定居点与基础设施*类别关联的树冠损失是毁林（森林向另一土地利用的永久转变）的近似表示，这些类别有时可能包括种植树木的清理。例如，清理并重植果园将被包括在*永久农业*类别中，但不是天然林的毁林。同样，天然林被木纤维人工林替代与 2000 年前已建立人工林内的例行采伐不做区分，因为两者都包括在采伐类别中。

此产品显示整个时段内每个 1 公里单元的主导驱动。若多个驱动在同一单元内以更小尺度发生，它不显示多个驱动，也不详述多个驱动在时段内不同时间发生的序列。此外，这些数据的范围限于为 [Global Forest Change v1.11](https://www.science.org/doi/10.1126/science.1244693) 树冠损失产品所制图的树冠损失归因驱动，因此损失的检测受该产品精度的制约。

**方法的完整说明、技术规格、定义、精度与局限见出版物**：[https://doi.org/10.1088/1748-9326/add606](https://doi.org/10.1088/1748-9326/add606)。数据也可在 [Zenodo](https://zenodo.org/records/15225267) 与 [WRI 数据浏览器](https://datasets.wri.org/datasets/dominant-drivers-of-tree-cover-loss-at-1km-v1-1) 下载。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2001–2023 年；分辨率：1,111.95 米。
- 时间范围：2001-01-01 至 2024-01-01

## 分辨率与规格

- 空间分辨率：约 1,111.95 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 基于原始概率的最可能类别。 | 1111.95 |  |
| probability_1 | 「永久农业」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_2 | 「硬商品」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_3 | 「轮垦」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_4 | 「采伐」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_5 | 「野火」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_6 | 「定居点与基础设施」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |
| probability_7 | 「其他自然扰动」类别的概率（缩放到 [0-250]）。 | 1111.95 |  |

## 能拿来做什么

- 做全球森林损失驱动归因。
- 分析毁林与退化的主导原因。
- 为森林政策与 REDD+ 提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/landandcarbon/assets/wri_gdm_drivers_forest_loss_1km/v1_1_2001_2023');
```

- 数据集编号（Earth Engine ID）：`projects/landandcarbon/assets/wri_gdm_drivers_forest_loss_1km/v1_1_2001_2023`
- 提供方：World Resources Institute、Google DeepMind、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_landandcarbon_assets_wri_gdm_drivers_forest_loss_1km_v1_1_2001_2023

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：agriculture, deforestation, forest, forest-biomass, google, landuse, wri
- 数据引用：Sims, M.J., R. Stanimirova, A. Raichuk, M. Neumann, J. Richter, F. Follett, 
J. MacCarthy, K. Lister, C. Randle, L. Sloat, E. Esipova, J. Jupiter, C. Stanton, 
D. Morris, C.M. Slay, D. Purves, and N. Harris. 2025. 
“Global Drivers of Forest Loss at 1 Km Resolution.” 
Environmental Research Letters 20 (7): 074027. 
[doi:10.1088/1748-9326/add606](https://doi.org/10.1088/1748-9326/add606)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [WRI/Google DeepMind Global Drivers of Forest Loss 2001-2022 v1.0](/pages/ecd487fd/)
- [WRI/Google DeepMind Global Drivers of Forest Loss 2001-2024 v1.2](/pages/10be9544/)
- [WRI/Google DeepMind Global Drivers of Forest Loss 2001-2025 v1.3](/pages/a08e035d/)
- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
