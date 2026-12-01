---
title: "WHRC 热带国家级碳储量数据集"
date: 2026-11-03 12:00:00
permalink: /pages/60b6e347/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "aboveground"
  - "biomass"
  - "carbon"
  - "forest-biomass"
  - "geophysical"
  - "pantropical"
  - "tropical"
  - "umd"
  - "whrc"
---

# WHRC 热带国家级碳储量数据集

<!-- imgpipe:hero -->
![WHRC 热带国家级碳储量数据集 示例图](/img/datasets/60b6e347.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WHRC/biomass/tropical），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WHRC Pantropical National Level Carbon Stock Dataset

## 这是什么数据

一幅 500 米的热带国家地上活木质生物量密度国家级图。此数据集由同地外业测量、LiDAR 观测与中分辨率成像光谱仪（MODIS）记录的影像组合组装。

## 覆盖范围与时间

- 覆盖范围：空间：热带国家；时间：2012 年；分辨率：500 米。
- 时间范围：2012-01-29 至 2012-01-29

## 分辨率与规格

- 空间分辨率：约 500 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Mg | 每公顷地上活木质生物量兆克 | 500 |  |

## 能拿来做什么

- 做热带地上生物量与碳储量评估。
- 为毁林排放估算提供碳密度。
- 做国家级碳制图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('WHRC/biomass/tropical');
```

- 数据集编号（Earth Engine ID）：`WHRC/biomass/tropical`
- 提供方：WHRC、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WHRC_biomass_tropical

## 许可与引用

- 许可：proprietary_non_commercial
- 关键词：aboveground, biomass, carbon, forest-biomass, geophysical, pantropical, tropical, umd, whrc
- 数据引用：A. Baccini, S J. Goetz, W.S. Walker, N. T. Laporte, M. Sun, D.
Sulla-Menashe, J. Hackler, P.S.A. Beck, R. Dubayah, M.A. Friedl, S. Samanta
and R. A. Houghton. Estimated carbon dioxide emissions from tropical
deforestation improved by carbon-density maps. 2012 Nature Climate Change,
[doi:10.1038/NCLIMATE1354](https://doi.org/10.1038/NCLIMATE1354)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：Mg = Mg/ha。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2012-01-29 至 2012-01-29。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：500 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Aboveground Live Woody Biomass（波段 Mg，拉伸 0 – 350，调色板 17 色）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：- The national level dataset is freely available for use for scientific, conservation, and educational purposes. - Users acknowledge that they themselves are responsible for determining whether the dataset is of sufficient quality and appropriateness for their objectives. - Users agree that they will make reasonable efforts to provide appropriate feedbacks and notification of any significant errors that they identify in the dataset.〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：WHRC（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WHRC/WHRC_biomass_tropical.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
