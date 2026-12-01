---
title: "MAPL-EMIT：模拟甲烷羽流"
date: 2026-11-03 12:00:00
permalink: /pages/d9121f09/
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

# MAPL-EMIT：模拟甲烷羽流

<!-- imgpipe:hero -->
![MAPL-EMIT：模拟甲烷羽流 示例图](/img/datasets/d9121f09.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_plumes_v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MAPL-EMIT: Modeled Methane Plumes

## 这是什么数据

甲烷分析与羽流定位 EMIT（MAPL-EMIT）数据集提供高分辨率（60 米）甲烷（CH₄）羽流复合图与羽流源位置，源自地球表面矿物尘埃源调查（EMIT）仪器捕获的辐射数据。

甲烷点源排放是近期气候强迫的主要驱动。传统的星基识别方法往往依赖人工分析员审查或可能遗漏较小排放、且刻画与勾绘费力的匹配滤波技术。MAPL-EMIT 使用深度学习视觉变换器框架解决此问题，同时分析完整的辐射光谱与邻近像元的空间上下文。在数百万合成羽流与真实世界基准上验证，该模型在全景辐射上提供自动羽流检测，估计每个羽流的空间范围、柱积分增强（超过背景的 ppm-m 增加）与源位置。

此数据集提供甲烷羽流复合体的模型预测产出。对每个识别的羽流，数据集提供相应的甲烷增强、勾绘羽流形状的实例掩膜与最可能的源位置。你也可以通过 [MAPL-EMIT EE 应用](https://nature-trace.projects.earthengine.app/view/mapl-emit) 交互探索与可视化羽流。若你对景级增强与羽流概率感兴趣，请见 [MAPL-EMIT 增强](https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_enhancements_v1_0)

每个羽流有一个 'confidence' 属性，包含以下置信度得分之一：

* **高置信度：** 在不同时间的不同 EMIT 观测中检测到三次或以上的羽流。对这些羽流的随机子集的人工审查得出约 3–5% 的假阳性率。此低错误率与现有人标注数据集相当，使高置信度羽流适合直接下游使用。* **中等置信度：** 在多次 EMIT 观测中没有时间匹配的羽流。人工审查表明此类别的假阳性率约 50–55%。由于假阳性的可能性高，用户在下游分析前应谨慎并应用二次过滤。推荐的过滤策略包括将羽流与已知基础设施匹配、分析光谱特征、应用 d_norm 或 d_cor 光谱得分，以及与当地风向交叉参考。

**示例用途：**

* **自动羽流勾绘与源定位：** 识别甲烷羽流的空间足迹并将其归因于具体基础设施特征（如油井、垃圾填埋场、压缩机站），即使在羽流重叠时。* **全球甲烷追踪：** 扫描完整的 EMIT 数据目录，自动构建全球甲烷点源的综合数据库。* **影响量化：** 结合实例掩膜与增强值，估计先前未检测或未捕获来源的泄漏严重程度。

**局限：**

* **假阳性：** 自动检测固有地带有假阳性风险。使用中等置信度羽流时，必须将检测视为候选，并对照物理基础设施的已知位置过滤、使用时间聚合确认持续来源，或用其他核查方法。* **假阴性：** 模型可能遗漏一些羽流，特别是增强低或空间范围小的羽流。专家标注的 NASA EMIT L2B 羽流中约 16% 被模型遗漏。* **增强与排放率：** 报告的像元值表示大气柱增强（ppm-m），不是排放率（kg/hr）。估算排放通量需要使用 IME 等方法与外部风场，并引入额外不确定性。* **仪器覆盖：** 数据覆盖受 EMIT 的轨道采样与视场约束；观测仅在仪器从国际空间站收集测量的地点与时间可用。* **环境因素：** 模型性能在厚云覆盖、阴影或低反照率（暗）表面等场景下降，这些会降低高光谱辐射信号的质量。

## 覆盖范围与时间

- 覆盖范围：空间：EMIT 覆盖区；时间：2022 年至 2026 年；分辨率：60 米。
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

- 做甲烷羽流检测与通量反演。
- 开发羽流识别算法与交叉验证。
- 分析羽流形态与扩散。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_plumes_v1_0');
```

- 数据集编号（Earth Engine ID）：`projects/climate-and-sustainability/assets/ghg/emit/mapl_emit_plumes_v1_0`
- 提供方：Google Research、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_climate-and-sustainability_assets_ghg_emit_mapl_emit_plumes_v1_0

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：atmosphere, emit, ghg, methane
- 数据引用：Batchu, V. V., Conserva, M., Wilson, A., Michalak, A. M., Gulshan, V., Brodrick, P. G., Thorpe, A. K., & Arsdale, C. V. (2026). Global monitoring of methane point sources using deep learning on hyperspectral radiance measurements from EMIT. arXiv preprint arXiv:2604.10094.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MAPL-EMIT: Modeled Methane Enhancement and Plume Probability](/pages/f2e17038/)
- [AERDB_D3_VIIRS_NOAA20.002：VIIRS/NOAA-20 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/fa53b9c1/)
- [AERDB_D3_VIIRS_SNPP.002：VIIRS/SNPP 深蓝气溶胶光学厚度逐日三级全球 1.0 度格网](/pages/64c851e2/)
- [ERA5 逐小时数据 — ECMWF 气候再分析](/pages/2de85afd/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
