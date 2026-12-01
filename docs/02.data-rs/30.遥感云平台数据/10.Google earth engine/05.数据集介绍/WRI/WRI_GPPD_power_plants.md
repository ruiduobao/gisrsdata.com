---
title: "全球发电厂数据库"
date: 2026-11-03 12:00:00
permalink: /pages/701c4f84/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "energy"
  - "infrastructure"
  - "infrastructure-boundaries"
  - "power"
  - "power-plants"
  - "table"
  - "wri"
---

# 全球发电厂数据库

<!-- imgpipe:hero -->
![全球发电厂数据库 示例图](/img/datasets/701c4f84.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/GPPD/power_plants），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Global Power Plant Database

## 这是什么数据

全球发电厂数据库是一个关于世界各地发电厂的综合开源数据库。它集中发电厂数据，使其更易于导航、比较与得出洞见。每个发电厂都做了地理定位，条目包含电厂容量、发电量、所有权与燃料类型信息。截至 2018 年 6 月，该数据库包括来自 164 个国家的约 28,500 座发电厂。它将随数据可用持续更新。

数据集创建的方法见世界资源研究所出版物 [《全球发电厂数据库》](https://www.wri.org/publication/global-power-plant-database)。

数据集创建的关联代码见 [GitHub](https://github.com/wri/global-power-plant-database)。数据库的最新前沿版本（可能与 Earth Engine 中的发布有实质差异）也在 GitHub 上提供。

若你使用此数据集，提供方（WRI）要求你 [登记你的使用](https://goo.gl/ivTvkd)，并（可选）注册接收更新通知。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2018 年；类型：矢量/表格。
- 时间范围：2018-06-11 至 2018-06-11

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| country | STRING | 符合 ISO 3166-1 alpha-3 规范的 3 字符国家代码 |
| country_lg | STRING | 国家称号的长形式 |
| name | STRING | 发电厂的名称或标题，一般为罗马化形式 |
| gppd_idnr | STRING | 发电厂的 10 或 12 字符标识符 |
| capacitymw | DOUBLE | 发电容量（兆瓦） |
| latitude | DOUBLE | 地理位置（十进制度） |
| longitude | DOUBLE | 地理位置（十进制度） |
| fuel1 | STRING | 用于发电或出口的能源 |
| fuel2 | STRING | 用于发电或出口的能源 |
| fuel3 | STRING | 用于发电或出口的能源 |
| fuel4 | STRING | 用于发电或出口的能源 |
| comm_year | STRING | 电厂运行年份，有数据时按机组容量加权 |
| owner | STRING | 发电厂的主要股东，一般为罗马化形式 |
| source | STRING | 报告数据的实体，可以是组织、报告或文档，一般为罗马化形式 |
| url | STRING | 与「source」字段对应的网络文档 |
| src_latlon | STRING | 地理位置信息的出处 |
| cap_year | DOUBLE | 报告容量信息的年份 |
| gwh_2013 | DOUBLE | 2013 年报告的发电量（吉瓦时） |
| gwh_2014 | DOUBLE | 2014 年报告的发电量（吉瓦时） |
| gwh_2015 | DOUBLE | 2015 年报告的发电量（吉瓦时） |
| gwh_2016 | DOUBLE | 2016 年报告的发电量（吉瓦时） |
| gwh_estimt | DOUBLE | 2015 年估算的年发电量（吉瓦时） |

## 能拿来做什么

- 做全球电力基础设施分析。
- 比较各国发电容量与燃料结构。
- 为能源转型研究提供电厂清单。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WRI/GPPD/power_plants');
```

- 数据集编号（Earth Engine ID）：`WRI/GPPD/power_plants`
- 提供方：World Resources Institute、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_GPPD_power_plants

## 许可与引用

- 许可：CC-BY-4.0
- 关键词：energy, infrastructure, infrastructure-boundaries, power, power-plants, table, wri
- 数据引用：Global Energy Observatory, Google, KTH Royal Institute of Technology in
Stockholm, University of Groningen, World Resources Institute. 2018. Global
Power Plant Database. Published on Resource Watch and Google Earth Engine;
[https://resourcewatch.org/](https://resourcewatch.org/)
[https://earthengine.google.com/](https://earthengine.google.com/)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2018-06-11 至 2018-06-11。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：[CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0.html)〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = 1.1.0。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：World Resources Institute（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GPPD_power_plants.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [GHSL：全球住区特征（10 米）2018（P2023A）](/pages/465f5706/)
- [GHSL：全球建成区表面 10 米（P2023A）](/pages/a10e4a06/)
- [GHSL：全球建成区表面 1975–2030（P2023A）](/pages/9724c860/)
- [GHSL：城市化程度 1975–2030 V2-0（P2023A）](/pages/5396cca7/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
