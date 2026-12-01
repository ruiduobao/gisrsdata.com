---
title: "WWF HydroSHEDS 自由流动河流网络 v1"
date: 2026-11-03 12:00:00
permalink: /pages/fff18c82/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "flow-regulation"
  - "geophysical"
  - "hydrography"
  - "hydrology"
  - "hydrosheds"
  - "river-networks"
  - "srtm"
  - "surface-ground-water"
  - "table"
  - "water"
  - "wwf"
---

# WWF HydroSHEDS 自由流动河流网络 v1

<!-- imgpipe:hero -->
![WWF HydroSHEDS 自由流动河流网络 v1 示例图](/img/datasets/fff18c82.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WWF/HydroSHEDS/v1/FreeFlowingRivers），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WWF HydroSHEDS Free Flowing Rivers Network v1

## 这是什么数据

HydroSHEDS 是一个制图产品，以一致格式为区域与全球尺度应用提供水文地理信息。它提供各种尺度的地理参考数据集套件（矢量与栅格），包括河流网络、流域边界、排水方向与汇流累积。HydroSHEDS 基于 NASA 航天飞机雷达地形测绘任务（SRTM）于 2000 年获得的高程数据。

此数据集提供表示河流网络的折线，源自其他 HydroSHEDS 数据集并与之一致。这些数据基于 15 角秒（赤道处约 500 米）分辨率栅格数据。

[制图世界自由流动河流：数据集与技术文档]( https://figshare.com/articles/Mapping_the_world_s_free-flowing_rivers_data_set_and_technical_documentation/7688801)

注意，北纬 60 度以北地区的 HydroSHEDS 数据质量显著较低，因为没有可用的基础 SRTM 高程数据，因此使用了较粗分辨率的 DEM（USGS 提供的 HYDRO1k；原文句子残缺）。

HydroSHEDS 由世界自然基金会（WWF）保护科学计划与美国地质调查局、国际热带农业中心、大自然保护协会与德国卡塞尔大学环境系统研究中心合作开发。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年；类型：矢量/表格。
- 时间范围：2000-02-11 至 2000-02-22

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| BAS_ID | INT | 流域标识符。按 HydroSHEDS 框架标识水文河流流域 |
| BAS_NAME | STRING | 流域名称（如有）。基于 HydroSHEDS 原始流域与其他来源。 |
| BB_DIS_ORD | INT | 主干河流流量等级。主干河流（BB_ID）最下游河段的河流等级（RIV_ORD）。 |
| BB_ID | INT | 主干河流标识符。表示连续的河流单元（定义为从源头/河源到汇/终点的流路）。 |
| BB_LEN_KM | DOUBLE | 主干河流长度。主干河流（BB_ID）各河段长度（LENGTH_KM）之和。 |
| BB_OCEAN | DOUBLE | 海洋连通性。确定河段是否属于直接与海洋连通的主干河流（BB_ID）的一部分（值=1）或否（值=0）。用于基于与海洋的连通性汇总统计。 |
| BB_VOL_TCM | DOUBLE | 主干河流体积。主干河流（BB_ID）各河段体积（VOLUME_TCM）之和。 |
| CONTINENT | STRING | 大洲名称。见 CON_ID。 |
| CON_ID | DOUBLE | 河段所属大洲的标识符。大洲边界基于 HydroBASINS 划定。* 1 = 北美洲 * 2 = 南美洲 * 3 = 欧洲 * 4 = 非洲 * 5 = 亚洲 * 6 = 澳大利亚 |
| COUNTRY | STRING | 国家名称 |
| CSI | DOUBLE | 连通性状态。指数 0 到 100%；100% = 完全连通；0% = 无连通。 |
| CSI_D | STRING | 主导压力因子（DOM）。可能的字段值有：DOF；DOR；SED；USE；RDD；URB。 |
| CSI_FF | INT | CSI 在自由流动阈值之上或之下。指示河段的 CSI 值低于（值 = 0）还是高于（值 = 1）95% 的阈值。该属性用于计算河流的自由流动状态（见 CSI_FF1 与 CSI_FF2）。 |
| CSI_FF1 | INT | 自由流动状态（两类）。指示属于「自由流动」状态河流（值 = 1）或「非自由流动」状态（值 = 3）的河段。注意值 2 保留给「连通性良好」状态的河段（见 CSI_FF2）。 |
| CSI_FF2 | INT | 自由流动状态（三类）。指示属于「自由流动」状态河流（值 = 1）、「连通性良好」状态河段（值 = 2）或「受影响」状态河流或河段（值 = 3）的河段。 |
| CSI_FFID | INT | 河段标识符。用于区分连续河段的附加标识符。 |
| DIS_AV_CMS | DOUBLE | 长期平均（1971–2000）自然化流量（立方米/秒，CMS）。 |
| DOF | DOUBLE | 破碎化程度。指数 0 到 100%（见手稿扩展数据图 5a）。 |
| DOR | DOUBLE | 调节程度。指数 0 到 100%（见手稿扩展数据图 5b）。 |
| ERO_YLD_TO | DOUBLE | 每河段每年的侵蚀总量（吨）。计算为河段集水区内泥沙侵蚀之和（即泥沙侵蚀不沿河流网络累积）。 |
| FLD | DOUBLE | 河段集水区内的淹没（洪泛平原）范围（%）。 |
| GOID | INT | 要素 ID。 |
| HYFALL | DOUBLE | 指示河段沿线是否存在一个或多个瀑布（1）或不存在（0）。 |
| INC | DOUBLE | 过滤字段。在 Grill 等（2019）中，我们出于路径目的考虑了所有河段，但仅对河段子集（INC = 1）分析并生产结果。 |
| LENGTH_KM | DOUBLE | 河段长度（公里）。 |
| NDOID | INT | 标识下一个下游河段的 NOID。若值=0，该河段表示终端河段（海洋、内陆汇）。 |
| NOID | INT | 网络对象标识符。与 GOID 用途相同（原文末尾有杂散引号） |
| NUOID | STRING | 标识下一个上游河段的 NOID。若给出「NoData」，该河段是河源河段。否则，该字段包含 2 个或更多 NOID。多个 NOID 时，NOID 以下划线分隔。 |
| OBJECTID | INT | 对象标识符 |
| RDD | DOUBLE | 道路建设。指数 0 到 100%（见手稿扩展数据图 5e）。 |
| REACH_ID | INT | 河段标识符。河段标识符可用于将此数据集链接到 HydroATLAS 数据库。 |
| RIV_ORD | INT | 河流等级。此处河流等级基于长期平均流量（DIS_AV_CMS）使用对数级数定义与计算：* 1 = > 100000 * 2 = 10000 - 100000 * 3 = 1000 - 10000 * 4 = 100 - 1000 * 5 = 10 - 100 * 6 = 1 - 10 * 7 = 0.1 - 1 * 8 = 0.01 - 0.1 * 9 = 0.001 - 0.01 * 10 = < 0.001 |
| SED | DOUBLE | 泥沙拦截。指数 0 到 100%（见手稿扩展数据图 5c）。 |
| Shape_Leng | DOUBLE | 改用 LENGTH_KM 字段。 |
| UPLAND_SKM | DOUBLE | 河段上游流域面积（平方公里，SKM）。 |
| URB | DOUBLE | 城市化。指数 0 到 100%（见手稿扩展数据图 5f）。 |
| USE | DOUBLE | 水消耗。指数 0 到 100%（见手稿扩展数据图 5d）。 |
| VOLUME_TCM | DOUBLE | 河段河道的体积（千立方米，TCM）。使用河道的宽度、长度与深度计算。 |

## 能拿来做什么

- 做全球河流连通性与自由流动状态评估。
- 分析大坝破碎化与调节程度。
- 为河流保护规划提供网络数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WWF/HydroSHEDS/v1/FreeFlowingRivers');
```

- 数据集编号（Earth Engine ID）：`WWF/HydroSHEDS/v1/FreeFlowingRivers`
- 提供方：WWF、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WWF_HydroSHEDS_v1_FreeFlowingRivers

## 许可与引用

- 许可：proprietary
- 关键词：flow-regulation, geophysical, hydrography, hydrology, hydrosheds, river-networks, srtm, surface-ground-water, table, water, wwf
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

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WWF/WWF_HydroSHEDS_v1_FreeFlowingRivers.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WWF HydroSHEDS Basins Level 1](/pages/013cb671/)
- [WWF HydroSHEDS Basins Level 10](/pages/bc06f139/)
- [WWF HydroSHEDS Basins Level 11](/pages/21372992/)
- [WWF HydroSHEDS Basins Level 12](/pages/ab1057dc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
