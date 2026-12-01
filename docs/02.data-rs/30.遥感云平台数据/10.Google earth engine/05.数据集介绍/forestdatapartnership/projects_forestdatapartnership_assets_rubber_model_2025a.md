---
title: "橡胶树概率模型 2025a [已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/d87a4a91/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "agriculture"
  - "biodiversity"
  - "conservation"
  - "crop"
  - "eudr"
  - "landuse"
  - "plantation"
  - "rubber"
---

# 橡胶树概率模型 2025a [已弃用]

<!-- imgpipe:hero -->
![橡胶树概率模型 2025a [已弃用] 示例图](/img/datasets/d87a4a91.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/forestdatapartnership/assets/rubber/model_2025a），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Rubber Tree Probability model 2025a [deprecated]

## 这是什么数据

此影像集合提供基础区域被该商品占据的估计逐像元概率。概率估计以 10 米分辨率提供，由机器学习模型生成。细节见 GitHub 上 [森林数据伙伴关系仓库](https://github.com/google/forest-data-partnership/tree/main) 的技术文档。

此影像集合的主要目的是支持 [森林数据伙伴关系](https://www.forestdatapartnership.org/) 的使命，该伙伴关系旨在通过协作改进全球监测、供应链追踪与恢复，制止并逆转商品生产导致的森林损失。

此数据集目前覆盖以下国家：泰国、印度尼西亚、越南、科特迪瓦、中国、马来西亚、巴西、墨西哥与斯里兰卡。

此社区数据产品旨在随时间演进，因为社区提供更多数据、生产地图所用的模型持续改进。若你想提供一般反馈或附加数据集来改进这些图层，请通过 [此表单](https://goo.gle/fdap-data) 联系。

局限：模型产出限于选定国家，为 2020 与 2023 年的日历年合成。产出的并非所有区域都有训练数据良好表示。精度以聚合形式报告，将随地理与用户选择的阈值变化。基于数据可用性、跨轨不均匀性或云量的传感器伪影可能在产出概率中视觉可见，并在某些阈值导致分类错误。

更多信息请见此 [GitHub README](https://github.com/google/forest-data-partnership/tree/main/models/model_2025a)。

**注意，此数据集对 Earth Engine 的商业用户有单独的使用条款。请见「使用条款」标签了解细节。**

更多信息请见此 [GitHub README](https://github.com/google/forest-data-partnership/tree/main/models/model_2025a)。

2025a 与 2025b 版本之间的区别是，2025b 版本基于 AlphaEarth Foundations 卫星嵌入，这使 2025b 相对于 2025a 能扩大地理与时间覆盖。此外，2025b 包括附加输入数据与演进的输入数据处理管道。注意 2025a 模型在某些情境下可能表现更好。

## 覆盖范围与时间

- 覆盖范围：空间：nine rubber-producing countries；时间：2020 年与 2023 年；分辨率：10 米。
- 时间范围：2020-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 10 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| probability | 该像元在给定年份包含橡胶树的概率。 | 10 |  |

## 能拿来做什么

- 做商品作物种植概率制图。
- 为欧盟毁林法规（EUDR）合规提供监测。
- 追踪商品供应链的毁林风险。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/forestdatapartnership/assets/rubber/model_2025a');
```

- 数据集编号（Earth Engine ID）：`projects/forestdatapartnership/assets/rubber/model_2025a`
- 提供方：Produced by Google for the Forest Data Partnership、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_forestdatapartnership_assets_rubber_model_2025a

## 许可与引用

- 许可：various
- 关键词：agriculture, biodiversity, conservation, crop, eudr, landuse, plantation, rubber
- 数据引用：Forest Data Partnership. 2025. Community models 2025a. [Online](https://github.com/google/forest-data-partnership/tree/main/models/model_2025a/README.md)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [Cocoa Probability model 2026a](/pages/5f7313e9/)
- [Coffee Probability model 2026a](/pages/0f1e433c/)
- [Palm Probability model 2026a](/pages/9eb19591/)
- [Rubber Probability model 2026a](/pages/e0b3ddaa/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
