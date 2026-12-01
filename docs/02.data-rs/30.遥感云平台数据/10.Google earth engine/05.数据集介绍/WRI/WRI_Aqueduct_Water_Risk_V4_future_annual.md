---
title: "WRI Aqueduct 未来年度第 4.0 版"
date: 2026-11-03 12:00:00
permalink: /pages/0943ca32/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "aqueduct"
  - "flood"
  - "monitoring"
  - "surface-ground-water"
  - "table"
  - "wri"
---

# WRI Aqueduct 未来年度第 4.0 版

<!-- imgpipe:hero -->
![WRI Aqueduct 未来年度第 4.0 版 示例图](/img/datasets/0943ca32.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/Aqueduct_Water_Risk/V4/future_annual），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WRI Aqueduct Future Annual Version 4.0

## 这是什么数据

Aqueduct 4.0 是 WRI 水风险框架的最新迭代，旨在将复杂的水文数据转化为直观的水相关风险指标。此数据集为数量、质量与声誉关切精选了 13 个水风险指标，构成一个综合框架。其中 5 个指标使用名为 PCR-GLOBWB 2 的全球水文模型生成关于子流域供水的新数据集。PCR-GLOBWB 2 模型还用于使用 CMIP6 气候强迫投影未来的子流域水条件。投影围绕三个时期（2030、2050 与 2080 年）与三种未来情景（照常 SSP 3 RCP 7.0、乐观 SSP 1 RCP 2.6 与悲观 SSP 5 RCP 8.5）。

水风险指标已按类别（数量、质量、声誉与总体）使用特定行业的加权方案聚合成综合风险得分。此外，选定的子流域得分已使用加权平均方法聚合到国家与省级行政边界，其中需求更高的子流域对最终行政得分影响更大。

WRI Aqueduct 未来年度数据集基于 CMIP6 气候投影，提供 3 个里程碑年份 2030、2050 与 2080 年的供水、需求、压力、耗减与变率的未来投影。此数据集可用于预见与适应未来的水挑战，对水资源管理、基础设施发展与气候变化适应有用。此 [技术说明](https://www.wri.org/research/aqueduct-40-updated-decision-relevant-global-water-risk-indicators) 详细解释了开发 Aqueduct Floods 所用的框架、方法与数据。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：基线与 2030/2050/2080 年投影；类型：矢量/表格。
- 时间范围：2010-01-01 至 2080-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| pfaf_id | INT | 水文流域的六位 Pfafstetter 代码 [水文流域](https://hydrosheds.org/page/hydrobasins) |
| fid | INT | 要素 Id |
| bau30_ba_x_l | STRING | 照常情景下 2030 年投影的可用蓝水标签 |
| bau30_ba_x_r | DOUBLE | 照常情景下 2030 年投影的可用蓝水原始值 |
| bau30_ww_x_l | STRING | 照常情景下 2030 年投影的总需水量标签 |
| bau30_ww_x_r | DOUBLE | 照常情景下 2030 年投影的总需水量原始值 |
| bau30_ws_x_c | INT | 照常情景下 2030 年投影的水压力类别 |
| bau30_ws_x_l | STRING | 照常情景下 2030 年投影的水压力标签 |
| bau30_ws_x_r | DOUBLE | 照常情景下 2030 年投影的水压力原始值 |
| bau30_ws_x_s | DOUBLE | 照常情景下 2030 年投影的水压力得分 |
| bau30_wd_x_c | INT | 照常情景下 2030 年投影的基线水耗减类别 |
| bau30_wd_x_l | STRING | 照常情景下 2030 年投影的基线水耗减标签 |
| bau30_wd_x_r | DOUBLE | 照常情景下 2030 年投影的基线水耗减原始值 |
| bau30_wd_x_s | DOUBLE | 照常情景下 2030 年投影的基线水耗减得分 |
| bau30_iv_x_c | INT | 照常情景下 2030 年投影的年际变率类别 |
| bau30_iv_x_l | STRING | 照常情景下 2030 年投影的年际变率标签 |
| bau30_iv_x_r | DOUBLE | 照常情景下 2030 年投影的年际变率原始值 |
| bau30_iv_x_s | DOUBLE | 照常情景下 2030 年投影的年际变率得分 |
| bau30_sv_x_c | INT | 照常情景下 2030 年投影的季节变率类别 |
| bau30_sv_x_l | STRING | 照常情景下 2030 年投影的季节变率标签 |
| bau30_sv_x_r | DOUBLE | 照常情景下 2030 年投影的季节变率原始值 |
| bau30_sv_x_s | DOUBLE | 照常情景下 2030 年投影的季节变率得分 |
| bau50_ba_x_l | STRING | 照常情景下 2050 年投影的可用蓝水标签 |
| bau50_ba_x_r | DOUBLE | 照常情景下 2050 年投影的可用蓝水原始值 |
| bau50_ww_x_l | STRING | 照常情景下 2050 年投影的总需水量标签 |
| bau50_ww_x_r | DOUBLE | 照常情景下 2050 年投影的总需水量原始值 |
| bau50_ws_x_c | INT | 照常情景下 2050 年投影的水压力类别 |
| bau50_ws_x_l | STRING | 照常情景下 2050 年投影的水压力标签 |
| bau50_ws_x_r | DOUBLE | 照常情景下 2050 年投影的水压力原始值 |
| bau50_ws_x_s | DOUBLE | 照常情景下 2050 年投影的水压力得分 |
| bau50_wd_x_c | INT | 照常情景下 2050 年投影的基线水耗减类别 |
| bau50_wd_x_l | STRING | 照常情景下 2050 年投影的基线水耗减标签 |
| bau50_wd_x_r | DOUBLE | 照常情景下 2050 年投影的基线水耗减原始值 |
| bau50_wd_x_s | DOUBLE | 照常情景下 2050 年投影的基线水耗减得分 |
| bau50_iv_x_c | INT | 照常情景下 2050 年投影的年际变率类别 |
| bau50_iv_x_l | STRING | 照常情景下 2050 年投影的年际变率标签 |
| bau50_iv_x_r | DOUBLE | 照常情景下 2050 年投影的年际变率原始值 |
| bau50_iv_x_s | DOUBLE | 照常情景下 2050 年投影的年际变率得分 |
| bau50_sv_x_c | INT | 照常情景下 2050 年投影的季节变率类别 |
| bau50_sv_x_l | STRING | 照常情景下 2050 年投影的季节变率标签 |
| bau50_sv_x_r | DOUBLE | 照常情景下 2050 年投影的季节变率原始值 |
| bau50_sv_x_s | DOUBLE | 照常情景下 2050 年投影的季节变率得分 |
| bau80_ba_x_l | STRING | 照常情景下 2080 年投影的可用蓝水标签 |
| bau80_ba_x_r | DOUBLE | 照常情景下 2080 年投影的可用蓝水原始值 |
| bau80_ww_x_l | STRING | 照常情景下 2080 年投影的总需水量标签 |
| bau80_ww_x_r | DOUBLE | 照常情景下 2080 年投影的总需水量原始值 |
| bau80_ws_x_c | INT | 照常情景下 2080 年投影的水压力类别 |
| bau80_ws_x_l | STRING | 照常情景下 2080 年投影的水压力标签 |
| bau80_ws_x_r | DOUBLE | 照常情景下 2080 年投影的水压力原始值 |
| bau80_ws_x_s | DOUBLE | 照常情景下 2080 年投影的水压力得分 |
| bau80_wd_x_c | INT | 照常情景下 2080 年投影的基线水耗减类别 |
| bau80_wd_x_l | STRING | 照常情景下 2080 年投影的基线水耗减标签 |
| bau80_wd_x_r | DOUBLE | 照常情景下 2080 年投影的基线水耗减原始值 |
| bau80_wd_x_s | DOUBLE | 照常情景下 2080 年投影的基线水耗减得分 |
| bau80_iv_x_c | INT | 照常情景下 2080 年投影的年际变率类别 |
| bau80_iv_x_l | STRING | 照常情景下 2080 年投影的年际变率标签 |
| bau80_iv_x_r | DOUBLE | 照常情景下 2080 年投影的年际变率原始值 |
| bau80_iv_x_s | DOUBLE | 照常情景下 2080 年投影的年际变率得分 |
| bau80_sv_x_c | INT | 照常情景下 2080 年投影的季节变率类别 |
| bau80_sv_x_l | STRING | 照常情景下 2080 年投影的季节变率标签 |
| bau80_sv_x_r | DOUBLE | 照常情景下 2080 年投影的季节变率原始值 |
| bau80_sv_x_s | DOUBLE | 照常情景下 2080 年投影的季节变率得分 |
| opt30_ba_x_l | STRING | 乐观情景下 2030 年投影的可用蓝水标签 |
| opt30_ba_x_r | DOUBLE | 乐观情景下 2030 年投影的可用蓝水原始值 |
| opt30_ww_x_l | STRING | 乐观情景下 2030 年投影的总需水量标签 |
| opt30_ww_x_r | DOUBLE | 乐观情景下 2030 年投影的总需水量原始值 |
| opt30_ws_x_c | INT | 乐观情景下 2030 年投影的水压力类别 |
| opt30_ws_x_l | STRING | 乐观情景下 2030 年投影的水压力标签 |
| opt30_ws_x_r | DOUBLE | 乐观情景下 2030 年投影的水压力原始值 |
| opt30_ws_x_s | DOUBLE | 乐观情景下 2030 年投影的水压力得分 |
| opt30_wd_x_c | INT | 乐观情景下 2030 年投影的基线水耗减类别 |
| opt30_wd_x_l | STRING | 乐观情景下 2030 年投影的基线水耗减标签 |
| opt30_wd_x_r | DOUBLE | 乐观情景下 2030 年投影的基线水耗减原始值 |
| opt30_wd_x_s | DOUBLE | 乐观情景下 2030 年投影的基线水耗减得分 |
| opt30_iv_x_c | INT | 乐观情景下 2030 年投影的年际变率类别 |
| opt30_iv_x_l | STRING | 乐观情景下 2030 年投影的年际变率标签 |
| opt30_iv_x_r | DOUBLE | 乐观情景下 2030 年投影的年际变率原始值 |
| opt30_iv_x_s | DOUBLE | 乐观情景下 2030 年投影的年际变率得分 |
| opt30_sv_x_c | INT | 乐观情景下 2030 年投影的季节变率类别 |
| opt30_sv_x_l | STRING | 乐观情景下 2030 年投影的季节变率标签 |

## 能拿来做什么

- 做全球水风险评估与排名。
- 为水资源管理与投资决策提供风险指标。
- 分析未来情景下的水压力变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WRI/Aqueduct_Water_Risk/V4/future_annual');
```

- 数据集编号（Earth Engine ID）：`WRI/Aqueduct_Water_Risk/V4/future_annual`
- 提供方：World Resources Institute、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Water_Risk_V4_future_annual

## 许可与引用

- 许可：proprietary
- 关键词：aqueduct, flood, monitoring, surface-ground-water, table, wri
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2080-12-31。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：The WRI datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI, where applicable, as the source of the data. For more information check [WRI's open data commitment](https://www.wri.org/data/open-data-commitment),（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 4.0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：World Resources Institute（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Water_Risk_V4_future_annual.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WRI Aqueduct Baseline Annual Version 4.0](/pages/82934379/)
- [WRI Aqueduct Baseline Monthly Version 4.0](/pages/5bb9bca6/)
- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)
- [GLCF：Landsat 全球内陆水体](/pages/500a347f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
