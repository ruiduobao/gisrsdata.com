---
title: "MethaneAIR L3 浓度 V1.1.0"
date: 2026-11-03 12:00:00
permalink: /pages/e82b9d1e/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "atmosphere"
  - "climate"
  - "edf"
  - "emissions"
  - "ghg"
  - "methane"
  - "methaneair"
  - "methanesat"
---

# MethaneAIR L3 浓度 V1.1.0

<!-- imgpipe:hero -->
![MethaneAIR L3 浓度 V1.1.0 示例图](/img/datasets/e82b9d1e.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/edf-methanesat-ee/assets/mair/L3concentration），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MethaneAIR L3 Concentration V1.1.0

## 这是什么数据

此数据集提供 MethaneAIR 成像光谱仪观测的大气甲烷总柱干空气摩尔分数「XCH4」的地理空间数据。XCH4 定义为沿从机载光谱仪到地球表面再回到太阳的视线，甲烷的总柱量（分子数）除以空气总量（分子数，已去除水汽量）。还提供参考用的附加数据层：1622 nm 处观测反照率、地表压力与地形高度。

飞机在 11.5–13 公里高度（37,000–43,000 英尺）飞行，以每秒 10 帧获取，幅宽 4.5–4.8 公里，视场 25 度，跨轨 896 个像元，星下点原生像元大小约沿轨 25 米、跨轨 5 米。光谱数据按跨轨 5 个聚合，给出 25 米 x 25 米的平均像元大小。浓度（XCH4）从这些高分辨率（0.1 nm 采样、0.3 nm 分辨率）、空间分布的光谱反演（[Chan Miller 等 (2024)](https://doi.org/10.5194/egusphere-2023-1962)），然后格网化到 0.0001 x 0.0001 度格网（美国上空约 10 米 x 8 米）。格网化数据的精度约 25 ppb（1s，约 1.3%），空间相关长度（1/e）约 70 米。根据运行条件、视角与地表反照率，飞行之间有一些变化。

飞行模式通常是一系列椭圆形条带，以 Zamboni 模式覆盖一个区域，通常约 70 公里 x 100 公里，历时 2–3 小时。此处呈现的数据在飞行轨道重叠处做了平均，通常在每条条带的边缘与 Zamboni 模式顶部与底部的转弯处（原文作「urns」，系 turns 之误）。

此数据集使用 2025 年 7 月 9 日至 10 月 10 日飞行中获取的 MethaneAIR 测量生成。MethaneAIR 由 [MethaneSAT LLC](https://www.methanesat.org/) 管理，它是环境保护基金的全资子公司。甲烷排放通量使用地理统计逆建模框架在这些 Zamboni 条带上逐条生产。

关于 MethaneAIR 仪器、仪器校准与排放检测的更多信息，请参阅近期出版物：[Loughner 等 (2021)](https://doi.org/10.1175/JAMC-D-20-0158.1)、[Staebell 等 (2021)](https://doi.org/10.5194/amt-14-3737-2021)、[Conway 等 (2023)](https://doi.org/10.5194/amt-2023-111)、[Chulakadabba 等 (2023)](https://doi.org/10.5194/egusphere-2023-822)、[Abbadi 等 (2023)](https://doi.org/10.31223/X51D4C)、[Omara 等 (2023)](https://doi.org/10.5194/essd-15-3761-2023) 与 [Miller 等 (2023)](https://doi.org/10.5194/egusphere-2023-1962)。

在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)。

## 覆盖范围与时间

- 覆盖范围：空间：美国油气与煤炭区（航飞覆盖）；时间：2025 年 7 月至 10 月；分辨率：10.2 米。
- 时间范围：2025-07-09 至 2025-10-10

## 分辨率与规格

- 空间分辨率：约 10.2 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| XCH4 | 反演的柱平均干空气 CH4 摩尔分数。 | 10.2 |  |
| albedo | 地面太阳辐射与传感器观测辐射之比。 | 10.2 |  |
| surface_pressure | 地表空气压力。 | 10.2 |  |
| terrain_height | 相对于 WGS84 参考椭球的高程。 | 10.2 |  |

## 能拿来做什么

- 做甲烷浓度与排放监测。
- 定位高排放点源并量化通量。
- 为甲烷减排提供观测证据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/edf-methanesat-ee/assets/mair/L3concentration');
```

- 数据集编号（Earth Engine ID）：`projects/edf-methanesat-ee/assets/mair/L3concentration`
- 提供方：Environmental Defense Fund - MethaneSAT、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_edf-methanesat-ee_assets_mair_L3concentration

## 许可与引用

- 许可：proprietary
- 关键词：atmosphere, climate, edf, emissions, ghg, methane, methaneair, methanesat
- 数据引用：Chulakadabba, A., Sargent, M., Lauvaux, T., Benmergui, J. S., Franklin, J.
E., Chan Miller, C., Wilzewski, J. S., Roche, S., Conway, E., Souri, A. H.,
Sun, K., Luo, B., Hawthrone, J., Samra, J., Daube, B. C., Liu, X., Chance,
K., Li, Y., Gautam, R., Omara, M., Rutherford, J. S., Sherwin, E. D.,
Brandt, A., and Wofsy, S. C. 2023. Methane point source quantification using
MethaneAIR: a new airborne imaging spectrometer, Atmos. Meas. Tech., 16,
5771-5785.
[doi:10.5194/amt-16-5771-2023](https://doi.org/10.5194/amt-16-5771-2023),


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MethaneAIR L4 Point Sources V1.1.0](/pages/fbd098e5/)
- [MethaneSAT L3 Concentration Public Preview V1.0.0](/pages/10eeb031/)
- [MethaneSAT L4 Area Sources Public Preview V1.0.0](/pages/a3ce864f/)
- [MethaneSAT L4 Area Sources Public Preview V2.0.0](/pages/96d54b07/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
