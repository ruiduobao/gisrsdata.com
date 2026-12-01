---
title: "Landsat 净初级生产力（美国本土）"
date: 2026-11-03 12:00:00
permalink: /pages/4d909514/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "conus"
  - "gridmet-derived"
  - "landsat"
  - "mod17"
  - "nlcd-derived"
  - "npp"
  - "photosynthesis"
  - "plant-productivity"
  - "production"
  - "productivity"
  - "yearly"
---

# Landsat 净初级生产力（美国本土）

<!-- imgpipe:hero -->
![Landsat 净初级生产力（美国本土） 示例图](/img/datasets/4d909514.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UMT/NTSG/v2/LANDSAT/NPP），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Landsat Net Primary Production CONUS

## 这是什么数据

Landsat 净初级生产力（NPP）美国本土数据集使用 Landsat 地表反射率估算美国本土的 NPP。NPP 是植物在生态系统中捕获的碳量扣除呼吸损失后的部分。NPP 使用 MOD17 算法（见 [MOD17 用户指南](https://www.ntsg.umt.edu/files/modis/MOD17UsersGuide2015_v3.pdf)），结合 Landsat 地表反射率、gridMET 与国家土地覆盖数据库计算。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土；时间：1986 年至 2020 年（逐年）；分辨率：30 米。
- 时间范围：1986-01-01 至 2020-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| annualNPP | 年度净初级生产力 | 30 |  |
| QC | 经填补的 Landsat 16 天合成的百分比。缺口由数据缺失、高云污染与/或错误像元引起。值 255 表示因填补方法失败导致数据不完整。 | 30 |  |

## 能拿来做什么

- 做区域碳循环与生态系统生产力分析。
- 评估干旱对植被生产力的影响。
- 为农业估产提供长时序生产力数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('UMT/NTSG/v2/LANDSAT/NPP');
```

- 数据集编号（Earth Engine ID）：`UMT/NTSG/v2/LANDSAT/NPP`
- 提供方：University of Montana Numerical Terradynamic Simulation Group (NTSG)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UMT_NTSG_v2_LANDSAT_NPP

## 许可与引用

- 许可：proprietary
- 关键词：conus, gridmet-derived, landsat, mod17, nlcd-derived, npp, photosynthesis, plant-productivity, production, productivity, yearly
- 数据引用：Robinson, N.P., B.W. Allred, W.K. Smith, M.O. Jones, A. Moreno, T.A.
Erickson, D.E. Naugle, and S.W. Running. 2018. Terrestrial primary
production for the conterminous United States derived from Landsat 30 m and
MODIS 250 m. Remote Sensing in Ecology and Conservation.
[doi:10.1002/rse2.74](https://doi.org/10.1002/rse2.74)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：annualNPP = kg*C/m^2；QC = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -124.84° 至 -64.82°，纬度 24.42° 至 49.72°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1986-01-01 至 2020-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：NPP（波段 annualNPP，拉伸 0 – 20000，调色板 bbe029, 0a9501, 074b03）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：This work is in the public domain and is free of known copyright restrictions. Users should properly cite the source used in the creation of any reports and publications resulting from the use of this dataset and note the date when the data was acquired.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 0.2.0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：University of Montana Numerical Terradynamic Simulation Group (NTSG)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UMT/UMT_NTSG_v2_LANDSAT_NPP.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Landsat Gross Primary Production CONUS](/pages/e57156b4/)
- [MODIS Gross Primary Production CONUS](/pages/8307084a/)
- [MODIS Net Primary Production CONUS](/pages/36a82d51/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
