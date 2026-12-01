---
title: "GLOBathy 全球湖泊水深数据集"
date: 2026-11-03 12:00:00
permalink: /pages/87664fa3/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "bathymetry"
  - "hydrology"
  - "lake"
  - "surface-ground-water"
---

# GLOBathy 全球湖泊水深数据集

<!-- imgpipe:hero -->
![GLOBathy 全球湖泊水深数据集 示例图](/img/datasets/87664fa3.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GLOBathy Global lakes bathymetry dataset

## 这是什么数据

全球水深（GLOBathy）数据集包含全球超过 140 万个水体的数据，经过精心开发以与广泛认可的 HydroLAKES 数据集协调。GLOBathy 利用复杂的基于地理信息系统（GIS）的框架，通过整合源自 HydroLAKES 的最大深度估计与几何/地球物理属性，构建详细的水深图。GLOBathy 通过涉及 1,503 个水体与多种观测数据源的严格验证程序确保数据精度与可靠性。因此，GLOBathy 是水文与水生科学的稳健综合数据集，为这些领域的研究人员与专业人员提供宝贵资源。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2022 年；分辨率：30 米。
- 时间范围：2022-01-26 至 2022-01-26

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| b1 | 最大深度 | 30 |  |

## 能拿来做什么

- 做全球湖泊水深制图。
- 为水文与水生科学提供深度数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry');
```

- 数据集编号（Earth Engine ID）：`projects/sat-io/open-datasets/GLOBathy/GLOBathy_bathymetry`
- 提供方：Bahram Khazaei、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_GLOBathy_GLOBathy_bathymetry

## 许可与引用

- 许可：CC0-1.0
- 关键词：bathymetry, hydrology, lake, surface-ground-water
- 数据引用：Khazaei, Bahram; Read, Laura K; Casali, Matthew; Sampson, Kevin M; Yates, David N (2022): GLOBathy Bathymetry Rasters. figshare. Dataset. https://doi.org/10.6084/m9.figshare.c.5243309.v1

- DOI：10.6084/m9.figshare.c.5243309.v1

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V2）](/pages/834e6e14/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
