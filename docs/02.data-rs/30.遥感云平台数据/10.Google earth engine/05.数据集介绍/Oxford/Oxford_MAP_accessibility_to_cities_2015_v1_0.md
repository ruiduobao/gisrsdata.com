---
title: "到城市的可达性 2015 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/17a7017f/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "accessibility"
  - "jrc"
  - "map"
  - "oxford"
  - "population"
  - "twente"
---

# 到城市的可达性 2015 [已弃用]

<!-- imgpipe:hero -->
![到城市的可达性 2015 [已弃用] 示例图](/img/datasets/17a7017f.jpg)

*示例图来源：Google Earth Engine 官方数据目录（Oxford/MAP/accessibility_to_cities_2015_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Accessibility to Cities 2015 [deprecated]

## 这是什么数据

本全球可达性地图列出名义年份 2015 年北纬 85 度至南纬 60 度之间所有区域到最近人口稠密区的陆上旅行时间。

人口稠密区定义为每平方公里 1,500 人或以上、或以建成土地覆盖类型为主且与至少 50,000 人的人口中心重合的连续区域。

本地图由牛津大学疟疾地图项目（MAP）、Google、欧盟联合研究中心（JRC）与荷兰特温特大学合作制作。制作本地图所用的底层数据集包括道路（包括 Open Street Map 与 Google 道路数据集的首次全球尺度使用）、铁路、河流、湖泊、海洋、地形条件（坡度与高程）、土地覆盖类型与国界。

这些数据集各被分配一个或多个旅行速度（以穿越该类型每个像元的时间计）。随后将数据集组合生成「摩擦面」——一幅每个像元按像元内出现的类型分配名义总体旅行速度的地图。最小成本路径算法（在 Google Earth Engine 中运行，高纬地区在 R 中运行）结合此摩擦面计算从所有位置到最近城市（按旅行时间）的旅行时间。城市使用全球人类住区项目创建的高密度覆盖产品确定。

因此，可达性地图中的每个像元代表从该位置到城市的建模最短时间。

源数据集的致谢见随附论文。

## 覆盖范围与时间

- 覆盖范围：空间：全球陆地（85°N–60°S）；时间：2015 年；分辨率：927.67 米。
- 时间范围：2015-01-01 至 2016-01-01

## 分辨率与规格

- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| accessibility | 到最近人口稠密区的旅行时间。 | 927.67 |  |

## 能拿来做什么

- 评估城乡可达性与服务覆盖差距。
- 为基础设施规划提供旅行时间基线。
- 做人口与市场可达性分析。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('Oxford/MAP/accessibility_to_cities_2015_v1_0');
```

- 数据集编号（Earth Engine ID）：`Oxford/MAP/accessibility_to_cities_2015_v1_0`
- 提供方：Malaria Atlas Project、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/Oxford_MAP_accessibility_to_cities_2015_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：accessibility, jrc, map, oxford, population, twente
- 数据引用：D.J. Weiss, A. Nelson, H.S. Gibson, W. Temperley, S. Peedell, A.
Lieber, M. Hancher, E. Poyart, S. Belchior, N. Fullman, B. Mappin,
U. Dalrymple, J. Rozier, T.C.D. Lucas, R.E. Howes, L.S. Tusting,
S.Y. Kang, E. Cameron, D. Bisanzio, K.E. Battle, S. Bhatt, and
P.W. Gething. A global map of travel time to cities to assess inequalities
in accessibility in 2015. Nature (2018).
[doi:10.1038/nature25181](https://doi.org/10.1038/nature25181)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Accessibility to Healthcare 2019 [deprecated]](/pages/5a6f325a/)
- [Global Friction Surface 2015 [deprecated]](/pages/b510ae4f/)
- [Global Friction Surface 2019 [deprecated]](/pages/67001827/)
- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
