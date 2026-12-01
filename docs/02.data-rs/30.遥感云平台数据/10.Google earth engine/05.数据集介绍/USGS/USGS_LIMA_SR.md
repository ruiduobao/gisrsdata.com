---
title: "南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位）"
date: 2026-11-03 12:00:00
permalink: /pages/9953b2c2/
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
  - "usgs"
---

# 南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位）

<!-- imgpipe:hero -->
![南极洲 Landsat 影像镶嵌图（LIMA）——处理过的 Landsat 景（16 位） 示例图](/img/datasets/9953b2c2.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/LIMA/SR），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit)

## 这是什么数据

南极洲 Landsat 影像镶嵌图（LIMA）是由处理过的 Landsat 7 ETM+ 景创建的无缝、几乎无云的镶嵌图。

处理过的 Landsat 景（16 位）是转换为 16 位的 1Gt 级 NLAPS 景，经太阳角校正处理，并转换为反射率值（[Bindschadler 2008](https://lima.usgs.gov/LIMA_paper.pdf)）。

每景 Landsat 影像都用高程数据与太阳角校正处理，以确保地表要素被准确表示。太阳在南极洲的角度给人落日的印象。由于太阳角低，当 Landsat 飞越南极洲时，大陆的外缘比靠近南极点的区域显得更亮，因此景有亮区与暗区。这些景已校正不一致的太阳角与阴影（原文作「where corrected」，系 were 之误）。没有此处理，镶嵌将产生景的拼凑，因为每景都会有更亮与更暗的一侧。

用户可在以下表找到单景影像元数据：[USGS/LIMA/SR_METADATA](USGS_LIMA_SR_METADATA)

## 覆盖范围与时间

- 覆盖范围：空间：南极洲；时间：1999 年至 2002 年；分辨率：15–30 米。
- 时间范围：1999-06-30 至 2002-09-04

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B1 | 蓝 | 30 | 0.45 - 0.52 &mu;m |
| B2 | 绿 | 30 | 0.52 - 0.60 &mu;m |
| B3 | 红 | 30 | 0.63 - 0.69 &mu;m |
| B4 | 近红外 | 30 | 0.77 - 0.90 &mu;m |
| B5 | 短波红外 1 | 30 | 1.55 - 1.75 &mu;m |
| B7 | 短波红外 2 | 30 | 2.08 - 2.35 &mu;m |
| B8 | 全色 | 15 | 0.52 - 0.90 &mu;m |

## 能拿来做什么

- 做南极洲冰盖与海岸制图。
- 为极地研究提供 Landsat 基准影像。
- 监测南极地表变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/LIMA/SR');
```

- 数据集编号（Earth Engine ID）：`USGS/LIMA/SR`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_LIMA_SR

## 许可与引用

- 许可：proprietary
- 关键词：antarctica, ice, landsat-derived, lima, mosaic, satellite-imagery, sr, usgs
- 数据引用：Bindschadler, R., Vornberger, P., Fleming, A., Fox, A., Mullins, J.,
Binnie, D., Paulson, S., Granneman, B., and Gorodetzky, D., 2008,
The Landsat Image Mosaic of Antarctica, Remote Sensing of
Environment, 112, pp. 4214-4226.
[PDF](https://lima.usgs.gov/LIMA_paper.pdf)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 -55°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1999-06-30 至 2002-09-04。〔来源：STAC extent.temporal.interval〕
- 波段中心波长：B1 0.485 µm；B2 0.56 µm；B3 0.66 µm；B4 0.835 µm；B5 1.65 µm；B7 2.215 µm；B8 0.71 µm。〔来源：STAC summaries.eo:bands 的 center_wavelength〕
- 官方推荐可视化参数：Antarctica（波段 B3/B2/B1，拉伸 0 – 10000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：These images are in the public domain and can be used freely and without acknowledgement. However, credit to the Landsat Image Mosaic of Antarctica (LIMA) Project is greatly appreciated.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_LIMA_SR.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata](/pages/db295264/)
- [Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic](/pages/68f1885d/)
- [CFSR：气候预报系统再分析（协调版）](/pages/a2388741/)
- [CFSV2：NCEP 气候预报系统版本 2，6 小时产品（协调版）](/pages/a1cd75f1/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
