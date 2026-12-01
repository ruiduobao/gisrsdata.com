---
title: "NLCD 2016：USGS 国家土地覆盖数据库，2016 发布 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/d466721f/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "blm"
  - "landcover"
  - "landuse-landcover"
  - "mrlc"
  - "nlcd"
  - "rangeland"
  - "shrub"
  - "shrubland"
  - "usgs"
---

# NLCD 2016：USGS 国家土地覆盖数据库，2016 发布 [已弃用]

<!-- imgpipe:hero -->
![NLCD 2016：USGS 国家土地覆盖数据库，2016 发布 [已弃用] 示例图](/img/datasets/d466721f.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2016_REL），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NLCD 2016: USGS National Land Cover Database, 2016 release [deprecated]

## 这是什么数据

此数据集已被更新的数据集部分取代：

* [USGS/NLCD_RELEASES/2019_REL/NLCD](USGS_NLCD_RELEASES_2019_REL_NLCD) 中的土地覆盖与不透水数据。

NLCD（国家土地覆盖数据库）是一个 30 米、基于 Landsat 的土地覆盖数据库，跨越 8 个时期（1992、2001、2004、2006、2008、2011、2013 与 2016）。1992 年数据主要基于 Landsat 数据的非监督分类，其余影像的城市类别依赖不透水数据层、其余依赖决策树分类。1992 年影像不能与 NLCD 的任何后续版本直接比较。

此数据集每个时期都有一景美国大陆影像，外加 2001、2011 与 2016 年阿拉斯加、夏威夷与波多黎各的单独影像。（由于投影与美国大陆影像不同，它们无法合并。）

注意阿拉斯加 2011 的不透水层与树木覆盖层只有阿拉斯加部分地区的数据。对不透水层，只有基奈半岛自治市与安克雷奇市的部分可用。树木覆盖仅在从阿拉斯加狭地南端沿海岸到基奈半岛的一条带上可用，外加科迪亚克岛。

NLCD 2016 牧场组分产品刻画美国西部每个 30 米像元被灌木、草本、裸地、枯落物、山艾、大山艾与一年生草本覆盖的百分比，并估算灌木高度与山艾高度。这些产品由 USGS 与土地管理局合作生产。

NLCD 产品由多分辨率土地特征（MRLC）联盟创建，该联盟是由 USGS 牵头的联邦机构伙伴关系。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：1992 年至 2016 年（8 个时期）；分辨率：30 米。
- 时间范围：1992-01-01 至 2017-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 所有影像（除 2011_HI、2011_PR、2016_HI 与 2016_PR 外）都包括 [2016 产品图例](https://www.mrlc.gov/data/legends/national-land-cover-database-2016-nlcd2016-legend) 中描述的土地覆盖分类方案。图例也可作为元数据在每景影像上获得。2016 产品图例中的类别如下。 | 30 |  |
| impervious | 像元被建成不透水面覆盖的百分比。包含在影像 2001、2001_AK、2001_HI、2001_PR、2006、2011、2011_AK、2016 与 2016_AK 中。 | 30 |  |
| impervious_descriptor | 定义不透水层哪些像元是道路，并为非道路的不透水像元提供最佳拟合描述。包含在影像 2001、2001_AK、2006、2011、2016 与 2016_AK 中。 | 30 |  |
| urban_descriptor | 建成城市描述符（阿拉斯加）表示为创建建成要素而合并的图层的勾绘，在这些地方不透水估算无法初始化。此附加图层给出与不透水描述符相同的描述。包含在影像 2001_AK、2011_AK 与 2016_AK 中。 | 30 |  |
| percent_tree_cover | 像元被树冠覆盖的百分比。此产品不对明显的非树木区域做掩膜。包含在影像 2011、2011_AK、2011_HI、2011_PR、2016、2016_AK、2016_HI 与 2016_PR 中。 | 30 |  |
| rangeland_annual_herbaceous | 每个 30 米像元中仅一年生草与杂类草的比例。包含在 2016 中。 | 30 |  |
| rangeland_bare_ground | 每个 30 米像元中裸地的比例。包含在 2016 中。 | 30 |  |
| rangeland_big_sagebrush | 每个 30 米像元中大山艾树冠的比例。包含在 2016 中。 | 30 |  |
| rangeland_herbaceous | 每个 30 米像元中一年生与多年生草与杂类草的比例。包含在 2016 中。 | 30 |  |
| rangeland_litter | 每个 30 米像元中枯死植物材料的比例。包含在 2016 中。 | 30 |  |
| rangeland_sagebrush | 每个 30 米像元中山艾树冠的比例。包含在 2016 中。 | 30 |  |
| rangeland_sagebrush_height | 山艾的平均高度。包含在 2016 中。 | 30 |  |
| rangeland_shrub | 每个 30 米像元中灌木树冠的比例。包含在 2016 中。 | 30 |  |
| rangeland_shrub_height | 灌木的平均高度。包含在 2016 中。 | 30 |  |

## 能拿来做什么

- 做美国土地覆盖变化分析。
- 为城市规划与生态评估提供土地覆盖数据。
- 分析不透水面与树冠覆盖变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2016_REL');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2016_REL`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2016_REL

## 许可与引用

- 许可：CC0-1.0
- 关键词：blm, landcover, landuse-landcover, mrlc, nlcd, rangeland, shrub, shrubland, usgs
- 数据引用：Yang, L., Jin, S., Danielson, P., Homer, C., Gass, L., Case, A.,
Costello, C., Dewitz, J., Fry, J., Funk, M., Grannemann, B., Rigge,
M. and G. Xian. 2018,
[A New Generation of the United States National Land Cover Database: Requirements, Research Priorities, Design, and Implementation Strategies](https://www.sciencedirect.com/science/article/abs/pii/S092427161830251X),
p. 108-123.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：impervious = %；percent_tree_cover = %；rangeland_annual_herbaceous = %；rangeland_bare_ground = %；rangeland_big_sagebrush = %；rangeland_herbaceous = %；rangeland_litter = %；rangeland_sagebrush = %；rangeland_sagebrush_height = cm；rangeland_shrub = %；rangeland_shrub_height = cm。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -130.24° 至 -63.66°，纬度 21.75° 至 57.68°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1992-01-01 至 2017-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Landcover（波段 landcover，拉伸 0 – 95，调色板 20 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = 2016_REL；latest-version: USGS_NLCD_RELEASES_2019_REL_NLCD；predecessor-version: USGS_NLCD；successor-version: USGS_NLCD_RELEASES_2019_REL_NLCD。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2016_REL.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [NLCD 2021: USGS National Land Cover Database, 2021 release](/pages/9011c2bb/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
