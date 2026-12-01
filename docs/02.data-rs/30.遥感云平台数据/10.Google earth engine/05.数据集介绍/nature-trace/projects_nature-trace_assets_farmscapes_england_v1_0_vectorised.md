---
title: "Farmscapes 2020 矢量化"
date: 2026-11-03 12:00:00
permalink: /pages/bf7bee38/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "biodiversity"
  - "climate"
  - "conservation"
  - "ecological-connectivity"
  - "forest"
  - "landuse-landcover"
  - "table"
---

# Farmscapes 2020 矢量化

<!-- imgpipe:hero -->
![Farmscapes 2020 矢量化 示例图](/img/datasets/bf7bee38.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/farmscapes/england_v1_0_vectorised），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Farmscapes 2020 Vectorised

## 这是什么数据

这是 [Farmscapes 2020](projects_nature-trace_assets_farmscapes_england_v1_0) 栅格数据集的矢量化版本。它提供表示英格兰农业景观中细尺度半自然景观要素（具体为树篱、林地与石墙）的多边形几何。此数据集与牛津 Leverhulme 自然恢复中心合作开发，作为景观恢复、生物多样性监测与生态连通性分析等应用的基线。

它通过矢量化高分辨率（25 厘米）Farmscapes 2020 概率图导出，滤波以排除「树篱间隙」要素，并简化为只保留要素分类属性。

**局限**

* 地理范围：在密集城市环境与山区模型表现下降，这些区域在以农村景观为主的训练数据中表示不足。* 时间精度：源影像拍摄于 2018 至 2020 年之间。因此，数据集不考虑此后发生的景观变化。* 类别特异表现：石墙类别的精度低于林地与树篱，源于训练数据中显著的类别不平衡。

## 覆盖范围与时间

- 覆盖范围：空间：英格兰；时间：2018 年至 2020 年；格式：多边形矢量。
- 时间范围：2018-01-01 至 2020-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| feature_name | STRING | 景观要素的类型：「hedgerow」、「copse」、「linear_woodland」、「stone wall」或「woodland」。 |

## 能拿来做什么

- 做农业景观半自然要素制图。
- 为生物多样性监测与生态连通性分析提供基线。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('projects/nature-trace/assets/farmscapes/england_v1_0_vectorised');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/farmscapes/england_v1_0_vectorised`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_farmscapes_england_v1_0_vectorised

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：biodiversity, climate, conservation, ecological-connectivity, forest, landuse-landcover, table
- 数据引用：Michelangelo Conserva, Alex Wilson, Charlotte Stanton, Vishal Batchu, Varun
Gulshan , "Mapping Farmed Landscapes from Remote Sensing" (in review).
[doi:10.48550/arXiv.2506.13993](https://doi.org/10.48550/arXiv.2506.13993),


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Farmscapes 2020](/pages/2e23eef3/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
