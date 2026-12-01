---
title: "FORMA 警报阈值"
date: 2026-11-03 12:00:00
permalink: /pages/299d3b97/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "daily"
  - "deforestation"
  - "fire"
  - "forest"
  - "forma"
  - "gfw"
  - "modis"
  - "monitoring"
  - "wri"
---

# FORMA 警报阈值

<!-- imgpipe:hero -->
![FORMA 警报阈值 示例图](/img/datasets/299d3b97.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WRI/GFW/FORMA/thresholds），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：FORMA Alert Thresholds

## 这是什么数据

**WRI 说明**：WRI 决定停止更新 FORMA 警报。目标是简化 [Global Forest Watch](https://www.globalforestwatch.org) 用户体验并减少冗余。我们发现 [Terra-i](http://www.terra-i.org/terra-i.html) 与 [GLAD](https://glad-forest-alert.appspot.com/) 被更频繁地使用。此外，以 GLAD 为标准，发现 Terra-i 在全球范围内优于 FORMA。

FORMA 警报使用两个 MODIS 产品的组合检测：NDVI（归一化植被指数）与 FIRMS（资源管理火灾信息系统）。NDVI 更新每 16 天处理一次，火灾更新每日处理。模型为每个生态组单独开发，将两个输入与采伐面积关联，使用 Hansen 年度树木覆盖损失数据训练模型。符合警报的最低阈值是像元被采伐 25%，但阈值因生态组而异，以尽量减少误报。这里有一个 FORMA 数据集快速入门的 [示例脚本](https://code.earthengine.google.com/f29b1e4360f3fc36847bd789ceeb20f6)。

此影像包含跨越时产生 FORMA 警报的阈值。值等于 max(25,40%*RegionalMax)，其中 RegionalMax 是此生态组中像元的历史最大采伐。

## 覆盖范围与时间

- 覆盖范围：空间：热带森林；时间：2012 年至 2016 年；分辨率：250 米。
- 时间范围：2012-01-01 至 2016-01-01

## 分辨率与规格

- 空间分辨率：约 250 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| delta_bound | 跨越时产生 FORMA 警报的阈值 | 250 |  |

## 能拿来做什么

- 做热带森林采伐近实时警报。
- 监测毁林热点。
- 为森林执法与核查提供线索。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('WRI/GFW/FORMA/thresholds');
```

- 数据集编号（Earth Engine ID）：`WRI/GFW/FORMA/thresholds`
- 提供方：World Resources Institute / Global Forest Watch、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WRI_GFW_FORMA_thresholds

## 许可与引用

- 许可：proprietary
- 关键词：daily, deforestation, fire, forest, forma, gfw, modis, monitoring, wri
> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 波段单位：delta_bound = %。〔来源：STAC summaries.eo:bands 的 gee:units〕
- 精确空间范围：经度 -120° 至 180°，纬度 -50° 至 40°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2012-01-01 至 2016-01-01。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：250 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：Thresholds for FORMA alerts（波段 delta_bound，拉伸 0 – 50）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The FORMA datasets are available without restriction on use or distribution. WRI does request that the user give proper attribution and identify WRI and GFW, where applicable, as the source of the data.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：World Resources Institute / Global Forest Watch（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WRI/WRI_GFW_FORMA_thresholds.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [FORMA Alerts](/pages/d92138fe/)
- [FORMA Raw Output FIRMS](/pages/721e383c/)
- [FIRMS：资源管理火灾信息系统](/pages/4ae50fa9/)
- [FireCCI51：MODIS Fire_cci 过火面积像元产品（5.1 版）](/pages/2a6e2416/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
