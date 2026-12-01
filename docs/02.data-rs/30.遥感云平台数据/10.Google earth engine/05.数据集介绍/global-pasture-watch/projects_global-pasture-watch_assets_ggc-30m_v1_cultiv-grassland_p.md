---
title: "GPW 耕作草地年度概率 v1"
date: 2026-11-03 12:00:00
permalink: /pages/56d5400c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "global"
  - "land"
  - "landcover"
  - "landuse"
  - "landuse-landcover"
  - "pasture"
  - "rangeland"
  - "vegetation"
---

# GPW 耕作草地年度概率 v1

<!-- imgpipe:hero -->
![GPW 耕作草地年度概率 v1 示例图](/img/datasets/56d5400c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/global-pasture-watch/assets/ggc-30m/v1/cultiv-grassland_p），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GPW Annual Probabilities of Cultivated Grasslands v1

## 这是什么数据

此数据集提供 2000 至 2022 年全球耕作草地年度概率图，空间分辨率 30 米。由陆地与碳实验室全球牧场观察（Global Pasture Watch）倡议生产，所制图的草地范围包括任何包含至少 30% 干或湿低植被（以草与杂类草为主，低于 3 米）的土地覆盖类型，且：

- 树冠覆盖（高于 5 米）最多 50%，- 其他木本植被（灌木与开放灌木地）最多 70%，以及 - 农田与其他植被镶嵌景观中活跃农田覆盖最多 50%。

草地范围分类为两类：- **耕作草地**：草与其他牧草植物被有意种植与管理的区域，以及原生草地型植被中明显表现出针对特定人类导向用途（如定向放牧牲畜）的主动与重度管理的区域。- **自然/半自然草地**：相对未扰动的原生草地/矮高植被，如草原与苔原，以及过去经历过不同程度人类活动、可能由于历史土地利用与自然过程而包含原生与引入物种混合的区域。一般而言，它们在整个景观中表现出外观自然的多样植被格局与明显有序的水文关系。

所实施的方法考虑了 [GLAD Landsat ARD-2 影像](https://glad.umd.edu/ard)（处理为无云双月聚合，见 [Consoli 等，2024](https://doi.org/10.7717/peerj.18585)），伴随气候、地形与邻近协变量、时空机器学习（逐类随机森林）与超过 230 万个参考样本（在甚高分辨率影像中视觉解译）。定制概率阈值（基于五折空间交叉验证与平衡的精确率与召回率）用于导出主导类图，耕作与自然/半自然草地概率阈值分别为 0.32 与 0.42。

**局限：** 草地范围在非洲东南部（津巴布韦与莫桑比克）与澳大利亚东部（Mulga 生态区的灌木地与林地）部分被低估。农田在北非部分地区、阿拉伯半岛、西澳大利亚、新西兰、玻利维亚中部与马托格罗索州（巴西）被误分类为草地。由于 Landsat 7 SLC 故障，草地概率的规则条纹在地块级可见，特别是在 2012 年。较粗分辨率图层（可达性图与 MODIS 产品）的使用在乌拉圭、阿根廷西南部、安哥拉南部与非洲萨赫勒地区引入了曲线宏观误差（由于基于三次样条的降尺度策略）。用户需要意识到这些局限与已知问题，并在使用此初始预测阶段的地图时仔细考虑。GPW 正积极通过 [Geo-Wiki 平台](https://www.geo-wiki.org) 收集系统反馈，验证当前版本并改进数据集的未来版本。

**更多信息见 [Parente 等，2024](http://doi.org/10.1038/s41597-024-04139-6)、[Zenodo](https://zenodo.org/records/13890401) 与 [Global Pasture Watch GitHub 站点](https://github.com/wri/global-pasture-watch)**

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2022 年（逐年）；分辨率：30 米。
- 时间范围：2000-01-01 至 2023-01-01

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| probability | 通过随机森林导出的耕作草地概率值。 | 30 |  |

## 能拿来做什么

- 做全球草地范围与分类制图。
- 分析耕作草地与自然草地分布。
- 为牧场管理与碳评估提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/global-pasture-watch/assets/ggc-30m/v1/cultiv-grassland_p');
```

- 数据集编号（Earth Engine ID）：`projects/global-pasture-watch/assets/ggc-30m/v1/cultiv-grassland_p`
- 提供方：Land and Carbon Lab Global Pasture Watch、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_ggc-30m_v1_cultiv-grassland_p

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：global, land, landcover, landuse, landuse-landcover, pasture, rangeland, vegetation
- 数据引用：Parente, L., Sloat, L., Mesquita, V., et al. (2024) 
Global Pasture Watch - Annual grassland class and extent 
maps at 30-m spatial resolution (2000—2022) (Version v1) 
[Data set]. Zenodo
[doi:https://doi.org/10.5281/zenodo.13890401](https://doi.org/10.5281/zenodo.13890401)

- DOI：10.5281/zenodo.13890401

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [GPW Annual Dominant Class of Grasslands v1](/pages/2d5999d1/)
- [GPW Annual Probabilities of Natural/Semi-natural Grasslands v1](/pages/a9fff33d/)
- [GPW Annual livestock headcount FAOSTAT-adjusted v1](/pages/8143047b/)
- [GPW Annual short vegetation height v1](/pages/8806b69b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
