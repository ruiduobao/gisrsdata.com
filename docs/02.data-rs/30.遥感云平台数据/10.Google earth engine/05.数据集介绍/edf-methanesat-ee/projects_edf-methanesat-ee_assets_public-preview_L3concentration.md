---
title: "MethaneSAT L3 浓度公共预览 V1.0.0"
date: 2026-11-03 12:00:00
permalink: /pages/10eeb031/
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
  - "methanesat"
---

# MethaneSAT L3 浓度公共预览 V1.0.0

<!-- imgpipe:hero -->
![MethaneSAT L3 浓度公共预览 V1.0.0 示例图](/img/datasets/10eeb031.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/edf-methanesat-ee/assets/public-preview/L3concentration），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MethaneSAT L3 Concentration Public Preview V1.0.0

## 这是什么数据

此早期「公共预览」数据集提供大气甲烷柱平均干空气摩尔分数「XCH4」的地理空间数据，由 MethaneSAT 成像光谱仪的测量反演。XCH4 定义为沿从卫星光谱仪到地球表面再回到太阳的视线，甲烷的总柱量（单位表面积上的分子数）除以空气总量（单位表面积上的分子数，已去除水汽量）。还提供参考用的附加数据层：1622 nm 处观测反照率、地表压力与地形高度。

单个 MethaneSAT 探测的空间足迹在星下点观测时为 110 米 x 400 米，长边在卫星飞行方向，短边在较高观测天顶角时可拉得更宽（这就是为什么有些目标显得更矩形）。星下点幅宽约 220 公里。这些原生探测上的数据是 2 级（L2）数据。L2 XCH4 的精度为 22–35 ppb（对应 0.7–0.2 的地表反照率）。L2 浓度（XCH4）使用 CO2 代理法（[Chan Miller 等 (2024)](https://doi.org/10.5194/amt-17-5429-2024)）从 1.6 微米波段测量的高分辨率（0.08 nm 采样、0.24 nm 分辨率）光谱反演。3 级（L3）数据集通过使用 [Sun 等 (2018)](https://doi.org/10.5194/amt-11-6679-2018) 详述的方法，将 L2 数据从原生探测位置重格网化到规则的 45 米 x 45 米格网创建。

并非所有数据产品（L3 浓度、L4 面源与 L4 点源）都对所有收集 ID 可用。在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)。

---

2025 年 7 月 2 日重要更新：

如你可能所知，我们最近与卫星失去了联系。在探索所有可能的恢复选项后，我们现在确认它已不再工作，原因是搭载我们甲烷探测器的外部平台出现未确定的问题。尽管这无疑是一个挫折，我们在推动减少甲烷污染的努力中不会气馁。请见我们的官方声明：[MethaneSAT 与卫星失去联系 | MethaneSAT](https://www.methanesat.org/project-updates/methanesat-loses-contact-satellite)。

这对公共预览数据意味着什么：现有数据集在可预见的未来仍可在 Google 平台与我们的门户网站上访问。此外，在接下来的几个月里，我们将发布 MethaneSAT 在失去联系前收集的大量新数据。这将包括数百景（目标约 200 公里 x 200 公里）。我们希望这对你有用。若数据可用性有任何变化，我们会提前通知你。

展望未来：虽然我们还没有所有答案，我们计划利用我们先进的数据处理平台（DPP）量化其他卫星和/或航空数据流。我们也将花必要的时间评估我们推动甲烷减排努力的最佳下一步。要及时了解进一步更新，请随时注册我们的 [通讯](https://mailchi.mp/methanesat/methanesat-newsletter-sign-up)。

## 覆盖范围与时间

- 覆盖范围：空间：全球目标区；时间：2024 年 5 月至 2025 年 6 月；分辨率：46.38 米。
- 时间范围：2024-05-22 至 2025-06-14

## 分辨率与规格

- 空间分辨率：约 46.38 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| XCH4 | 反演的柱平均干空气 CH4 摩尔分数。 | 46.38 |  |
| albedo | 地面太阳辐射与传感器观测辐射之比。 | 46.38 |  |
| surface_pressure | 地表空气压力。 | 46.38 |  |
| terrain_height | 相对于 WGS84 参考椭球的高程。 | 46.38 |  |

## 能拿来做什么

- 做甲烷浓度与排放监测。
- 定位高排放点源并量化通量。
- 为甲烷减排提供观测证据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/edf-methanesat-ee/assets/public-preview/L3concentration');
```

- 数据集编号（Earth Engine ID）：`projects/edf-methanesat-ee/assets/public-preview/L3concentration`
- 提供方：Environmental Defense Fund - MethaneSAT、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_edf-methanesat-ee_assets_public-preview_L3concentration

## 许可与引用

- 许可：proprietary
- 关键词：atmosphere, climate, edf, emissions, ghg, methane, methanesat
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

- [MethaneAIR L3 Concentration V1.1.0](/pages/e82b9d1e/)
- [MethaneAIR L4 Point Sources V1.1.0](/pages/fbd098e5/)
- [MethaneSAT L4 Area Sources Public Preview V1.0.0](/pages/a3ce864f/)
- [MethaneSAT L4 Area Sources Public Preview V2.0.0](/pages/96d54b07/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
