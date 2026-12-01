---
title: "HUC12：USGS 流域边界数据集——子分水岭"
date: 2026-11-03 12:00:00
permalink: /pages/9497bce4/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "hydrology"
  - "surface-ground-water"
  - "table"
  - "usgs"
  - "water"
  - "watershed"
  - "wbd"
---

# HUC12：USGS 流域边界数据集——子分水岭

<!-- imgpipe:hero -->
![HUC12：USGS 流域边界数据集——子分水岭 示例图](/img/datasets/9497bce4.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/WBD/2017/HUC12），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：HUC12: USGS Watershed Boundary Dataset of Subwatersheds

## 这是什么数据

流域边界数据集（WBD）是水文单元（HU）数据的综合汇总集合，符合划界与分辨率的国家标准。它定义了地表水汇流到一点的面状范围，但在海岸或湖岸地区可能有多个出口，如 [《国家流域边界数据集联邦标准与程序》](https://pubs.usgs.gov/tm/11/a3) 所述。流域边界仅依据科学的水文原理确定，不偏向任何行政边界或特殊项目，也不偏向特定计划或机构。为 WBD 定义 HU 的意图是建立一个基线排水边界框架，涵盖所有陆地与地表面积。

HU 在美国本土按 1:24,000 比例尺、夏威夷与加勒比按 1:25,000、阿拉斯加按 1:63,360 划定，满足国家地图精度标准（NMAS）。WBD 以定义 HU 边界的多边形表示。HU 被赋予 2 位到 12 位的水文单元代码（HUC）。这些代码描述单元在国家中的位置与层级。HUC 的位数与 WBD 的 6 个详细层级相关：较低层级的多边形覆盖比更高层级更大的面积。层级越高，HUC 位数越多，因为先前层级嵌套其中。

WBD 多边形属性包括 HUC、大小（英亩与平方公里形式）、名称、下游 HUC、流域类型、无贡献区与流量修改。WBD 线属性包含每条边界的最高层级水文单元、线源信息与流量修改。

*由数据提供方计算。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2017 年；类型：矢量/表格。
- 时间范围：2017-04-22 至 2017-04-23

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| areaacres | STRING | 要素面积（英亩） |
| areasqkm | STRING | 要素面积（平方公里） |
| gnis_id | STRING | 将水文单元名称与 GNIS 名称数据库关联的唯一编号（始终为空） |
| loaddate | STRING | 数据载入官方提供方数据库的日期 |
| metasource | STRING | 将要素与元数据表关联的唯一标识符 |
| name | STRING | 水文单元所在地理区域的 GNIS 名称 |
| shape_area | STRING | 要素面积（内部单位平方） |
| shape_leng | STRING | 要素长度（内部单位） |
| sourcedata | STRING | 用于提供更新或更改当前 WBD 所用基础数据类型简述的空间（始终为空） |
| sourcefeat | STRING | 若要素是拆分或合并的结果，标识其父要素（始终为空） |
| sourceorig | STRING | 创建用于改进 WBD 的基础数据的机构说明（始终为空） |
| states | STRING | 水文单元位于或接触的州或外围地区 |
| tnmid | STRING | 在数据库中唯一标识每个要素的 40 字符字段 |
| huc12 | STRING | 唯一水文单元代码 |
| humod | STRING | 水文单元修改属性 |
| hutype | STRING | 12 位水文单元类型属性，是 WBD 标准中官方名称列表中流域类型的单字母缩写 |
| noncontr00 | STRING | 在正常流量条件下不贡献下游径流累积的水文单元面积（英亩）（始终为空） |
| noncontrib | STRING | 在正常流量条件下不贡献下游径流累积的水文单元面积（平方公里）（始终为空） |
| tohuc | STRING | 位于下游、自然接收本单元大部分流量的 12 位水文单元代码 |

| Name         | Level | Digit | HU Code |
|--------------|-------|-------|---------|
| Region       | 1     | 2     | 2       |
| Subregion    | 2     | 4     | 4       |
| Basin        | 3     | 6     | 6       |
| Subbasin     | 4     | 8     | 8       |
| Watershed    | 5     | 10    | 10      |
| Subwatershed | 6     | 12    | 12      |

## 能拿来做什么

- 做美国流域边界与水文单元分析。
- 为水文模型提供流域框架。
- 按 HUC 层级做水资源管理。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USGS/WBD/2017/HUC12');
```

- 数据集编号（Earth Engine ID）：`USGS/WBD/2017/HUC12`
- 提供方：United States Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_WBD_2017_HUC12

## 许可与引用

- 许可：proprietary
- 关键词：hydrology, surface-ground-water, table, usgs, water, watershed, wbd
- 数据引用：Coordinated effort between the United States Department of Agriculture-Natural
Resources Conservation Service (USDA-NRCS), the United States Geological
Survey (USGS), and the Environmental Protection Agency (EPA). The
Watershed Boundary Dataset (WBD) was created from a variety of
sources from each state and aggregated into a standard national
layer for use in strategic planning and accountability. Watershed
Boundary Dataset for HUC# [Online WWW]. Available URL: (https://datagateway.nrcs.usda.gov)
[Accessed 22/04/2017].


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -14.69° 至 71.567°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2017-04-22 至 2017-04-23。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：Most U.S. Geological Survey (USGS) information resides in the public domain and may be used without restriction. Additional information on [Acknowledging or Crediting USGS as Information Source](https://www.usgs.gov/information-policies-and-instructions/crediting-usgs) is available.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：United States Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_WBD_2017_HUC12.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [HUC02: USGS Watershed Boundary Dataset of Regions](/pages/348487a1/)
- [HUC04: USGS Watershed Boundary Dataset of Subregions](/pages/b9192551/)
- [HUC06: USGS Watershed Boundary Dataset of Basins](/pages/3d3c64c9/)
- [HUC08: USGS Watershed Boundary Dataset of Subbasins](/pages/92e609f8/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
