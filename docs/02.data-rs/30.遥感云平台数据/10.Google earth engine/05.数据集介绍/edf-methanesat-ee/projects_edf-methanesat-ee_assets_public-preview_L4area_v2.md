---
title: "MethaneSAT L4 面源公共预览 V2.0.0"
date: 2026-11-03 12:00:00
permalink: /pages/96d54b07/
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

# MethaneSAT L4 面源公共预览 V2.0.0

<!-- imgpipe:hero -->
![MethaneSAT L4 面源公共预览 V2.0.0 示例图](/img/datasets/96d54b07.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/edf-methanesat-ee/assets/public-preview/L4area_v2），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：MethaneSAT L4 Area Sources Public Preview V2.0.0

## 这是什么数据

*分散面源排放模型仍在开发中，不代表最终产品。*

此早期「公共预览」数据集提供来自分散面源的甲烷排放的高精度数据。这些新颖测量展示了以高分辨率量化甲烷总排放以满足全球甲烷减缓目标的重要性。

一景的总排放可通过对给定收集 ID 求和面源排放获得。

分散面源排放使用逆模型从柱平均干空气摩尔分数（XCH4）形式的甲烷浓度观测估计。一个大气传输模型——随机时间反演拉格朗日传输（STILT）模型；[Lin 等 (2003)](https://doi.org/10.1029/2002JD003161)、[Fasoli 等 (2018)](https://doi.org/10.5194/gmd-11-2813-2018)；由国家环境预测中心（[NCEP](https://www.weather.gov/ncep/)）全球预报系统（[GFS](https://www.emc.ncep.noaa.gov/emc/pages/numerical_forecast_systems/gfs.php)）的气象数据驱动——用于将观测 XCH4 的变化与潜在的上风向来源关联。

这些预测关联用于使用一种昵称 CORE（排放的守恒与优化反演）的新颖马尔可夫链蒙特卡洛技术，从 MethaneSAT 观测反演一组估计排放。跨区域边界的流入与先存背景浓度被估计，但不报告。

MethaneSAT 做的这组初始观测在有其他来源的独立经验数据处与之一致。并非所有数据产品（L3 浓度、L4 面源与 L4 点源）都对所有收集 ID 可用。单个热图可能由于若干因素（包括风场不确定性、观测不确定性与可变排放率）出现空间错配。建议用户谨慎解释单个排放格网。定义与局限的更多信息见我们的 [技术说明](https://www.methanesat.org/sites/default/files/2025-11/MethaneSAT%20Dispersed%20Area%20Emissions_Definitions%20and%20Limitations.pdf)。在此链接联系数据提供方了解项目更多信息：[https://www.methanesat.org/contact/](https://www.methanesat.org/contact/)。

---

2025 年 7 月 2 日重要更新：

如你可能所知，我们最近与卫星失去了联系。在探索所有可能的恢复选项后，我们现在确认它已不再工作，原因是搭载我们甲烷探测器的外部平台出现未确定的问题。尽管这无疑是一个挫折，我们在推动减少甲烷污染的努力中不会气馁。请见我们的官方声明：[MethaneSAT 与卫星失去联系 | MethaneSAT](https://www.methanesat.org/project-updates/methanesat-loses-contact-satellite)。

这对公共预览数据意味着什么：现有数据集在可预见的未来仍可在 Google 平台与我们的门户网站上访问。此外，在接下来的几个月里，我们将发布 MethaneSAT 在失去联系前收集的大量新数据。这将包括数百景（目标约 200 公里 x 200 公里）。我们希望这对你有用。若数据可用性有任何变化，我们会提前通知你。

展望未来：虽然我们还没有所有答案，我们计划利用我们先进的数据处理平台（DPP）量化其他卫星和/或航空数据流。我们也将花必要的时间评估我们推动甲烷减排努力的最佳下一步。要及时了解进一步更新，请随时注册我们的 [通讯](https://mailchi.mp/methanesat/methanesat-newsletter-sign-up)。

## 覆盖范围与时间

- 覆盖范围：空间：全球油气盆地；时间：2024 年 5 月至 2025 年 6 月；分辨率：4,000 米。
- 时间范围：2024-05-01 至 2025-06-14

## 分辨率与规格

- 空间分辨率：约 4,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| mean_flux | 可追溯到 4 平方公里区域的甲烷排放。 | 4000 |  |
| lower_bound_flux | 通量 95% 置信区间的下界。 | 4000 |  |
| upper_bound_flux | 通量 95% 置信区间的上界。 | 4000 |  |
| l4_retained_emitter | * 0：可能不排放、低于 1 kg/hr/km^2 噪声阈值的排放者。排放者不计入排放总量。* 1：可能排放、高于 1 kg/hr/km^2 噪声阈值的排放者。排放者计入排放总量。仅出现在两步 CORE 产品上。 | 4000 |  |

## 能拿来做什么

- 做甲烷浓度与排放监测。
- 定位高排放点源并量化通量。
- 为甲烷减排提供观测证据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/edf-methanesat-ee/assets/public-preview/L4area_v2');
```

- 数据集编号（Earth Engine ID）：`projects/edf-methanesat-ee/assets/public-preview/L4area_v2`
- 提供方：Environmental Defense Fund - MethaneSAT、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_edf-methanesat-ee_assets_public-preview_L4area_v2

## 许可与引用

- 许可：proprietary
- 关键词：atmosphere, climate, edf, emissions, ghg, methane, methanesat
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [MethaneAIR L3 Concentration V1.1.0](/pages/e82b9d1e/)
- [MethaneAIR L4 Point Sources V1.1.0](/pages/fbd098e5/)
- [MethaneSAT L3 Concentration Public Preview V1.0.0](/pages/10eeb031/)
- [MethaneSAT L4 Area Sources Public Preview V1.0.0](/pages/a3ce864f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
