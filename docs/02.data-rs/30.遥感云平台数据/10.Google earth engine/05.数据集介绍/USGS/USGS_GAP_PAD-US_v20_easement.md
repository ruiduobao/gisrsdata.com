---
title: "地役权：USGS GAP PAD-US v2.0"
date: 2026-11-03 12:00:00
permalink: /pages/3311e509/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "conservation-easements"
  - "designation"
  - "infrastructure-boundaries"
  - "management"
  - "ownership"
  - "protected-areas"
  - "public-lands"
  - "table"
  - "usgs"
---

# 地役权：USGS GAP PAD-US v2.0

<!-- imgpipe:hero -->
![地役权：USGS GAP PAD-US v2.0 示例图](/img/datasets/3311e509.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USGS/GAP/PAD-US/v20/easement），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：Easement: USGS GAP PAD-US v2.0

## 这是什么数据

PAD-US 是美国官方的国家清查，涵盖致力于保护生物多样性及其他自然、休闲与文化用途、通过法律或其他有效手段为这些目的管理的美国陆地与海洋保护区。此数据库分为 4 个单独的表资产：designation、easement、fee 与 proclamation。

「Easement」资产包含直接来自[国家保护地役权数据库（NCED）](https://conservationeasement.us)、适合在公共领域分发的非敏感数据。FLWG 提供所有联邦地役权。NCED 估计所有地役权中有 5% 作为敏感信息未纳入 PAD-US。「Easement」要素类包含一些 NCED 独有的属性（如 Easement Holder Name）。

PAD-US 数据库力求成为致力于保护生物多样性及其他自然（包括采掘）、休闲或文化用途、通过法律或其他有效手段为这些目的管理的区域的完整清查。PAD-US 是机构与组织在某一时间点提供的「最佳可用」空间数据的聚合。这包括土地的完全所有权（fee ownership），以及通过租赁、地役权或其他有约束力协议的管理。数据还跟踪管理计划中确定的国会指定、行政指定与行政管理指定（如土地管理局的「环境关注区」）。这些因素提供了一个强大的数据集，空间上再现了复杂的美国保护区网络。在着手如何使用数据时，心中有一个具体的分析问题很重要。作为从权威源数据聚合的区域完整清查，PAD-US 包括重叠的指定类型与机构数据集之间的小边界差异。重叠指定主要发生在「Designation」或「Combined」要素类的联邦地产中（如「Wilderness Area」叠加在「Wild and Scenic River」与「National Forest」之上）。

注意重叠的存在很重要，尤其在尝试计算面积统计时；重叠边界将同一块地面多次计数。虽然小边界差异仍然存在，但大多数主要重叠已从「Fee」资产中移除，这是 PAD-US 数据库内按土地管理者（「Manager Name」）计算总土地面积的最佳来源（数据缺口限制了按完全所有权或「Owner Name」的计算）。按管理机构或组织汇总的「公共可达性」或保护状态（「GAP Status Code」）统计，源自对 PAD-US 1.4「Combined」要素类的分析，[可在此获得](https://www.usgs.gov/core-science-systems/science-analytics-and-synthesis/gap/science/pad-us-statistics-and-reports)，并将随 PAD-US 2.0 更新。由于 PAD-US 数据库是源数据的直接聚合，PAD-US 开发团队不更改空间线条。例外是沿州界线（使用美国人口普查局提供的权威州界文件）「裁剪」土地数据，并移除此过程产生的与州或地方土地（非联邦或非营利土地）相关的小边界段。数据集中仍存在一些边界差异（或碎片）。数据重叠已被识别并与美国人口普查局州管辖边界文件一起共享给机构数据管理员，以便利源文件的编辑，这些编辑随后将随时间纳入后续 PAD-US 版本。PAD-US 数据库与许多伙伴与数据管理员合作建成。[数据管理员相关信息可在此获得](https://www.usgs.gov/core-science-systems/science-analytics-and-synthesis/gap/science/pad-us-data-stewards)。

## 覆盖范围与时间

- 覆盖范围：空间：美国；时间：2018 年；类型：矢量/表格。
- 时间范围：2018-09-01 至 2018-09-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| Agg_Src | STRING | 数据聚合者的来源。 |
| Category | STRING | 保护类型：designation、easement、fee、marine、other、proclamation 或 unknown。 |
| Comments | STRING | 附加注释。 |
| Date_Est | STRING | 保护区建立年份。 |
| Des_Tp | STRING | 指定的详细类型，如「area of critical environmental concern」「local park」「national park」「wilderness area」等。 |
| EsmtHldr | STRING | 持有地役权的组织。 |
| EHoldTyp | STRING | 地役权持有者类型。 |
| FeatClass | DOUBLE | 唯一 id。 |
| GAP_Sts | STRING | 保护等级或「状态」：1 为生物多样性管理，扰动事件照常进行或被模拟；2 为生物多样性管理，扰动事件被抑制；3 多用途管理，可采掘（如采矿或伐木）或 OHV 使用；4 无已知的生物多样性保护授权。 |
| GAPCdDt | STRING | 状态代码确定日期。 |
| GAPCdSrc | STRING | 状态代码来源。 |
| GIS_Acres | DOUBLE | 计算的保护区英亩数。 |
| GIS_Src | STRING | GIS 数据来源。 |
| Src_Date | STRING | GIS 数据所代表的日期。 |
| IUCN_Cat | STRING | 使用 IUCN 保护状态的保护等级：Ia 严格自然保护区；Ib 荒野区；II 国家公园；III 自然纪念物或特征；IV 栖息地/物种管理；其他保护区；未分配；V 受保护景观/海景；VI 可持续利用自然资源的保护区 |
| IUCNCtDt | STRING | IUCN 类别日期。 |
| IUCNCtSrc | STRING | IUCN 保护状态来源。 |
| Loc_Ds | STRING | 地方层面的保护区指定。 |
| Loc_Mang | STRING | 保护区的管理者。 |
| Loc_Nm | STRING | 保护区名称。 |
| Loc_Own | STRING | 保护区的所有者。 |
| Mang_Name | STRING | 管理组织名称。 |
| Mang_Type | STRING | 管理者类型。 |
| Own_Name | STRING | 保护区所有者名称。 |
| Own_Type | STRING | 所有者组织类型。 |
| Access | STRING | 保护区的可达性。 |
| Access_Dt | STRING | 可达性日期。 |
| Access_Src | STRING | 可达性数据来源。 |
| ID | STRING | 保护区的 id。 |
| State_Nm | STRING | 两位字母缩写的州名 |
| Unit_Nm | STRING | 单元名称 |
| WDPA_Cd | STRING | 与 WDPA 数据集关联的站点代码。 |

## 能拿来做什么

- 做美国保护区清查与面积统计。
- 按 GAP 状态评估保护等级。
- 为土地管理与保护规划提供边界数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('USGS/GAP/PAD-US/v20/easement');
```

- 数据集编号（Earth Engine ID）：`USGS/GAP/PAD-US/v20/easement`
- 提供方：US Geological Survey、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USGS_GAP_PAD-US_v20_easement

## 许可与引用

- 许可：proprietary
- 关键词：conservation-easements, designation, infrastructure-boundaries, management, ownership, protected-areas, public-lands, table, usgs
- 数据引用：U.S. Geological Survey (USGS) Gap Analysis Project (GAP), 2018,
Protected Areas Database of the United States (PAD-US): U.S.
Geological Survey data release, [doi:10.5066/P955KPLE](https://doi.org/10.5066/P955KPLE).

- DOI：10.5066/P955KPLE

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2018-09-01 至 2018-09-01。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：The Digital Object Identifier [doi:10.5066/P955KPLE](https://doi.org/10.5066/P955KPLE) for PAD-US 2.0 provides the persistent reference that should be used to obtain the data for use. The U.S. Geological Survey and all contributing data partners shall not be held liable for improper or incorrect use of the data described and (or) contained herein. All information is created with a specific end use or uses in mind. This is especially true for GIS data, which is expensive to produce and must be directed to meet the immediate program needs. These data were created with the expectation that they would be used for other applications; however, inappropriate uses are listed below. This list is in no way exhaustive but should serve as a guide to assess whether a proposed use can or cannot be supported by these data. For many uses, it is unlikely that PAD-US will provide the only data needed, and for uses with a regulatory outcome, authoritative agency data and field surveys should verify the result. PAD-US is recommended for users seeking basic information about more than one agency or organizations lands. Users should seek authoritative source data directly to answer questions regarding one agency or those requiring more frequent updates. Ultimately, it will be the responsibility of each data user to determine if these data can answer the question being asked. Inappropriate uses include: Using PAD-US for applications or analyses associated with one agency or a particular unit (agencies are always the best and authoritative source of their lands data and many publish updates more frequently than PAD-US). Using some data to map small areas (less than thousands of hectares), typically requiring mapping resolution at 1:24,000 scale (as boundary quality varies by data source) and using aerial photographs or ground surveys in areas where data are incomplete. Combining these data with other data finer than 1:100,000 scale to produce new hybrid maps or answer queries. Generating specific areal measurements from the data finer than the nearest thousand hectares. Representing boundaries as a legal representation for regulation or acquisition. Establishing definite occurrence or non-occurrence of any feature for an exact geographic area. Determining abundance, health, or condition of any feature. Using the data without acquiring and reviewing the metadata.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：US Geological Survey（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USGS/USGS_GAP_PAD-US_v20_easement.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [Designation: USGS GAP PAD-US v2.0](/pages/3a617def/)
- [Fee: USGS GAP PAD-US v2.0](/pages/c7440348/)
- [Proclamation: USGS GAP PAD-US v2.0](/pages/97ecd8a0/)
- [ESA WorldCereal 农业生态区（AEZ）v100](/pages/1c72ec66/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
