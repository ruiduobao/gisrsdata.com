---
title: "VNP14A1.002：热异常/火逐日三级全球 1 千米 SIN 格网"
date: 2026-11-03 12:00:00
permalink: /pages/ef413f33/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "fire"
  - "land"
  - "nasa"
  - "noaa"
  - "surface"
  - "viirs"
---

# VNP14A1.002：热异常/火逐日三级全球 1 千米 SIN 格网

<!-- imgpipe:hero -->
![VNP14A1.002：热异常/火逐日三级全球 1 千米 SIN 格网 示例图](/img/datasets/ef413f33.jpg)

*示例图来源：Google Earth Engine 官方数据目录（NASA/VIIRS/002/VNP14A1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：VNP14A1.002: Thermal Anomalies/Fire Daily L3 Global 1km SIN Grid

## 这是什么数据

逐日 Suomi 国家极轨伙伴 NASA 可见光红外成像辐射计套件（VIIRS）热异常/火（VNP14A1）版本 1 数据产品提供活火与其他热异常的逐日信息。VNP14A1 数据产品是全球 1 千米格网合成，由逐日（24 小时）时段内从 VIIRS 750 米波段探测的火像元组成。VNP14 数据产品仿照中分辨率成像光谱仪（MODIS）热异常/火产品套件设计。

## 覆盖范围与时间

- 覆盖范围：覆盖范围：全球；时间范围：2012 年至 2026 年；分辨率：1,000 米。
- 时间范围：2012-01-19 至 2026-10-30

## 分辨率与规格

- 空间分辨率：约 1,000 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| FireMask | 火的置信度。 | 1000 |  |
| MaxFRP | 最大火辐射功率。 | 1000 |  |
| QA | 全球地表物候质量控制。 | 1000 |  |
| sample | 条带内的样本编号。 | 1000 |  |

## 能拿来做什么

- 活火与热异常监测
- 火灾管理
- 火烧迹地研究

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('NASA/VIIRS/002/VNP14A1');
```

- 数据集编号（Earth Engine ID）：`NASA/VIIRS/002/VNP14A1`
- 提供方：NASA LP DAAC at the USGS EROS Center、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/NASA_VIIRS_002_VNP14A1
* [User's Guide](https://lpdaac.usgs.gov/documents/427/VNP14_User_Guide_V1.pdf)
* [Algorithm Theoretical Basis Document (ATBD)](https://lpdaac.usgs.gov/documents/427/VNP14_User_Guide_V1.pdf)
* [General Documentation](https://lpdaac.usgs.gov/products/vnp14a1v002/)
* [Land Product Quality Assessment website](https://landweb.modaps.eosdis.nasa.gov/browse?sensor=VIIRS&sat=SNPP)

## 许可与引用

- 许可：proprietary
- 关键词：fire, land, nasa, noaa, surface, viirs
- 数据引用：Please visit [LP DAAC 'Citing Our Data' page](https://lpdaac.usgs.gov/citing_our_data)
for information on citing LP DAAC datasets.

- DOI：10.5067/VIIRS/VNP14A1.002

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [VNP64A1.002：火烧迹地月度四级全球 500 米 SIN 格网](/pages/49ac0524/)
- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)
- [GOES-16 FDCC 系列 ABI 二级火/热点特征 CONUS](/pages/fdfe82fc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
