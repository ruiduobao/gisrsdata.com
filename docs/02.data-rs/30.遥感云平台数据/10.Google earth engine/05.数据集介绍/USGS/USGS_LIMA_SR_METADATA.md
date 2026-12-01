---
title: "南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位）元数据"
date: 2026-11-03 12:00:00
permalink: /pages/db295264/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "antarctica"
  - "ice"
  - "landsat-derived"
  - "lima"
  - "mosaic"
  - "satellite-imagery"
  - "sr"
  - "table"
  - "usgs"
---

# 南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位）元数据

<!-- imgpipe:hero -->
![南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位）元数据 示例图](/img/datasets/db295264.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/LIMA/SR_METADATA），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata

## 这是什么数据

南极洲 Landsat 影像镶嵌图（LIMA）是由处理过的 Landsat 7 ETM+ 景创建的无缝、几乎无云的镶嵌图。

处理过的 Landsat 景（16 位）是转换为 16 位的 1Gt 级 NLAPS 景，经太阳角校正处理，并转换为反射率值（[Bindschadler 2008](https://lima.usgs.gov/LIMA_paper.pdf)）。

每景 Landsat 影像都用高程数据与太阳角校正处理，以确保地表要素被准确表示。太阳在南极洲的角度给人落日的印象。由于太阳角低，当 Landsat 飞越南极洲时，大陆的外缘比靠近南极点的区域显得更亮，因此景有亮区与暗区。这些景已校正不一致的太阳角与阴影（原文作「where corrected」，系 were 之误）。没有此处理，镶嵌将产生景的拼凑，因为每景都会有更亮与更暗的一侧。

这是一个包含影像集合 [USGS/LIMA/SR](USGS_LIMA_SR) 元数据的表

## 覆盖范围与时间

- 覆盖范围：空间：南极洲；时间：1999 年至 2002 年；类型：矢量/表格。
- 时间范围：1999-06-30 至 2002-09-04

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| ACQ_DATE | STRING | 获取日期，格式 YYYY-MM-DD |
| PATH | INT | WRS 轨道号 |
| POLY_ID | INT | 赋予多边形的唯一 ID |
| ROW | INT | WRS 行号 |
| SCENE_ID | STRING | 景 ID |
| SENSOR | STRING | 传感器 |
| SPACE | STRING | 用于收集数据的卫星名称 |

## 能拿来做什么

- 做南极洲冰盖与海岸制图。
- 为极地研究提供 Landsat 基准影像。
- 监测南极地表变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USGS/LIMA/SR_METADATA');
```

- 数据集编号（Earth Engine ID）：`USGS/LIMA/SR_METADATA`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_LIMA_SR_METADATA

## 许可与引用

- 许可：proprietary
- 关键词：antarctica, ice, landsat-derived, lima, mosaic, satellite-imagery, sr, table, usgs
- 数据引用：Bindschadler, R., Vornberger, P., Fleming, A., Fox, A., Mullins, J.,
Binnie, D., Paulson, S., Granneman, B., and Gorodetzky, D., 2008,
The Landsat Image Mosaic of Antarctica, Remote Sensing of
Environment, 112, pp. 4214-4226.
[PDF](https://lima.usgs.gov/LIMA_paper.pdf)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 -55°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1999-06-30 至 2002-09-04。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：These images are in the public domain and can be used freely and without acknowledgement. However, credit to the Landsat Image Mosaic of Antarctica (LIMA) Project is greatly appreciated.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_LIMA_SR_METADATA.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit)](/pages/9953b2c2/)
- [Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic](/pages/68f1885d/)
- [CFSR：气候预报系统再分析（协调版）](/pages/a2388741/)
- [CFSV2：NCEP 气候预报系统版本 2，6 小时产品（协调版）](/pages/a1cd75f1/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
