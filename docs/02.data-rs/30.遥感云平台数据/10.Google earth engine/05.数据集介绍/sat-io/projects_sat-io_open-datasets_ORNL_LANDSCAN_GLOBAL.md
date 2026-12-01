---
title: "LandScan 全球人口数据 1km"
date: 2026-11-03 12:00:00
permalink: /pages/3ec3bff1/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "demography"
  - "landscan"
  - "population"
---

# LandScan 全球人口数据 1km

<!-- imgpipe:hero -->
![LandScan 全球人口数据 1km 示例图](/img/datasets/3ec3bff1.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：LandScan Population Data Global 1km

## 这是什么数据

LandScan 数据集由橡树岭国家实验室（ORNL）提供，提供综合的高分辨率全球人口分布数据集，是广泛应用的宝贵资源。LandScan 利用最先进的空间建模技术与先进的地理空间数据源，提供 30 角秒分辨率的人口计数与密度详细信息，支持对全球人类住区格局的精确、最新洞察。凭借其精度与粒度，LandScan 支持城市规划、灾害响应、流行病学与环境研究等多个领域，是决策者与研究人员在全球尺度理解与应对各种社会与环境挑战的重要工具。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2023 年；分辨率：1,000 米。
- 时间范围：2000-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| b1 | 估计人口计数 | 1000 |  |

## 能拿来做什么

- 做全球人口分布制图。
- 为灾害响应与城市规划提供人口数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL');
```

- 数据集编号（Earth Engine ID）：`projects/sat-io/open-datasets/ORNL/LANDSCAN_GLOBAL`
- 提供方：Oak Ridge National Laboratory、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_ORNL_LANDSCAN_GLOBAL

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：demography, landscan, population
- 数据引用：Sims, K., Reith, A., Bright, E., Kaufman, J., Pyle, J., Epting, J., Gonzales, J., Adams, D., Powell, E., Urban, M., & Rose, A. (2023). LandScan Global 2022 [Data set]. Oak Ridge National Laboratory. https://doi.org/10.48690/1529167

- DOI：10.48690/1529167

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)
- [LandScan 高清人口数据：乌克兰（2022 年 1 月）](/pages/c7a57ce4/)
- [TIGER：2020 年制表（人口普查）街区](/pages/17e8e957/)
- [TIGER：美国人口普查 5 位邮编制表区 2020](/pages/c4396997/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
