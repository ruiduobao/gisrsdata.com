---
title: "WorldPop 全球项目人口数据：每 100x100 米格网约束估计年龄与性别结构"
date: 2026-11-03 12:00:00
permalink: /pages/f98431c6/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "demography"
  - "population"
  - "worldpop"
---

# WorldPop 全球项目人口数据：每 100x100 米格网约束估计年龄与性别结构

<!-- imgpipe:hero -->
![WorldPop 全球项目人口数据：每 100x100 米格网约束估计年龄与性别结构 示例图](/img/datasets/f98431c6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WorldPop/GP/100m/pop_age_sex_cons_unadj），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WorldPop Global Project Population Data: Constrained Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square

## 这是什么数据

全球高分辨率、当代的人口分布数据是准确测度人口增长影响、监测变化与规划干预的前提。WorldPop 项目旨在通过提供使用透明、同行评审方法构建的详细、开放获取的人口分布数据集满足这些需求。

构建数据所用方法与数据集的完整细节以及开放获取出版物见 [WorldPop 网站](https://www.worldpop.org/)。简言之，与其关联行政单元匹配的近期基于普查的人口计数，通过利用人口密度与一系列地理空间协变量层之间关系的机器学习方法，分解到约 100x100 米格网单元。制图方法是基于随机森林的面积比重分配再分布。

此数据集包含自上而下约束的按年龄与性别组分解的估计人口。目前仅有 2020 年数据。

各国 2020 年自上而下约束的年龄/性别结构估计数据集，空间分辨率 100 米，国家总量调整以匹配联合国秘书处经济与社会事务部人口司编制的相应官方联合国人口估计（[《世界人口展望 2019 年修订版》](https://population.un.org/wpp/Download/Files/1_Indicators%20(Standard)/EXCEL_FILES/1_Population/WPP2019_POP_F01_1_TOTAL_POPULATION_BOTH_SEXES.xlsx))。

[见约束与非约束数据集的说明](https://www.worldpop.org/methods/top_down_constrained_vs_unconstrained)。

更多关于人口年龄结构、贫困、城市增长与人口动态的 WorldPop 格网数据集可在 WorldPop 网站免费获得。WorldPop 是南安普顿大学、布鲁塞尔自由大学与路易斯维尔大学研究人员之间的合作。该项目主要由比尔及梅琳达·盖茨基金会资助。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2020 年；分辨率：92.77 米。
- 时间范围：2020-01-01 至 2021-01-01

## 分辨率与规格

- 空间分辨率：约 92.77 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| population | 每个格网单元的估计居住人数 | 92.77 |  |
| M_0 | 居住在每个格网单元的0 至 1 岁男性估计人数 | 92.77 |  |
| M_1 | 居住在每个格网单元的1 至 4 岁男性估计人数 | 92.77 |  |
| M_5 | 居住在每个格网单元的5 至 9 岁男性估计人数 | 92.77 |  |
| M_10 | 居住在每个格网单元的10 至 14 岁男性估计人数 | 92.77 |  |
| M_15 | 居住在每个格网单元的15 至 19 岁男性估计人数 | 92.77 |  |
| M_20 | 居住在每个格网单元的20 至 24 岁男性估计人数 | 92.77 |  |
| M_25 | 居住在每个格网单元的25 至 29 岁男性估计人数 | 92.77 |  |
| M_30 | 居住在每个格网单元的30 至 34 岁男性估计人数 | 92.77 |  |
| M_35 | 居住在每个格网单元的35 至 39 岁男性估计人数 | 92.77 |  |
| M_40 | 居住在每个格网单元的40 至 44 岁男性估计人数 | 92.77 |  |
| M_45 | 居住在每个格网单元的45 至 49 岁男性估计人数 | 92.77 |  |
| M_50 | 居住在每个格网单元的50 至 54 岁男性估计人数 | 92.77 |  |
| M_55 | 居住在每个格网单元的55 至 59 岁男性估计人数 | 92.77 |  |
| M_60 | 居住在每个格网单元的60 至 64 岁男性估计人数 | 92.77 |  |
| M_65 | 居住在每个格网单元的65 至 69 岁男性估计人数 | 92.77 |  |
| M_70 | 居住在每个格网单元的70 至 74 岁男性估计人数 | 92.77 |  |
| M_75 | 居住在每个格网单元的75 至 79 岁男性估计人数 | 92.77 |  |
| M_80 | 居住在每个格网单元的80 岁或以上男性估计人数 | 92.77 |  |
| F_0 | 居住在每个格网单元的0 至 1 岁女性估计人数 | 92.77 |  |
| F_1 | 居住在每个格网单元的1 至 4 岁女性估计人数 | 92.77 |  |
| F_5 | 居住在每个格网单元的5 至 9 岁女性估计人数 | 92.77 |  |
| F_10 | 居住在每个格网单元的10 至 14 岁女性估计人数 | 92.77 |  |
| F_15 | 居住在每个格网单元的15 至 19 岁女性估计人数 | 92.77 |  |
| F_20 | 居住在每个格网单元的20 至 24 岁女性估计人数 | 92.77 |  |
| F_25 | 居住在每个格网单元的25 至 29 岁女性估计人数 | 92.77 |  |
| F_30 | 居住在每个格网单元的30 至 34 岁女性估计人数 | 92.77 |  |
| F_35 | 居住在每个格网单元的35 至 39 岁女性估计人数 | 92.77 |  |
| F_40 | 居住在每个格网单元的40 至 44 岁女性估计人数 | 92.77 |  |
| F_45 | 居住在每个格网单元的45 至 49 岁女性估计人数 | 92.77 |  |
| F_50 | 居住在每个格网单元的50 至 54 岁女性估计人数 | 92.77 |  |
| F_55 | 居住在每个格网单元的55 至 59 岁女性估计人数 | 92.77 |  |
| F_60 | 居住在每个格网单元的60 至 64 岁女性估计人数 | 92.77 |  |
| F_65 | 居住在每个格网单元的65 至 69 岁女性估计人数 | 92.77 |  |
| F_70 | 居住在每个格网单元的70 至 74 岁女性估计人数 | 92.77 |  |
| F_75 | 居住在每个格网单元的75 至 79 岁女性估计人数 | 92.77 |  |
| F_80 | 居住在每个格网单元的80 岁或以上女性估计人数 | 92.77 |  |

## 能拿来做什么

- 做高分辨率人口分布制图。
- 为灾害风险与公共卫生规划提供人口数据。
- 分析人口年龄性别结构。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WorldPop/GP/100m/pop_age_sex_cons_unadj');
```

- 数据集编号（Earth Engine ID）：`WorldPop/GP/100m/pop_age_sex_cons_unadj`
- 提供方：WorldPop、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop_age_sex_cons_unadj

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：demography, population, worldpop
- 数据引用：Please cite the WorldPop website as the source: [www.worldpop.org]
(https://www.worldpop.org).

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2020-01-01 至 2021-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：92.77 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Population（波段 population，拉伸 0 – 50，调色板 24126c, 1fff4f, d4ff50）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：WorldPop datasets are licensed under the Creative Commons Attribution 4.0 International License. Users are free to use, copy, distribute, transmit, and adapt the work for commercial and non-commercial purposes, without restriction, as long as clear attribution of the source is provided.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WorldPop（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WorldPop/WorldPop_GP_100m_pop_age_sex_cons_unadj.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WorldPop Global Project Population Data (R2025A): Estimated Residential Population per 100x100m Grid Square](/pages/093b5f8e/)
- [WorldPop Global Project Population Data: Estimated Age and Sex Structures of Residential Population per 100x100m Grid Square](/pages/0b732317/)
- [WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square [deprecated]](/pages/282d6af9/)
- [GHSL：全球人口表面 1975–2030（P2023A）](/pages/cf948667/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
