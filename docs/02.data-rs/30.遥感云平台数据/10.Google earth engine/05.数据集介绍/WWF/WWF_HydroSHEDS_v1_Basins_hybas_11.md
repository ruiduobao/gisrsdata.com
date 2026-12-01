---
title: "WWF HydroSHEDS 流域第 11 级"
date: 2026-11-03 12:00:00
permalink: /pages/21372992/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "geophysical"
  - "hydrography"
  - "hydrology"
  - "hydrosheds"
  - "srtm"
  - "surface-ground-water"
  - "table"
  - "water"
  - "watershed"
  - "wwf"
---

# WWF HydroSHEDS 流域第 11 级

<!-- imgpipe:hero -->
![WWF HydroSHEDS 流域第 11 级 示例图](/img/datasets/21372992.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WWF/HydroSHEDS/v1/Basins/hybas_11），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WWF HydroSHEDS Basins Level 11

## 这是什么数据

HydroSHEDS 是一个制图产品，以一致格式为区域与全球尺度应用提供水文地理信息。它提供各种尺度的地理参考数据集套件（矢量与栅格），包括河流网络、流域边界、排水方向与汇流累积。HydroSHEDS 基于 NASA 航天飞机雷达地形测绘任务（SRTM）于 2000 年获得的高程数据。

此数据集提供嵌套的层级分水岭多边形，基于 15 角秒（赤道处约 500 米）分辨率栅格数据。分水岭从 1 级（粗）到 12 级（详细），使用 Pfafstetter 代码（原文作「Pfastetter」）。

技术文档：

[https://hydrosheds.org/images/inpages/HydroBASINS_TechDoc_v1c.pdf](https://hydrosheds.org/images/inpages/HydroBASINS_TechDoc_v1c.pdf)

注意，北纬 60 度以北地区的 HydroSHEDS 数据质量显著较低，因为没有可用的基础 SRTM 高程数据，因此使用了较粗分辨率的 DEM（USGS 提供的 HYDRO1k；原文句子残缺）。

HydroSHEDS 由世界自然基金会（WWF）保护科学计划与美国地质调查局、国际热带农业中心、大自然保护协会与德国卡塞尔大学环境系统研究中心合作开发。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年；类型：矢量/表格。
- 时间范围：2000-02-11 至 2000-02-22

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| HYBAS_ID | INT | 第 1 位表示区域：* 1 = 非洲 * 2 = 欧洲 * 3 = 西伯利亚 * 4 = 亚洲 * 5 = 澳大利亚 * 6 = 南美洲 * 7 = 北美洲 * 8 = 北极（北美） * 9 = 格陵兰。接下来 2 位定义 Pfafstetter 层级（01–12）。值「00」用于包含所有原始子流域与所有 Pfafstetter 代码（所有层级）的「0 级」图层；「0 级」仅存在于 HydroBASINS 的标准格式（不含湖泊）。接下来 6 位表示 HydroSHEDS 网络内的唯一标识符；大于 900,000 的值表示湖泊，仅出现在定制格式（含湖泊）。最后 1 位指示子流域相对于河流网络的侧别（0 = 无侧；1 = 左；2 = 右）。侧别仅为定制格式（含湖泊）定义。 |
| NEXT_DOWN | INT | 下一个下游多边形的 Hybas_id。 |
| NEXT_SINK | INT | 下一个下游汇的 Hybas_id。 |
| MAIN_BAS | INT | 最下游汇的 Hybas_id，即主河流流域的出口。 |
| DIST_SINK | DOUBLE | 从多边形出口到下一个下游汇的距离（公里）。 |
| DIST_MAIN | DOUBLE | 从多边形出口到最下游汇的距离（公里）。 |
| SUB_AREA | DOUBLE | 流域面积（平方公里）。 |
| UP_AREA | DOUBLE | 上游总面积（平方公里）。 |
| PFAF_ID | INT | Pfafstetter 代码。 |
| ENDO | INT | 内流（内陆）流域（与海洋无地表流连接）的指示：0 = 不属于内流流域；1 = 属于内流流域；2 = 内流流域的汇（即最下游多边形）。 |
| COAST | INT | 汇总海岸流域的指示：0 = 否；1 = 是。海岸流域表示在较大河流流域之间汇入海洋的小型海岸分水岭的集合。 |
| ORDER | INT | 河流等级的指示（经典分级系统）：* 1 级表示从汇到源的主干河流；* 2 级表示所有流入 1 级河流的支流；* 3 级表示所有流入 2 级河流的支流；以此类推；* 0 级用于小型海岸分水岭的集合。 |
| SORT | INT | 指示原始多边形在 shapefile 中存储的记录号（序号）（即在原始 shapefile 中从 1 向上计数）。原始多边形按从下游到上游排序。此字段可用于将多边形排回其原始顺序或执行拓扑搜索。 |

## 能拿来做什么

- 做全球水文分析与流域划定。
- 推导排水方向与汇流累积。
- 为水文模型提供 DEM 与流域数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WWF/HydroSHEDS/v1/Basins/hybas_11');
```

- 数据集编号（Earth Engine ID）：`WWF/HydroSHEDS/v1/Basins/hybas_11`
- 提供方：WWF、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_v1_Basins_hybas_11

## 许可与引用

- 许可：proprietary
- 关键词：geophysical, hydrography, hydrology, hydrosheds, srtm, surface-ground-water, table, water, watershed, wwf
- 数据引用：Lehner, B., Verdin, K., Jarvis, A. (2008): New global hydrography
derived from spaceborne elevation data. Eos, Transactions, AGU,
89(10): 93-94.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2000-02-11 至 2000-02-22。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：HydroSHEDS data are free for non-commercial and commercial use. For more information, please refer to the [License Agreement](https://www.hydrosheds.org/page/license).（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WWF（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroSHEDS_v1_Basins_hybas_11.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WWF HydroSHEDS Basins Level 1](/pages/013cb671/)
- [WWF HydroSHEDS Basins Level 10](/pages/bc06f139/)
- [WWF HydroSHEDS Basins Level 12](/pages/ab1057dc/)
- [WWF HydroSHEDS Basins Level 2](/pages/345209b1/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
