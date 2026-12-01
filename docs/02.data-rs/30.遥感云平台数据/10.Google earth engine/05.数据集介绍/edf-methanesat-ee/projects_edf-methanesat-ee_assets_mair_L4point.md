---
title: "MethaneAIR L4 点源 V1.1.0"
date: 2026-11-03 12:00:00
permalink: /pages/fbd098e5/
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
  - "table"
---

# MethaneAIR L4 点源 V1.1.0

<!-- imgpipe:hero -->
![MethaneAIR L4 点源 V1.1.0 示例图](/img/datasets/fbd098e5.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/edf-methanesat-ee/assets/mair/L4point），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MethaneAIR L4 Point Sources V1.1.0

## 这是什么数据

此数据集提供 13 个油气或煤炭开采区的高排放甲烷点源检测（kg/hr）数据，这些区域从西部的科罗拉多、新墨西哥与得克萨斯到东部的宾夕法尼亚、俄亥俄与西弗吉尼亚，另加三个城市区（纽约市、菲尼克斯与盐湖城）。

此数据集使用 2025 年 7 月 9 日至 10 月 10 日飞行中获取的 MethaneAIR 测量生成。MethaneAIR 由 [MethaneSAT LLC](https://www.methanesat.org/) 管理，它是环境保护基金的全资子公司。甲烷排放通量使用点源检测框架（[Zhang 等 (2026) 所述](https://doi.org/10.5194/egusphere-2026-141)）与专门利用 MethaneAIR 数据高空间分辨率、宽空间覆盖与高精度的量化框架（[Chulakdabba 等 (2023) 所述](https://doi.org/10.5194/amt-16-5771-2023)）生产。点源量化框架在盲控释放实验中做了广泛测试，详见 [Chulakdabba 等 (2023)](https://doi.org/10.5194/amt-16-5771-2023) 与 [Abbadi 等 (2024)](https://doi.org/10.1021/acs.est.4c02439)。并非所有飞行都有全部数据产品。

关于 MethaneAIR 仪器、仪器校准与排放检测的更多信息，请参阅近期出版物：[Loughner 等 (2021)](https://doi.org/10.1175/JAMC-D-20-0158.1)、[Staebell 等 (2021)](https://doi.org/10.5194/amt-14-3737-2021)、[Conway 等 (2023)](https://doi.org/10.5194/amt-2023-111)、[Chulakadabba 等 (2023)](https://doi.org/10.5194/egusphere-2023-822)、[Abbadi 等 (2023)](https://doi.org/10.31223/X51D4C)、[Omara 等 (2023)](https://doi.org/10.5194/essd-15-3761-2023) 与 [Miller 等 (2023)](https://doi.org/10.5194/egusphere-2023-1962)。

在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)。

## 覆盖范围与时间

- 覆盖范围：空间：美国 13 个油气/煤炭区与 3 个城市区；时间：2025 年 7 月至 10 月；类型：矢量/表格。
- 时间范围：2025-07-09 至 2025-10-10

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| plume_id | STRING | 羽流 id（每飞行唯一）。 |
| flux | INT | 甲烷通量量化。 |
| flux_sd | INT | 甲烷通量量化的标准差（kg/h）。 |
| flight_id | STRING | 研究飞行标识符。 |
| basin | STRING | 油气盆地（如 Permian）或关注区（如纽约市）。 |
| time_coverage_start | STRING | 数据收集结束时间（原文如此），格式 YYYY-MM-DDThh:mm:ssZ 的字符串（ISO 8601）。 |
| time_coverage_end | STRING | 数据收集结束时间，格式 YYYY-MM-DDThh:mm:ssZ 的字符串（ISO 8601）。 |
| processing_id | STRING | （内部）处理运行标识符，表示导致这些要素的计算。它不是描述飞行的属性，而是处理管道。 |

## 能拿来做什么

- 做甲烷浓度与排放监测。
- 定位高排放点源并量化通量。
- 为甲烷减排提供观测证据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('projects/edf-methanesat-ee/assets/mair/L4point');
```

- 数据集编号（Earth Engine ID）：`projects/edf-methanesat-ee/assets/mair/L4point`
- 提供方：Environmental Defense Fund - MethaneSAT、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_edf-methanesat-ee_assets_mair_L4point

## 许可与引用

- 许可：proprietary
- 关键词：atmosphere, climate, edf, emissions, ghg, methane, methaneair, methanesat, table
- 数据引用：Chulakadabba, A., Sargent, M., Lauvaux, T., Benmergui, J. S., Franklin, J.
E., Chan Miller, C., Wilzewski, J. S., Roche, S., Conway, E., Souri, A. H.,
Sun, K., Luo, B., Hawthrone, J., Samra, J., Daube, B. C., Liu, X., Chance,
K., Li, Y., Gautam, R., Omara, M., Rutherford, J. S., Sherwin, E. D.,
Brandt, A., and Wofsy, S. C. 2023. Methane point source quantification using
MethaneAIR: a new airborne imaging spectrometer, Atmos. Meas. Tech., 16,
5771-5785.
[doi:10.5194/amt-16-5771-2023](https://doi.org/10.5194/amt-16-5771-2023),
Zhang, Z., Sargent, M., Warren, J. D., Chulakadabba, A., Russi, M., Ayvazov,
S., Benmergui, J., Knapp, M., Kyzivat, E., Miller, C. C., Roche, S., Luo, B.,
Miller, D. J., Nasr, M., Sun, K., Williams, J. P., MacKay, K., Omara, M.,
Guanter, L., Gautam, R., Franklin, J., Liu, X., and Wofsy, S. C. 2026. Automatic
Methane Plume Masking Based on Wavelet Transform Image Processing: Application to
MethaneAIR and MethaneSAT data, EGUsphere (preprint),
[doi.org/10.5194/egusphere-2026-141](https://doi.org/10.5194/egusphere-2026-141),


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MethaneAIR L3 Concentration V1.1.0](/pages/e82b9d1e/)
- [MethaneSAT L3 Concentration Public Preview V1.0.0](/pages/10eeb031/)
- [MethaneSAT L4 Area Sources Public Preview V1.0.0](/pages/a3ce864f/)
- [MethaneSAT L4 Area Sources Public Preview V2.0.0](/pages/96d54b07/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
