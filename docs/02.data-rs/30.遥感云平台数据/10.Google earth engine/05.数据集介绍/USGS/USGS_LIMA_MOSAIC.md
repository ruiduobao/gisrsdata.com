---
title: "南极洲 Landsat 影像镶嵌图（LIMA）16 位全色融合镶嵌"
date: 2026-11-03 12:00:00
permalink: /pages/68f1885d/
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

# 南极洲 Landsat 影像镶嵌图（LIMA）16 位全色融合镶嵌

<!-- imgpipe:hero -->
![南极洲 Landsat 影像镶嵌图（LIMA）16 位全色融合镶嵌 示例图](/img/datasets/68f1885d.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/LIMA/MOSAIC），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Landsat Image Mosaic of Antarctica (LIMA) 16-Bit Pan-Sharpened Mosaic

## 这是什么数据

南极洲 Landsat 影像镶嵌图（LIMA）是由处理过的 Landsat 7 ETM+ 景创建的无缝、几乎无云的镶嵌图。

此 LIMA 数据集是 16 位中间 LIMA。镶嵌图由全色融合的归一化地表反射率景（Landsat ETM+ 波段 1、2、3 与 4）组成。镶嵌图通过将无云影像排在上面、并在出现分幅不连续时修剪影像边界构建。

## 覆盖范围与时间

- 覆盖范围：空间：南极洲；时间：1999 年至 2002 年；分辨率：15 米。
- 时间范围：1999-06-30 至 2002-09-04

## 分辨率与规格

- 空间分辨率：约 15 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B1 | 蓝 | 15 | 0.45 - 0.52 &mu;m |
| B2 | 绿 | 15 | 0.52 - 0.60 &mu;m |
| B3 | 红 | 15 | 0.63 - 0.69 &mu;m |
| B4 | 近红外 | 15 | 0.77 - 0.90 &mu;m |

## 能拿来做什么

- 做南极洲冰盖与海岸制图。
- 为极地研究提供 Landsat 基准影像。
- 监测南极地表变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/LIMA/MOSAIC');
```

- 数据集编号（Earth Engine ID）：`USGS/LIMA/MOSAIC`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_LIMA_MOSAIC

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
- 原生地面采样距离（GSD）：15 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 波段中心波长：B1 0.485 µm；B2 0.56 µm；B3 0.66 µm；B4 0.835 µm。〔来源：STAC summaries.eo:bands 的 center_wavelength〕
- 官方推荐可视化参数：Antarctica（波段 B3/B2/B1，拉伸 0 – 10000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：These images are in the public domain and can be used freely and without acknowledgement. However, credit to the Landsat Image Mosaic of Antarctica (LIMA) Project is greatly appreciated.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_LIMA_MOSAIC.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit)](/pages/9953b2c2/)
- [Landsat Image Mosaic of Antarctica (LIMA) - Processed Landsat Scenes (16 bit) Metadata](/pages/db295264/)
- [CFSR：气候预报系统再分析（协调版）](/pages/a2388741/)
- [CFSV2：NCEP 气候预报系统版本 2，6 小时产品（协调版）](/pages/a1cd75f1/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
