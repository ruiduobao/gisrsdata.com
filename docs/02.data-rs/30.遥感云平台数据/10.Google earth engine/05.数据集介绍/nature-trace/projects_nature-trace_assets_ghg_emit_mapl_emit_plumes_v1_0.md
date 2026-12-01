---
title: "MAPL-EMIT：建模甲烷羽流 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/cd8ebe07/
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

# MAPL-EMIT：建模甲烷羽流 [已弃用]

<!-- imgpipe:hero -->
![MAPL-EMIT：建模甲烷羽流 [已弃用] 示例图](/img/datasets/cd8ebe07.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/ghg/emit/mapl_emit_plumes_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MAPL-EMIT: Modeled Methane Plumes [deprecated]

## 这是什么数据

甲烷分析与羽流定位 EMIT（MAPL-EMIT）数据集提供高分辨率（60 米）甲烷（CH₄）羽流复合体图与羽流源位置，源自地球表面矿物尘源调查（EMIT）仪器捕获的辐射数据。

甲烷点源排放是近期气候强迫的主要驱动。传统的星基识别方法常依赖人工分析员审查或匹配滤波技术，可能漏掉较小排放且表征与描绘费力。MAPL-EMIT 使用深度学习视觉变换器框架解决此问题，同时分析完整辐射光谱与邻近像元的空间上下文。在数百万合成羽流与真实基准上验证，该模型在全颗粒辐射上提供自动羽流检测，估计逐羽流的空间范围、柱综合增强（相对背景的 ppm-m 增加）与源位置。

此数据集提供甲烷羽流复合体的模型预测产出。对每个识别的羽流，数据集提供相应的甲烷增强、描绘羽流形状的实例掩膜以及最可能的源位置。你也可以通过 [MAPL-EMIT EE 应用](https://nature-trace.projects.earthengine.app/view/mapl-emit) 交互探索与可视化羽流。若你对颗粒级增强与羽流概率感兴趣，请见 [MAPL-EMIT 增强](https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_ghg_emit_mapl_emit_enhancements_v1_0)

每个羽流有一个「confidence」属性，包含以下置信分数之一：

* **高置信：** 在不同时间跨多个 EMIT 观测检测到三次或以上的羽流。对这些羽流随机子集的人工审查得出约 3-5% 的假阳性率。此低错误率与现有人类标注数据集相当，使高置信羽流适合直接下游使用。* **中置信：** 跨多个 EMIT 观测没有时间匹配的羽流。人工审查表明此类别约 50-55% 的假阳性率。由于假阳性的可能性高，用户应在下游分析前小心并应用二次滤波。推荐的滤波策略包括将羽流与已知基础设施匹配、分析光谱特征、应用 d_norm 或 d_cor 光谱分数，以及与局地风向交叉参考。

**示例用途：**

* **自动羽流描绘与源定位：** 识别甲烷羽流的空间足迹并将其归因于特定基础设施要素（如井、垃圾填埋场、压缩站），即使在羽流重叠中。* **全球甲烷追踪：** 扫描完整的 EMIT 数据目录，自动构建全球甲烷点源的综合数据库。* **影响量化：** 结合实例掩膜与增强值，估计先前未检测或未捕获来源的泄漏严重程度。

**局限：**

* **假阳性：** 自动检测内在地带有假阳性风险。使用中置信羽流时，关键是将检测视为候选，并对照物理基础设施的已知位置滤波、采用时间聚合确认持续源，或其他验证方法。* **假阴性：** 模型可能漏掉一些羽流，特别是增强低或空间范围小的羽流。专家标注的 NASA EMIT L2B 羽流约 16% 被模型漏掉。* **增强与排放率：** 报告的像元值表示大气柱增强（ppm-m），不是排放率（kg/hr）。估计排放通量需要使用 IME 等方法配合外部风场，并引入附加不确定性。* **仪器覆盖：** 数据覆盖受 EMIT 轨道采样与视场的约束；观测只在仪器从国际空间站收集测量的位置与时间可用。* **环境因素：** 模型表现在厚云覆盖、阴影或低反照率（暗）表面情形下下降，这些降低了高光谱辐射信号的质量。

## 覆盖范围与时间

- 覆盖范围：空间：全球（EMIT 覆盖）；时间：2022 年 8 月至 2026 年 6 月；分辨率：60 米。
- 时间范围：2022-08-10 至 2026-06-09

## 分辨率与规格

- 空间分辨率：约 60 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| methane_enhancement | 甲烷增强 | 60 |  |
| plume_probability | 羽流概率 | 60 |  |
| origin_probability | 源概率 | 60 |  |

## 能拿来做什么

- 做甲烷羽流检测与定位。
- 为点源排放量化提供增强数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/nature-trace/assets/ghg/emit/mapl_emit_plumes_v1_0');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/ghg/emit/mapl_emit_plumes_v1_0`
- 提供方：Google Research、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_ghg_emit_mapl_emit_plumes_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：atmosphere, emit, ghg, methane
- 数据引用：Batchu, V. V., Conserva, M., Wilson, A., Michalak, A. M., Gulshan, V., Brodrick, P. G., Thorpe, A. K., & Arsdale, C. V. (2026). Global monitoring of methane point sources using deep learning on hyperspectral radiance measurements from EMIT. arXiv preprint arXiv:2604.10094.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MAPL-EMIT: Modeled Methane Enhancement and Plume Probability [deprecated]](/pages/9d56755f/)
- [AERDB_D3_VIIRS_NOAA20.002：VIIRS/NOAA-20 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/fa53b9c1/)
- [AERDB_D3_VIIRS_SNPP.002：VIIRS/SNPP 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/64c851e2/)
- [ERA5 逐小时数据 — ECMWF 气候再分析](/pages/2de85afd/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
