---
title: "KBDI：Keetch-Byram 干旱指数"
date: 2026-11-03 12:00:00
permalink: /pages/ba005b82/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "drought"
  - "fire"
  - "kbdi"
  - "lst-derived"
  - "rainfall"
  - "utokyo"
  - "wtlab"
---

# KBDI：Keetch-Byram 干旱指数

<!-- imgpipe:hero -->
![KBDI：Keetch-Byram 干旱指数 示例图](/img/datasets/ba005b82.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UTOKYO/WTLAB/KBDI/v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：KBDI: Keetch-Byram Drought Index

## 这是什么数据

Keetch-Byram 干旱指数（KBDI）是一个估算土壤与腐殖质层干旱程度的连续参考尺度。该指数在每个无雨日增加（增加量取决于日最高温），降雨时减小。此系统主要基于近期降雨模式。它是气象干旱的度量，反映土壤内的水分得失。

尺度范围从 0（无水分亏缺）到 800（极端干旱）。该指数的范围由假设饱和土壤中有 20 厘米水分可供植被随时利用确定（Keetch 与 Byram，1968）。KBDI 在世界范围内广泛用于国家天气预报、野火预防的干旱监测，在雨养作物地区尤其有用。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2007 年至 2026 年；分辨率：4,000 米。
- 时间范围：2007-01-01 至 2026-11-01

## 分辨率与规格

- 空间分辨率：约 4,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| KBDI | Keetch-Byram 干旱指数 | 4000 |  |

## 能拿来做什么

- 做气象干旱监测与预警。
- 为野火预防提供干旱指标。
- 评估雨养农业区干旱风险。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('UTOKYO/WTLAB/KBDI/v1');
```

- 数据集编号（Earth Engine ID）：`UTOKYO/WTLAB/KBDI/v1`
- 提供方：Institute of Industrial Science, The University of Tokyo, Japan、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UTOKYO_WTLAB_KBDI_v1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：drought, fire, kbdi, lst-derived, rainfall, utokyo, wtlab
- 数据引用：Wataru Takeuchi, Soni Darmawan, Rizatus Shofiyati, Mai Van Khiem, Kyaw San Oo, Uday Pimple
and Suthy Heng, 2015. Near-real time meteorological drought monitoring and early warning
system for croplands in Asia.
36th Asian conference on remote sensing (ACRS): Manila, Philippines, Oct. 20, 2015.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 60° 至 180°，纬度 -60° 至 60°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2007-01-01 至 2026-11-17。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：4000 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：KBDI（波段 KBDI，拉伸 0 – 800，调色板 0000ff, 33ccff, 339933, ffff00, cc9900, cc6600, ff0000）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Institute of Industrial Science, The University of Tokyo, Japan（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UTOKYO/UTOKYO_WTLAB_KBDI_v1.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)
- [GOES-16 FDCC 系列 ABI 二级火/热点特征 CONUS](/pages/fdfe82fc/)
- [GOES-16 FDCF 系列 ABI 二级火/热点特征全圆盘](/pages/a85f942c/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
