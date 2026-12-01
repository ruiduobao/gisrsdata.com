---
title: "地球延时摄影 v0"
date: 2026-11-03 12:00:00
permalink: /pages/4f1740e6/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "copernicus"
  - "global"
  - "google"
  - "landsat-derived"
  - "satellite-imagery"
  - "sentinel2-derived"
---

# 地球延时摄影 v0

<!-- imgpipe:hero -->
![地球延时摄影 v0 示例图](/img/datasets/4f1740e6.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/ee-earth-timelapse/assets/annual），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Earth Timelapse v0

## 这是什么数据

地球延时摄影（Earth Timelapse）数据集提供跨越 1984 至 2022 年的行星变化的四十年视觉记录。该数据集由 Google 从 NASA/USGS Landsat 任务（Landsat 4、5、7、8 与 9）与 ESA 哥白尼 Sentinel-2 星座获取的 PB 级星载观测合成，以年度镶嵌图形式提供，供视觉解译。

年度镶嵌图是全球完整、空隙填补、水掩膜的视觉底图，驱动公共 Google Earth Timelapse 交互查看器。1999 年前观测空洞使用跨相邻有效观测年份的像元级时间线性回归插值平滑重建。开阔海洋水域被替换为风格化的 NOAA ETOPO1 晕渲测深与全球水掩膜（使用 Hansen GFC 与 MOD44W 数据集）。这些数据适合：视觉解译、教育叙事、底图制图或定制视频导出。

注意：RGB 波段包含由大气顶（TOA）反射率导出的视觉归一化 8 位值（从 [0.02, 0.50] 对比度拉伸、gamma 1.7，并与 MODIS BRDF 基线匹配），不是地表反射率。不推荐将 Timelapse 用于定量辐射分析。

数据特征、处理与局限的更多细节见 [Timelapse 开发者文档](https://developers.google.com/earth-engine/timelapse/about)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：1984 年至 2022 年（逐年）；分辨率：30 米。
- 时间范围：1984-01-01 至 2022-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| red | 由 TOA 反射率导出的视觉归一化 8 位红值（最小 0.02，最大 0.50，gamma 1.7，与 MODIS BRDF 匹配；非地表反射率）。 | 30 |  |
| green | 由 TOA 反射率导出的视觉归一化 8 位绿值（最小 0.02，最大 0.50，gamma 1.7，与 MODIS BRDF 匹配；非地表反射率）。 | 30 |  |
| blue | 由 TOA 反射率导出的视觉归一化 8 位蓝值（最小 0.02，最大 0.50，gamma 1.7，与 MODIS BRDF 匹配；非地表反射率）。 | 30 |  |

## 能拿来做什么

- 做地表变化的视觉解译与教育展示。
- 制作变化延时视频。
- 做可视化底图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/ee-earth-timelapse/assets/annual');
```

- 数据集编号（Earth Engine ID）：`projects/ee-earth-timelapse/assets/annual`
- 提供方：Google Earth Outreach、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_ee-earth-timelapse_assets_annual

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：copernicus, global, google, landsat-derived, satellite-imagery, sentinel2-derived
- 数据引用：Google Earth Timelapse (Google, Landsat, Copernicus). [Online](https://developers.google.com/earth-engine/timelapse/about)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [2000 年格陵兰镶嵌影像——格陵兰冰制图项目（GIMP）](/pages/c8cdeaa2/)
- [ALOS AVNIR-2 正射影像（ORI）](/pages/d4abf354/)
- [ALOS-2 PALSAR-2 条带模式 2.1 级产品（2024 年 1 月能登地震应急观测）](/pages/b836b19e/)
- [ASTER L1T 辐射亮度影像](/pages/b48e6fb4/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
