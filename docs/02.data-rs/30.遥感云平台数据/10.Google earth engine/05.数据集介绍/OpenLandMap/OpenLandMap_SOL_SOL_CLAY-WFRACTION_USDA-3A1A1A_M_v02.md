---
title: "OpenLandMap 黏粒含量"
date: 2026-11-03 12:00:00
permalink: /pages/f45c0586/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "clay"
  - "envirometrix"
  - "opengeohub"
  - "openlandmap"
  - "soil"
  - "usda"
---

# OpenLandMap 黏粒含量

<!-- imgpipe:hero -->
![OpenLandMap 黏粒含量 示例图](/img/datasets/f45c0586.jpg)

*示例图来源：Google Earth Engine 官方数据目录（OpenLandMap/SOL/SOL_CLAY-WFRACTION_USDA-3A1A1A_M/v02），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：OpenLandMap Clay Content

## 这是什么数据

250 米分辨率、6 个标准深度（0、10、30、60、100 与 200 厘米）的黏粒含量 %（kg / kg）

基于全球土壤剖面与样本汇编的机器学习预测。处理步骤在 [此处](https://gitlab.com/openlandmap/global-layers/tree/master/soil) 详细说明。不包括南极洲。

要在 Earth Engine 之外访问与可视化地图，使用 [此页面](https://opengeohub.org/about-openlandmap)。

如果您发现 LandGIS 地图中的错误、伪影或不一致，或有问题，请使用以下渠道：

## 覆盖范围与时间

- 覆盖范围：空间：全球（不含南极洲）；时间：1950 年至 2018 年；分辨率：250 米。
- 时间范围：1950-01-01 至 2018-01-01

## 分辨率与规格

- 空间分辨率：约 250 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| b0 | 0 厘米深度的黏粒含量 | 250 |  |
| b10 | 10 厘米深度的黏粒含量 | 250 |  |
| b30 | 30 厘米深度的黏粒含量 | 250 |  |
| b60 | 60 厘米深度的黏粒含量 | 250 |  |
| b100 | 100 厘米深度的黏粒含量 | 250 |  |
| b200 | 200 厘米深度的黏粒含量 | 250 |  |

## 能拿来做什么

- 作为全球气候与土地系统分析的基础图层。
- 为生态、水文与土壤建模提供环境变量。
- 与其他全球格网产品做对比与融合。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('OpenLandMap/SOL/SOL_CLAY-WFRACTION_USDA-3A1A1A_M/v02');
```

- 数据集编号（Earth Engine ID）：`OpenLandMap/SOL/SOL_CLAY-WFRACTION_USDA-3A1A1A_M/v02`
- 提供方：EnvirometriX Ltd、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_CLAY-WFRACTION_USDA-3A1A1A_M_v02
*  [Technical issues and questions about the code](https://gitlab.com/openlandmap/global-layers/issues)
*  [General questions and comments](https://disqus.com/home/forums/landgis/)

## 许可与引用

- 许可：CC-BY-SA-4.0
- 关键词：clay, envirometrix, opengeohub, openlandmap, soil, usda
- 数据引用：Tomislav Hengl. (2018). Clay content in % (kg / kg) at 6 standard depths (0, 10, 30, 60, 100 and 200 cm) at 250 m resolution (Version v02) [Data set].
[10.5281/zenodo.1476854](https://doi.org/10.5281/zenodo.1476854)

- DOI：10.5281/zenodo.1476854

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [OpenLandMap Predicted Hapludalfs Probability](/pages/ef97e31c/)
- [OpenLandMap Sand Content](/pages/9cc6623a/)
- [OpenLandMap Soil Bulk Density](/pages/df36abab/)
- [OpenLandMap Soil Organic Carbon Content](/pages/5e17d7ce/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
