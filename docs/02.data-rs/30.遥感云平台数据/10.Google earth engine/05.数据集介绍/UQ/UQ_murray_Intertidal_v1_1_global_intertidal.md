---
title: "Murray 全球潮间带变化分类"
date: 2026-11-03 12:00:00
permalink: /pages/a7fd1501/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "coastal"
  - "google"
  - "intertidal"
  - "landsat-derived"
  - "murray"
  - "surface-ground-water"
  - "tidal-flats"
  - "uq"
---

# Murray 全球潮间带变化分类

<!-- imgpipe:hero -->
![Murray 全球潮间带变化分类 示例图](/img/datasets/a7fd1501.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UQ/murray/Intertidal/v1_1/global_intertidal），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Murray Global Intertidal Change Classification

## 这是什么数据

Murray 全球潮间带变化数据集包含通过对 707,528 景 Landsat 档案影像做监督分类生产的全球潮滩生态系统图。每个像元参照全球分布的训练数据集被分类为潮滩、永久水体或其他。

分类沿 1984 年 1 月 1 日至 2016 年 12 月 31 日期间北纬 60 度至南纬 60 度之间的整个全球海岸线实施。影像集合由设定时段（1984–1986；1987–1989；1990–1992；1993–1995；1996–1998；1999–2001；2002–2004；2005–2007；2008–2010；2011–2013；2014–2016）潮滩的 11 幅全球图的时间序列组成，像元分辨率 30 米（原文作「consists consists」，衍字）。

本产品描绘全球海岸线周围的潮滩生态系统。

分析中被分类为潮滩的像元代表几种类型的潮滩生态系统，包括未固结细粒沉积物（潮汐泥滩）、未固结粗粒沉积物（潮汐沙滩），以及固结沉积物、有机物质或岩石（宽阔的潮汐岩台），同时排除指示红树林与植被沼泽等植被主导潮间带生态系统存在的光谱特征。分析旨在识别受规律潮汐淹没的像元，因此也可能包括其他可观测到潮间带动态的潮间带系统。

## 覆盖范围与时间

- 覆盖范围：空间：全球海岸线（60°N–60°S）；时间：1984 年至 2016 年（11 个时段）；分辨率：30 米。
- 时间范围：1984-01-01 至 2017-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 该时段的潮间带区域分类（原文拼写作「Intertertidal」）。 | 30 |  |

## 能拿来做什么

- 做全球潮滩分布与变化监测。
- 评估海岸生态系统与候鸟栖息地。
- 为海岸带管理提供潮间带基线。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('UQ/murray/Intertidal/v1_1/global_intertidal');
```

- 数据集编号（Earth Engine ID）：`UQ/murray/Intertidal/v1_1/global_intertidal`
- 提供方：Murray/UQ/Google/USGS/NASA、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UQ_murray_Intertidal_v1_1_global_intertidal

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：coastal, google, intertidal, landsat-derived, murray, surface-ground-water, tidal-flats, uq
- 数据引用：Murray, N.J., Phinn, S.R., DeWitt, M., Ferrari, R., Johnston, R., Lyons, M.B.,
Clinton, N., Thau, D. & Fuller, R.A. (2019) The global distribution and
trajectory of tidal flats. Nature, 565, 222-225.
[doi:10.1038/s41586-018-0805-8](https://doi.org/10.1038/s41586-018-0805-8),

- DOI：10.1038/s41586-018-0805-8

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：classification = occurrence。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -60° 至 60°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1984-01-01 至 2017-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Intertidal areas（波段 classification，拉伸 0 – 1，调色板 0000ff）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html) This work is licensed under a Creative Commons Attribution 4.0 International License. Any use of the intertidal data must include proper acknowledgement, including citing the associated journal article.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v1.1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Murray/UQ/Google/USGS/NASA（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UQ/UQ_murray_Intertidal_v1_1_global_intertidal.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Murray Global Intertidal Change Data Mask](/pages/cad62956/)
- [Murray Global Intertidal Change QA Pixel Count](/pages/627e2271/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
