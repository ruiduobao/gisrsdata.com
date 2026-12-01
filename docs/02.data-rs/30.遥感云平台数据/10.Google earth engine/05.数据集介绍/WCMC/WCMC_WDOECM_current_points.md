---
title: "WDOECM：其他有效区域保护措施（点）"
date: 2026-11-03 12:00:00
permalink: /pages/b2f88eed/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "boundaries"
  - "ecosystems"
  - "iucn"
  - "mpa"
  - "oceans"
  - "protected"
  - "table"
  - "wcmc"
  - "wdpa"
---

# WDOECM：其他有效区域保护措施（点）

<!-- imgpipe:hero -->
![WDOECM：其他有效区域保护措施（点） 示例图](/img/datasets/b2f88eed.jpg)

*示例图来源：Google Earth Engine 官方数据目录（WCMC/WDOECM/current/points），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WDOECM: Other Effective Area-based Conservation Measures (points)

## 这是什么数据

保护区以外、经治理与管理以实现生物多样性就地保护的积极与持续长期成果、并伴随生态系统功能与服务以及（如适用）文化、精神、社会经济与其他本地相关价值的地理界定区域。

WDOECM 有两个带关联空间与表格数据的要素类。其他有效区域保护措施世界数据库（WDOECM）是 OECM 信息的全球仓库。它由联合国环境规划署世界保护监测中心（UNEP-WCMC）管理，并得到生物多样性公约（CBD）的支持。

