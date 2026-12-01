---
title: "WorldPop 全球项目人口数据（R2025A）：每 100x100 米格网估计居住人口"
date: 2026-11-03 12:00:00
permalink: /pages/093b5f8e/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "demography"
  - "population"
  - "worldpop"
---

# WorldPop 全球项目人口数据（R2025A）：每 100x100 米格网估计居住人口

<!-- imgpipe:hero -->
![WorldPop 全球项目人口数据（R2025A）：每 100x100 米格网估计居住人口 示例图](/img/datasets/093b5f8e.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WorldPop/GP/100m/R2025A/v1/pop），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WorldPop Global Project Population Data (R2025A): Estimated Residential Population per 100x100m Grid Square

## 这是什么数据

WorldPop 项目旨在提供详细、开放获取的人口分布数据集，使用透明、同行评审的方法构建，以促进准确测度人口增长的影响、监测变化与规划干预。

构建数据所用方法与数据集的完整细节以及开放获取出版物见 [WorldPop 网站](https://www.worldpop.org/)。简言之，与其关联行政单元匹配的近期基于普查的人口计数，通过利用人口密度与一系列地理空间协变量层之间关系的机器学习方法，分解到约 100x100 米格网单元。制图方法是基于随机森林的面积比重分配再分布。

此数据集描绘 2015 至 2030 年年度时段每个格网单元的估计居住人数（发布 R2025A，v1）。各国栅格被约束到居民点区域，并调整以匹配国家人口估计。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2015 年至 2030 年（逐年）；分辨率：100 米。
- 时间范围：2015-01-01 至 2031-01-01

## 分辨率与规格

- 空间分辨率：约 100 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| population | 每个格网单元的估计居住人数 | 100 |  |

## 能拿来做什么

- 做高分辨率人口分布制图。
- 为灾害风险与公共卫生规划提供人口数据。
- 分析人口年龄性别结构。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WorldPop/GP/100m/R2025A/v1/pop');
```

- 数据集编号（Earth Engine ID）：`WorldPop/GP/100m/R2025A/v1/pop`
- 提供方：WorldPop、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_R2025A_v1_pop

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：demography, population, worldpop
- 数据引用：Bondarenko M., Priyatikanto R., Tejedor-Garavito N., Zhang W., McKeen T., Cunningham A.,
Woods T., Hilton J., Cihan D., Nosatiuk B., Brinkhoff T., Tatem A., Sorichetta A. 2025.
Constrained estimates of 2015-2030 total number of people per grid square at a resolution of 3 arc
(approximately 100m at the equator) R2025A version v1. Global Demographic Data Project - Funded by
The Bill and Melinda Gates Foundation (INV-045237). WorldPop - School of Geography and Environmental
Science, University of Southampton.
[doi:10.5258/SOTON/WP00839](https://doi.org/10.5258/SOTON/WP00839)

- DOI：10.5258/SOTON/WP00839

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2015-01-01 至 2031-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：92.77 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Population（波段 population，拉伸 0 – 50，调色板 24126c, 1fff4f, d4ff50）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = R2025A_v1；latest-version: WorldPop_GP_100m_R2025A_v1_pop；predecessor-version: WorldPop_GP_100m_pop。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WorldPop（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_GP_100m_R2025A_v1_pop.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/f98431c6/)
- [WorldPop Global Project Population Data: Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/0b732317/)
- [WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]](/pages/282d6af9/)
- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
