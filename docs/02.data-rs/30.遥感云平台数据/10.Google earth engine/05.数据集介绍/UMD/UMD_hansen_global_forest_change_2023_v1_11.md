---
title: "Hansen 全球森林变化 v1.11（2000–2023） [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/273af994/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "forest"
  - "forest-biomass"
  - "geophysical"
  - "hansen"
  - "landsat-derived"
  - "umd"
---

# Hansen 全球森林变化 v1.11（2000–2023） [已弃用]

<!-- imgpipe:hero -->
![Hansen 全球森林变化 v1.11（2000–2023） [已弃用] 示例图](/img/datasets/273af994.jpg)

*示例图来源：Google Earth Engine 官方数据目录（UMD/hansen/global_forest_change_2023_v1_11），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Hansen Global Forest Change v1.11 (2000-2023) [deprecated]

## 这是什么数据

对 Landsat 影像做时间序列分析、刻画全球森林范围与变化的结果。

「first」与「last」波段是对应红、近红外、短波红外 1 与短波红外 2 的 Landsat 光谱波段在首个与末个可用年份的参考多光谱影像。参考合成影像表示这些波段各自经质量评估的生长季观测集合的中位数观测。

请参阅此 Version 1.11 更新的[用户说明](https://storage.googleapis.com/earthenginepartners-hansen/GFC-2023-v1.11/download.html)，以及相关期刊文章：Hansen, Potapov, Moore, Hancher 等 "High-resolution global maps of 21st-century forest cover change." Science 342.6160 (2013): 850-853。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2023 年；分辨率：30.92 米。
- 时间范围：2000-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 30.92 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| treecover2000 | 2000 年树冠覆盖，定义为所有高度超过 5 米植被的冠层郁闭度。 | 30.92 |  |
| loss | 研究期内的森林损失，定义为林分替代型干扰（从森林状态变为非森林状态）。 | 30.92 |  |
| gain | 2000–2012 年期间的森林增加，定义为损失的逆过程（在研究期内完全发生的非森林到森林的变化）。注意：此波段在后续版本中未再更新。 | 30.92 |  |
| first_b30 | Landsat 红波段无云影像合成（对应 Landsat 5/7 波段 3 与 Landsat 8/9 波段 4）。首个可用年份（通常为 2000 年）的参考多光谱影像。 | 30.92 | 0.63-0.69&micro;m |
| first_b40 | Landsat 近红外无云影像合成（对应 Landsat 5/7 波段 4 与 Landsat 8/9 波段 5）。首个可用年份（通常为 2000 年）的参考多光谱影像。 | 30.92 | 0.77-0.90&micro;m |
| first_b50 | Landsat 短波红外 1无云影像合成（对应 Landsat 5/7 波段 5 与 Landsat 8/9 波段 6）。首个可用年份（通常为 2000 年）的参考多光谱影像。 | 30.92 | 1.55-1.75&micro;m |
| first_b70 | Landsat 短波红外 2无云影像合成（对应 Landsat 5/7 波段 7 与 Landsat 8/9 波段 7）。首个可用年份（通常为 2000 年）的参考多光谱影像。 | 30.92 | 2.09-2.35&micro;m |
| last_b30 | Landsat 红波段无云影像合成（对应 Landsat 5/7 波段 3 与 Landsat 8/9 波段 4）。末个可用年份（通常为研究期最后一年）的参考多光谱影像。 | 30.92 | 0.63-0.69&micro;m |
| last_b40 | Landsat 近红外无云影像合成（对应 Landsat 5/7 波段 4 与 Landsat 8/9 波段 5）。末个可用年份（通常为研究期最后一年）的参考多光谱影像。 | 30.92 | 0.77-0.90&micro;m |
| last_b50 | Landsat 短波红外 1无云影像合成（对应 Landsat 5/7 波段 5 与 Landsat 8/9 波段 6）。末个可用年份（通常为研究期最后一年）的参考多光谱影像。 | 30.92 | 1.55-1.75&micro;m |
| last_b70 | Landsat 短波红外 2无云影像合成（对应 Landsat 5/7 波段 7 与 Landsat 8/9 波段 7）。末个可用年份（通常为研究期最后一年）的参考多光谱影像。 | 30.92 | 2.09-2.35&micro;m |
| datamask | 三个值，分别表示无数据区域、已制图陆地表面与永久水体。 | 30.92 |  |
| lossyear | 总森林覆盖损失事件年份。研究期内的森林损失，定义为林分替代型干扰，即从森林状态变为非森林状态。编码为 0（无损失），或 1–23 范围内的值，分别表示主要在 2001–2023 年探测到的损失。 | 30.92 |  |

## 能拿来做什么

- 做全球森林砍伐监测与年度损失统计。
- 评估森林碳储量变化与 REDD+ 活动。
- 为土地利用变化研究提供 2000 年基准树冠覆盖。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('UMD/hansen/global_forest_change_2023_v1_11');
```

- 数据集编号（Earth Engine ID）：`UMD/hansen/global_forest_change_2023_v1_11`
- 提供方：Hansen/UMD/Google/USGS/NASA、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/UMD_hansen_global_forest_change_2023_v1_11

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：forest, forest-biomass, geophysical, hansen, landsat-derived, umd
- 数据引用：Hansen, M. C., P. V. Potapov, R. Moore, M. Hancher, S. A. Turubanova, A.
Tyukavina, D. Thau, S. V. Stehman, S. J. Goetz, T. R. Loveland, A.
Kommareddy, A. Egorov, L. Chini, C. O. Justice, and J. R. G. Townshend.
2013. "High-Resolution Global Maps of 21st-Century Forest Cover Change."
Science 342 (15 November): 850-53.
[10.1126/science.1244693](https://doi.org/10.1126/science.1244693)
Data available on-line at:
[https://glad.earthengine.app/view/global-forest-change](https://glad.earthengine.app/view/global-forest-change).

- DOI：10.1126/science.1244693

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：treecover2000 = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2000-01-01 至 2023-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：27.83 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 波段中心波长：first_b30 0.66 µm；first_b40 0.835 µm；first_b50 1.65 µm；first_b70 2.22 µm；last_b30 0.66 µm；last_b40 0.835 µm；last_b50 1.65 µm；last_b70 2.22 µm。〔来源：STAC summaries.eo:bands 的 center_wavelength〕
- 官方推荐可视化参数：Tree Canopy Cover（波段 treecover2000，拉伸 0 – 100，调色板 3d3d3d, 080a02, 080a02, 080a02, 106e12, 37a930, 03ff17）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = v1.11；latest-version: UMD_hansen_global_forest_change_2025_v1_13；predecessor-version: UMD_hansen_global_forest_change_2022_v1_10；successor-version: UMD_hansen_global_forest_change_2024_v1_12。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：Hansen/UMD/Google/USGS/NASA（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/UMD/UMD_hansen_global_forest_change_2023_v1_11.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Hansen Global Forest Change v1.13 (2000-2025)](/pages/443eace0/)
- [Hansen Global Forest Change v1.0 (2000-2012) [deprecated]](/pages/eb88f3b3/)
- [Hansen Global Forest Change v1.1 (2000-2013) [deprecated]](/pages/6b23004b/)
- [Hansen Global Forest Change v1.10 (2000-2022) [deprecated]](/pages/c8f806c6/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
