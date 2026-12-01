---
title: "geoBoundaries：ADM1（地区级边界）政治行政边界，v6.0.0"
date: 2026-11-03 12:00:00
permalink: /pages/cad0e333/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "borders"
  - "countries"
  - "infrastructure-boundaries"
  - "table"
---

# geoBoundaries：ADM1（地区级边界）政治行政边界，v6.0.0

<!-- imgpipe:hero -->
![geoBoundaries：ADM1（地区级边界）政治行政边界，v6.0.0 示例图](/img/datasets/cad0e333.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WM/geoLab/geoBoundaries/600/ADM1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：geoBoundaries: Political administrative boundaries at District level (ADM1), v6.0.0

## 这是什么数据

geoBoundaries 全球政治行政边界数据库是一个在线、开放许可的边界（即州、县）资源，涵盖世界上每个国家。目前跟踪 199 个实体，包括全部 195 个联合国会员国、格陵兰、台湾、纽埃与科索沃。

综合全球行政区（CGAZ）是一套行政边界的全球合成。争议区被移除，代之以遵循美国国务院定义的多边形。它有 ADM0、ADM1 与 ADM2 三个边界层级，裁剪到国际边界（美国国务院），并填补边界之间的空隙。

此数据集是 CGAZ 的一部分。它从全球合成文件的 [6.0.0 版](https://github.com/wmgeolab/geoBoundaries/tree/1289e40e366c7b320550be1ee0614a9472d572d4) 摄取，DBF_DATE_LAST_UPDATE=2023-09-13。它显示 ADM1（地区级边界） 的边界。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2023 年；类型：矢量/表格。
- 时间范围：2023-09-14 至 2023-09-14

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| shapeGroup | STRING | 唯一国家代码 |
| shapeName | STRING | 行政区名称 |
| shapeType | STRING | 边界类型：* ADM0：国家级 * ADM1：地区级 * ADM2：市级 |
| shapeID | DOUBLE | 赋予形状的唯一 ID |

## 能拿来做什么

- 做全球行政边界制图。
- 为空间分析提供国家与行政区边界。
- 做行政区划统计与可视化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WM/geoLab/geoBoundaries/600/ADM1');
```

- 数据集编号（Earth Engine ID）：`WM/geoLab/geoBoundaries/600/ADM1`
- 提供方：William and Mary geoLab、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WM_geoLab_geoBoundaries_600_ADM1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：borders, countries, infrastructure-boundaries, table
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2023-09-14 至 2023-09-14。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：geoBoundaries datasets are provided under the CC BY 4.0 license, which allows for most commmercial, noncommercial, and academic uses. See [provider terms of use](https://www.geoboundaries.org/index.html#usage).〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 6.0.0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：William and Mary geoLab（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WM/WM_geoLab_geoBoundaries_600_ADM1.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [geoBoundaries: Political administrative boundaries at Country level (ADM0), v6.0.0](/pages/3f48090d/)
- [geoBoundaries: Political administrative boundaries at Municipality level (ADM2), v6.0.0](/pages/ae653c75/)
- [ESA WorldCereal 农业生态区（AEZ）v100](/pages/1c72ec66/)
- [FAO GAUL 500 米简化版：全球行政区划图层 2015，国家边界](/pages/6acf3380/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
