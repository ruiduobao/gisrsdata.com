---
title: "森林类型学（ForTy）2020 v1.0"
date: 2026-11-03 12:00:00
permalink: /pages/0dd1f91c/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "alphaearth-derived"
  - "biodiversity"
  - "climate"
  - "conservation"
  - "deforestation"
  - "eudr"
  - "forest"
  - "forest-biomass"
---

# 森林类型学（ForTy）2020 v1.0

<!-- imgpipe:hero -->
![森林类型学（ForTy）2020 v1.0 示例图](/img/datasets/0dd1f91c.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/nature-trace/assets/forest_typology/forest_typology_2020_v1_0_collection），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Forest Typology (ForTy) 2020 v1.0

## 这是什么数据

森林类型学（ForTy）v1 数据集由 10 米分辨率的全球逐类别概率图组成，覆盖南纬 65° 至北纬 84° 之间所有陆地区域，针对 2020 年。

六类类型学与 FAO 及欧盟毁林法规（EUDR）定义对齐：

* 类别 1——原始林：无可见人类扰动迹象的本地物种天然林。* 类别 2——天然更新林：主要通过天然更新建立的森林，包括从扰动中恢复的次生林与天然更新占主导的混交林。* 类别 3——人工林：主要通过种植或播种建立的森林，经营轮伐期超过 40 年。* 类别 4——种植园林：集约经营的森林，特征为一到两个物种、同龄、规则间距，轮伐期 40 年或更短。* 类别 5——树木作物与农林业：生产木材以外商品的农业种植园（如油棕、橡胶、水果园），包括农林系统。在 EUDR 下分类为农业土地利用。* 类别 6——其他土地：所有非树土地利用、稀疏木本植被（冠层覆盖 < 10%）、其他林地、城市环境中的树木，以及不满足森林阈值的小树斑块。

主要数据记录是一个五波段栅格，包含无符号 8 位整数值（0–250），表示五个森林类型类别各自的量化概率值。第六类（其他土地）的概率以补数获得：p_other = 250 − sum(p_i)。图使用通用横轴墨卡托（UTM）坐标系。

要获得第六类「其他土地」的概率分数，用 250 减去前五个概率之和。类别图可通过将每个像元赋予概率最高的类别（argmax）导出。概率表示使用户能够应用定制阈值、评估预测置信度，并为下游应用计算不确定性估计。

源数据以云优化 GeoTIFF（COG）形式提供，存储在 Google Cloud Storage 的 `gs://nature-trace/export_rasters/forest_typology_2020_v1_0/`。Earth Engine ImageCollection 由这些 COG 支撑。

局限：虽然此图提供有价值的全球基线，用户应意识到几个局限：

* 时间参考日期：图表示截至 2020 年的土地覆盖状态，基于多时相卫星合成。合成期内发生的快速土地利用变化可能未被完全捕捉。* 定义模糊：EUDR 分类所依据的 FAO 定义依赖经营意图与历史，这些不能从卫星影像直接观测。模型从代理指标（光谱特征、冠层结构、空间格局）推断这些类别，在类别边界引入不可约的不确定性。例如，成熟的天然更新（次生）林在光谱与结构上可能与未扰动的原始林无法区分。* 农林业模糊：混合农林系统——树木作物如可可或咖啡生长在本地冠层之下——是最难解析的类别之一。遮荫可可与咖啡农林在某些地区仍可能被误分类为天然林。* 人工林混淆：人工林在所有森林类别中分类精度最低（F1 = 58.2%）。此类别在一端与天然更新林、另一端与种植园林在光谱与结构上相似，导致双向频繁误分类。* 小斑块与阈值冠层覆盖：接近 FAO 森林面积阈值（0.5 公顷）的孤立树斑块与处于冠层覆盖边界（10%）的区域本身就模糊。* 概率校准：逐类别概率表示集成平均的 softmax 产出，未做后验校准。需要良好校准概率做定量风险评估的用户应考虑使用独立参考数据做区域再校准。* 野火：野火之后的土地利用并不总是能确定。* 保守的原始林制图：原始林类别边界在人类基础设施附近保守。由于源自训练数据的空间缓冲效应，模型系统性地将道路、定居点或农业附近的森林边缘排除在原始林类别之外，常将其标为天然更新。* 暂时无林区域：按 FAO 定义，暂时无林区域（如等待重植的近期采伐种植园或扰动后早期恢复的森林）仍视为森林。然而，由于此图依赖单年观测（2020），这些区域可能表现为非森林并被误分类为「其他土地」。* 人工林与种植园代理：人工林与种植园林之间的区别使用 40 年经营轮伐阈值作为代理。真正的 EUDR/FAO 经营强度标准（如同龄级、规则间距）不能从卫星影像直接观测。* 其他林地（OWL）遗漏：EUDR 将「其他林地」（OWL）承认为独立类别，但在此数据集中，OWL 未被解析为单独类别，完全归入「其他土地」类别。* 亚像元异质性：混合像元，特别是在复杂的小农景观中，可降低分类精度。此外，虽然产出为 10 米，模型输入数据的有效分辨率可能粗于 10 米。

## 覆盖范围与时间

- 覆盖范围：空间：全球（65°S 至 84°N）；时间：2020 年；分辨率：10 米。
- 时间范围：2020-01-01 至 2020-12-31

## 分辨率与规格

- 空间分辨率：约 10 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| PrimaryForest | 像元属于原始林类别的量化概率（无符号 8 位整数，0–250）。 | 10 |  |
| NaturallyRegeneratingForest | 像元属于天然更新林类别的量化概率（无符号 8 位整数，0–250）。 | 10 |  |
| PlantedForest | 像元属于人工林类别的量化概率（无符号 8 位整数，0–250）。 | 10 |  |
| PlantationForest | 像元属于种植园林类别的量化概率（无符号 8 位整数，0–250）。 | 10 |  |
| TreeCropsAndAgroforestry | 像元属于树木作物与农林业类别的量化概率（无符号 8 位整数，0–250）。第六类（其他土地）的概率以补数获得：p_other = 250 − 全部五个波段值之和。 | 10 |  |

## 能拿来做什么

- 做全球森林类型分类。
- 为 EUDR 合规提供森林类别概率。
- 区分原始林、人工林与树木作物。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/nature-trace/assets/forest_typology/forest_typology_2020_v1_0_collection');
```

- 数据集编号（Earth Engine ID）：`projects/nature-trace/assets/forest_typology/forest_typology_2020_v1_0_collection`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_nature-trace_assets_forest_typology_forest_typology_2020_v1_0_collection

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：alphaearth-derived, biodiversity, climate, conservation, deforestation, eudr, forest, forest-biomass
- 数据引用：Maxim Neumann, Anton Raichuk, Peter Potapov, Myroslava Lesiv,
Matthew Overlan, Melanie Rey, Ravindran Rajakumar, Michelangelo
Conserva, Radost Stanimirova, Michelle Sims, Sarah Carter,
Elizabeth Goldman, Yuchang Jiang, Linus Scheibenreif, Ivelina
Georgieva, Maria Shchepashchenko, Steffen Fritz, Nicholas Clinton,
Charlotte Stanton, Dan Morris, Drew Purves: "Global forest typology
at 10-meter resolution for forest and land-use monitoring", May 2026
(preprint:
[doi.org/10.31223/X58R27](https://doi.org/10.31223/X58R27)).


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Natural Forests of the World 2020](/pages/ed95a390/)
- [Species Distribution, Australia Mammals](/pages/5f62c483/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