**WDOECM 用户手册。** 方法、标准、数据提供方、元数据字段定义与说明等细节见 [WDOECM 用户手册](https://wdpa.s3-eu-west-1.amazonaws.com/WDPA_Manual/English/WDPA_WDOECM_Manual_1_6.pdf)。

**资产命名约定。** WCMC 每月更新 WDOECM。最新版本始终以 WCMC/WDOECM/current/polygons 与 WCMC/WDOECM/current/points 提供。自 2024 年 5 月起的历史版本以 WCMC/WDOECM/YYYYMM/polygons 与 WCMC/WDOECM/YYYYMM/points 格式提供。

字段列表的更多细节见 [WDOECM 用户手册](https://wdpa.s3-eu-west-1.amazonaws.com/WDPA_Manual/English/WDPA_WDOECM_Manual_1_6.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2024 年起（月度更新）；类型：矢量/表格。
- 时间范围：2024-05-01 至 2030-01-01

## 分辨率与规格

- 数据类型：矢量/表格（FeatureCollection），在 Google Earth Engine 中调用

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| CONS_OBJ | STRING | 称号类型，分类为国家、区域、国际或不适用。（原文如此，疑为 DESIG_TYPE 之误） |
| DESIG | STRING | 保护区或 OECM 以本地语言表示的称号，由数据提供方提供。 |
| DESIG_ENG | STRING | 保护区或 OECM 的英文称号。若原文语言是英语，此字段与 DESIG 相同。国家级称号无固定值。 |
| DESIG_TYPE | STRING | 称号类型，分类为国家、区域、国际或不适用。 |
| GOV_TYPE | STRING | 保护区或 OECM 运行的治理类型，如联邦或国家部委或机构、次国家部委或机构、协作治理等。 |
| INT_CRIT | STRING | 用于世界遗产地与拉姆萨尔湿地的国际标准，由 UNEP-WCMC 赋予。 |
| ISO3 | STRING | ISO3 代码。保护区或 OECM 所在国家或领地的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| IUCN_CAT | STRING | IUCN 管理类别按管理目标对保护区分类。类别包括 Ia（严格自然保护区）、II（国家公园）、VI（可持续利用自然资源的保护区）等。 |
| MANG_AUTH | STRING | 负责管理保护区或 OECM 的管理机构。 |
| MANG_PLAN | STRING | 指示保护区或 OECM 是否有管理计划。 |
| MARINE | STRING | 指示该区域是陆地还是海洋。值：0 为陆地，1 为海岸，2 为海洋。对理解保护区性质至关重要。 |
| METADATAID | INT | 与保护区或 OECM 关联的元数据记录的唯一标识符。 |
| NAME | STRING | 以拉丁字符表示的保护区或 OECM 的法定名称或其他名称。 |
| NO_TAKE | STRING | 保护区或 OECM 内禁止采掘活动的禁捕区。值包括全部、部分、无、未报告与不适用。 |
| NO_TK_AREA | DOUBLE | 保护区或 OECM 内禁捕区的面积（平方公里）。 |
| ORIG_NAME | STRING | 保护区或 OECM 以其原文语言或字符表示的原始名称。 |
| OWN_TYPE | STRING | 保护区或 OECM 内土地和/或水域的所有权类型。接受的值包括国家、社区、个人土地所有者、营利组织等。 |
| PARENT_ISO | STRING | 父 ISO3 代码。若保护区或 OECM 跨多个国家，为父国的 [ISO 3166-3 字符代码](https://en.wikipedia.org/wiki/ISO_3166-3)。 |
| PA_DEF | STRING | 指示该区域是否符合 IUCN 的保护区定义。值：1 为是，0 为否（存储在 WDPA 之外）。 |
| REP_AREA | DOUBLE | 保护区或 OECM 的报告总面积（平方公里），包括海洋（如适用）与陆地面积，如法律文本所规定。 |
| REP_M_AREA | DOUBLE | 保护区或 OECM 内的报告海洋面积（平方公里）。 |
| STATUS | STRING | 保护区或 OECM 的当前状态，如提议、指定或设立。 |
| STATUS_YR | INT | 当前状态颁布的年份。 |
| SUB_LOC | STRING | 保护区或 OECM 所在的次国家位置或行政区域。若 PA 位于多个区域，可列出多个 ISO-3166-2 代码。 |
| SUPP_INFO | STRING | 支持将该地分类为 OECM 的补充信息。 |
| VERIF | STRING | 数据的核查状态，指示是否经国家当局或其他认可实体核查。值：国家核查、专家核查或未报告。 |
| WDPAID | DOUBLE | 保护区（PA）的唯一标识符，由 UNEP-WCMC 赋予。 |
| WDPA_PID | STRING | PA 内地块或分区的唯一标识符，由 UNEP-WCMC 赋予。 |

## 能拿来做什么

- 做全球保护地覆盖与差距分析。
- 为生物多样性保护规划提供边界数据。
- 统计各国保护地面积与类别。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.FeatureCollection('WCMC/WDOECM/current/points');
```

- 数据集编号（Earth Engine ID）：`WCMC/WDOECM/current/points`
- 提供方：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/WCMC_WDOECM_current_points

## 许可与引用

- 许可：proprietary
- 关键词：boundaries, ecosystems, iucn, mpa, oceans, protected, table, wcmc, wdpa
- 数据引用：UNEP-WCMC and IUCN (year), Protected Planet: The World Database
on OECM Database [On-line], [insert month/year of the
version used], Cambridge, UK: UNEP-WCMC and IUCN Available at:
www.protectedplanet.net.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -180° 至 180°，纬度 -90° 至 90°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：2024-05-01 至 2030-01-01。〔来源：STAC extent.temporal.interval〕
- 使用条款原文：Please visit the [full terms and conditions page](https://www.protectedplanet.net/c/terms-and-conditions) of Protected Planet. Select highlights below: **No Commercial Use.** Neither (a) the WDOECM Materials nor (b) any work derived from or based upon the WDOECM Materials (\"Derivative Works\") may be put to Commercial Use without the prior written permission of UNEP-WCMC. \"Commercial Use\" means a) any use by, on behalf of, or to inform or assist the activities of, a commercial entity (an entity that operates 'for profit') or b) use by any individual or non-profit entity for the purposes of revenue generation. **Disclaimer.** The designations of geographical entities in any Data Set do not imply the expression of any view or opinion whatsoever on the part of UNEP or WCMC concerning the legal status of any country, territory, or area, or of its authorities, or concerning the delimitation of its frontiers or boundaries. **Attribution.** You must ensure that the citation is always clearly reproduced in any publication or analysis involving the WDOECM Materials in any derived form or format.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：gee:status = ready；version = July 2024。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：UN Environment World Conservation Monitoring Centre (UNEP-WCMC) / Protected Planet（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/WCMC/WCMC_WDOECM_current_points.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [WDOECM: Other Effective Area-based Conservation Measures (polygons)](/pages/4295d2af/)
- [ECMWF 近实时 IFS 海浪预报](/pages/2f7bc360/)
- [ECMWF 近实时 IFS 海浪预报（短截断）](/pages/423330ad/)
- [GCOM-C/SGLI 三级叶绿素 a 浓度产品（V1）](/pages/9e90afdc/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
