---
title: "YCEO 地表城市热岛：年度、夏季与冬季日间与夜间强度的空间平均"
date: 2026-11-03 12:00:00
permalink: /pages/05bf15d2/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "climate"
  - "uhi"
  - "urban"
  - "weather-and-climate"
  - "yale"
---

# YCEO 地表城市热岛：年度、夏季与冬季日间与夜间强度的空间平均

<!-- imgpipe:hero -->
![YCEO 地表城市热岛：年度、夏季与冬季日间与夜间强度的空间平均 示例图](/img/datasets/05bf15d2.jpg)

*示例图来源：Google Earth Engine 官方数据目录（YALE/YCEO/UHI/UHI_all_averaged/v4），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：YCEO Surface Urban Heat Islands: Spatially-Averaged Daytime and Nighttime Intensity for Annual, Summer, and Winter

## 这是什么数据

此数据集包含世界 10,000 多个城市集群的年度、夏季与冬季地表城市热岛（SUHI）强度的日间与夜间数据。该数据集使用 MODIS 8 天 TERRA 与 AQUA 地表温度（LST）产品、Landscan 城市范围数据库、全球多分辨率地形高程数据 2010 与欧洲空间局（ESA）气候变化倡议（CCI）土地覆盖数据，使用简化城市范围算法创建。该产品以像元级（降尺度后 300 米分辨率）与 2003 至 2018 年的城市集群均值两种形式提供。月合成仅以城市集群均值提供。

旧版本的摘要，包括与最初发表手稿中创建与分析的数据集相比的变化，见 [耶鲁地球观测中心网站](https://yceo.yale.edu/research/global-surface-uhi-explorer)。该数据集也可使用 [全球地表 UHI 探索器网络应用](https://yceo.users.earthengine.app/view/uhimap) 探索。

数据集分为以下六个组成部分：

1. **UHI_all_averaged：** 包含年度、夏季与冬季集群均值合成日间与夜间 SUHI 强度的影像。

2. **UHI_monthly_averaged：** 包含集群均值月合成日间与夜间 SUHI 强度的影像。

3. **UHI_yearly_averaged：** 2003 至 2018 年集群均值年合成日间与夜间 SUHI 强度的影像集合（原文作「from 2003. to 2018」）。

4. **UHI_yearly_pixel：** 2003 至 2018 年空间分解（名义尺度 300 米）年度日间与夜间 SUHI 强度的影像集合。

5. **Summer_UHI_yearly_pixel：** 2003 至 2018 年空间分解（名义尺度 300 米）夏季日间与夜间 SUHI 强度的影像集合。

6. **Winter_UHI_yearly_pixel：** 2003 至 2018 年空间分解（名义尺度 300 米）冬季日间与夜间 SUHI 强度的影像集合。

此资产是第一个组成部分。

## 覆盖范围与时间

- 覆盖范围：空间：全球城市集群；时间：2003 年至 2018 年；分辨率：300 米。
- 时间范围：2003-01-01 至 2018-12-31

## 分辨率与规格

- 空间分辨率：约 300 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| all_daytime_UHI | 全部白天 UHI | 300 |  |
| all_nighttime_UHI | 全部夜间 UHI | 300 |  |
| summer_daytime_UHI | 夏季白天 UHI | 300 |  |
| summer_nighttime_UHI | 夏季夜间 UHI | 300 |  |
| winter_daytime_UHI | 冬季白天 UHI | 300 |  |
| winter_nighttime_UHI | 冬季夜间 UHI | 300 |  |

## 能拿来做什么

- 做全球城市热岛强度分析。
- 研究植被对热岛的调控。
- 为城市热风险评估提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('YALE/YCEO/UHI/UHI_all_averaged/v4');
```

- 数据集编号（Earth Engine ID）：`YALE/YCEO/UHI/UHI_all_averaged/v4`
- 提供方：Yale Center for Earth Observation (YCEO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/YALE_YCEO_UHI_UHI_all_averaged_v4

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：climate, uhi, urban, weather-and-climate, yale
- 数据引用：Chakraborty, T., & Lee, X. (2019). A simplified urban-extent algorithm
to characterize surface urban heat islands on a global scale and examine
vegetation control on their spatiotemporal variability. International
Journal of Applied Earth Observation and Geoinformation, 74, 269-280.
[doi:10.1016/j.jag.2018.09.015](https://doi.org/10.1016/j.jag.2018.09.015)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：all_daytime_UHI = °C；all_nighttime_UHI = °C；summer_daytime_UHI = °C；summer_nighttime_UHI = °C；winter_daytime_UHI = °C；winter_nighttime_UHI = °C。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -49.98° 至 69.7°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2003-01-01 至 2018-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：300 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：All Daytime UHI（波段 all_daytime_UHI，拉伸 -1.5 – 7.5，调色板 313695, 74add1, fed976, feb24c, fd8d3c, fc4e2a, e31a1c, b10026）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 4。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Yale Center for Earth Observation (YCEO)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/YALE/YALE_YCEO_UHI_UHI_all_averaged_v4.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [YCEO Surface Urban Heat Islands: Pixel-Level Annual Daytime and Nighttime Intensity](/pages/2bf0c0f9/)
- [YCEO Surface Urban Heat Islands: Pixel-Level Composites of Yearly Summertime Daytime and Nighttime Intensity](/pages/11d25185/)
- [YCEO Surface Urban Heat Islands: Pixel-Level Yearly Composites of Wintertime Daytime and Nighttime Intensity](/pages/b0a40dc1/)
- [YCEO Surface Urban Heat Islands: Spatially-Averaged Monthly Composites of Daytime and Nighttime Intensity](/pages/d72c07b0/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
