---
title: "ArcticDEM 镶嵌 V4.1"
date: 2026-11-03 12:00:00
permalink: /pages/7ffa5c19/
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

# ArcticDEM 镶嵌 V4.1

<!-- imgpipe:hero -->
![ArcticDEM 镶嵌 V4.1 示例图](/img/datasets/7ffa5c19.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UMN/PGC/ArcticDEM/V4/2m_mosaic），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：ArcticDEM Mosaic V4.1

## 这是什么数据

ArcticDEM 是美国国家地理空间情报局（NGA）与国家科学基金会（NSF）的公私合作倡议，旨在使用光学立体影像、高性能计算与开源摄影测量软件，自动生产北极的高分辨率、高质量数字地表模型（DSM）。它包含植被、树冠、建筑与其他人造地表要素。2 米资产是条带集合而非单个镶嵌图，因为条带之间投影不同。

镶嵌 DEM 文件由质量最好的条带 DEM 文件汇编而成，经混合与羽化以减少空洞区域与边缘匹配伪影。经过滤的 IceSAT 测高数据已应用于栅格文件以提高绝对精度。

此版本（V4.1）镶嵌图包含额外的栅格波段：「count」「mad」「mindate」与「maxdate」，提供数据来源与不确定性信息。

## 覆盖范围与时间

- 覆盖范围：空间：北极地区；时间：2012 年至 2020 年；分辨率：2 米。
- 时间范围：2012-06-03 至 2020-09-03

## 分辨率与规格

- 空间分辨率：约 2 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程 | 2 |  |
| count | 用于计算该像元高程值的源 DEM 数量。 | 2 |  |
| mad | 源数据集堆栈相对于中位高程值的中位绝对偏差。 | 2 |  |
| mindate | 用于构建镶嵌图的源 DEM 的最早日期，以自 2000 年 1 月 1 日起的天数计。 | 2 |  |
| maxdate | 用于构建镶嵌图的源 DEM 的最晚日期，以自 2000 年 1 月 1 日起的天数计。 | 2 |  |
| datamask | 数据掩膜，指示高程为 0 还是 1。0 表示已填充/与另一数据集合并，或在质量控制步骤中被掩膜为 NoData。1 表示由 SETSM（俄亥俄州立大学的基于 TIN 搜索空间最小化的表面提取软件包）输出。（原文表述如此） | 2 |  |

## 能拿来做什么

- 做极地地形分析与冰川研究。
- 为极地科考与制图提供高分辨率高程。
- 监测极地地表高程变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('UMN/PGC/ArcticDEM/V4/2m_mosaic');
```

- 数据集编号（Earth Engine ID）：`UMN/PGC/ArcticDEM/V4/2m_mosaic`
- 提供方：University of Minnesota Polar Geospatial Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UMN_PGC_ArcticDEM_V4_2m_mosaic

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

- 波段单位：elevation = m；mad = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 50° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2012-06-03 至 2020-09-03。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：2 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 -50 – 1000，调色板 0d13d8, 60e1ff, ffffff）；Data Count（波段 count，拉伸 0 – 10，调色板 black, blue, purple, cyan, green, yellow, red）；MAD（波段 mad，拉伸 0 – 50，调色板 006633, E69800, D4E157, FFF59D）；Data Mask（波段 datamask，拉伸 0 – 1，调色板 black, white）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：National Science Foundation (PGC's primary funding source) policy requires researchers to acknowledge NSF support in all publications, web pages, and media interviews. By using PGC data in Earth Engine, users agree to cite PGC and its sponsorship by the NSF. The original source of any third-party data supplied by PGC must also be properly attributed. For more information see the PGC's [Acknowledgement Policy](https://www.pgc.umn.edu/guides/user-services/acknowledgement-policy/).（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 4.1；latest-version: UMN_PGC_ArcticDEM_V4_2m_mosaic；predecessor-version: UMN_PGC_ArcticDEM_V3_2m_mosaic。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of Minnesota Polar Geospatial Center（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UMN/UMN_PGC_ArcticDEM_V4_2m_mosaic.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ArcticDEM Strips](/pages/c2e20357/)
- [REMA Mosaic](/pages/74767b42/)
- [REMA Strips 2m](/pages/21b57013/)
- [REMA Strips 8m](/pages/8f5528a7/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
