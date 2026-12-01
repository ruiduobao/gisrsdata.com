---
title: "全球年度红树林分数冠层覆盖（1984–2023）"
date: 2026-11-03 12:00:00
permalink: /pages/1d338cf7/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "annual"
  - "coastal"
  - "forest-biomass"
  - "global"
  - "landsat-derived"
  - "mangrove"
  - "vegetation-indices"
  - "wetland"
---

# 全球年度红树林分数冠层覆盖（1984–2023）

<!-- imgpipe:hero -->
![全球年度红树林分数冠层覆盖（1984–2023） 示例图](/img/datasets/1d338cf7.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/mangrovedatahub2/assets/CGMD-AFCC30），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Global Annual Mangrove Fractional Canopy Cover (1984-2023)

## 这是什么数据

此数据集提供 1984 至 2023 年全球年度红树林分数冠层覆盖（FCC），空间分辨率 30 米，支持红树林长期动态的大规模分析，包括冠层退化与恢复、蓝碳评估与海岸生态系统监测。FCC 量化每个 Landsat 像元被红树林冠层占据的比例，以 0% 至 100% 的百分比表示。

数据集在 Google Earth Engine 平台内使用时间序列 Landsat 影像生成。年度 Landsat 合成在严格的云、云影与低质量观测滤波后生产。FCC 随后使用线性光谱解混方法估计，并在空间上约束到每年的全球红树林范围。

FCC 估计对照不同地区的高分辨率 Planet 影像评估，均方根误差（RMSE）在 9% 至 22% 之间。

用户应注意，FCC 值源自年度中值 Landsat 合成。因此，日历年晚期发生的冠层变化可能在下一年的合成中捕捉，这可能在检测的 FCC 变化时序上引入一年滞后。为快速可视化与探索性分析，鼓励用户访问 [CGMD Earth Engine 应用](https://zhenzhang.users.earthengine.app/view/globalmangrovedynamic)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：1984 年至 2023 年（逐年）；分辨率：30 米。
- 时间范围：1984-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| FCC | 红树林分数冠层覆盖，以 0 至 100 的整数百分比覆盖存储 | 30 |  |

## 能拿来做什么

- 做全球红树林动态分析。
- 为蓝碳评估与海岸监测提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/mangrovedatahub2/assets/CGMD-AFCC30');
```

- 数据集编号（Earth Engine ID）：`projects/mangrovedatahub2/assets/CGMD-AFCC30`
- 提供方：The Mangrove Lab、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_mangrovedatahub2_assets_CGMD-AFCC30

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：annual, coastal, forest-biomass, global, landsat-derived, mangrove, vegetation-indices, wetland
- 数据引用：Zhang, Z., Murray, N., Song, X., ... & Friess, D. (2026) Continuous Global Mangrove Dynamics: Annual mangrove fractional canopy cover, 1984-2023 [Data set]. Zenodo. https://doi.org/10.5281/zenodo.18496588



> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Global Annual Mangrove Extent (1984-2023)](/pages/d9b25120/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
