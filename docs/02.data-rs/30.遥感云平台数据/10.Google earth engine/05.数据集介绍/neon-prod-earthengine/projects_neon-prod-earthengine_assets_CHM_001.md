---
title: "NEON 冠层高度模型（CHM）"
date: 2026-11-03 12:00:00
permalink: /pages/99d51ae1/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "airborne"
  - "canopy"
  - "forest"
  - "forest-biomass"
  - "highres"
  - "lidar"
  - "neon"
  - "vegetation"
---

# NEON 冠层高度模型（CHM）

<!-- imgpipe:hero -->
![NEON 冠层高度模型（CHM） 示例图](/img/datasets/99d51ae1.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/neon-prod-earthengine/assets/CHM/001），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NEON Canopy Height Model (CHM)

## 这是什么数据

裸地上方冠层顶部的高度（冠层高度模型；CHM）。CHM 源自 [NEON 激光雷达](https://www.neonscience.org/data-collection/lidar) 点云，通过在激光雷达调查的整个空间域上创建冠层高度估计的连续表面生成。点云被分为表示地面与植被回波的类别。地面分类点用于生成高度归一化点云，提供植被高程的相对估计。随后使用高度归一化的植被点生成无坑表面以生产 CHM。对用 Optech Gemini 激光雷达传感器收集的数据，低于 2 米的任何冠层高度设为零；对 Riegl Q780 与 Optech Galaxy 传感器，低于 0.7 米。数据在 AOP 足迹上镶嵌到 1 米空间分辨率的空间均匀格网。GEE 中的可用性可能不代表 NEON 数据门户（下文链接）中的完整可用性。附加站点与年份可应请求添加到 GEE，发送电子邮件至 listaopgee@battelleecology.org。

更多细节见 [NEON 数据产品 DP3.30015.001](https://data.neonscience.org/data-products/DP3.30015.001)。

文档：[NEON 生态系统结构（DP3.30015.001）快速入门指南](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30015.001v1?inline=true&fallback=html)

从探索 [GEE 中 AOP 数据入门教程系列](https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series) 开始。

在 [NEON AOP GEE 数据查看器应用](https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop) 中浏览 AOP 数据并与之交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国 NEON 站点；时间：2013 年至 2026 年；分辨率：1 米。
- 时间范围：2013-01-01 至 2026-05-14

## 分辨率与规格

- 空间分辨率：约 1 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| CHM | 冠层高度模型 | 1 |  |

## 能拿来做什么

- 做 NEON 站点生态遥感分析。
- 为植被与地形研究提供机载观测数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/CHM/001');
```

- 数据集编号（Earth Engine ID）：`projects/neon-prod-earthengine/assets/CHM/001`
- 提供方：NEON、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_CHM_001

## 许可与引用

- 许可：CC0-1.0
- 关键词：airborne, canopy, forest, forest-biomass, highres, lidar, neon, vegetation
- 数据引用：See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing).

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [NEON Canopy Nitrogen Content (CNC)](/pages/367cdba3/)
- [NEON RGB Camera Imagery](/pages/703789c5/)
- [NEON Surface Bidirectional Reflectance](/pages/5eca6c2f/)
- [NEON Surface Directional Reflectance](/pages/9b88087a/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
