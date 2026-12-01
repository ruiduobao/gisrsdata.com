---
title: "iNaturalist 多物种开放分布图"
date: 2026-11-03 12:00:00
permalink: /pages/6cc41dda/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "bigquery"
  - "biodiversity"
  - "ecosystems"
  - "range"
  - "species"
---

# iNaturalist 多物种开放分布图

<!-- imgpipe:hero -->
![iNaturalist 多物种开放分布图 示例图](/img/datasets/6cc41dda.jpg)

*示例图来源：Google Earth Engine 官方数据目录（iNaturalist/MULTI_SPECIES/LATEST），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：iNaturalist Multispecies Open Range Maps

## 这是什么数据

iNaturalist 多物种分布数据集提供数千个物种的建模地理分布。数据集包含物种多边形，属性如 taxon_id、name、scientific_name 与 geomodel_version。分布由 iNaturalist 社区观测估计，每月更新。这些数据集支持大规模生物多样性分析、生态建模以及与其他空间数据的整合。此数据集包含 iNaturalist 多个物种的最新可用分布图。数据集通过 BigQuery 提供。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2025 年 2 月至 3 月（月度更新）；分辨率：多边形矢量。
- 时间范围：2025-02-25 至 2025-03-25

## 分辨率与规格

- 数据类型：bigquery_table，在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| taxon_id | STRING | iNaturalist 中物种的唯一标识符 |
| parent_taxon_id | STRING | 直接上级分类单元（如属或科）的标识符，提供分类学上下文。 |
| name | STRING | 物种的学名。 |
| rank | STRING | 分类单元的分类等级（如种、属、科、目）。可用于按级别过滤或分组分类单元。 |
| iconic_taxon_id | STRING | iNaturalist「标志性分类单元」之一的内部标识符——宽泛、可识别的类群，如哺乳纲、鸟纲、爬行纲、植物界。 |
| iconic_taxon_name | STRING | 物种的标志性分类单元名（如哺乳纲、鸟纲）。 |
| geomodel_version | STRING | 所用地理模型的版本。 |
| geometry | GEOMETRY | WGS84（EPSG:4326）中的多边形或多多边形，表示建模的分布。 |

## 能拿来做什么

- 做多物种分布制图。
- 为生物多样性分析提供分布数据。
- 将物种分布与其他空间数据整合。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('iNaturalist/MULTI_SPECIES/LATEST');
```

- 数据集编号（Earth Engine ID）：`iNaturalist/MULTI_SPECIES/LATEST`
- 提供方：iNaturalist、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/iNaturalist_MULTI_SPECIES_LATEST

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：bigquery, biodiversity, ecosystems, range, species
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2025-02-25 至 2025-03-25。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 2.23。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：iNaturalist（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/iNaturalist/iNaturalist_MULTI_SPECIES_LATEST.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
