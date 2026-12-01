---
title: "棕榈概率 v20240312 [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/75b93d37/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "biodiversity"
  - "conservation"
  - "crop"
  - "deforestation"
  - "eudr"
  - "landuse"
  - "palm"
  - "plantation"
---

# 棕榈概率 v20240312 [已弃用]

<!-- imgpipe:hero -->
![棕榈概率 v20240312 [已弃用] 示例图](/img/datasets/75b93d37.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/forestdatapartnership/assets/community_palm/20240312），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Palm Probability v20240312 [deprecated]

## 这是什么数据

此影像集合提供基础区域被棕榈占据的逐像元概率。

这些概率估计以 10 米分辨率提供，由机器学习模型生成。已知棕榈与非棕榈的标注示例由森林数据伙伴关系的社区贡献者提供。预测器是由 Sentinel-1、Sentinel-2 与 ALOS DSM 提供的公开卫星影像构建的年度合成。概率预测针对单个年份提供，由集合中每景影像的开始与结束时间表示。对初始版本，包括基于 2020 年影像与 2023 年影像镶嵌的预测。方法见 [此预印本](https://goo.gle/a_community_palm_model)。

此社区数据产品旨在随时间演进，因为社区提供更多数据、生产地图的社区模型持续改进。若你想对这些图层提供反馈，请访问我们的 [Collect Earth Online](https://app.collect.earth/review-institution?institutionId=2494) 项目做贡献。

若你有兴趣为此努力贡献数据集，[请通过此表单联系](https://goo.gle/fdap-data)。

此数据集对应 GitHub 上 [20240312 模型](https://github.com/google/forest-data-partnership/tree/main/models) 的产出。

森林数据伙伴关系的更多信息见我们的 [网站](https://www.forestdatapartnership.org/)。

## 覆盖范围与时间

- 覆盖范围：空间：热带棕榈种植区；时间：2020 年与 2023 年；分辨率：10 米。
- 时间范围：2020-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 10 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| probability | 该像元在给定年份包含油棕种植园的概率。 | 10 |  |

## 能拿来做什么

- 做商品作物种植概率制图。
- 为欧盟毁林法规（EUDR）合规提供监测。
- 追踪商品供应链的毁林风险。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/forestdatapartnership/assets/community_palm/20240312');
```

- 数据集编号（Earth Engine ID）：`projects/forestdatapartnership/assets/community_palm/20240312`
- 提供方：Produced by Google for the Forest Data Partnership、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_forestdatapartnership_assets_community_palm_20240312

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：agriculture, biodiversity, conservation, crop, deforestation, eudr, landuse, palm, plantation
- 数据引用：N. Clinton, et al. A community palm model. 2024. [Online](https://goo.gle/a_community_palm_model)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Cocoa Probability model 2026a](/pages/5f7313e9/)
- [Coffee Probability model 2026a](/pages/0f1e433c/)
- [Palm Probability model 2026a](/pages/9eb19591/)
- [Rubber Probability model 2026a](/pages/e0b3ddaa/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
