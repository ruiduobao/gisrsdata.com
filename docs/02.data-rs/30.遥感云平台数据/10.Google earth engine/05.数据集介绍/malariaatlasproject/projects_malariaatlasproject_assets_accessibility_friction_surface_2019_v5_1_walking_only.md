---
title: "疟疾地图项目全球摩擦面 2019（仅步行）"
date: 2026-11-03 12:00:00
permalink: /pages/b8f48e30/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "accessibility"
  - "map"
  - "population"
---

# 疟疾地图项目全球摩擦面 2019（仅步行）

<!-- imgpipe:hero -->
![疟疾地图项目全球摩擦面 2019（仅步行） 示例图](/img/datasets/b8f48e30.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/malariaatlasproject/assets/accessibility/friction_surface/2019_v5_1_walking_only），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Malaria Atlas Project Global Friction Surface 2019 (Walking Only)

## 这是什么数据

此全球摩擦面列举了 2019 标称年北纬 85 度至南纬 60 度之间所有陆地像元的陆上旅行速度。此表面基于「仅步行」旅行速度，只使用非机动交通方式。此图通过 MAP（牛津大学）、Telethon Kids 研究所（澳大利亚珀斯）、Google 与荷兰特温特大学的合作生产。

此项目建立在 Weiss 等 2018 先前发表的工作（[doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)）之上。Weiss 等（2018）利用了道路（包括 Open Street Map 与 Google 道路数据集的首次全球尺度使用）、铁路、河流、湖泊、海洋、地形条件（坡度与高程）、土地覆盖类型与国界数据集。这些数据集各被赋予一个或多个旅行速度，以穿越该类型每个像元的时间表示。数据集随后合并生产「摩擦面」；一张每个像元按其中出现的类型被赋予标称总体旅行速度的图。

对当前项目，创建了更新的摩擦面以纳入 OSM 道路数据的近期改进。此摩擦面与 2015 版本（Weiss 等 2018）之间的差异不必然指示基础设施的变化（如新道路建成）。此类差异远更可能与数据质量改进关联，特别是对 OSM 道路覆盖的更新。因此，摩擦面与所得旅行时间图之间的比较应谨慎进行，一般不应解读为表示可达性随时间的变化。

此图表示此分配过程的旅行速度，以行进一米所需的分钟数表示。它构成随附论文所述全球医疗可达性图的基础数据集。

源数据集的致谢如随附论文所述。

## 覆盖范围与时间

- 覆盖范围：空间：全球（85°N 至 60°S）；时间：2019 年；分辨率：927.67 米。
- 时间范围：2019-01-01 至 2020-01-01

## 分辨率与规格

- 空间分辨率：约 927.67 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| friction | 使用非机动交通的陆上旅行速度。 | 927.67 |  |

## 能拿来做什么

- 做全球医疗可达性分析。
- 为卫生规划提供旅行时间与摩擦面数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/malariaatlasproject/assets/accessibility/friction_surface/2019_v5_1_walking_only');
```

- 数据集编号（Earth Engine ID）：`projects/malariaatlasproject/assets/accessibility/friction_surface/2019_v5_1_walking_only`
- 提供方：Malaria Atlas Project、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_accessibility_friction_surface_2019_v5_1_walking_only

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：accessibility, map, population
- 数据引用：D.J. Weiss, A. Nelson, C.A. Vargas-Ruiz, K. Gligori&cacute;, S. Bavadekar,
E. Gabrilovich, A. Bertozzi-Villa, J. Rozier, H.S. Gibson, T. Shekel,
C. Kamath, A. Lieber, K. Schulman, Y. Shao, V. Qarkaxhija, A.K. Nandi,
S.H. Keddie, S. Rumisha, E. Cameron, K.E. Battle, S. Bhatt, P.W. Gething.
Global maps of travel time to healthcare facilities. Nature Medicine (2020).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Malaria Atlas Project Accessibility to Cities 2015](/pages/d30f2aba/)
- [Malaria Atlas Project Accessibility to Healthcare 2019](/pages/3d15e06b/)
- [Malaria Atlas Project Accessibility to Healthcare 2019 (Walking Only)](/pages/6bdd5894/)
- [Malaria Atlas Project Global Friction Surface 2015](/pages/71a698eb/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
