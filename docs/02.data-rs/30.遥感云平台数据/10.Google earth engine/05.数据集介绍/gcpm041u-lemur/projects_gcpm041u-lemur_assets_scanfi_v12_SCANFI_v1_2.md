---
title: "SCANFI：空间化加拿大国家森林清查数据产品 1.2"
date: 2026-11-03 12:00:00
permalink: /pages/03c0c2c1/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "canada"
  - "forest"
  - "forest-biomass"
  - "tree-cover"
---

# SCANFI：空间化加拿大国家森林清查数据产品 1.2

<!-- imgpipe:hero -->
![SCANFI：空间化加拿大国家森林清查数据产品 1.2 示例图](/img/datasets/03c0c2c1.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gcpm041u-lemur/assets/scanfi_v12/SCANFI_v1_2），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：SCANFI: the Spatialized CAnadian National Forest Inventory data product1.2

## 这是什么数据

此数据出版物包含一组 30 米分辨率栅格文件，表示 2020 年加拿大全国的宽泛土地覆盖类型、森林冠层高度、树冠郁闭度与地上树木生物量图，以及几个主要树种的物种组成。空间化加拿大国家森林清查数据产品（SCANFI）使用新更新的国家森林清查照片样地数据集开发，该数据集由覆盖加拿大全部非北极陆地的照片解译高分辨率影像的规则样本格网组成。SCANFI 使用时间协调的夏季与冬季 Landsat 光谱影像以及数百个基于新颖 k 近邻与随机森林插补方法的瓦片级区域模型生产。

所有方法与验证分析的完整说明见 [Guindon 等 (2024)](https://doi.org/10.1139/cjfr-2023-0118)。由于北极生态区在 NFI 覆盖区之外，这些区域的植被属性使用单个随机森林模型预测。这些北极区域的植被属性无法严格验证。「articExtrapolationArea」波段标识这些区域。

数据局限：

1. 一些被病虫害扰动区域的光谱扰动在训练集中未全面表示，因此无法预测所有落叶情形。一个这样的区域受近期东部云杉芽卷叶蛾暴发严重影响，位于圣劳伦斯河北岸。这些森林在我们的训练数据中表示错误，因此估计有不精确。

2. 开放林分类别的属性，即灌木、草本、岩石与苔藓，较难通过航空影像的照片解译估计。因此，这些估计可能不如森林属性估计可靠。

3. 如 [手稿](https://doi.org/10.1139/cjfr-2023-0118) 所报告，树种覆盖预测的不确定性相对高。对较不丰富的树种（如西黄松与落叶松）尤其如此。因此树种图层适合区域与较粗尺度研究。另外，此产品版本中阔叶比例略有低估。

4. 我们的验证表明育空地区的区域表现出明显更低的 R2 值。因此，这些区域内的估计较不可靠。

5. 城市区与道路按 2020 年加拿大农业与农业食品部土地利用分类图分类为岩石。尽管这些区域主要包含建筑与基础设施，它们也可能包含树木。森林化的城市公园通常分类为森林区。农业区中的森林区的植被属性也被预测。

此数据集也可从加拿大的 [「开放政府」](https://doi.org/10.23687/18e6a919-53fd-41ce-b4e2-44a9707c52dc) 网站下载。

包含根据 [加拿大开放政府许可](https://open.canada.ca/en/open-government-licence-canada) 许可的信息

## 覆盖范围与时间

- 覆盖范围：空间：加拿大；时间：2020 年；分辨率：30 米。
- 时间范围：2020-01-01 至 2021-01-01

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| biomass | 地上树木生物量：由省级机构生产的总可采伐材积估计导出的生物量 | 30 |  |
| closure | 树冠郁闭度（%）：像元被树冠覆盖的百分比 | 30 |  |
| height | 高度（米）：植被高度 | 30 |  |
| nfiLandCover | NFI 土地覆盖类别值：土地覆盖类别包括苔藓（1）、草本（2）、岩石（3）、灌木（4）、乔木阔叶（5）、乔木针叶（6）、乔木混交（7）与水（8) | 30 |  |
| balsamFir | 香脂冷杉（%）：估计为树冠被 Abies balsamea 覆盖的比例 | 30 |  |
| blackSpruce | 黑云杉（%）：估计为树冠被 Picea mariana 覆盖的比例 | 30 |  |
| douglasFir | 花旗松（%）：估计为树冠被 Pseudotsuga menziesii 覆盖的比例 | 30 |  |
| jackPine | 班克松（%）：估计为树冠被 Pinus banksiana 覆盖的比例 | 30 |  |
| lodgepolePine | 扭叶松（%）：估计为树冠被 Pinus contorta 覆盖的比例 | 30 |  |
| ponderosaPine | 西黄松（%）：估计为树冠被 Pinus ponderosa 覆盖的比例 | 30 |  |
| prcB | 阔叶树覆盖百分比（PrcB） | 30 |  |
| prcC | 其他针叶树覆盖百分比（PrcC） | 30 |  |
| tamarack | 落叶松（%）：估计为树冠被 Larix laricina 覆盖的比例 | 30 |  |
| whiteRedPine | 白松与红松（%）：估计为树冠被 Pinus strobus 与 Pinus resinosa 覆盖的比例 | 30 |  |
| articExtrapolationArea | 标记北极不可靠外推像元的标志 | 30 |  |

## 能拿来做什么

- 做加拿大森林属性制图。
- 分析树种组成与生物量。
- 为森林清查提供空间化产品。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/gcpm041u-lemur/assets/scanfi_v12/SCANFI_v1_2');
```

- 数据集编号（Earth Engine ID）：`projects/gcpm041u-lemur/assets/scanfi_v12/SCANFI_v1_2`
- 提供方：NRCan、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gcpm041u-lemur_assets_scanfi_v12_SCANFI_v1_2

## 许可与引用

- 许可：OGL-Canada-2.0
- 关键词：canada, forest, forest-biomass, tree-cover
- 数据引用：Guindon L., Villemaire P., Correia D.L.P., Manka F., Lacarte S., Smiley B. 2023.
SCANFI: Spatialized CAnadian National Forest Inventory data product.
Natural Resources Canada, Canadian Forest Service, Laurentian Forestry Centre, Quebec, Canada.
[https://doi.org/10.23687/18e6a919-53fd-41ce-b4e2-44a9707c52dc](https://doi.org/10.23687/18e6a919-53fd-41ce-b4e2-44a9707c52dc)

Guindon, L., Manka, F., Correia, D.L.P., Villemaire, P., Smiley, B., Bernier, P., Gauthier, S., Beaudoin, A., Boucher, J., and Boulanger, Y. 2024.
A new approach for Spatializing the Canadian National Forest Inventory (SCANFI) using Landsat dense time series. Can. J. For. Res.
[https://doi.org/10.1139/cjfr-2023-0118](https://doi.org/10.1139/cjfr-2023-0118)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
