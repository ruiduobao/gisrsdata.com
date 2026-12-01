---
title: "SBTN 自然土地图 v1.1"
date: 2026-11-03 12:00:00
permalink: /pages/87578adf/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "ecosystems"
  - "landcover"
  - "landuse-landcover"
  - "wri"
---

# SBTN 自然土地图 v1.1

<!-- imgpipe:hero -->
![SBTN 自然土地图 v1.1 示例图](/img/datasets/87578adf.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/SBTN/naturalLands/v1_1/2020），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：SBTN Natural Lands Map v1.1

## 这是什么数据

SBTN 自然土地图 v1.1 是一幅 2020 年自然与非自然土地覆盖的基线图，供设定 [基于科学的自然目标](https://sciencebasedtargetsnetwork.org/companies/take-action/) 的公司使用，特别是 SBTN 土地目标 #1：不转换自然生态系统。

「自然」与「非自然」的定义改编自 [问责框架倡议对自然生态系统的定义](https://accountability-framework.org/use-the-accountability-framework/definitions/natural-ecosystem/)，即「在物种组成、结构与生态功能方面与在没有重大人类影响时某地区应有状态实质相似」的生态系统，可包括受管理的生态系统以及预期自然或通过管理再生的退化生态系统（AFi 2024）。SBTN 自然土地图通过使用基于可用数据、尽可能与 AFi 指南一致的代理来操作化此定义。

此图通过汇编现有的全球与区域数据制作。解释方法的完整技术说明链接在 [自然土地 GitHub](https://github.com/wri/natural-lands-map) 上。此工作是世界资源研究所陆地与碳实验室、美国世界自然基金会、Systemiq 与 SBTN 的合作。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2020 年；分辨率：30 米。
- 时间范围：2020-01-01 至 2020-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| classification | 土地覆盖分类。 | 30 |  |
| natural | 土地覆盖分类。 | 30 |  |

## 能拿来做什么

- 为企业基于科学的自然目标提供基线图。
- 评估自然生态系统转换风险。
- 做自然与非自然土地覆盖制图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('WRI/SBTN/naturalLands/v1_1/2020');
```

- 数据集编号（Earth Engine ID）：`WRI/SBTN/naturalLands/v1_1/2020`
- 提供方：WRI、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_SBTN_naturalLands_v1_1_2020

## 许可与引用

- 许可：CC-BY-SA-4.0
- 关键词：ecosystems, landcover, landuse-landcover, wri
- 数据引用：Mazur, E., M. Sims, E. Goldman, M. Schneider, M.D. Pirri, C.R. Beatty, F.
Stolle, M. Stevenson. 2025. "SBTN Natural Lands Map v1.1: Technical
Documentation". Science Based Targets for Land Version 1 - Supplementary
Material. Science Based Targets Network.
[https://sciencebasedtargetsnetwork.org/wp-content/uploads/2025/02/Technical-Guidance-2025-Step3-Land-v1_1-Natural-Lands-Map.pdf](https://sciencebasedtargetsnetwork.org/wp-content/uploads/2025/02/Technical-Guidance-2025-Step3-Land-v1_1-Natural-Lands-Map.pdf)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -60° 至 75°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2020-01-01 至 2020-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Natural lands（波段 natural，调色板 969696, a8ddb5）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-SA-4.0](https://spdx.org/licenses/CC-BY-SA-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = v1.1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WRI（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_SBTN_naturalLands_v1_1_2020.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [SBTN Natural Lands Map v1](/pages/d3ec8797/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)
- [DESS 中国梯田图 v1](/pages/3c0d1c61/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
