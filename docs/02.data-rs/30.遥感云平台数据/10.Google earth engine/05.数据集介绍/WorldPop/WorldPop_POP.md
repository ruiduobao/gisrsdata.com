---
title: "WorldPop 项目人口数据：每 100x100 米格网估计居住人口 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/91a8ea86/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "demography"
  - "population"
  - "worldpop"
---

# WorldPop 项目人口数据：每 100x100 米格网估计居住人口 [已弃用]

<!-- imgpipe:hero -->
![WorldPop 项目人口数据：每 100x100 米格网估计居住人口 [已弃用] 示例图](/img/datasets/91a8ea86.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WorldPop/POP），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WorldPop Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]

## 这是什么数据

全球高分辨率、当代的人口分布数据是准确测度人口增长影响、监测变化与规划干预的前提。WorldPop 项目旨在通过提供使用透明、同行评审方法构建的详细、开放获取的人口分布数据集满足这些需求。

构建数据所用方法与数据集的完整细节以及开放获取出版物见 [WorldPop 网站](https://www.worldpop.org/)。简言之，与其关联行政单元匹配的近期基于普查的人口计数，通过利用人口密度与一系列地理空间协变量层之间关系的机器学习方法，分解到约 100x100 米格网单元（原文为 &asymp; 实体）。这些数据集描绘 2010、2015 与其他年份每个格网单元的估计居住人数。

更多关于人口年龄结构、贫困、城市增长与人口动态的 WorldPop 格网数据集可在 WorldPop 网站免费获得。WorldPop 是南安普顿大学、布鲁塞尔自由大学与路易斯维尔大学研究人员之间的合作。该项目主要由比尔及梅琳达·盖茨基金会资助。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2010 年至 2015 年；分辨率：92.77 米。
- 时间范围：2010-01-01 至 2016-01-01

## 分辨率与规格

- 空间分辨率：约 92.77 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| population | 每个格网单元的估计居住人数 | 92.77 |  |

## 能拿来做什么

- 做高分辨率人口分布制图。
- 为灾害风险与公共卫生规划提供人口数据。
- 分析人口年龄性别结构。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WorldPop/POP');
```

- 数据集编号（Earth Engine ID）：`WorldPop/POP`
- 提供方：WorldPop、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WorldPop_POP

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：demography, population, worldpop
- 数据引用：Please cite the WorldPop website as the source: [www.worldpop.org]
(www.worldpop.org).

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -59.94° 至 54.08°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2016-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：92.77 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Population（波段 population，拉伸 0 – 50，调色板 24126c, 1fff4f, d4ff50）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = 0.0；latest-version: WorldPop_GP_100m_R2025A_v1_pop；successor-version: WorldPop_GP_100m_pop。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WorldPop（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_POP.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)
- [LandScan 高清人口数据：乌克兰（2022 年 1 月）](/pages/c7a57ce4/)
- [TIGER：2020 年制表（人口普查）街区](/pages/17e8e957/)
- [TIGER：美国人口普查 5 位邮编制表区 2020](/pages/c4396997/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
