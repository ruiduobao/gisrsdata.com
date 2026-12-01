---
title: "GPW 年度矮植被高度 v1"
date: 2026-11-03 12:00:00
permalink: /pages/8806b69b/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "canopy"
  - "global"
  - "land"
  - "landcover"
  - "plant-productivity"
  - "vegetation"
---

# GPW 年度矮植被高度 v1

<!-- imgpipe:hero -->
![GPW 年度矮植被高度 v1 示例图](/img/datasets/8806b69b.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/global-pasture-watch/assets/gsvh-30m/v1/short-veg-height_m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GPW Annual short vegetation height v1

## 这是什么数据

此数据集提供 2000 年起全球植被高度中位数，空间分辨率 30 米。由陆地与碳实验室全球牧场观察倡议生产，此数据集在全球以 30 米空间分辨率提供 2000 年起的**植被高度中位数**值（第 50 百分位）。数据集基于 **ICESat-2 ATL08** 植被回波高度中位数，通过机器学习（集成梯度提升树）建模，使用每两个月聚合的 [**GLAD Landsat ARD**（collection-2）](https://glad.umd.edu/ard/home)（见 [Consoli 等，2024](https://peerj.com/articles/18585/)），并结合附加协变量，包括**地形高程**（[GEDTM30](https://doi.org/10.7717/peerj.19673)）、**几何平均温度**以及 **MODIS 长期温度**与**水汽**。

最初设计为支持**开放生态系统**（草地、开放灌木地、稀树草原、苔原）的监测，此数据集提供所有陆地生态系统的满覆盖。因此，森林生态系统的高度中位数值不应被解读为冠层顶部。为与现有其他冠层高度产品比较，访问应用 [GPW 高度比较工具包（GPW-HCT）](https://gpw-lapig.projects.earthengine.app/view/hct)。

**90% 预测区间值**（第 5 与第 95 百分位）的估计在 [OpenLandMap STAC](https://stac.openlandmap.org/gpw_gsvh-30m/collection.json) 提供。

**逐像元趋势分析**使用 [GEE App](https://global-pasture-watch.projects.earthengine.app/view/gsvh-30m) 即时计算。

**局限：**

- **植被异质性**：高度中位数对以草本覆盖为主的景观内的灌木与乔木敏感。专注于草本生物量的用户应考虑使用分数覆盖图处理亚像元混合。未来版本可能纳入 ICESat-2 的垂直结构信息以更好分离木本覆盖。

- **亚年度与季节格局**：当前 ICESat-2 数据密度不足以制图草地生态系统常见的季节高度变化。需要更多激光雷达采集或来自持续测量的更密集采样来捕捉更频繁的快照，从而改进年内变化与扰动（包括放牧、火烧与收割）的监测。

- **数据限制与不确定性**：训练数据限于强波束、夜间测量以最小化信号噪声，并应用了附加滤波，但这并未完全考虑 ICESat-2 任务的所有数据不确定性来源。此外，云覆盖与烟雾阻碍信号穿透，增加了某些区域的不确定性。具体对 2019 年，模型表现略差于较近年份，可能与 ICESat-2 任务初期的数据可用性与质量差异有关。

- **极矮植被检测困难**：包括 ICESat-2 在内的激光雷达传感器难以准确测量极低的冠层，尤其在稀疏覆盖或部分地面遮挡时。训练数据不识别距地表低于 50 cm 的植被，可能导致最矮或最稀疏土地覆盖（如湿地盐沼）高度的高估。

- **最大高度的低估**：训练的机器学习模型表现出趋向均值的倾向，导致过窄且乐观的[预测区间](https://stac.openlandmap.org/gpw_gsvh-30m/collection.json)。由于极高处植被高度被低估，解读极高森林区域的绝对值时应小心，但相对格局与趋势仍有信息量。

- **有限的独立验证**：虽然已对照 ICESat-2 数据（测试集）验证，但使用机载或无人机激光雷达的更广泛验证对在区域级全面评估数据集质量是必要的。

**更多信息见 [Hunter 等，2025](https://doi.org/10.1038/s41597-025-05739-6)、[Zenodo](https://doi.org/10.5281/zenodo.15198654) 与 [Global Pasture Watch GitHub 站点](https://github.com/wri/global-pasture-watch)**

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2024 年（逐年）；分辨率：30 米。
- 时间范围：2000-01-01 至 2025-01-01

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| height | 植被高度中位数 | 30 |  |

## 能拿来做什么

- 做全球植被高度制图。
- 监测开放生态系统结构。
- 为生物量与碳评估提供高度数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/global-pasture-watch/assets/gsvh-30m/v1/short-veg-height_m');
```

- 数据集编号（Earth Engine ID）：`projects/global-pasture-watch/assets/gsvh-30m/v1/short-veg-height_m`
- 提供方：Land and Carbon Lab Global Pasture Watch、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_gsvh-30m_v1_short-veg-height_m

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：canopy, global, land, landcover, plant-productivity, vegetation
- 数据引用：Parente, L., Hunter, M., Ho, Y., Bonannella, C. el al. (2025).
Global Pasture Watch - Annual short vegetation height maps at
30-m spatial resolution (2000—2022) (Version v1)
[Data set]. Zenodo. [doi:https://doi.org/10.5281/zenodo.15198654](https://doi.org/10.5281/zenodo.15198654)

- DOI：10.5281/zenodo.15198654

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [GPW 耕作草地年度概率 v1](/pages/56d5400c/)
- [GPW Annual Dominant Class of Grasslands v1](/pages/2d5999d1/)
- [GPW Annual Probabilities of Natural/Semi-natural Grasslands v1](/pages/a9fff33d/)
- [GPW Annual livestock headcount FAOSTAT-adjusted v1](/pages/8143047b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
