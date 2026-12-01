---
title: "WDKBA：世界关键生物多样性区域数据库（KBA）——2026 年 3 月"
date: 2026-11-03 12:00:00
permalink: /pages/363cff9d/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "biodiversity"
  - "boundaries"
  - "ecosystems"
  - "global"
  - "iucn"
  - "management"
  - "oceans"
  - "table"
---

# WDKBA：世界关键生物多样性区域数据库（KBA）——2026 年 3 月

<!-- imgpipe:hero -->
![WDKBA：世界关键生物多样性区域数据库（KBA）——2026 年 3 月 示例图](/img/datasets/363cff9d.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/ee-kbas-in-gee/assets/current），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WDKBA: World Database of Key Biodiversity Areas (KBAs) - March 2026

## 这是什么数据

**若你有兴趣访问 KBA 数据集，请填写 [KBA 数据请求表](https://www.keybiodiversityareas.org/request-gis-data)，批准后将允许直接在 GEE 中访问。**

关键生物多样性区域（KBA）是「对生物多样性的全球持续做出重大贡献的地点」，涵盖陆地、淡水与海洋生态系统。若地点满足 KBA 标准（IUCN，2016）中关于受威胁或地理受限物种或生态系统、生态完整性、生物过程或不可替代性的至少一项标准，可被识别为 KBA。KBA 的表格与空间数据都在世界关键生物多样性区域数据库（WDKBA）中管理。

KBA 的识别借鉴了庞大的本地专家网络的努力，并依赖本地收集的数据。重新评估现有 KBA 或识别新 KBA 的过程高度包容、协商与国家驱动。任何拥有适当数据的人都可提议一个地点作为 KBA，但在识别地点时需要与本地与国家级的相关利益相关方协商，并需在提案中记录。KBA 可由一个国家的 KBA 国家协调组（KBA NCG）（若已建立）或由个人或小组提议者识别。KBA 的更多信息见 [KBA 网站](https://www.keybiodiversityareas.org/)。

**数据来源。** 在 2016 年 KBA 标准发布之前，使用其他先存标准识别的生物多样性重要地点构成了 KBA 数据集的基础。这些主要是 BirdLife International 识别的重要鸟类与生物多样性区域（IBA），加上零灭绝联盟（AZE）地点与在先前发布标准下涵盖淡水、海洋与陆地系统多个分类群的 KBA。自 2016 年以来，这些地点中许多已按全球标准重新评估。目前，全球 KBA 网络由 16,500 多个地点组成，分类为全球（满足全球 KBA 标准的）、区域（不满足全球 KBA 标准但继续满足其他先存标准的）或全球/区域待定（信息不足以证明是否满足全球 KBA 标准的遗留地点）。当前 KBA 数据集的更多细节发布在 KBA 网站上。

**资产命名约定。** WDKBA 的更新版本目前每六个月发布一次。最新版本永久以 projects/ee-kbas-in-gee/assets/current 提供。先前版本自 2025 年 3 月起，以 projects/ee-kbas-in-gee/assets/YYYYMM 格式提供。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2016 年至 2026 年；类型：矢量/表格。
- 时间范围：2016-01-01 至 2026-03-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| AzeStatus | STRING | KBA 是否为零灭绝联盟（AZE）地点（已确认或 ""）。 |
| Country | STRING | 包含 KBA 的国家/领地名称。 |
| IbaStatus | STRING | KBA 的重要鸟类与生物多样性区域（IBA）状态，取以下值之一：候选、已确认、已除名、不符合、已被取代或 ""。 |
| IntName | STRING | 国际使用的 KBA 名称，通常为英文。 |
| ISO3 | STRING | 包含 KBA 的国家/领地的 ISO3 代码。 |
| KbaClass | STRING | KBA 的分类，为以下之一：* 全球——满足 KBA 标准的 KBA。* 区域——在 KBA 标准之前识别、满足其他先存标准的 KBA。* 全球/区域待定——在 KBA 标准之前使用先存标准识别、但证据不足以显示是否继续满足标准的 KBA。此组中的地点优先重新评估。 |
| KbaStatus | STRING | KBA 评估的当前状态，此字段对所有已发布地点都等于已确认 |
| LastUpdate | STRING | 基础 KBA 数据最后更新的年份。 |
| LegacyKba | STRING | KBA 是否使用 [KBA 标准](https://www.keybiodiversityareas.org/working-with-kbas/proposing-updating/criteria) 发布之前的 KBA 标准识别。 |
| NatName | STRING | 国家使用的 KBA 名称，通常为其国家的语言。 |
| Region | STRING | 包含 KBA 的区域名称。 |
| SitAreaKM2 | DOUBLE | 计算的地点面积（平方公里）。 |
| SitLat | DOUBLE | 质心的纬度坐标。 |
| SitLong | DOUBLE | 质心的经度坐标。 |
| SitRecID | DOUBLE | KBA 的唯一标识符。 |
| Source | STRING | 空间数据的来源。 |

## 能拿来做什么

- 做关键生物多样性区域识别与保护规划。
- 评估保护地覆盖差距。
- 为生物多样性政策提供地点数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('projects/ee-kbas-in-gee/assets/current');
```

- 数据集编号（Earth Engine ID）：`projects/ee-kbas-in-gee/assets/current`
- 提供方：KBA Partnership、BirdLife International、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_ee-kbas-in-gee_assets_current

## 许可与引用

- 许可：proprietary
- 关键词：biodiversity, boundaries, ecosystems, global, iucn, management, oceans, table
- 数据引用：BirdLife International (year). Digital boundaries of Key Biodiversity
Areas from the World Database of Key Biodiversity Areas. Developed by
the KBA Partnership: BirdLife International, International Union for
the Conservation of Nature, American Bird Conservancy, Amphibian Survival
Alliance, Conservation International, Critical Ecosystem Partnership Fund,
Global Environment Facility, Re:Wild, NatureServe, Rainforest Trust, Royal
Society for the Protection of Birds, Wildlife Conservation Society and World
Wildlife Fund. [insert month/year of version used].  Available at http://www.keybiodiversityareas.org/kba-data/request.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V2）](/pages/834e6e14/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
