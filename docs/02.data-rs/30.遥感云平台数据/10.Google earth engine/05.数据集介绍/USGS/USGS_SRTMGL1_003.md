---
title: "NASA SRTM 数字高程 30 米"
date: 2026-11-03 12:00:00
permalink: /pages/1d3261d4/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "geophysical"
  - "nasa"
  - "srtm"
  - "topography"
  - "usgs"
---

# NASA SRTM 数字高程 30 米

<!-- imgpipe:hero -->
![NASA SRTM 数字高程 30 米 示例图](/img/datasets/1d3261d4.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/SRTMGL1_003），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NASA SRTM Digital Elevation 30m

## 这是什么数据

航天飞机雷达地形测绘任务（SRTM，见 [Farr 等 2007](https://onlinelibrary.wiley.com/doi/10.1029/2005RG000183/full)）数字高程数据是一项国际研究努力，获得了近全球尺度的数字高程模型。此 SRTM V3 产品（SRTM Plus）由 NASA JPL 以 1 角秒（约 30 米）分辨率提供。

此数据集使用开源数据（ASTER GDEM2、GMTED2010 与 NED）做了空洞填补处理，与其他包含空洞或用商业来源填补空洞的版本不同。不同版本的更多信息见 [SRTM 快速指南](https://lpdaac.usgs.gov/documents/13/SRTM_Quick_Guide.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：近全球；时间：2000 年 2 月；分辨率：30 米（1 角秒）。
- 时间范围：2000-02-11 至 2000-02-22

## 分辨率与规格

- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| elevation | 高程 | 30 |  |

## 能拿来做什么

- 做地形分析与地貌研究。
- 为水文模型提供高程数据。
- 做地形可视化与坡度坡向分析。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/SRTMGL1_003');
```

- 数据集编号（Earth Engine ID）：`USGS/SRTMGL1_003`
- 提供方：NASA / USGS / JPL-Caltech、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003
* [User's Guide](https://lpdaac.usgs.gov/documents/179/SRTM_User_Guide_V3.pdf)
* [General Documentation](https://lpdaac.usgs.gov/documents/13/SRTM_Quick_Guide.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://doi.org/10.1029/2005RG000183)

## 许可与引用

- 许可：proprietary
- 关键词：dem, elevation, elevation-topography, geophysical, nasa, srtm, topography, usgs
- 数据引用：Farr, T.G., Rosen, P.A., Caro, E., Crippen, R., Duren, R., Hensley,
S., Kobrick, M., Paller, M., Rodriguez, E., Roth, L., Seal, D.,
Shaffer, S., Shimada, J., Umland, J., Werner, M., Oskin, M., Burbank,
D., and Alsdorf, D.E., 2007, The shuttle radar topography mission:
Reviews of Geophysics, v. 45, no. 2, RG2004, at
[https://doi.org/10.1029/2005RG000183](https://doi.org/10.1029/2005RG000183).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：elevation = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -56° 至 60°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2000-02-11 至 2000-02-22。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：Elevation（波段 elevation，拉伸 0 – 6000，gamma [1.6]）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Unless otherwise noted, images and video on JPL public web sites (public sites ending with a jpl.nasa.gov address) may be used for any purpose without prior permission. For more information and exceptions visit the [JPL Image Use Policy site](https://www.jpl.nasa.gov/imagepolicy/).（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 3。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：NASA / USGS / JPL-Caltech（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_SRTMGL1_003.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [CryoSat-2 南极 1 公里高程模型](/pages/a0390601/)
- [GHSL：全球建筑体积 1975–2030（P2023A）](/pages/a37f30e2/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
