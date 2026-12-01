---
title: "GEM-15：近全球地表与地形高程模型（15 米）（实验性）"
date: 2026-11-03 12:00:00
permalink: /pages/2c266cb4/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "dem"
  - "elevation"
  - "elevation-topography"
  - "google"
  - "height"
  - "ml"
  - "topography"
---

# GEM-15：近全球地表与地形高程模型（15 米）（实验性）

<!-- imgpipe:hero -->
![GEM-15：近全球地表与地形高程模型（15 米）（实验性） 示例图](/img/datasets/2c266cb4.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/climate-and-sustainability/assets/gem-15_v1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：GEM-15: Near-Global Surface and Terrain Elevation Models (15m) (Experimental)

## 这是什么数据

Google 的 15 米近全球高程模型（GEM-15）是一个实验性（评审中）的近全球高程数据集，格网间距 15 米，源自亚米级光学立体卫星影像。该数据集由 2024 年前获取的光学立体影像构建（主要是 2022&ndash;2024 年 30 厘米 Pl&eacute;iades Neo 影像，辅以 WorldView-2/3/4、GeoEye-1、Pl&eacute;iades 1A/1B 与 1.5 米 SPOT 立体影像），将原生 0.5 米 DSM 重建与 1.0 米 DTM 预测聚合到 15 米分辨率。

除主要的 15 米数字地表模型（`dsm`）外，GEM-15 还包括像元内高程百分位（`dsm_percentile_5`、`dsm_percentile_50`、`dsm_percentile_95`）、子格网高程标准差（`dsm_std`），以及在聚合前用深度学习模型以 1.0 米分辨率预测的裸地数字地形模型（`dtm`）。

* 通过 [GEM-15 Earth Engine 应用](https://climate-and-sustainability.projects.earthengine.app/view/gem-15) 交互探索高程图层。* 访问 [Google Cloud Storage (GCS) COG](https://storage.googleapis.com/climate-and-sustainability/gem-15)（`gs://climate-and-sustainability/gem-15`）与 [STAC 目录](https://storage.googleapis.com/climate-and-sustainability/gem-15/stac/catalog.json)。* 在 [GitHub](https://github.com/google-research/google-research/tree/master/gem_15) 查找评估代码。

所有高程图层报告以 EGM96 大地水准面垂直基准（[EPSG:5773](https://epsg.io/5773)）为参考的正高（米），投影于当地 UTM 带，像元分辨率 15 米。

**可能用途：**

* **洪水与淹没建模：** 使用 15 米裸地 `dtm` 与 `dsm` 图层做流域、流量与淹没建模。* **冠层与建筑高度估算：** 将 `dsm_percentile_95`（或 `dsm`）与 `dtm` 结合估算地上建筑与森林冠层高度（`dsm - dtm`）与局部垂直变异（`dsm_std`）。注意超高（>约 50 米）建筑由于立体限制往往捕获不佳。* **地形分析：** 使用 15 米高程图层做卫星影像正射校正与坡度或坡向计算。

**局限：**

* **多时相影像：** 瓦片由三个传感器层级的多视角影像构建：63.2% 的已制图瓦片使用 2022&ndash;2024 年 30 厘米 Pl&eacute;iades Neo 影像，24.4% 使用其他亚米级传感器（WorldView-2/3/4、GeoEye-1、Pl&eacute;iades 1A/1B），12.4% 使用 1.5 米 SPOT 影像。时间过渡可能沿获取边界出现。* **覆盖排除：** 覆盖跨越南纬 60&deg; 至北纬 84&deg;，排除俄罗斯、中国、蒙古、格陵兰与南极洲。印度数据做了偏移（偏移在印度边界外数十公里内渐消），以符合印度地理空间法规。* **水掩膜与空洞：** 水体（加 9 米缓冲区）、雪/冰、盐盘与其他低纹理表面（约 1&ndash;3% 的像元），以及与 Copernicus GLO-30 相差超过 50 米的像元，被掩膜为无数据。* **茂密森林冠层：** 由于高程源自光学立体影像而非 LiDAR，地面从上方不可见的茂密森林中裸地 `dtm` 精度较低。* **绝对垂直精度：** 相对于机载激光雷达出现数米的区域平均偏移（论文验证区域为 −4.8 米至 +1.9 米）。绝对精度关键时，应对本地控制做去偏。

## 覆盖范围与时间

- 覆盖范围：空间：近全球（南纬 60° 至北纬 84°，部分国家除外）；时间：2025 年；分辨率：15 米。
- 时间范围：2025-01-01 至 2025-01-01

## 分辨率与规格

- 空间分辨率：约 15 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| dsm | 数字地表模型（15 米像元内 2.5 米双线性原生 DSM 的平均） | 15 |  |
| dsm_std | 15 米像元内 2.5 米双线性原生 DSM 的标准差 | 15 |  |
| dsm_percentile_5 | 15 米像元内 2.5 米双线性原生 DSM 的第 5 百分位 | 15 |  |
| dsm_percentile_50 | 15 米像元内 2.5 米双线性原生 DSM 的第 50 百分位（中位数） | 15 |  |
| dsm_percentile_95 | 15 米像元内 2.5 米双线性原生 DSM 的第 95 百分位 | 15 |  |
| dtm | 裸地数字地形模型（15 米像元内 2.5 米双线性原生 DTM 的平均） | 15 |  |

## 能拿来做什么

- 做洪水与淹没建模。
- 估算建筑与森林冠层高度。
- 做地形分析与正射校正。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/climate-and-sustainability/assets/gem-15_v1');
```

- 数据集编号（Earth Engine ID）：`projects/climate-and-sustainability/assets/gem-15_v1`
- 提供方：Google Research、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_gem-15_v1

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：dem, elevation, elevation-topography, google, height, ml, topography
- 数据引用：Batchu, V. V., et al. (2026). GEM-15: Global surface and terrain elevation
models (15 meters) from sub-meter optical stereo imagery.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [ArcticDEM 条带](/pages/c2e20357/)
- [ArcticDEM 镶嵌 V4.1](/pages/7ffa5c19/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
