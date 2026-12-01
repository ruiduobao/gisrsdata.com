---
title: "Overture Maps——地点：Place"
date: 2026-11-03 12:00:00
permalink: /pages/fe31a17a/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "global"
  - "infrastructure-boundaries"
  - "map"
  - "population"
  - "urban"
---

# Overture Maps——地点：Place

<!-- imgpipe:hero -->
![Overture Maps——地点：Place 示例图](/img/datasets/fe31a17a.jpg)

*示例图来源：Google Earth Engine 官方数据目录（overture-maps/places_place），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Overture Maps - Places: Place

## 这是什么数据

Overture Maps 地点主题包含超过 6,400 万个真实世界实体的点表示：企业、学校、医院、宗教组织、地标、山峰等等。

每条地点记录包括位置坐标、名称、类别、联系信息（网站、社交媒体、电子邮件、电话）、品牌信息、地址与营业状态。置信分数指示每个地点存在的确定性。

此数据集是 Overture Maps 基金会开发可互操作开放地图数据的协作努力的一部分。数据每月发布，始终反映最新发布。

数据来源：[Overture Maps 基金会](https://overturemaps.org/)

文档：[地点主题指南](https://docs.overturemaps.org/guides/places/)

BigQuery 表：`bigquery-public-data.overture_maps.place`

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2023 年 7 月至今（月度发布）；格式：点矢量（BigQuery 表）。
- 时间范围：2023-07-01 至 至今

## 分辨率与规格

- 数据类型：bigquery_table，在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| addresses | RECORD_LIST | 地点的地址。地址记录数组，每条包含：freeform（街道地址文本）、locality（城市/镇名）、postcode、region（行政区代码，如「US-NY」）与 country（ISO 国家代码，如「US」）。 |
| bbox | RECORD | 要素几何的边界框。包含字段的记录：xmin（最小经度）、xmax（最大经度）、ymin（最小纬度）、ymax（最大纬度）。 |
| brand | RECORD | 地点的品牌。包含以下内容的记录：names（品牌名容器，含主要名与常用名）与 wikidata（品牌的 Wikidata 标识符）。有多个品牌的地点表示为独立的地点条目。 |
| categories | RECORD | 地点的类别。包含以下内容的记录：primary（主要类别）与 alternate（附加适用类别数组）。完整列表见 [GitHub](https://github.com/OvertureMaps/schema/blob/main/docs/schema/concepts/by-theme/places/overture_categories.csv)。 |
| confidence | DOUBLE | 地点存在的置信度。0 到 1 之间的数，较高的值指示更大的确定性。 |
| emails | RECORD_LIST | 与地点关联的电子邮件地址。包含电子邮件地址字符串的记录数组。 |
| geometry | GEOMETRY | WGS84（EPSG:4326）中的点几何。 |
| id | STRING | 要素 ID。可能是与全球实体参考系统（GERS）关联的 ID。 |
| names | RECORD | 地点的名称。包含以下内容的记录：primary（主要名）、common（按语言代码的翻译，如西班牙语「es」）与 rules（命名变体数组，如短形式或缩写）。 |
| operating_status | STRING | 指示营业状态。可能的值：『open』、『permanently_closed』或『temporarily_closed』。 |
| phones | RECORD_LIST | 与地点关联的电话号码。包含电话号码字符串的记录数组。 |
| socials | RECORD_LIST | 与地点关联的社交媒体档案。包含社交媒体页面 URL 的记录数组。 |
| sources | RECORD_LIST | 要素属性的来源归因。记录数组，每条包含：property（JSON Pointer 表示法的属性名）、dataset（源数据集名）与 record_id（源数据集中的标识符）。 |
| version | INT | 要素的版本号，在几何或属性变化的每个 Overture 发布中递增。 |
| websites | RECORD_LIST | 与地点关联的网站。包含地点网站 URL 的记录数组。 |

## 能拿来做什么

- 做全球地点（POI）数据应用。
- 为地图与位置服务提供开放地点数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('overture-maps/places_place');
```

- 数据集编号（Earth Engine ID）：`overture-maps/places_place`
- 提供方：Overture Maps Foundation、CARTO、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/overture-maps_places_place

## 许可与引用

- 许可：ODbL-1.0
- 关键词：global, infrastructure-boundaries, map, population, urban
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2023-07-01 起，持续更新（STAC 未给结束日期）。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：[ODbL-1.0](https://spdx.org/licenses/ODbL-1.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = latest。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Overture Maps Foundation（许可方、生产方）；CARTO（处理方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/overture-maps/overture-maps_places_place.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)
- [LandScan 高清人口数据：乌克兰（2022 年 1 月）](/pages/c7a57ce4/)
- [TIGER：2020 年制表（人口普查）街区](/pages/17e8e957/)
- [TIGER：美国人口普查 5 位邮编制表区 2020](/pages/c4396997/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
