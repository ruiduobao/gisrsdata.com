---
title: "WRI Aqueduct 基线月度第 4.0 版"
date: 2026-11-03 12:00:00
permalink: /pages/5bb9bca6/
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

# WRI Aqueduct 基线月度第 4.0 版

<!-- imgpipe:hero -->
![WRI Aqueduct 基线月度第 4.0 版 示例图](/img/datasets/5bb9bca6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/Aqueduct_Water_Risk/V4/baseline_monthly），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WRI Aqueduct Baseline Monthly Version 4.0

## 这是什么数据

Aqueduct 4.0 是 WRI 水风险框架的最新迭代，旨在将复杂的水文数据转化为直观的水相关风险指标。此数据集为数量、质量与声誉关切精选了 13 个水风险指标，构成一个综合框架。其中 5 个指标使用名为 PCR-GLOBWB 2 的全球水文模型生成关于子流域供水的新数据集。PCR-GLOBWB 2 模型还用于使用 CMIP6 气候强迫投影未来的子流域水条件。投影围绕三个时期（2030、2050 与 2080 年）与三种未来情景（照常 SSP 3 RCP 7.0、乐观 SSP 1 RCP 2.6 与悲观 SSP 5 RCP 8.5）。

水风险指标已按类别（数量、质量、声誉与总体）使用特定行业的加权方案聚合成综合风险得分。此外，选定的子流域得分已使用加权平均方法聚合到国家与省级行政边界，其中需求更高的子流域对最终行政得分影响更大。

WRI Aqueduct 基线月度数据集提供关键水风险指标的月度数据，包括基线水压力、基线水耗减与年际变率等指标。此月度数据允许更详细地分析全年的水风险动态，这对理解季节性水短缺、规划水管理干预与适应不断变化的水可用性模式至关重要。

此 [技术说明](https://www.wri.org/research/aqueduct-40-updated-decision-relevant-global-water-risk-indicators) 详细解释了开发 Aqueduct Floods 所用的框架、方法与数据。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：基线与 2030/2050/2080 年投影；类型：矢量/表格。
- 时间范围：2010-01-01 至 2080-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| fid_1 | INT | 要素 Id |
| pfaf_id | INT | 水文流域的六位 Pfafstetter 代码 [水文流域](https://hydrosheds.org/page/hydrobasins) |
| bwd_01_cat | INT | 1 月基线水耗减类别 |
| bwd_01_label | STRING | 1 月基线水耗减标签 |
| bwd_01_raw | DOUBLE | 1 月基线水耗减原始值 |
| bwd_01_score | DOUBLE | 1 月基线水耗减得分 |
| bwd_02_cat | INT | 2 月基线水耗减类别 |
| bwd_02_label | STRING | 2 月基线水耗减标签 |
| bwd_02_raw | DOUBLE | 2 月基线水耗减原始值 |
| bwd_02_score | DOUBLE | 2 月基线水耗减得分 |
| bwd_03_cat | INT | 3 月基线水耗减类别 |
| bwd_03_label | STRING | 3 月基线水耗减标签 |
| bwd_03_raw | DOUBLE | 3 月基线水耗减原始值 |
| bwd_03_score | DOUBLE | 3 月基线水耗减得分 |
| bwd_04_cat | INT | 4 月基线水耗减类别 |
| bwd_04_label | STRING | 4 月基线水耗减标签 |
| bwd_04_raw | DOUBLE | 4 月基线水耗减原始值 |
| bwd_04_score | DOUBLE | 4 月基线水耗减得分 |
| bwd_05_cat | INT | 5 月基线水耗减类别 |
| bwd_05_label | STRING | 5 月基线水耗减标签 |
| bwd_05_raw | DOUBLE | 5 月基线水耗减原始值 |
| bwd_05_score | DOUBLE | 5 月基线水耗减得分 |
| bwd_06_cat | INT | 6 月基线水耗减类别 |
| bwd_06_label | STRING | 6 月基线水耗减标签 |
| bwd_06_raw | DOUBLE | 6 月基线水耗减原始值 |
| bwd_06_score | DOUBLE | 6 月基线水耗减得分 |
| bwd_07_cat | INT | 7 月基线水耗减类别 |
| bwd_07_label | STRING | 7 月基线水耗减标签 |
| bwd_07_raw | DOUBLE | 7 月基线水耗减原始值 |
| bwd_07_score | DOUBLE | 7 月基线水耗减得分 |
| bwd_08_cat | INT | 8 月基线水耗减类别 |
| bwd_08_label | STRING | 8 月基线水耗减标签 |
| bwd_08_raw | DOUBLE | 8 月基线水耗减原始值 |
| bwd_08_score | DOUBLE | 8 月基线水耗减得分 |
| bwd_09_cat | INT | 9 月基线水耗减类别 |
| bwd_09_label | STRING | 9 月基线水耗减标签 |
| bwd_09_raw | DOUBLE | 9 月基线水耗减原始值 |
| bwd_09_score | DOUBLE | 9 月基线水耗减得分 |
| bwd_10_cat | INT | 10 月基线水耗减类别 |
| bwd_10_label | STRING | 10 月基线水耗减标签 |
| bwd_10_raw | DOUBLE | 10 月基线水耗减原始值 |
| bwd_10_score | DOUBLE | 10 月基线水耗减得分 |
| bwd_11_cat | INT | 11 月基线水耗减类别 |
| bwd_11_label | STRING | 11 月基线水耗减标签 |
| bwd_11_raw | DOUBLE | 11 月基线水耗减原始值 |
| bwd_11_score | DOUBLE | 11 月基线水耗减得分 |
| bwd_12_cat | INT | 12 月基线水耗减类别 |
| bwd_12_label | STRING | 12 月基线水耗减标签 |
| bwd_12_raw | DOUBLE | 12 月基线水耗减原始值 |
| bwd_12_score | DOUBLE | 12 月基线水耗减得分 |
| bws_01_cat | INT | 1 月基线水压力类别 |
| bws_01_label | STRING | 1 月基线水压力标签 |
| bws_01_raw | DOUBLE | 1 月基线水压力原始值 |
| bws_01_score | DOUBLE | 1 月基线水压力得分 |
| bws_02_cat | INT | 2 月基线水压力类别 |
| bws_02_label | STRING | 2 月基线水压力标签 |
| bws_02_raw | DOUBLE | 2 月基线水压力原始值 |
| bws_02_score | DOUBLE | 2 月基线水压力得分 |
| bws_03_cat | INT | 3 月基线水压力类别 |
| bws_03_label | STRING | 3 月基线水压力标签 |
| bws_03_raw | DOUBLE | 3 月基线水压力原始值 |
| bws_03_score | DOUBLE | 3 月基线水压力得分 |
| bws_04_cat | INT | 4 月基线水压力类别 |
| bws_04_label | STRING | 4 月基线水压力标签 |
| bws_04_raw | DOUBLE | 4 月基线水压力原始值 |
| bws_04_score | DOUBLE | 4 月基线水压力得分 |
| bws_05_cat | INT | 5 月基线水压力类别 |
| bws_05_label | STRING | 5 月基线水压力标签 |
| bws_05_raw | DOUBLE | 5 月基线水压力原始值 |
| bws_05_score | DOUBLE | 5 月基线水压力得分 |
| bws_06_cat | INT | 6 月基线水压力类别 |
| bws_06_label | STRING | 6 月基线水压力标签 |
| bws_06_raw | DOUBLE | 6 月基线水压力原始值 |
| bws_06_score | DOUBLE | 6 月基线水压力得分 |
| bws_07_cat | INT | 7 月基线水压力类别 |
| bws_07_label | STRING | 7 月基线水压力标签 |
| bws_07_raw | DOUBLE | 7 月基线水压力原始值 |
| bws_07_score | DOUBLE | 7 月基线水压力得分 |
| bws_08_cat | INT | 8 月基线水压力类别 |
| bws_08_label | STRING | 8 月基线水压力标签 |

## 能拿来做什么

- 做全球水风险评估与排名。
- 为水资源管理与投资决策提供风险指标。
- 分析未来情景下的水压力变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WRI/Aqueduct_Water_Risk/V4/baseline_monthly');
```

- 数据集编号（Earth Engine ID）：`WRI/Aqueduct_Water_Risk/V4/baseline_monthly`
- 提供方：World Resources Institute、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Water_Risk_V4_baseline_monthly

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

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Water_Risk_V4_baseline_monthly.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WRI Aqueduct Baseline Annual Version 4.0](/pages/82934379/)
- [WRI Aqueduct Future Annual Version 4.0](/pages/0943ca32/)
- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)
- [GLCF：Landsat 全球内陆水体](/pages/500a347f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
