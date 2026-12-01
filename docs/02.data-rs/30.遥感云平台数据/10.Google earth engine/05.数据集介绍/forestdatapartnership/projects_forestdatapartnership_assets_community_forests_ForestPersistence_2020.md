---
title: "森林持续性 v0"
date: 2026-11-03 12:00:00
permalink: /pages/13d9f4f6/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "biodiversity"
  - "conservation"
  - "deforestation"
  - "eudr"
  - "forest-biomass"
  - "primary-forest"
  - "undisturbed-forest"
---

# 森林持续性 v0

<!-- imgpipe:hero -->
![森林持续性 v0 示例图](/img/datasets/13d9f4f6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/forestdatapartnership/assets/community_forests/ForestPersistence_2020），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Forest Persistence v0

## 这是什么数据

此影像提供逐像元得分（在 [0, 1] 内），指示像元区域在 2020 年是否被未扰动森林占据。

这些得分以 30 米分辨率提供，由证据汇合方法生成，将多个森林覆盖数据集合并为对未扰动森林存在的连续支持水平，未扰动森林定义为「没有明显可见的人类活动迹象、生态过程未受显著干扰」的自然再生森林，或「主要由通过自然再生建立的树木组成」的森林。此数值支持称为 ForestPersistence，由一组为描述森林扰动与管理历史能力而选择的现有数据集的集合创建，与定义一致。

此社区数据产品旨在随时间演进，因为社区提供更多数据、生产地图所用的模型持续改进。要对此集合提供基于地图的反馈，请见我们的 [Collect Earth Online 实例](https://app.collect.earth/collection?projectId=50862) 并遵循 [这些说明](https://collect-earth-online-doc.readthedocs.io/en/latest/collection/simplified.html)。

若你想提供一般反馈或附加数据集来改进这些图层，请通过 [此表单](https://goo.gle/fdap-data) 联系。

此数据集的更多信息见 Google 森林数据伙伴关系 GitHub 站点上的 [README](https://github.com/google/forest-data-partnership/tree/main/models/model_2024a/forests)。森林数据伙伴关系的更多信息见 [森林数据伙伴关系网站](https://www.forestdatapartnership.org/)。

**局限**：地理范围限于纬度 ±80 度与 2020 日历年。并非所有地理区域都有同等表示。例如，中国、俄罗斯、澳大利亚、新西兰与其他国家在集合中缺乏区域特定数据集。北方森林可能表示不佳。此数据集由现有数据集构建，与这些数据集关联的任何局限与错误都可能存在。Landsat TimeLapse 是 Google 开发的产品，先前未与 LandTrendr 一起使用过。与 2020 年重合的这些森林覆盖类型的概率样本不可用，使精度难以评估。

## 覆盖范围与时间

- 覆盖范围：空间：全球（纬度 ±80 度）；时间：2020 年；分辨率：30 米。
- 时间范围：2020-01-01 至 2020-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| value | 指示像元在 2020 年被未扰动森林占据的数值支持的值。 | 30 |  |

## 能拿来做什么

- 做未扰动森林识别与制图。
- 为欧盟毁林法规（EUDR）提供森林基线。
- 评估原始森林分布。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/forestdatapartnership/assets/community_forests/ForestPersistence_2020');
```

- 数据集编号（Earth Engine ID）：`projects/forestdatapartnership/assets/community_forests/ForestPersistence_2020`
- 提供方：Produced by Google for the Forest Data Partnership、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_forestdatapartnership_assets_community_forests_ForestPersistence_2020

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：biodiversity, conservation, deforestation, eudr, forest-biomass, primary-forest, undisturbed-forest
- 数据引用：[Forest Data Partnership](https://github.com/google/forest-data-partnership/tree/main/models/model_2024a/forests)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)
- [ECOSTRESS 分片辅助 NDVI 与反照率 L2 全球 70 米 V002](/pages/a7bebe55/)
- [ECOSTRESS 地表温度与发射率 L2 全球 70 米 V002](/pages/f726b0e6/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
