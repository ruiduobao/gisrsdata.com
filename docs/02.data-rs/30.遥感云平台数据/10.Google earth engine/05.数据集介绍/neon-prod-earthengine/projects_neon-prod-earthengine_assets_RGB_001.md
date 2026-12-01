---
title: "NEON RGB 相机影像"
date: 2026-11-03 12:00:00
permalink: /pages/703789c5/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "airborne"
  - "forest"
  - "highres"
  - "neon"
  - "orthophoto"
  - "orthophotos"
  - "rgb"
  - "vegetation"
---

# NEON RGB 相机影像

<!-- imgpipe:hero -->
![NEON RGB 相机影像 示例图](/img/datasets/703789c5.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/neon-prod-earthengine/assets/RGB/001），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NEON RGB Camera Imagery

## 这是什么数据

高分辨率红-绿-蓝（RGB）正射校正相机影像，镶嵌并使用最近邻重采样输出到固定的均匀空间格网；空间分辨率 0.1 米。数码相机是 NEON 机载观测平台（AOP）仪器套件的一部分，该套件还包括全波形激光雷达系统与 NEON 成像光谱仪。在正射校正过程中，数字影像被重映射到与同时获取的激光雷达与成像光谱仪数据相同的地理投影。所得影像与正射校正的光谱仪与激光雷达影像共享相同的地图投影格网空间。由于数码相机影像以比成像光谱仪数据更高的空间分辨率获取，它可帮助识别光谱仪影像中的要素，包括指示土地利用变化的人造要素（如道路、栅栏线与建筑）。GEE 中的可用性可能不代表 NEON 数据门户（下文链接）中的完整可用性。附加站点与年份可应请求添加到 GEE，发送电子邮件至 listaopgee@battelleecology.org。

更多细节见 [NEON 数据产品 DP3.30010.001](https://data.neonscience.org/data-products/DP3.30010.001)。

文档：[NEON DP3.30010.001 相机影像镶嵌快速入门指南](https://data.neonscience.org/api/v0/documents/quick-start-guides/NEON.QSG.DP3.30010.001v1?inline=true&fallback=html)

从探索 [GEE 中 AOP 数据入门教程系列](https://www.neonscience.org/resources/learning-hub/tutorials/intro-aop-data-google-earth-engine-tutorial-series) 开始。

在 [NEON AOP GEE 数据查看器应用](https://neon-prod-earthengine.projects.earthengine.app/view/neon-aop-gee-data-viewer---desktop) 中浏览 AOP 数据并与之交互。

## 覆盖范围与时间

- 覆盖范围：空间：美国 NEON 站点；时间：2013 年至 2026 年；分辨率：0.1 米。
- 时间范围：2013-01-01 至 2026-05-14

## 分辨率与规格

- 空间分辨率：约 0.1 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| R | 红 | 0.1 |  |
| G | 绿 | 0.1 |  |
| B | 蓝 | 0.1 |  |

## 能拿来做什么

- 做 NEON 站点生态遥感分析。
- 为植被与地形研究提供机载观测数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/neon-prod-earthengine/assets/RGB/001');
```

- 数据集编号（Earth Engine ID）：`projects/neon-prod-earthengine/assets/RGB/001`
- 提供方：NEON、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_neon-prod-earthengine_assets_RGB_001

## 许可与引用

- 许可：CC0-1.0
- 关键词：airborne, forest, highres, neon, orthophoto, orthophotos, rgb, vegetation
- 数据引用：See [NEON citation guidelines](https://www.neonscience.org/data-samples/guidelines-policies/citing)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [NEON Canopy Height Model (CHM)](/pages/99d51ae1/)
- [NEON Canopy Nitrogen Content (CNC)](/pages/367cdba3/)
- [NEON Surface Bidirectional Reflectance](/pages/5eca6c2f/)
- [NEON Surface Directional Reflectance](/pages/9b88087a/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
