---
title: "Oya：5 公里准全球降水估计"
date: 2026-11-03 12:00:00
permalink: /pages/1f5accf0/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "climate"
  - "geophysical"
  - "gpm"
  - "precipitation"
  - "weather"
---

# Oya：5 公里准全球降水估计

<!-- imgpipe:hero -->
![Oya：5 公里准全球降水估计 示例图](/img/datasets/1f5accf0.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/global-precipitation-nowcast/assets/global_estimation），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Oya: 5km Quasi-Global Precipitation Estimates

## 这是什么数据

Oya 是一个准全球高分辨率降水估计数据集，源自地球静止（GEO）卫星观测。

Oya 模型利用 GEO 卫星星座——包括 GOES-16/18、Meteosat-9/10 与 Himawari-8/9——的可见光与红外（VIS-IR）通道全谱，生成覆盖 60°N 至 60°S 的降水估计。

为解决降雨与无雨事件之间固有的数据不平衡，Oya 采用两阶段深度学习方法。它结合两个 U-Net 模型：一个专用于降水检测，另一个用于定量降水估计（QPE）。模型使用高分辨率 GPM 联合雷达-辐射计算法（CORRA）v07 数据作为真值训练，并用 IMERG-Final 反演预训练以增强稳健性。

在所有降水强度上，Oya 的表现优于现有的业务 GEO 基线，如 PERSIANN DynamicInfrared Rain Rate（PDIR-Now）与对流降雨率（CRR）。它也优于基于被动微波（PMW）的产品如 GPM 多卫星综合反演（IMERG）Early，并与研究级产品 IMERG Final 相当，后者有 3.5 个月延迟。此数据集包括自 2004 年生成的半小时历史记录，空间分辨率 5 公里。

局限：

* 地理衰减：反演精度在热带区最高，随纬度升高而下降。这归因于地球静止卫星视角效应，具体为临边变暗与视差位移。* 地形挑战：模型在干旱与高海拔地区表现下降，尤以青藏高原为著。* 间接观测：作为 IR/VIS 产品，Oya 从云顶属性推断降水，而非直接感知雨滴（如雷达或被动微波仪器那样）。

Google 不承诺此数据集的未来更新。

**注意：相关论文《Oya：用于准确全球降水估计的深度学习》尚未经过正式同行评审。它将很快在 arXiv 发布。**

## 覆盖范围与时间

- 覆盖范围：空间：60°N 至 60°S；时间：2004 年至 2026 年（半小时）；分辨率：5,000 米。
- 时间范围：2004-01-01 至 2026-05-26

## 分辨率与规格

- 空间分辨率：约 5,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| precipitation | 降水估计 | 5000 |  |

## 能拿来做什么

- 做准全球降水估计与监测。
- 为水文与天气分析提供高分辨率降水。
- 评估深度学习降水反演。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/global-precipitation-nowcast/assets/global_estimation');
```

- 数据集编号（Earth Engine ID）：`projects/global-precipitation-nowcast/assets/global_estimation`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_global-precipitation-nowcast_assets_global_estimation

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：climate, geophysical, gpm, precipitation, weather
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [CHIRPS 降水候：气候危害中心带站点的红外降水（2.0 版定版）](/pages/82b64c2f/)
- [CHIRPS 降水候：气候危害中心带站点的红外降水（3.0 版）](/pages/babe4e05/)
- [CHIRPS 降水逐日再分析：气候危害中心带站点的红外降水（3.0 版，基于 ERA5）](/pages/11a19c2e/)
- [CHIRPS 降水逐日近实时：气候危害中心带站点的红外降水（3.0 版，基于 IMERG）](/pages/09ea3f30/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
