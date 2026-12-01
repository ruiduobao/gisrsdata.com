---
title: "GPW 年度牲畜存栏量（FAOSTAT 校准）v1"
date: 2026-11-03 12:00:00
permalink: /pages/8143047b/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "global"
  - "gpw"
  - "land"
  - "landuse"
  - "pasture"
  - "rangeland"
---

# GPW 年度牲畜存栏量（FAOSTAT 校准）v1

<!-- imgpipe:hero -->
![GPW 年度牲畜存栏量（FAOSTAT 校准）v1 示例图](/img/datasets/8143047b.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/global-pasture-watch/assets/gld-1km/v1/livestock-headcount-faostat_m），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GPW Annual livestock headcount FAOSTAT-adjusted v1

## 这是什么数据

此数据集提供 2000 至 2022 年全球牲畜存栏量，空间分辨率 1 公里。由陆地与碳实验室全球牧场观察倡议生产，当前数据集提供经 FAOSTAT 国家统计校准的全球存栏量预测。数据集基于已知最大的次国家级牲畜普查数据汇编（[协调自 147 个国家 55,336 个行政单元](https://doi.org/10.5281/zenodo.17665040)），通过机器学习（随机森林）建模，使用 128 个环境、社会经济与人为空间图层（包括地形高程、MODIS 数据、干旱指数、可达性指标、宗教人口分布等）。建模区域限于 [牲畜生产潜在土地年度图层](https://doi.org/10.5281/zenodo.14933679)，该图层源自 2000 至 2022 年基于 Landsat 的农田与草地范围。

数据集旨在支持环境与农业应用（细化 GHG 排放估计、建模养分循环、估计土壤碳封存速率、为国家牲畜政策提供信息等）。最终预测使用逐国线性缩放方法校准，使国家汇总总量与 FAOSTAT 提供的统计相符。此校准将国家总量约束到 FAOSTAT，但不验证牲畜在国内的放置位置；次国家级分配是建模的，应如此看待。对需要高精度的次国家级应用，鼓励用户应用国家机构的局地校准因子，而不是完全依赖 FAOSTAT 校准估计。

95% 概率预测区间值的估计（均值预测周围的下限与上限；第 2.5 与第 97.5 百分位）以及原始密度与存栏量预测在 Zenodo 提供：

数据集也在 [OpenLandMap STAC](https://browser.stac.opengeohub.org/cat/landmetric) 提供。

**局限：**

**1 公里建模分配，非观测的牲畜位置**：像元表示粗次国家级普查计数在 [牲畜生产潜在土地年度图层](https://doi.org/10.5281/zenodo.14933679) 上的统计再分配；它们不标记观测到的畜群或农场。模型精度在留出的普查多边形上用多边形均值协变量评估。由于平均普查单元约 2,900 km²（SD 约 21,500），这些指标描述行政单元级别的一致性，不表征 1 公里细节的精度。应将细尺度格局视为合理的分解，而非独立验证的 1 公里估计。

**FAOSTAT 一致性不是局地精度**：逐国重缩放按构造保证国家总量与 FAOSTAT 相符；它不约束或验证动物在国内的放置位置。因此国家总量可以正确，而次国家级分配仍不确定。

**国家边界处的不连续**：由于存栏量按每国分别重缩放到 FAOSTAT 国家总量，国际边界两侧可能出现突变——例如蒙古与其邻国之间，报告的国家总量差异很大。这些是校准的伪影，不是真实密度梯度。

**不规则与不完整的普查数据**：牲畜普查数据常不规则、不完整，并可能因牲畜跨普查边界流动或农场所有权变化导致的重复计数而被高估。此外，空间可用性差异很大；许多发展中国家只提供粗行政尺度（州/县级）的数据，可能导致未记录牲畜的系统性低估。

**输入尺度不匹配与不现实的密度**：牲畜密度通过将行政存栏量估计与 [牲畜生产潜在土地年度图层](https://doi.org/10.5281/zenodo.14933679) 结合导出。在以无土地牲畜系统或饲养场为主的区域，高牲畜数量可能与所制图的潜在土地不匹配，导致不现实的高密度值（局地超过 2,500 头牛/km²）。

**跨牲畜物种的均匀分配**：表示 [牲畜生产潜在土地](https://doi.org/10.5281/zenodo.14933679) 的中间图层作为所有建模牲畜物种的输入被均匀应用。当前模型未考虑不同牲畜管理系统（奶牛 vs. 母牛-犊牛 vs. 育肥系统）的复杂性或物种特异行为差异，如山羊主要作为食叶动物。

**高密度区域的低估与不可靠的预测区间**：所选机器学习模型难以预测牲畜密度很高的区域，可能低估强烈的牲畜热点。预测区间远窄于其名义 95% 水平所暗示的，低估了真实不确定性。尽管标为 95% 区间，预测区间覆盖概率（PICP）被发现仅 30-45%，意味着留出的普查多边形观测只有约 30-45% 的时间落在预测区间内。这些区间不应在未经独立再校准的情况下用作风险阈值、超标概率或下游误差传播的概率界。

**时间覆盖与验证动态**：图层逐年跨越 2000–2022 年，但没有时间留出验证。大部分年际信号源自 FAOSTAT 国家总量与逐年变化的土地覆盖输入，而逐像元密度模型实质上依赖静态与长期协变量；一些社会经济输入保持恒定并向前结转（如 HDI 至 2015 年、夜间灯光至约 2020 年）。应谨慎解读短期（逐年）变化。

**断裂古德同态投影注意事项**：为确保精确空间对齐并最小化变形，所有建模在等面积坐标系中进行，具体为断裂古德同态投影（用于 [Zenodo](https://doi.org/10.5281/zenodo.20396303) 中的所有图层）。在 GEE 摄入前，数据集转换为 EPSG:4326 坐标系。由于原始存栏量数据表示每 1 km² 的绝对值，使用了空间再分配方法校正投影引起的变形（见 [Github](https://github.com/wri/global-pasture-watch/blob/main/gld-1km/workflow/08-reprojection_to_wgs84.py)）。此校准保持国家总值与 FAOSTAT 统计一致，尽管可能略微移动存栏量在国界内的局地分配。

**更多信息见 [Parente 等，2026](https://dx.doi.org/10.7717/peerj.21494)、[Zenodo](https://doi.org/10.5281/zenodo.20396303) 与 [Global Pasture Watch GitHub 站点](https://github.com/wri/global-pasture-watch)**

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2022 年（逐年）；分辨率：1,000 米。
- 时间范围：2000-01-01 至 2022-12-31

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| cattle | 考虑每 km² 可用牲畜生产土地的牛存栏量 | 1000 |  |
| buffalo | 考虑每 km² 可用牲畜生产土地的水牛存栏量 | 1000 |  |
| horse | 考虑每 km² 可用牲畜生产土地的马存栏量 | 1000 |  |
| goat | 考虑每 km² 可用牲畜生产土地的山羊存栏量 | 1000 |  |
| sheep | 考虑每 km² 可用牲畜生产土地的绵羊存栏量 | 1000 |  |

## 能拿来做什么

- 做全球牲畜分布制图。
- 细化农业 GHG 排放估计。
- 为牲畜政策与养分循环建模提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/global-pasture-watch/assets/gld-1km/v1/livestock-headcount-faostat_m');
```

- 数据集编号（Earth Engine ID）：`projects/global-pasture-watch/assets/gld-1km/v1/livestock-headcount-faostat_m`
- 提供方：Land and Carbon Lab Global Pasture Watch、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_global-pasture-watch_assets_gld-1km_v1_livestock-headcount-faostat_m
- [Annual cattle densities](https://doi.org/10.5281/zenodo.17486471)
- [Annual goat densities](https://doi.org/10.5281/zenodo.17490112)
- [Annual sheep densities](https://doi.org/10.5281/zenodo.17490692)
- [Annual horse densities](https://doi.org/10.5281/zenodo.17490457)
- [Annual buffalo densities](https://doi.org/10.5281/zenodo.17485929)

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：agriculture, global, gpw, land, landuse, pasture, rangeland
- 数据引用：Parente, L., Ehrmann, S., Hengl, T., Fritz, S., Bonannella, C., et al. (2026). Global Pasture Watch - Annual livestock headcount layers for livestock, goats, sheep, horses, and buffaloes at 1-km 2000–2022 (FAOSTAT-adjusted) (Version v1) [Data set]. Zenodo. [doi:https://doi.org/10.5281/zenodo.20396303](https://doi.org/10.5281/zenodo.20396303)

- DOI：10.5281/zenodo.20396303

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [GPW 耕作草地年度概率 v1](/pages/56d5400c/)
- [GPW Annual Dominant Class of Grasslands v1](/pages/2d5999d1/)
- [GPW Annual Probabilities of Natural/Semi-natural Grasslands v1](/pages/a9fff33d/)
- [GPW Annual short vegetation height v1](/pages/8806b69b/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
