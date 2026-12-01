---
title: "Farmscapes 2020"
date: 2026-11-03 12:00:00
permalink: /pages/2e23eef3/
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
---

# Farmscapes 2020

<!-- imgpipe:hero -->
![Farmscapes 2020 示例图](/img/datasets/2e23eef3.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/farmscapes/england_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Farmscapes 2020

## 这是什么数据

Farmscapes 2020 数据集为英格兰农业景观内三个关键半自然要素——树篱、林地与石墙——提供高分辨率（25 厘米）概率图。此数据集与牛津 Leverhulme 自然恢复中心合作开发，作为景观恢复、生物多样性监测与生态连通性分析等应用的基线。

数据集通过将视觉变换器模型应用于高分辨率航空影像镶嵌生成，使用大量人工标注标签训练。产出由三个不同的概率图层组成，每个要素类别一层。此概率格式允许用户应用定制阈值，生成针对其特定分析需求的二元要素图。

**局限**

* 地理范围：在密集城市环境与山区模型表现下降，这些区域在以农村景观为主的训练数据中表示不足。* 时间精度：源影像拍摄于 2018 至 2020 年之间。因此，数据集不考虑此后发生的景观变化。* 类别特异表现：石墙类别的精度低于林地与树篱，源于训练数据中显著的类别不平衡。

**欧洲数据集**

除英格兰的主要数据集外，还生成了欧洲尺度的初步版本。此数据集未经过同样的定量验证，应视为实验性。可以提交[此表单](https://docs.google.com/forms/d/e/1FAIpQLSfokil1-UFfTxvVhihLx9W3-K51o900VF4ACqkwG1jYmP0W8g/viewform) 请求访问此数据集。

## 覆盖范围与时间

- 覆盖范围：空间：英格兰；时间：2018 年至 2020 年；分辨率：0.25 米。
- 时间范围：2018-01-01 至 2020-12-31

## 分辨率与规格

- 空间分辨率：约 0.25 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B0 | 树篱概率（缩放到 [0-250]）。 | 0.25 |  |
| B1 | 石墙概率（缩放到 [0-250]）。 | 0.25 |  |
| B2 | 林地/树木概率（缩放到 [0-250]）。 | 0.25 |  |

## 能拿来做什么

- 做农业景观半自然要素制图。
- 为生物多样性监测与生态连通性分析提供基线。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/nature-trace/assets/farmscapes/england_v1_0');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/farmscapes/england_v1_0`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_farmscapes_england_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：biodiversity, climate, conservation, ecological-connectivity, forest, landuse-landcover
- 数据引用：Michelangelo Conserva, Alex Wilson, Charlotte Stanton, Vishal Batchu, Varun
Gulshan , "Mapping Farmed Landscapes from Remote Sensing" (in review).
[doi:10.48550/arXiv.2506.13993](https://doi.org/10.48550/arXiv.2506.13993),


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Farmscapes 2020 Vectorised](/pages/bf7bee38/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
