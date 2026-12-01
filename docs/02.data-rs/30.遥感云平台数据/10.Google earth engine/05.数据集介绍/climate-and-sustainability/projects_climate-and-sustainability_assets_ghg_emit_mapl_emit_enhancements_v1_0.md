---
title: "MAPL-EMIT：模拟甲烷增强与羽流概率"
date: 2026-11-03 12:00:00
permalink: /pages/f2e17038/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "atmosphere"
  - "emit"
  - "ghg"
  - "methane"
---

# MAPL-EMIT：模拟甲烷增强与羽流概率

<!-- imgpipe:hero -->
![MAPL-EMIT：模拟甲烷增强与羽流概率 示例图](/img/datasets/f2e17038.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MAPL-EMIT: Modeled Methane Enhancement and Plume Probability

## 这是什么数据

甲烷分析与羽流定位 EMIT（MAPL-EMIT）增强数据集提供高分辨率（60 米）甲烷（CH₄）增强图与羽流概率，源自地球表面矿物尘埃源调查（EMIT）仪器捕获的辐射数据，作为研究论文的一部分生成与发布：「出版物待更新，预印本：[https://arxiv.org/abs/2604.10094](https://arxiv.org/abs/2604.10094)」

甲烷点源排放是近期气候强迫的主要驱动。传统的星基识别方法往往依赖人工分析员审查或可能遗漏较小羽流的匹配滤波技术。MAPL-EMIT 使用深度学习视觉变换器框架解决此问题，同时分析完整的辐射光谱与邻近像元的空间上下文。在数百万合成羽流与真实世界基准上验证，该模型实现了显著更低的检测限，比人工分析员捕获更弱的羽流与更可信的排放。

此数据集提供模型生成的景级甲烷增强（ppm-m）以及每个像元的羽流概率得分。你也可以通过 [MAPL-EMIT EE 应用](https://nature-trace.projects.earthengine.app/view/mapl-emit) 交互探索与可视化增强数据。若你对羽流级数据感兴趣，请见 [MAPL-EMIT 羽流](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_plumes_v1_0)。

数据按像元提供：

* **增强：** 估计的柱积分甲烷增强（ppm-m）。* **羽流概率：** 一个得分（0 到 1），表示模型对该像元包含甲烷羽流的置信度。

**示例用途：**

* **基于增强的通量反演：** 使用景级增强与风及其他相关来源配对，生产通量反演估计。* **算法开发与交叉验证：** 利用原始像元级增强与概率开发定制羽流识别算法，或与其他反演技术比较。* **详细形态研究：** 分析羽流的连续扩散与蔓延，不依赖预计算的离散边界多边形。

**局限：**

* **增强噪声：** 增强可能有噪声，特别是查看非常低的增强时，可能被模型完全遗漏或错误估计。我们观察到 MAPL-EMIT 增强的 SNR（信噪比）远高于匹配滤波或其他方法，但噪声仍然存在，应相应处理。* **仪器覆盖：** 数据覆盖受 EMIT 的轨道采样与视场约束；观测仅在仪器从国际空间站收集测量的地点与时间可用。* **环境因素：** 模型性能在厚云覆盖、阴影或低反照率（暗）表面等场景下降，这些会降低高光谱辐射信号的质量。

## 覆盖范围与时间

- 覆盖范围：空间：EMIT 覆盖区；时间：2022 年至 2026 年；分辨率：60 米。
- 时间范围：2022-08-10 至 2026-06-09

## 分辨率与规格

- 空间分辨率：约 60 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| methane_enhancement | 甲烷增强（ppm-m） | 60 |  |
| plume_probability | 羽流概率 | 60 |  |

## 能拿来做什么

- 做甲烷羽流检测与通量反演。
- 开发羽流识别算法与交叉验证。
- 分析羽流形态与扩散。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0');
```

- 数据集编号（Earth Engine ID）：`projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_enhancements_v1_0`
- 提供方：Google Research、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_enhancements_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：atmosphere, emit, ghg, methane
- 数据引用：Batchu, V. V., Conserva, M., Wilson, A., Michalak, A. M., Gulshan, V., Brodrick, P. G., Thorpe, A. K., & Arsdale, C. V. (2026). Global monitoring of methane point sources using deep learning on hyperspectral radiance measurements from EMIT. arXiv preprint arXiv:2604.10094.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MAPL-EMIT: Modeled Methane Plumes](/pages/d9121f09/)
- [AERDB_D3_VIIRS_NOAA20.002：VIIRS/NOAA-20 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/fa53b9c1/)
- [AERDB_D3_VIIRS_SNPP.002：VIIRS/SNPP 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/64c851e2/)
- [ERA5 逐小时数据 — ECMWF 气候再分析](/pages/2de85afd/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
