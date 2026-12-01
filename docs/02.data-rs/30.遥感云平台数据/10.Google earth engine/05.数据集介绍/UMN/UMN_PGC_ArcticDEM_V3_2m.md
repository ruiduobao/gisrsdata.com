---
title: "ArcticDEM 条带"
date: 2026-11-03 12:00:00
permalink: /pages/c2e20357/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "arctic"
  - "dem"
  - "elevation-topography"
  - "geophysical"
  - "pgc"
  - "umn"
---

# ArcticDEM 条带

<!-- imgpipe:hero -->
![ArcticDEM 条带 示例图](/img/datasets/c2e20357.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UMN/PGC/ArcticDEM/V3/2m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：ArcticDEM Strips

## 这是什么数据

ArcticDEM 是美国国家地理空间情报局（NGA）与国家科学基金会（NSF）的公私合作倡议，旨在使用光学立体影像、高性能计算与开源摄影测量软件，自动生产北极的高分辨率、高质量数字地表模型（DSM）。它包含植被、树冠、建筑与其他人造地表要素。2 米资产是条带集合而非单个镶嵌图，因为条带之间投影不同。

条带 DEM 文件对应输入立体像对影像条带的重叠区域，这些影像由 DigitalGlobe 的极轨卫星星座采集。条带 DEM 的尺寸取决于获取影像的卫星传感器与采集的离轴角。大多数条带宽 16 至 18 公里、长 110 至 120 公里。

## 覆盖范围与时间

- 覆盖范围：空间：北极地区；时间：2009 年至 2017 年；分辨率：2 米。
- 时间范围：2009-08-16 至 2017-03-12

## 分辨率与规格

- 空间分辨率：约 2 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程 | 2 |  |
| matchtag | 指示 DEM 像元处理的位掩码栅格（原文如此） | 2 |  |

## 能拿来做什么

- 做极地地形分析与冰川研究。
- 为极地科考与制图提供高分辨率高程。
- 监测极地地表高程变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('UMN/PGC/ArcticDEM/V3/2m');
```

- 数据集编号（Earth Engine ID）：`UMN/PGC/ArcticDEM/V3/2m`
- 提供方：University of Minnesota Polar Geospatial Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UMN_PGC_ArcticDEM_V3_2m

## 许可与引用

- 许可：proprietary
- 关键词：arctic, dem, elevation-topography, geophysical, pgc, umn
- 数据引用：DEM(s) created by the Polar Geospatial Center from DigitalGlobe, Inc. imagery.
Porter, Claire; Morin, Paul; Howat, Ian; Noh, Myoung-Jon; Bates, Brian;
Peterman, Kenneth; Keesey, Scott; Schlenk, Matthew; Gardiner, Judith;
Tomko, Karen; Willis, Michael; Kelleher, Cole; Cloutier, Michael; Husby, Eric;
Foga, Steven; Nakamura, Hitomi; Platson, Melisa; Wethington, Michael, Jr.;
Williamson, Cathleen; Bauer, Gregory; Enos, Jeremy; Arnold, Galen; Kramer, William;
Becker, Peter; Doshi, Abhijit; D'Souza, Cristelle; Cummens, Pat; Laurier, Fabien;
Bojesen, Mikkel, 2018, ArcticDEM, Harvard Dataverse, V1, [Date Accessed].

- DOI：10.7910/DVN/OHHUKH

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 50° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2009-08-16 至 2017-03-12。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：2 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 -50 – 1000，调色板 0d13d8, 60e1ff, ffffff）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：National Science Foundation (PGC's primary funding source) policy requires researchers to acknowledge NSF support in all publications, web pages, and media interviews. By using PGC data in Earth Engine, users agree to cite PGC and its sponsorship by the NSF. The original source of any third-party data supplied by PGC must also be properly attributed. For more information see the PGC's [Acknowledgement Policy](https://www.pgc.umn.edu/guides/user-services/acknowledgement-policy/).（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 3.0；latest-version: UMN_PGC_ArcticDEM_V3_2m；predecessor-version: UMN_PGC_ArcticDEM_V2_2m。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of Minnesota Polar Geospatial Center（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UMN/UMN_PGC_ArcticDEM_V3_2m.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ArcticDEM Mosaic V4.1](/pages/7ffa5c19/)
- [REMA Mosaic](/pages/74767b42/)
- [REMA Strips 2m](/pages/21b57013/)
- [REMA Strips 8m](/pages/8f5528a7/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
