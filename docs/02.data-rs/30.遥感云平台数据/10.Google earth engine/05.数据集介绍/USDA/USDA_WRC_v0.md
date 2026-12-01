---
title: "社区野火风险 v0"
date: 2026-11-03 12:00:00
permalink: /pages/aa411893/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "burn"
  - "fire"
  - "usda"
  - "wildfire"
---

# 社区野火风险 v0

<!-- imgpipe:hero -->
![社区野火风险 v0 示例图](/img/datasets/aa411893.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USDA/WRC/v0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Wildfire Risk to Communities v0

## 这是什么数据

本数据集描绘美国所有土地的野火风险组成部分，这些组成部分：1) 是全景观的（即在景观的每个像元都可测量）；2) 表示原位风险——即不利影响在景观上发生位置的风险。

由 USDA 林务局落基山研究站（原文作「Researc Station」，缺字）与 Pyrologix LLC 生成的全国年度燃烧概率与火灾强度野火危害数据集，构成社区野火风险数据的基础。LANDFIRE 2020（2.2.0 版）的植被与野外燃料数据被用作两个不同但相关的地理空间火灾模拟系统的输入。年度燃烧概率用 USFS 地理空间火灾模拟器（FSim）以相对粗的 270 米像元生产。燃烧概率栅格数据被上采样到 LANDFIRE 燃料与植被数据的原生 30 米分辨率，使数据达到对评估社区危害与风险更有用的更细分辨率。在此上采样过程中，提供方还将建模的燃烧概率值扩散到 LANDFIRE 燃料数据中表示为不可燃的建成区域。

燃烧概率栅格表示截至 2020 年底的景观条件。火灾强度特征以 30 米分辨率建模，过程是执行一整套 FlamMap 运行，跨越火灾季节内出现的全部天气相关特征范围，然后将这些运行按这些天气类型出现的可能性整合为多种结果。在火灾强度建模之前，LANDFIRE 2020 数据已更新以反映 2021 与 2022 年发生的燃料扰动。因此，火灾强度数据集表示截至 2022 年底的景观条件。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2020 年至 2022 年景观条件；分辨率：30 米。
- 时间范围：2020-12-31 至 2022-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| BP | 年度燃烧概率。 | 30 |  |
| CFL | 条件火焰长度；若发生火灾，沿最大蔓延方向燃烧的火灾的平均火焰长度。野火强度的平均度量。 | 30 |  |
| CRPS | 对潜在建筑的条件风险；若某地发生火灾且该地有住宅时，火灾对住宅的潜在后果。 | 30 |  |
| Exposure | 住房单元暴露于野火的程度度量。值 1 为「直接」暴露。0 到 1 之间的值表示「间接」暴露，值越高表示离直接暴露区域越近 | 30 |  |
| FLEP4 | 火焰长度超越概率——4 英尺；若发生火灾，像元火焰长度超过 4 英尺的条件概率；指示中到高野火强度的潜力。 | 30 |  |
| FLEP8 | 火焰长度超越概率——8 英尺（原文作「Farm Length」，系 Flame 之误）；若发生火灾，像元火焰长度超过 8 英尺的条件概率；指示高野火强度的潜力。 | 30 |  |
| RPS | 对潜在建筑的风险；若某地存在住宅时对房屋的相对风险。 | 30 |  |
| WHP | 野火危害潜势指数。 | 30 |  |

## 能拿来做什么

- 评估社区野火风险与暴露。
- 为防火规划与保险提供危害指数。
- 识别高风险住宅区做减灾优先级排序。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USDA/WRC/v0');
```

- 数据集编号（Earth Engine ID）：`USDA/WRC/v0`
- 提供方：USDA Forest Service Research Data Archive、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USDA_WRC_v0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：burn, fire, usda, wildfire
- 数据引用：Scott, Joe H.; Dillon, Gregory K.; Jaffe, Melissa R.; Vogler, Kevin C.;
Olszewski, Julia H.; Callahan, Michael N.; Karau, Eva C.; Lazarz,
Mitchell T.; Short, Karen C.; Riley, Karin L.; Finney, Mark A.; Grenfell,
Isaac C. 2024. Wildfire Risk to Communities: Spatial datasets of
landscape-wide wildfire risk components for the United States. 2nd Edition.
Fort Collins, CO: Forest Service Research Data Archive.
[doi:10.2737/RDS-2020-0016-2](https://doi.org/10.2737/RDS-2020-0016-2)


- DOI：10.2737/RDS-2020-0016-2

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：CFL = ft。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 18.854°，纬度 -67.933° 至 63.904°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2020-12-31 至 2022-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Annual burn probability（波段 BP，拉伸 0 – 0.14）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Forest Service Research Data Archive（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USDA/USDA_WRC_v0.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)
- [GOES-16 FDCC 系列 ABI 二级火/热点特征 CONUS](/pages/fdfe82fc/)
- [GOES-16 FDCF 系列 ABI 二级火/热点特征全圆盘](/pages/a85f942c/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
