---
title: "WRI Aqueduct 洪水灾害图第 2 版"
date: 2026-11-03 12:00:00
permalink: /pages/770eae24/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "flood"
  - "monitoring"
  - "surface-ground-water"
  - "wri"
---

# WRI Aqueduct 洪水灾害图第 2 版

<!-- imgpipe:hero -->
![WRI Aqueduct 洪水灾害图第 2 版 示例图](/img/datasets/770eae24.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/Aqueduct_Flood_Hazard_Maps/V2），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WRI Aqueduct Floods Hazard Maps Version 2

## 这是什么数据

Aqueduct Floods 数据测度当前基线条件与 2030、2050 与 2080 年未来投影下的河流与海岸洪水风险（原文两处误作「food risks」）。除了提供灾害图与评估风险，Aqueduct Floods 还帮助进行全面的成本效益分析，以评估堤防洪水防护策略的价值。

Aqueduct Floods 旨在为灾害风险分析者与管理者提供关于洪水风险与适应策略成本的定量信息（原文误作「food risks」），并帮助为政策与投资决策提供依据。

Google Earth Engine 团队建议：

此数据集可用于：

* 更大尺度的区域分析：美国县级/大城市大小的大区域的总体风险是什么？* 初步评估：当你需要快速、区域尺度地「初步查看」河流流量的潜在变化，而不需要精确的洪泛平原淹没图时。* 相对变化：这着眼于不同气候情景，因此可用于影响量级的概括性变化

此数据集不应用于：

* 详细的洪水淹没制图：如查看房产的具体风险 * 平坦的低地河流：方程的简化未考虑回水效应（水倒流），这在洪泛平原上经常发生 * 分析水工建筑物：不适合评估桥梁、堤防或堰等造成显著回水效应的建筑物的具体影响

方法的完整细节、以及判断此数据是否适合你的应用，请见数据提供方的 [技术说明](https://files.wri.org/d8/s3fs-public/aqueduct-floods-methodology.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2010 年至 2080 年（含未来投影）；分辨率：1,000 米。
- 时间范围：2010-01-01 至 2080-12-31

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| inundation_depth | 洪水淹没深度 | 1000 |  |

## 能拿来做什么

- 做区域尺度洪水风险初步评估。
- 比较不同气候情景下的洪水影响变化。
- 评估堤防防护策略的成本效益。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WRI/Aqueduct_Flood_Hazard_Maps/V2');
```

- 数据集编号（Earth Engine ID）：`WRI/Aqueduct_Flood_Hazard_Maps/V2`
- 提供方：World Resources Institute、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Flood_Hazard_Maps_V2

## 许可与引用

- 许可：proprietary
- 关键词：flood, monitoring, surface-ground-water, wri
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：inundation_depth = m。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2080-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：1000 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Aqueduct Flood Hazard Maps（波段 inundation_depth，拉伸 0 – 1，调色板 ffffff, 0000ff）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The WRI datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI, where applicable, as the source of the data. For more information check [WRI's open data commitment](https://www.wri.org/data/open-data-commitment),（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：World Resources Institute（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Flood_Hazard_Maps_V2.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)
- [GLCF：Landsat 全球内陆水体](/pages/500a347f/)
- [GRACE 月度质量格网版本 06 第 04 版 - 陆地](/pages/d281cddf/)
- [GRACE 月度质量格网版本 6.3 第 4 版 - 全球 Mascons](/pages/180b7c10/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
