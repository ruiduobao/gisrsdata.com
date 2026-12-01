---
title: "疟疾地图项目全球摩擦面 2015"
date: 2026-11-03 12:00:00
permalink: /pages/71a698eb/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "accessibility"
  - "map"
  - "population"
---

# 疟疾地图项目全球摩擦面 2015

<!-- imgpipe:hero -->
![疟疾地图项目全球摩擦面 2015 示例图](/img/datasets/71a698eb.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/malariaatlasproject/assets/accessibility/friction_surface/2015_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Malaria Atlas Project Global Friction Surface 2015

## 这是什么数据

注意：此表面已被「疟疾地图项目全球摩擦面 2019」替代。

此全球摩擦面列举了 2015 标称年北纬 85 度至南纬 60 度之间所有陆地像元的陆上旅行速度。

此图通过牛津大学疟疾地图项目（MAP）、Google、欧盟联合研究中心（JRC）与荷兰特温特大学的合作生产。用于生产此图的基础数据集包括道路（包括 Open Street Map 与 Google 道路数据集的首次全球尺度使用）、铁路、河流、湖泊、海洋、地形条件（坡度与高程）、土地覆盖类型与国界。

这些数据集各被赋予一个或多个旅行速度，以穿越该类型每个像元的时间表示。数据集随后合并生产此「摩擦面」：一张每个像元按其中出现的类型被赋予标称总体旅行速度的图，其中与像元相交的最快旅行模式用于确定该像元的旅行速度（有一些例外，如国界，其作用是施加旅行时间惩罚）。

此图表示此分配过程的旅行速度，以行进一米所需的分钟数表示。它构成随附论文所述全球可达性图的基础数据集。

源数据集的致谢如随附论文所述。

## 覆盖范围与时间

- 覆盖范围：空间：全球（85°N 至 60°S）；时间：2015 年；分辨率：927.67 米。
- 时间范围：2015-01-01 至 2016-01-01

## 分辨率与规格

- 空间分辨率：约 927.67 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| friction | 陆上旅行速度。 | 927.67 |  |

## 能拿来做什么

- 做全球医疗可达性分析。
- 为卫生规划提供旅行时间与摩擦面数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/malariaatlasproject/assets/accessibility/friction_surface/2015_v1_0');
```

- 数据集编号（Earth Engine ID）：`projects/malariaatlasproject/assets/accessibility/friction_surface/2015_v1_0`
- 提供方：Malaria Atlas Project、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_malariaatlasproject_assets_accessibility_friction_surface_2015_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：accessibility, map, population
- 数据引用：D.J. Weiss, A. Nelson, H.S. Gibson, W. Temperley, S. Peedell, A.
Lieber, M. Hancher, E. Poyart, S. Belchior, N. Fullman, B. Mappin,
U. Dalrymple, J. Rozier, T.C.D. Lucas, R.E. Howes, L.S. Tusting,
S.Y. Kang, E. Cameron, D. Bisanzio, K.E. Battle, S. Bhatt, and
P.W. Gething. A global map of travel time to cities to assess inequalities
in accessibility in 2015. Nature (2018).
[doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Malaria Atlas Project Accessibility to Cities 2015](/pages/d30f2aba/)
- [Malaria Atlas Project Accessibility to Healthcare 2019](/pages/3d15e06b/)
- [Malaria Atlas Project Accessibility to Healthcare 2019 (Walking Only)](/pages/6bdd5894/)
- [Malaria Atlas Project Global Friction Surface 2019](/pages/5d6c0b1e/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
