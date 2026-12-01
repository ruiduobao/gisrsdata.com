---
title: "美国干旱监测"
date: 2026-11-03 12:00:00
permalink: /pages/74eaf939/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "drought"
  - "ndmc"
  - "noaa"
  - "precipitation"
  - "usda"
---

# 美国干旱监测

<!-- imgpipe:hero -->
![美国干旱监测 示例图](/img/datasets/74eaf939.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/sat-io/open-datasets/us-drought-monitor），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：United States Drought Monitor

## 这是什么数据

美国干旱监测是一张每周四发布的地图，显示美国处于干旱中的部分。地图使用五个分类：异常干燥（D0），显示可能进入或正在走出干旱的区域，以及四个干旱级别：中度（D1）、严重（D2）、极端（D3）与异常（D4）。干旱监测自 1999 年创立以来一直是团队努力的成果，由内布拉斯加大学林肯分校的国家干旱减灾中心（NDMC）、国家海洋与大气管理局（NOAA）与美国农业部（USDA）联合生产。NDMC 托管干旱监测的网站与相关数据，并向 NOAA、USDA 与其他机构提供地图与数据。它在 droughtmonitor.unl.edu 免费提供。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2000 年至 2026 年（每周）；分辨率：250 米。
- 时间范围：2000-01-04 至 2026-10-20

## 分辨率与规格

- 空间分辨率：约 250 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| DM | 干旱类别 | 250 |  |

## 能拿来做什么

- 做美国干旱监测。
- 为农业与水资源管理提供干旱分级数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/sat-io/open-datasets/us-drought-monitor');
```

- 数据集编号（Earth Engine ID）：`projects/sat-io/open-datasets/us-drought-monitor`
- 提供方：National Drought Mitigation Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_sat-io_open-datasets_us-drought-monitor

## 许可与引用

- 许可：proprietary
- 关键词：drought, ndmc, noaa, precipitation, usda
- 数据引用：National Drought Mitigation Center; U.S. Department of Agriculture; National Oceanic and Atmospheric Administration (2023). United States Drought Monitor. University of Nebraska-Lincoln. https://droughtmonitor.unl.edu/. Accessed 2023-09-17


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（3.0 版）](/pages/babe4e05/)
- [CHIRPS 降水逐日再分析：气候危害中心带站点的红外降水（3.0 版，基于 ERA5）](/pages/11a19c2e/)
- [CHIRPS 降水逐日近实时：气候危害中心带站点的红外降水（3.0 版，基于 IMERG）](/pages/09ea3f30/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
