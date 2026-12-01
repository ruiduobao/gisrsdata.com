---
title: "LSIB 2013：大比例尺国际边界多边形（详细）[已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/2a74780c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "borders"
  - "countries"
  - "dos"
  - "infrastructure-boundaries"
  - "political"
  - "table"
  - "usdos"
---

# LSIB 2013：大比例尺国际边界多边形（详细）[已弃用]

<!-- imgpipe:hero -->
![LSIB 2013：大比例尺国际边界多边形（详细）[已弃用] 示例图](/img/datasets/2a74780c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USDOS/LSIB/2013），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：LSIB 2013: Large Scale International Boundary Polygons, Detailed [deprecated]

## 这是什么数据

美国国务院地理学家办公室提供大比例尺国际边界（LSIB）数据集。它源自另外两个数据集：一个 LSIB 线矢量文件与国家地理空间情报局（NGA）的世界矢量海岸线（WVS）。内部边界反映美国政府关于边界、边界争端与主权的政策。外部边界源自 WVS；但 WVS 海岸线数据已过时，通常偏移数百米至一公里以上。每个要素是内部边界与外部海岸线（适用处）所围成的多边形区域，许多国家由多个要素组成，每个不相连区域一个。180,741 个要素中的每一个，都是本数据集中描述的 284 个国家之一的几何的一部分。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2013 年；类型：矢量/表格。
- 时间范围：2013-03-08 至 2013-03-08

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| cc | STRING | [两位 FIPS 国家代码](https://en.wikipedia.org/wiki/List_of_FIPS_country_codes) |
| iso_alpha2 | STRING | ISO 3166-1 alpha-2 国家代码 |
| iso_alpha3 | STRING | ISO 3166-1 alpha-3 国家代码 |
| iso_num | DOUBLE | 国家记录 ID |
| name | STRING | 美国承认的国家名称 |
| region | STRING | 缩写的大陆区域，如 EUROPE-SW ASIA |
| tld | STRING | 互联网顶级域名 |

## 能拿来做什么

- 做国际边界制图与地缘分析。
- 按美国官方口径获取国家多边形。
- 为全球统计提供国家边界底图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USDOS/LSIB/2013');
```

- 数据集编号（Earth Engine ID）：`USDOS/LSIB/2013`
- 提供方：United States Department of State, Office of the Geographer、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USDOS_LSIB_2013

## 许可与引用

- 许可：proprietary
- 关键词：borders, countries, dos, infrastructure-boundaries, political, table, usdos
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2013-03-08 至 2013-03-08。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：There are no restrictions on use of this US public domain data.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = 2013；latest-version: USDOS_LSIB_2017；successor-version: USDOS_LSIB_2017。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Department of State, Office of the Geographer（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USDOS/USDOS_LSIB_2013.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [LSIB 2017: Large Scale International Boundary Polygons, Detailed](/pages/742bf8e5/)
- [ESA WorldCereal 农业生态区（AEZ）v100](/pages/1c72ec66/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2015，国家边界](/pages/6acf3380/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2025，一级行政区划](/pages/b2ab3105/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
