---
title: "PML_V2.2a：耦合蒸散与总初级生产（MODIS 版）"
date: 2026-11-03 12:00:00
permalink: /pages/877f8294/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "evapotranspiration"
  - "gpp"
  - "plant-productivity"
  - "water-vapor"
---

# PML_V2.2a：耦合蒸散与总初级生产（MODIS 版）

<!-- imgpipe:hero -->
![PML_V2.2a：耦合蒸散与总初级生产（MODIS 版） 示例图](/img/datasets/877f8294.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (MODIS Edition)

## 这是什么数据

数据集由大尺度水文实验室生产，该实验室专注于通过综合多源地球观测与基于过程的建模推进全球与区域水循环研究。

PML-V2.2a（MODIS 版）产品提供 2000 至 2024 年全球陆地蒸散（ET）与总初级生产（GPP），分辨率 500 米、8 天。由 MSWEP 与 MSWX 数据驱动，此版本以 208 个通量站点做扩展的自下而上校准，参数化细化，明确区分灌溉与雨养农田。

验证确认跨植物功能型的高精度（NSE > 0.60，绝对偏差 < 5%）与可靠的流域尺度水量平衡表现（NSE：0.89–0.91）。为高分辨率生态水文监测优化，此基于 MODIS 的记录提供稳健的历史基线。由于卫星轨道漂移，此资产在 2024 年后将不再更新。对近现时监测与延伸至 2025 年的数据，请参考配套的 VIIRS 版资产，它确保数据无缝连续。

此数据集是更广泛的 PML-V2.2 套件的一部分，其描述论文见 [《地球系统科学数据》](https://doi.org/10.5194/essd-18-5663-2026)。对长期与整合记录（1982 年至近现时，不同遥感驱动下 0.1° 分辨率的 PML-V2.2a/b/c），请访问 [TPDC 数据仓库](https://doi.org/10.11888/Terre.tpdc.303314)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2000 年至 2024 年（8 天）；分辨率：500 米。
- 时间范围：2000-03-05 至 2024-12-26

## 分辨率与规格

- 空间分辨率：约 500 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| GPP | 总初级生产 | 500 |  |
| ET | 蒸散 | 500 |  |
| Ec | 蒸腾 | 500 |  |
| Es | 土壤蒸发 | 500 |  |
| Ei | 截留蒸发 | 500 |  |
| PET | 潜在蒸散（PET），使用 Shuttleworth 简化的 Penman 方程估计。 | 500 |  |
| Ew | 水体、雪与冰的蒸发，使用 Penman 方程在无限供水下估计。 | 500 |  |

## 能拿来做什么

- 做全球蒸散与总初级生产估算。
- 为生态水文监测提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a');
```

- 数据集编号（Earth Engine ID）：`projects/pml_evapotranspiration/PML/OUTPUT/PML_V22a`
- 提供方：Large Scale Hydrology Lab、PML_V2、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_pml_evapotranspiration_PML_OUTPUT_PML_V22a

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：evapotranspiration, gpp, plant-productivity, water-vapor
- 数据引用：Xu, Z., Zhang, Y., Kong, D., Ma, N., and Zhang, X., 2026. Extended global
terrestrial evapotranspiration and gross primary production dataset from
1982 to near present. Earth Syst. Sci. Data, 18, 5663-5695,
[doi:10.5194/essd-18-5663-2026](https://doi.org/10.5194/essd-18-5663-2026)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [PML_V2.2a: Coupled Evapotranspiration and Gross Primary Product (VIIRS Edition)](/pages/ea4a3021/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
