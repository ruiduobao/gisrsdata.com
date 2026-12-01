---
title: "北美土地覆盖 30 米，2020"
date: 2026-11-03 12:00:00
permalink: /pages/b25aaa54/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "landcover"
  - "landsat"
  - "landuse-landcover"
  - "nlcd"
  - "reflectance"
---

# 北美土地覆盖 30 米，2020

<!-- imgpipe:hero -->
![北美土地覆盖 30 米，2020 示例图](/img/datasets/b25aaa54.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2020_REL/NALCMS），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Land Cover of North America at 30 meters, 2020

## 这是什么数据

2020 年北美土地覆盖 30 米数据集是北美土地变化监测系统（NALCMS）的一部分生产的，NALCMS 是加拿大自然资源部、美国地质调查局与三个墨西哥组织之间的三边努力，墨西哥组织包括国家统计与地理研究所（Instituto Nacional de Estad&iacute;stica y Geograf&iacute;a）、国家生物多样性知识与利用委员会（Comisi&oacute;n Nacional Para el Conocimiento y Uso de la Biodiversidad）与墨西哥国家林业委员会（Comisi&oacute;n Nacional Forestal）。此合作由环境合作委员会促成，该委员会是加拿大、墨西哥与美国政府根据《北美环境合作协定》创建的国际组织，旨在促进三国之间的环境合作。

NALCMS 的总体目标是通过集体努力，设计一种协调的多尺度土地覆盖监测方法，确保在北美尺度监测土地覆盖变化的高精度与一致性，并满足每个国家的具体要求。

此北美土地覆盖 30 米数据集反映：墨西哥与加拿大为 2020 年、美国本土为 2019 年、阿拉斯加为 2021 年的土地覆盖信息。每个国家开发了自己的分类方法来识别土地覆盖类别，然后提供一个输入图层，以生产跨北美的 continental 土地覆盖图。加拿大、墨西哥与美国都开发了自己的 30 米土地覆盖产品；数据生成的具体章节见下文。

影像分类的主要输入是三国（加拿大、美国与墨西哥）的 30 米 Landsat 8 Collection 2 的 1 级数据。由于研究地点特定的要求，影像选择过程与约简到特定光谱波段在各国之间有所不同。加拿大选择的影像大多来自 2020 年，少数来自 2019 与 2021 年；美国本土主要采用 2019 年影像；阿拉斯加土地覆盖图主要基于 2021 年影像。墨西哥的土地覆盖图基于 2015 至 2020 年墨西哥 Landsat 8 镶嵌图之间的土地覆盖变化检测。

为生成无缝、一致的北美土地覆盖图，国家图由 CCRS 为加拿大生成；由 CONABIO、INEGI 与 CONAFOR 为墨西哥生成；由 USGS 为美国生成。每个国家选择自己的方法、辅助数据与土地覆盖制图方法来创建国家数据集。此北美数据集通过合并国家土地覆盖数据集生产。三个国家产品的整合合并了四个土地覆盖图部分：阿拉斯加、加拿大、美国本土与墨西哥。

另见：

* 加拿大自然资源部的北美土地覆盖信息在线见 [https://open.canada.ca/data/en/dataset/ee1580ab-a23d-4f86-a09b-79763677eb47]( https://open.canada.ca/data/en/dataset/ee1580ab-a23d-4f86-a09b-79763677eb47)

* 国家生物多样性知识与利用委员会的北美土地覆盖信息在线见 [https://www.biodiversidad.gob.mx/monitoreo/cobertura-suelo]( https://www.biodiversidad.gob.mx/monitoreo/cobertura-suelo)

* 美国地质调查局的北美土地覆盖信息在线见 [www.mrlc.gov](https://www.mrlc.gov)

## 覆盖范围与时间

- 覆盖范围：空间：北美；时间：2019 年至 2021 年（名义 2020）；分辨率：30 米。
- 时间范围：2019-01-01 至 2021-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 土地覆盖分类格网像元值。值分类如下。[Product Legend](   https://www.mrlc.gov/sites/default/files/inline-images/2005_nalcms_large_0.jpg)。2020 产品图例中的类别如下。 | 30 |  |

## 能拿来做什么

- 做美国土地覆盖变化分析。
- 为城市规划与生态评估提供土地覆盖数据。
- 分析不透水面与树冠覆盖变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('USGS/NLCD_RELEASES/2020_REL/NALCMS');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2020_REL/NALCMS`
- 提供方：The Commission for Environmental Cooperation (CEC)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2020_REL_NALCMS

## 许可与引用

- 许可：CC0-1.0
- 关键词：landcover, landsat, landuse-landcover, nlcd, reflectance
- 数据引用：North American Land Change Monitoring System download webpage.
[www.cec.org/north-american-land-change-monitoring-system](
  http://www.cec.org/north-american-land-change-monitoring-system/)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -175° 至 -50°，纬度 14° 至 84°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2019-01-01 至 2021-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：NALCMS Land Cover（波段 landcover，拉伸 0 – 100，调色板 101 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC0-1.0](https://spdx.org/licenses/CC0-1.0.html) This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights [https://creativecommons.org/publicdomain/mark/1.0/]( https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：The Commission for Environmental Cooperation (CEC)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2020_REL_NALCMS.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
