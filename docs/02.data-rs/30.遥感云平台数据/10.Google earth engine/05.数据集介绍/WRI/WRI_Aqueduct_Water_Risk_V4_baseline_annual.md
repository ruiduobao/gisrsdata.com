---
title: "WRI Aqueduct 基线年度第 4.0 版"
date: 2026-11-03 12:00:00
permalink: /pages/82934379/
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

# WRI Aqueduct 基线年度第 4.0 版

<!-- imgpipe:hero -->
![WRI Aqueduct 基线年度第 4.0 版 示例图](/img/datasets/82934379.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/Aqueduct_Water_Risk/V4/baseline_annual），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WRI Aqueduct Baseline Annual Version 4.0

## 这是什么数据

Aqueduct 4.0 是 WRI 水风险框架的最新迭代，旨在将复杂的水文数据转化为直观的水相关风险指标。此数据集为数量、质量与声誉关切精选了 13 个水风险指标，构成一个综合框架。其中 5 个指标使用名为 PCR-GLOBWB 2 的全球水文模型生成关于子流域供水的新数据集。PCR-GLOBWB 2 模型还用于使用 CMIP6 气候强迫投影未来的子流域水条件。投影围绕三个时期（2030、2050 与 2080 年）与三种未来情景（照常 SSP 3 RCP 7.0、乐观 SSP 1 RCP 2.6 与悲观 SSP 5 RCP 8.5）。

水风险指标已按类别（数量、质量、声誉与总体）使用特定行业的加权方案聚合成综合风险得分。此外，选定的子流域得分已使用加权平均方法聚合到国家与省级行政边界，其中需求更高的子流域对最终行政得分影响更大。

WRI Aqueduct 基线年度数据集提供水相关风险的年度综合概览，包括基线水压力、基线水耗减与年际变率等指标。此年度数据对于理解水风险的长期趋势、评估人类活动对水资源的累积影响与制定长期水管理策略至关重要。

此 [技术说明](https://www.wri.org/research/aqueduct-40-updated-decision-relevant-global-water-risk-indicators) 详细解释了开发 Aqueduct Floods 所用的框架、方法与数据。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：基线与 2030/2050/2080 年投影；类型：矢量/表格。
- 时间范围：2010-01-01 至 2080-12-31

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| aq30_id | INT | 数字格式的唯一标识符 |
| aqid | INT | 基于 WHYMAP 的地下水含水层标识符 |
| area_km2 | DOUBLE | 几何面积（平方公里）（子流域、省与地下水含水层的并集） |
| gid_0 | STRING | 基于 [GADM](https://gadm.org/data.html) 的 ISO A3 国家代码 |
| gid_1 | STRING | 基于 [GADM](https://gadm.org/data.html) 数据集的次国家单元标识符。它包含 ISO A3 国家代码，后跟每个次国家单元以下划线分隔的数值。 |
| name_0 | STRING | 基于 [GADM](https://gadm.org/data.html) 的国家或政治实体名称 |
| name_1 | STRING | 基于 [GADM](https://gadm.org/data.html) 的次国家或政治实体名称 |
| pfaf_id | INT | 水文流域的六位 Pfafstetter 代码 [水文流域](https://hydrosheds.org/page/hydrobasins) |
| string_id | STRING | 每个几何的唯一字符串。几何是水文流域、省与地下水含水层的并集。string_id 是 pfaf_id-gid_1-aqid 的组合。见这些列的说明。 |
| bws_cat | INT | 基线水压力类别 |
| bws_label | STRING | 基线水压力标签 |
| bws_raw | DOUBLE | 基线水压力原始值 |
| bws_score | DOUBLE | 基线水压力得分 |
| bwd_cat | INT | 基线水耗减类别 |
| bwd_label | STRING | 基线水耗减标签 |
| bwd_raw | DOUBLE | 基线水耗减原始值 |
| bwd_score | DOUBLE | 基线水耗减得分 |
| iav_cat | INT | 年际变率类别 |
| iav_label | STRING | 年际变率标签 |
| iav_raw | DOUBLE | 年际变率原始值 |
| iav_score | DOUBLE | 年际变率得分 |
| sev_cat | INT | 季节变率类别 |
| sev_label | STRING | 季节变率标签 |
| sev_raw | DOUBLE | 季节变率原始值 |
| sev_score | DOUBLE | 季节变率得分 |
| gtd_cat | INT | 地下水位下降类别 |
| gtd_label | STRING | 地下水位下降标签 |
| gtd_raw | DOUBLE | 地下水位下降原始值 |
| gtd_score | DOUBLE | 地下水位下降得分 |
| rfr_cat | INT | 河流洪水风险类别 |
| rfr_label | STRING | 河流洪水风险标签 |
| rfr_raw | DOUBLE | 河流洪水风险原始值 |
| rfr_score | DOUBLE | 河流洪水风险得分 |
| cfr_cat | INT | 海岸洪水风险类别 |
| cfr_label | STRING | 海岸洪水风险标签 |
| cfr_raw | DOUBLE | 海岸洪水风险原始值 |
| cfr_score | DOUBLE | 海岸洪水风险得分 |
| drr_cat | INT | 干旱风险类别 |
| drr_label | STRING | 干旱风险标签 |
| drr_raw | DOUBLE | 干旱风险原始值 |
| drr_score | DOUBLE | 干旱风险得分 |
| ucw_cat | INT | 未处理的连通废水类别 |
| ucw_label | STRING | 未处理的连通废水标签 |
| ucw_raw | DOUBLE | 未处理的连通废水原始值 |
| ucw_score | DOUBLE | 未处理的连通废水得分 |
| udw_cat | INT | 未改善/无饮用水类别 |
| udw_label | STRING | 未改善/无饮用水标签 |
| udw_raw | DOUBLE | 未改善/无饮用水原始值 |
| udw_score | DOUBLE | 未改善/无饮用水得分 |
| usa_cat | INT | 未改善/无卫生设施类别 |
| usa_label | STRING | 未改善/无卫生设施标签 |
| usa_raw | DOUBLE | 未改善/无卫生设施原始值 |
| usa_score | DOUBLE | 未改善/无卫生设施得分 |
| cep_cat | INT | 海岸富营养化潜力类别 |
| cep_label | STRING | 海岸富营养化潜力标签 |
| cep_raw | DOUBLE | 海岸富营养化潜力原始值 |
| cep_score | DOUBLE | 海岸富营养化潜力得分 |
| rri_cat | INT | Peak RepRisk 国家 ESG 风险指数类别 |
| rri_label | STRING | Peak RepRisk 国家 ESG 风险指数标签 |
| rri_raw | DOUBLE | Peak RepRisk 国家 ESG 风险指数原始值 |
| rri_score | DOUBLE | Peak RepRisk 国家 ESG 风险指数得分 |
| w_awr_def_qan_cat | INT | 使用默认加权方案聚合物理风险数量组的类别 |
| w_awr_def_qan_label | STRING | 使用默认加权方案聚合物理风险数量组的标签 |
| w_awr_def_qan_raw | DOUBLE | 使用默认加权方案聚合物理风险数量组的原始值 |
| w_awr_def_qan_score | DOUBLE | 使用默认加权方案聚合物理风险数量组的得分 |
| w_awr_def_qal_cat | INT | 使用默认加权方案聚合物理风险质量组的类别 |
| w_awr_def_qal_label | STRING | 使用默认加权方案聚合物理风险质量组的标签 |
| w_awr_def_qal_raw | DOUBLE | 使用默认加权方案聚合物理风险质量组的原始值 |
| w_awr_def_qal_score | DOUBLE | 使用默认加权方案聚合物理风险质量组的得分 |
| w_awr_def_rrr_cat | INT | 使用默认加权方案聚合监管与声誉风险组的类别 |
| w_awr_def_rrr_label | STRING | 使用默认加权方案聚合监管与声誉风险组的标签 |
| w_awr_def_rrr_raw | DOUBLE | 使用默认加权方案聚合监管与声誉风险组的原始值 |
| w_awr_def_rrr_score | DOUBLE | 使用默认加权方案聚合监管与声誉风险组的得分 |
| w_awr_def_tot_cat | INT | 使用默认加权方案聚合总体水风险组的类别 |
| w_awr_def_tot_label | STRING | 使用默认加权方案聚合总体水风险组的标签 |
| w_awr_def_tot_raw | DOUBLE | 使用默认加权方案聚合总体水风险组的原始值 |
| w_awr_def_tot_score | DOUBLE | 使用默认加权方案聚合总体水风险组的得分 |
| w_awr_agr_qan_cat | INT | 使用农业加权方案聚合物理风险数量组的类别 |
| w_awr_agr_qan_label | STRING | 使用农业加权方案聚合物理风险数量组的标签 |
| w_awr_agr_qan_raw | DOUBLE | 使用农业加权方案聚合物理风险数量组的原始值 |

## 能拿来做什么

- 做全球水风险评估与排名。
- 为水资源管理与投资决策提供风险指标。
- 分析未来情景下的水压力变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WRI/Aqueduct_Water_Risk/V4/baseline_annual');
```

- 数据集编号（Earth Engine ID）：`WRI/Aqueduct_Water_Risk/V4/baseline_annual`
- 提供方：World Resources Institute、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_Aqueduct_Water_Risk_V4_baseline_annual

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

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_Aqueduct_Water_Risk_V4_baseline_annual.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WRI Aqueduct Baseline Monthly Version 4.0](/pages/5bb9bca6/)
- [WRI Aqueduct Future Annual Version 4.0](/pages/0943ca32/)
- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)
- [GLCF：Landsat 全球内陆水体](/pages/500a347f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
