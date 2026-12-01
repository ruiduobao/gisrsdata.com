---
title: "WCMC 地上与地下生物量碳密度"
date: 2026-11-03 12:00:00
permalink: /pages/0f1e6d2e/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "biomass"
  - "carbon"
  - "forest-biomass"
  - "unep"
  - "wcmc"
---

# WCMC 地上与地下生物量碳密度

<!-- imgpipe:hero -->
![WCMC 地上与地下生物量碳密度 示例图](/img/datasets/0f1e6d2e.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WCMC/biomass_carbon_density/v1_0），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WCMC Above and Below Ground Biomass Carbon Density

## 这是什么数据

此数据集表示约 2010 年地上与地下陆地碳储量（吨（t）C/公顷（ha））。该数据集通过合并最可靠的公开数据集、并将其与 2010 年 ESA CCI 土地覆盖图（ESA，2017）叠加构建，为每个格网单元赋予最适合其土地覆盖类型的生物量图中的地上生物量值。输入碳数据集通过对同行评审文献中发表的陆地生态系统生物量碳现有数据集的文献综述识别。为确定合并哪些数据集来生产全球碳密度图，识别出的数据集根据分辨率、精度、生物量定义与参考日期评估（所选数据集的更多信息见所引论文表 1）。将每个所选数据集聚合到名义 300 米分辨率后，使用 CCI ESA 2010 土地覆盖数据集中的森林类别，从 Santoro 等 2018 提取森林区域的地上生物量。然后纳入非洲的林地与稀树草原生物量（Bouvet 等 2018），以及非洲以外、森林以外区域的（Santoro 等 2018）。CCI ESA 中农田、稀疏植被与草地土地覆盖类别的生物量，以及 Santoro 等 2018 中缺失的非洲以外灌木地，从 Xia 等 2014 提取，并从 Spawn 等 2017 按每个土地覆盖类型的生态区平均。地下生物量使用 2006 年 IPCC 国家温室气体清单指南（IPCC，2006）的根冠比添加。由于比率不可用，未给农田赋地下值。地上与地下生物量随后相加并乘以 0.5 转换为碳，生成单个地上与地下生物量碳图层。此数据集未经验证。

References:

* Bouvet, A. et al. 2018. An above-ground biomass map of African savannahs and woodlands at 25 m resolution derived from ALOS PALSAR. Remote Sensing of the Environment 206, 156-173.
* ESA (2017) [Land Cover CCI Product User Guide Version 2. Tech. Rep.](https://maps.elie.ucl.ac.be/CCI/viewer/download/ESACCI-LC-Ph2-PUGv2_2.0.pdf).
* IPCC (2006) 2006 IPCC guidelines for national greenhouse gas inventories (eds HS Eggleston, L Buendia, K Miwa, T Ngara, K Tanabe.) Kanagawa, Japan: IGES.
* Santoro, M. et al. (2018). A detailed portrait of the forest aboveground biomass pool for the year 2010 obtained from multiple remote sensing observations. Geophysical Research Abstracts 20, EGU2018-EG18932.
* Spawn SA et al. (2017) New global biomass map for the year 2010. New Orleans, LA: American Geophysical Union.
* Xia, J. et al. (2014) Spatio-temporal patterns and climate variables controlling of biomass carbon stock of global grassland ecosystems from 1982 to 2006. Remote Sensing 6, 1783-1802.

提供方说明：联合国环境规划署世界保护监测中心（UNEP-WCMC）碳生物量数据集表示 1982 至 2010 年间的状况，取决于土地覆盖类型。此数据集很好地表示了碳储量的相对格局。[NASA/ORNL 碳生物量数据集](https://daac.ornl.gov/VEGETATION/guides/Global_Maps_C_Density_2010.html) 表示 2010 年的生物量状况，带像元级不确定性估算。每个像元内还表示非主导土地覆盖类型的额外生物量。更详细信息请参阅描述每个数据集的论文：WCMC [（Soto-Navarro 等 2020）](https://royalsocietypublishing.org/doi/full/10.1098/rstb.2019.0128) 与 [NASA/ORNL](NASA_ORNL_biomass_carbon_density_v1) [（Spawn 等 2020）](https://www.nature.com/articles/s41597-020-0444-4)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：约 2010 年；分辨率：300 米。
- 时间范围：2010-01-01 至 2010-12-31

## 分辨率与规格

- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| carbon_tonnes_per_ha | 每公顷地上与地下生物量碳吨数 | 300 |  |

## 能拿来做什么

- 做全球生物量碳储量评估。
- 为 REDD+ 与碳核算提供碳密度数据。
- 分析森林碳汇格局。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('WCMC/biomass_carbon_density/v1_0');
```

- 数据集编号（Earth Engine ID）：`WCMC/biomass_carbon_density/v1_0`
- 提供方：UNEP-WCMC (UN Environment Programme World Conservation Monitoring Centre)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WCMC_biomass_carbon_density_v1_0

## 许可与引用

- 许可：CC-BY-SA-4.0
- 关键词：biomass, carbon, forest-biomass, unep, wcmc
- 数据引用：Soto-Navarro C., Ravilious C., Arnell A., de Lamo X., Harfoot M., Hill S. L. L.,
Wearn O. R., Santoro M., Bouvet A., Mermoz S., Le Toan T., Xia J., Liu S.,
Yuan W., Spawn S. A., Gibbs H. K., Ferrier S., Harwood T., Alkemade R.,
Schipper A. M., Schmidt-Traub G., Strassburg B., Miles L., Burgess N. D.
and Kapos V. (2020) Mapping co-benefits for carbon storage and biodiversity to
inform conservation policy and action. Philosophical Transactions of the Royal
Society B. 375 [Link](https://doi.org/10.1098/rstb.2019.0128)

- DOI：10.34892/rh7v-hg80

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2010-01-01 至 2010-12-31。〔来源：STAC extent.temporal.interval〕
- 官方推荐可视化参数：carbon_tonnes_per_ha（波段 carbon_tonnes_per_ha，拉伸 1 – 180，调色板 d9f0a3, addd8e, 78c679, 41ab5d, 238443, 005a32）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：These data are subject to Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). Details can be found [here.](https://creativecommons.org/licenses/by-sa/4.0/)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：UNEP-WCMC (UN Environment Programme World Conservation Monitoring Centre)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WCMC/WCMC_biomass_carbon_density_v1_0.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
