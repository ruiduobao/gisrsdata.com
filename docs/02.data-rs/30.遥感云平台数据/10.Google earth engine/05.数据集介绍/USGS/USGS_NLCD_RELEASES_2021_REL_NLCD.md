---
title: "NLCD 2021：USGS 国家土地覆盖数据库，2021 发布"
date: 2026-11-03 12:00:00
permalink: /pages/9011c2bb/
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
  - "usgs"
---

# NLCD 2021：USGS 国家土地覆盖数据库，2021 发布

<!-- imgpipe:hero -->
![NLCD 2021：USGS 国家土地覆盖数据库，2021 发布 示例图](/img/datasets/9011c2bb.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/NLCD_RELEASES/2021_REL/NLCD），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NLCD 2021: USGS National Land Cover Database, 2021 release

## 这是什么数据

美国地质调查局（USGS）与几个联邦机构合作，现已开发并发布了七个国家土地覆盖数据库（NLCD）产品：NLCD 1992、2001、2006、2011、2016、2019 与 2021。自 2016 发布起，土地覆盖产品以 2001 年至最近年份之间两到三年的间隔创建。这些产品提供关于国家土地覆盖与土地覆盖变化的空间明确、可靠的信息。NLCD 继续为生产多时相土地覆盖与土地覆盖变化数据库提供创新、一致与稳健的方法。

NLCD 2021 发布是基于更新的，因此 [2019](USGS_NLCD_RELEASES_2019_REL_NLCD) 发布的土地覆盖与不透水面产品未更改，直接与 NLCD 2021 一起用于整个 NLCD 时段的变化分析。科学产品与变化指数已更新，需要重新获取以包含额外的 2021 变化。这些新产品使用简化的合成过程来组装与预处理 Landsat 影像与地理空间辅助数据集；一种时间、光谱与空间集成的土地覆盖变化分析策略；一种基于主题的分类后协议来生成土地覆盖与变化产品；一种连续场生物物理参数建模方法；以及一个脚本化的业务系统。2019 年一级土地覆盖的总体精度为 91%。本研究结果证实了此全面、高度自动化程序对 NLCD 2021 业务制图的稳健性（最新精度评估出版物见 [doi:10.1080/15481603](https://doi.org/10.1080/15481603.2023.2181143)）。关于 NLCD 2021 土地覆盖产品的问题可咨询 USGS EROS（Sioux Falls, SD）的 NLCD 2021 土地覆盖制图团队，电话 (605) 594-6151 或 mrlc@usgs.gov。更多细节见所含空间元数据。

请参阅国家土地覆盖数据库（NLCD）[2019 NLCD 发布](https://doi.org/10.5066/P9KZCM54)，该 2019 发布与 2021 发布一起用于跨年份比较。另请参阅更大的 NLCD 社区页面，了解所有 NLCD 相关事宜：国家土地覆盖数据库（NLCD）[NLCD 社区页面](https://www.sciencebase.gov/catalog/item/6345b637d34e342aee0863aa)。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：2021 年；分辨率：30 米。
- 时间范围：2021-01-01 至 2022-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| landcover | 所有影像都包括 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description) 中描述的土地覆盖分类方案。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| impervious | 像元被建成不透水面覆盖的百分比。 | 30 |  |
| impervious_descriptor | 定义不透水层哪些像元是道路，并为非道路的不透水像元提供最佳拟合描述。 | 30 |  |
| science_products_land_cover_change_count | 这些产品既作为生成基础 NLCD 产品的中间步骤开发，也作为可独立提供额外洞见的增值产品开发。此产品使用已发布的 NLCD 2021 产品套件中的 9 期 NLCD 土地覆盖（2001、2003、2006、2008、2011、2013、2016、2019 与 2021）导出。计算任意两个连续时期之间的任何变化，并记录每个像元的总变化频次/时间。此产品显示 2001–2021 时段内任何记录变化的整数计数总计。此产品旨在与变化指数与单个土地覆盖日期一起使用，为用户提供更深入的视角，了解景观上同一位置发生多次变化事件之处。所有影像都包括遵循土地覆盖系统的科学产品分类方案，见 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description)。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| science_products_land_cover_change_first_disturbance_date | 这些产品既作为生成基础 NLCD 产品的中间步骤开发，也作为可独立提供额外洞见的增值产品开发。此产品使用 NLCD 土地覆盖的九个发布日期（2001、2003、2006、2008、2011、2013、2016、2019、2021）导出。此产品显示这 9 个土地覆盖日期中首次土地覆盖变化事件的日期。所有影像都包括遵循土地覆盖系统的科学产品分类方案，见 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description)。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| science_products_land_cover_change_index | 这些产品既作为生成基础 NLCD 产品的中间步骤开发，也作为可独立提供额外洞见的增值产品开发。NLCD 土地覆盖变化指数合并所有年份土地覆盖变化的信息，提供一种简单、全面的方式，在单个图层中可视化全部 9 个日期土地覆盖的变化。变化指数旨在帮助 NLCD 用户用单个产品理解复杂的土地覆盖变化。NLCD 2021 尚不包含阿拉斯加、夏威夷与波多黎各的更新产品。所有影像都包括遵循土地覆盖系统的科学产品分类方案，见 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description)。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| science_products_land_cover_science_product | 这些产品既作为生成基础 NLCD 产品的中间步骤开发，也作为可独立提供额外洞见的增值产品开发。为更好地开发 NLCD 2021 土地覆盖，光谱稳定的草与灌木区域与由森林采伐、燃烧、再生长与其他扰动表示的光谱变化的灌木与草区域分开。本质上，这种分离通常将灌木与草的顶极区域与正在过渡回森林的灌木与草区域区分开。此差异以两个额外的土地覆盖类别表示，称为灌木-森林与草本-森林，表示当前预计将过渡回森林的灌木与草区域。相反，灌木/灌丛与草地/草本的灌木与草类别可能不会过渡为森林。但请注意，这些类别勾绘没有做广泛的生态分析，它们主要是基于光谱的分离，用于勾绘大类的草与灌木。所有影像都包括遵循土地覆盖系统的科学产品分类方案，见 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description)。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |
| science_products_forest_disturbance_date | 这些产品既作为生成基础 NLCD 产品的中间步骤开发，也作为可独立提供额外洞见的增值产品开发。此产品显示每年 1986–2021 年间最近的森林扰动日期。此产品合并 NLCD 2021 变化检测、土地覆盖分类与 LANDFIRE 植被变化跟踪器（VCT）1984–2010 扰动产品的信息。对 NLCD 2021，此产品用于评估森林区域发生扰动之处。此产品最初仅打算用于森林区域，但对其他土地覆盖类别也可能有用。例如，通常每年被耕作扰动的农业区域被表示为在 1986 年之前受扰动。此「86 年之前」扰动判定在某些情况下被用作森林与非森林区域之间的勾绘。其他非森林类别若在 1986–2021 期间某时点曾是森林，也可能带有扰动指示。所有影像都包括遵循土地覆盖系统的科学产品分类方案，见 [Product Legend](https://www.mrlc.gov/data/legends/national-land-cover-database-class-legend-and-description)。图例也可作为元数据在每景影像上获得。产品图例中的类别如下。 | 30 |  |

## 能拿来做什么

- 做美国土地覆盖变化分析。
- 为城市规划与生态评估提供土地覆盖数据。
- 分析不透水面与树冠覆盖变化。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USGS/NLCD_RELEASES/2021_REL/NLCD');
```

- 数据集编号（Earth Engine ID）：`USGS/NLCD_RELEASES/2021_REL/NLCD`
- 提供方：USGS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_NLCD_RELEASES_2021_REL_NLCD

## 许可与引用

- 许可：CC0-1.0
- 关键词：blm, landcover, landuse-landcover, mrlc, nlcd, usgs
- 数据引用：Dewitz, J., 2023, National Land Cover Database (NLCD) 2021 Products:
U.S. Geological Survey data release, [doi:10.5066/P9JZ7AO3](https://doi.org/10.5066/P9JZ7AO3)

- DOI：10.5066/P9JZ7AO3

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：impervious = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -130.24° 至 -63.66°，纬度 21.75° 至 50°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2021-01-01 至 2022-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：landcover（波段 landcover，拉伸 0 – 95，调色板 16 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information is federally created data and therefore reside in the public domain and may be used, transferred, or reproduced without copyright restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/centers/eros/data-citation) is available. This work was authored as part of the Contributor's official duties as an Employee of the United States Government and is therefore a work of the United States Government. In accordance with 17 U.S.C. 105, no copyright protection is available for such works under U.S. Law. This is an Open Access article that has been identified as being free of known restrictions under copyright law, including all related and neighboring rights (https://creativecommons.org/publicdomain/mark/1.0/). You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1.0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USGS（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_NLCD_RELEASES_2021_REL_NLCD.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Land Cover of North America at 30 meters, 2020](/pages/b25aaa54/)
- [NLCD 2019: USGS National Land Cover Database, 2019 release](/pages/c162d55c/)
- [RCMAP Rangeland Component Timeseries (1985-2023), v06](/pages/6303ae17/)
- [RCMAP Rangeland Trends Year for Component Timeseries  (1985-2023), v06](/pages/dba91d12/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
