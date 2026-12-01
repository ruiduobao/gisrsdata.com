---
title: "NICFI 卫星数据计划热带森林监测底图——美洲"
date: 2026-11-03 12:00:00
permalink: /pages/918948ff/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "basemaps"
  - "forest"
  - "nicfi"
  - "planet"
  - "satellite-imagery"
  - "sr"
  - "surface-reflectance"
  - "tropics"
---

# NICFI 卫星数据计划热带森林监测底图——美洲

<!-- imgpipe:hero -->
![NICFI 卫星数据计划热带森林监测底图——美洲 示例图](/img/datasets/918948ff.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/planet-nicfi/assets/basemaps/americas），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Americas

## 这是什么数据

此影像集合提供热带高分辨率卫星监测的访问，主要目的是减少与逆转热带森林损失、助力应对气候变化、保护生物多样性、助力森林再生长、恢复与增强，并促进可持续发展，所有这些都必须是非商业使用。

要了解如何访问 Basemaps，遵循[此处的注册说明](https://docs.planet.com/platform/integrations/google-earth-engine/nicfi-gee/)。

NICFI 卫星数据计划镶嵌（也称为 Planet-NICFI 镶嵌）包含月度与每 6 个月生成的半年集合。镶嵌的类型存储在影像元数据字段『cadence』中。使用该字段以及每个镶嵌的开始与结束日期找到所需影像。

关于 Basemaps 的完整细节见 [NICFI 卫星数据计划 Basemap 规格](https://assets.planet.com/docs/NICFI_Basemap_Spec_Addendum.pdf)。

关于 NICFI（挪威国际气候与森林倡议）卫星数据计划与所提供数据的更多信息，请访问[该计划的网站](https://assets.planet.com/docs/NICFI_General_FAQs.pdf)。

为支持 NICFI 的使命，你可将此数据用于多个项目，包括但不限于：

* 推进关于世界热带森林及其提供的关键服务的科学研究。* 在热带森林发展中国家与司法管辖区实施与改进可持续森林管理与土地利用政策。* 增加热带的透明度与问责制。* 保护与改进热带森林国家原住民与地方社区的权利。* 创新解决方案以减少全球商品与金融市场对森林的压力。

## 覆盖范围与时间

- 覆盖范围：空间：热带Americas地区；时间：2015 年 12 月至 2026 年 9 月；分辨率：4.77 米。
- 时间范围：2015-12-01 至 2026-09-01

## 分辨率与规格

- 空间分辨率：约 4.77 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| B | 蓝 | 4.77 |  |
| G | 绿 | 4.77 |  |
| R | 红 | 4.77 |  |
| N | 近红外 | 4.77 |  |

## 能拿来做什么

- 做热带森林监测。
- 为毁林减少与森林恢复提供高分辨率底图。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/planet-nicfi/assets/basemaps/americas');
```

- 数据集编号（Earth Engine ID）：`projects/planet-nicfi/assets/basemaps/americas`
- 提供方：Planet、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_planet-nicfi_assets_basemaps_americas

## 许可与引用

- 许可：proprietary
- 关键词：basemaps, forest, nicfi, planet, satellite-imagery, sr, surface-reflectance, tropics
- 数据引用：Planet Team (2017). Planet Application Program Interface: In Space for Life
on Earth. San Francisco, CA. [https://api.planet.com](https://api.planet.com)


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Africa](/pages/b0803602/)
- [NICFI Satellite Data Program Basemaps for Tropical Forest Monitoring - Asia](/pages/c5b72586/)
- [AG100：ASTER 全球发射率数据集 100 米 V003](/pages/3510f165/)
- [CSIRO 全球生物多样性指标](/pages/5e19a751/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
