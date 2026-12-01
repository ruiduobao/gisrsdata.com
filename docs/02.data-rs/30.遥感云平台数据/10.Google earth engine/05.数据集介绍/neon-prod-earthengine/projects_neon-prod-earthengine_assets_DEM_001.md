---
title: "NEON 数字高程模型（DEM）"
date: 2026-11-03 12:00:00
permalink: /pages/a7f5a8f5/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "airborne"
  - "dem"
  - "elevation-topography"
  - "forest"
  - "highres"
  - "lidar"
  - "neon"
  - "vegetation"
---

# NEON 数字高程模型（DEM）

<!-- imgpipe:hero -->
![NEON 数字高程模型（DEM） 示例图](/img/datasets/a7f5a8f5.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/neon-prod-earthengine/assets/DEM/001），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NEON Digital Elevation Model (DEM)

## 这是什么数据

源自 [NEON 激光雷达数据](https://www.neonscience.org/data-collection/lidar) 的地表（DSM）与地形（DTM）数字模型。DSM：地表要素（有植被与人造结构的地形信息）。DTM：裸地高程（去除植被与人造结构的地形信息）。影像以米为单位（平均海平面以上），镶嵌到 1 米分辨率的空间均匀格网。GEE 中的可用性可能不代表 NEON 数据门户（下文链接）中的完整可用性。附加站点与年份可应请求添加到 GEE，发送电子邮件至 listaopgee@battelleecology.org。

更多细节见 [NEON 数据产品 DP3.30024.001](https://data.neonscience.org/data-products/DP3.30024.001)。

文档：[高程——激光雷达（DP3.30024.001）快速入门指南](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30024.001v1?inline=true&fallback=html)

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
| DTM | 数字地形模型 | 1 |  |
| DSM | 数字地表模型 | 1 |  |

## 能拿来做什么

- 做 NEON 站点生态遥感分析。
- 为植被与地形研究提供机载观测数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/DEM/001');
```

- 数据集编号（Earth Engine ID）：`projects/neon-prod-earthengine/assets/DEM/001`
- 提供方：NEON、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_DEM_001

## 许可与引用

- 许可：CC0-1.0
- 关键词：airborne, dem, elevation-topography, forest, highres, lidar, neon, vegetation
- 数据引用：See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [ArcticDEM 条带](/pages/c2e20357/)
- [ArcticDEM 镶嵌 V4.1](/pages/7ffa5c19/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
