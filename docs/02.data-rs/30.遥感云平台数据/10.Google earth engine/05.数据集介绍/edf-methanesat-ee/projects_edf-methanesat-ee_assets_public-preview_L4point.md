---
title: "MethaneSAT L4 点源公共预览 V1.0.0"
date: 2026-11-03 12:00:00
permalink: /pages/efd9f44a/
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
  - "table"
---

# MethaneSAT L4 点源公共预览 V1.0.0

<!-- imgpipe:hero -->
![MethaneSAT L4 点源公共预览 V1.0.0 示例图](/img/datasets/efd9f44a.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/edf-methanesat-ee/assets/public-preview/L4point），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MethaneSAT L4 Point Sources Public Preview V1.0.0

## 这是什么数据

此早期「公共预览」数据集提供来自离散点源的甲烷排放的高精度数据。这些甲烷排放通量使用专门利用 MethaneSAT 数据高空间分辨率、宽空间覆盖与高精度的点源检测与排放量化框架生产（方法见 [Chulakdabba 等 (2023)](https://doi.org/10.5194/amt-16-5771-2023)）。点源量化框架在盲控释放实验中做了广泛测试，详见 [Chulakdabba 等 (2023)](https://doi.org/10.5194/amt-16-5771-2023) 与 [Abbadi 等 (2024)](https://doi.org/10.1021/acs.est.4c02439)。

一景的总排放——来自分散面源与点源排放——可通过对给定收集 ID 求和面源排放与点源排放获得（见 L4 面源公共预览）。

并非所有数据产品（L3 浓度、L4 面源与 L4 点源）都对所有收集 ID 可用。在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)。

---

2025 年 7 月 2 日重要更新：

如你可能所知，我们最近与卫星失去了联系。在探索所有可能的恢复选项后，我们现在确认它已不再工作，原因是搭载我们甲烷探测器的外部平台出现未确定的问题。尽管这无疑是一个挫折，我们在推动减少甲烷污染的努力中不会气馁。请见我们的官方声明：[MethaneSAT 与卫星失去联系 | MethaneSAT](https://www.methanesat.org/project-updates/methanesat-loses-contact-satellite)。

这对公共预览数据意味着什么：现有数据集在可预见的未来仍可在 Google 平台与我们的门户网站上访问。此外，在接下来的几个月里，我们将发布 MethaneSAT 在失去联系前收集的大量新数据。这将包括数百景（目标约 200 公里 x 200 公里）。我们希望这对你有用。若数据可用性有任何变化，我们会提前通知你。

展望未来：虽然我们还没有所有答案，我们计划利用我们先进的数据处理平台（DPP）量化其他卫星和/或航空数据流。我们也将花必要的时间评估我们推动甲烷减排努力的最佳下一步。要及时了解进一步更新，请随时注册我们的 [通讯](https://mailchi.mp/methanesat/methanesat-newsletter-sign-up)。关于 MethaneAIR 仪器、仪器校准与排放检测的更多信息，请参阅近期出版物：[Loughner 等 (2021)](https://doi.org/10.1175/JAMC-D-20-0158.1)、[Staebell 等 (2021)](https://doi.org/10.5194/amt-14-3737-2021)、[Conway 等 (2023)](https://doi.org/10.5194/amt-2023-111)、[Chulakadabba 等 (2023)](https://doi.org/10.5194/egusphere-2023-822)、[Abbadi 等 (2023)](https://doi.org/10.31223/X51D4C)、[Omara 等 (2023)](https://doi.org/10.5194/essd-15-3761-2023) 与 [Miller 等 (2023)](https://doi.org/10.5194/egusphere-2023-1962)。

在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)

## 覆盖范围与时间

- 覆盖范围：空间：全球油气盆地；时间：2024 年 6 月至 2025 年 1 月；类型：矢量/表格。
- 时间范围：2024-06-14 至 2025-01-17

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| collection_id | STRING | 卫星观测标识符。 |
| date | STRING | 数据收集日期，格式字符串（ISO 8601）。 |
| flux | INT | 甲烷通量量化。注意：若我们对点的存在与位置有信心但对其通量值没有信心，此值可能为空。 |
| flux_sd | INT | 甲烷通量量化的标准差（kg/h）。注意：若我们对点的存在与位置有信心但对其通量值没有信心，此值可能为空。 |
| processing_id | STRING | （内部）处理运行标识符，表示导致这些要素的计算。它不是描述飞行的属性，而是处理管道。 |
| plume_id | STRING | 羽流 id（跨卫星观测唯一）。 |
| plume_id_in_scene | INT | 羽流 id（每卫星观测唯一）。 |
| region | STRING | 景的区域。 |
| target_id | INT | 卫星目标 ID。 |

## 能拿来做什么

- 做甲烷浓度与排放监测。
- 定位高排放点源并量化通量。
- 为甲烷减排提供观测证据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('projects/edf-methanesat-ee/assets/public-preview/L4point');
```

- 数据集编号（Earth Engine ID）：`projects/edf-methanesat-ee/assets/public-preview/L4point`
- 提供方：Environmental Defense Fund - MethaneSAT、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_edf-methanesat-ee_assets_public-preview_L4point

## 许可与引用

- 许可：proprietary
- 关键词：atmosphere, climate, edf, emissions, ghg, methane, methanesat, table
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
- [MethaneSAT L3 Concentration Public Preview V1.0.0](/pages/10eeb031/)
- [MethaneSAT L4 Area Sources Public Preview V1.0.0](/pages/a3ce864f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
