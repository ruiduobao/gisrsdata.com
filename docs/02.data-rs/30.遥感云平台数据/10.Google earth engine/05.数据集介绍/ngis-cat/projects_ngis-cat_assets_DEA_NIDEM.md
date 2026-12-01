---
title: "预览：国家潮间带数字高程模型 25m 1.0.0"
date: 2026-11-03 12:00:00
permalink: /pages/79dd3f3f/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "australia"
  - "dem"
  - "elevation-topography"
  - "ga"
---

# 预览：国家潮间带数字高程模型 25m 1.0.0

<!-- imgpipe:hero -->
![预览：国家潮间带数字高程模型 25m 1.0.0 示例图](/img/datasets/79dd3f3f.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/ngis-cat/assets/DEA/NIDEM），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Preview National Intertidal Digital Elevation Model 25m 1.0.0

## 这是什么数据

国家潮间带数字高程模型（NIDEM；Bishop-Taylor 等 2018，2019）是澳大利亚暴露潮间带的大陆尺度高程数据集。NIDEM 提供澳大利亚潮间带沙滩与海岸、潮滩与岩石海岸和礁石的首个三维表示，分辨率 25 米，填补了潮下水深与陆地高程数据可用性之间的关键空白。NIDEM 通过将全球潮汐建模与在数字地球澳大利亚（DEA）平台内管理的 30 年时间序列、经空间与光谱校准的 Landsat 卫星数据存档结合生成。NIDEM 补充现有的潮间带范围产品，并提供数据支持需要更详细理解潮间带三维地形的新用例套件，如水动力建模、海岸风险管理与生态栖息地制图。

更多信息请见 [DEA 潮间带高程](https://cmi.ga.gov.au/data-products/dea/325/dea-intertidal-elevation-landsat#basics)

## 覆盖范围与时间

- 覆盖范围：空间：澳大利亚；时间：1986 年至 2017 年；分辨率：25 米。
- 时间范围：1986-08-16 至 2017-07-31

## 分辨率与规格

- 空间分辨率：约 25 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| nidem | 主要产品：相对建模平均海平面（MSL）的高程（米）。[波段细节](https://cmi.ga.gov.au/data-products/dea/325/dea-intertidal-elevation-landsat#details) | 25 |  |
| nidem_mask | 质量标志。[波段细节](https://cmi.ga.gov.au/data-products/dea/325/dea-intertidal-elevation-landsat#details) | 25 |  |
| nidem_uncertainty | 不确定性（米）。[波段细节](https://cmi.ga.gov.au/data-products/dea/325/dea-intertidal-elevation-landsat#details) | 25 |  |
| nidem_unfiltered | 未清理的高程（米）。[波段细节](https://cmi.ga.gov.au/data-products/dea/325/dea-intertidal-elevation-landsat#details) | 25 |  |

## 能拿来做什么

- 做澳大利亚潮间带地形制图。
- 为海岸风险与水动力建模提供高程数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/ngis-cat/assets/DEA/NIDEM');
```

- 数据集编号（Earth Engine ID）：`projects/ngis-cat/assets/DEA/NIDEM`
- 提供方：Geoscience Australia、NGIS、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_ngis-cat_assets_DEA_NIDEM

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：australia, dem, elevation-topography, ga
- 数据引用：Bishop-Taylor, R., Sagar, S., Lymburner, L., & Beaman, R. J. (2019).
Between the tides: Modelling the elevation of Australia's exposed intertidal
zone at continental scale.  Estuarine, Coastal and Shelf Science, 223,
115-128.
[doi:10.1016/j.ecss.2019.03.006](https://doi.org/10.1016/j.ecss.2019.03.006)

- DOI：10.1016/j.ecss.2019.03.006

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ALOS 全球 30 米 DSM v4.1](/pages/774620fb/)
- [ASTER传感器(TERRA)](/pages/da7fa1/)
- [ArcticDEM 条带](/pages/c2e20357/)
- [ArcticDEM 镶嵌 V4.1](/pages/7ffa5c19/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
