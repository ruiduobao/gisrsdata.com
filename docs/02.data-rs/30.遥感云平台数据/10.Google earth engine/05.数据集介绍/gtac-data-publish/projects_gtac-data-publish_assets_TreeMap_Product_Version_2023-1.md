---
title: "USFS TreeMap 2023-1"
date: 2026-11-03 12:00:00
permalink: /pages/0e92aeb8/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "aboveground"
  - "biomass"
  - "carbon"
  - "climate-change"
  - "conus"
  - "forest"
  - "forest-biomass"
  - "forest-inventory-and-analysis"
  - "forest-type"
  - "fsic-go"
  - "gtac"
  - "landcover"
---

# USFS TreeMap 2023-1

<!-- imgpipe:hero -->
![USFS TreeMap 2023-1 示例图](/img/datasets/0e92aeb8.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gtac-data-publish/assets/TreeMap/Product_Version/2023-1），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS TreeMap 2023-1

## 这是什么数据

TreeMap 数据集提供 2016、2020、2022 与 2023 年美国本土（CONUS）全部森林范围的森林特征详细空间信息。TreeMap 2014 也可用于 CONUS，但不包括在此数据存档中。TreeMap 2024 预计于 2026 年秋季发布。

每年，TreeMap 包含美国森林的 22 波段、30 x 30 米分辨率格网图影像，每个波段表示源自选定森林清查分析（FIA）数据的属性，一个波段表示 TreeMap ID（TM_ID）。一些常用属性已为用户生成并在此表示，包括森林类型、冠层覆盖百分比、活树蓄积、活/死树生物量以及活/死树中的碳。

TreeMap 数据集使用 [LANDFIRE](https://www.landfire.gov/) 数据作为关键输入图层，并限于 LANDFIRE 数据可用的年份。TreeMap 只包括被 LANDFIRE 定义为至少 10% 森林覆盖的像元。

TreeMap 使用随机森林机器学习插补算法生产，将最相似的 FIA 样地赋予格网化 LANDFIRE 输入数据的每个像元。目标是结合详细但空间稀疏的 FIA 数据与较不详细但空间全面的 LANDFIRE 数据的互补优势，在各种尺度上生产更好的森林特征估计。

TreeMap 与其他插补森林植被产品的不同之处在于，它为每个像元赋予一个 FIA 样地标识符，而其他数据集对每个单独森林特征（如活断面积）使用独立模型（如 Ohmann 与 Gregory 2002；Pierce Jr 等 2009；Wilson、Lister 与 Riemann 2012）。FIA 样地标识符可链接到 FIA DataMart 中为每棵树与样地记录的数百个变量与属性，FIA DataMart 是 FIA 的样地信息公共仓库（Forest Inventory Analysis 2022a）。虽然我们在这个数据包中提供 21 个属性栅格，用户可通过将 TM_ID 链接到 FIA 样地控制号（PLT_CN）生成其他属性，PLT_CN 对应唯一的样地访问。更多信息与将 TM_ID 链接到 FIA PLT_CN 的查找表，见下文「附加资源」节给出的林务局研究数据存档（DOI）。

TreeMap 在私营与公共部门都用于燃料处理规划、枯立木危险制图与陆地碳资源估计等项目。

TreeMap 2016 数据集使用 [Riley 等（2022）](https://research.fs.usda.gov/treesearch/65597) 描述的方法生产。TreeMap 2020、2022 与 2023 数据集使用 Riley 等（2026，准备中）描述的方法生产，与 TreeMap 2016 的方法相似，但不同之处在于：1) 生物物理变量通过样地坐标与 Daymet 栅格叠加导出，而非 LANDFIRE 生物物理变量，包括平均降水、平均最高温、平均最低温、平均水汽压、平均土壤水当量、平均水汽压亏缺、平均日短波辐射；2) 每个 LANDFIRE 区可用于插补的样地限于树种出现在该 LANDFIRE 区内 FIA 样地中、或紧邻区中的样地。这减少了在其观测范围之外插补的带树样地数量，此问题曾影响先前 TreeMap 版本的少数像元。

所有年份的结果都显示目标 LANDFIRE 数据与插补样地数据之间良好的对应。森林覆盖、森林高度、植被组与扰动代码的类内总体一致性值见每个年份在 USFS 研究数据存档与 USFS 栅格数据网关的元数据，以及 Riley 等（准备中）。

**附加资源**

* 在林务局研究数据存档查看 TreeMap 的 CONUS 全域数据集、TM_ID 到 FIA PLT_CN 查找表、样地级树木数据（树木表）与 [TreeMap 2014](https://www.fs.usda.gov/rds/archive/catalog/RDS-2019-0026)、[TreeMap 2016](https://www.fs.usda.gov/rds/archive/catalog/RDS-2021-0074)、[TreeMap 2020](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0031)、[TreeMap 2022](https://www.fs.usda.gov/rds/archive/catalog/RDS-2025-0032) 与 [TreeMap 2023](https://www.fs.usda.gov/rds/archive/catalog/RDS-2026-0038) 的附加信息。

* 关于方法与精度评估的更详细信息，见 [TreeMap 2016 出版物，Riley 等 2022](https://www.fs.usda.gov/research/treesearch/65597)。

* [TreeMap 数据浏览器](https://apps.fs.usda.gov/lcms-viewer/treemap.html) 是一个基于 Web 的应用，为用户提供查看与下载 TreeMap 属性数据的能力。

* 访问 [TreeMap 栅格数据网关](https://data.fs.usda.gov/geodata/rastergateway/treemap/) 下载 TreeMap 属性数据、元数据与支持文档。

* [TreeMap GitHub 站点](https://github.com/firelab/gtac-treemap) 包含生成 TreeMap 数据集的脚本与文档，包括随机森林插补算法，面向想生成自己的 TreeMap 数据集的用户。

* 关于 TreeMap 所含属性的更详细信息，见 [FIA 数据库手册 9.4 版](https://research.fs.usda.gov/understory/forest-inventory-and-analysis-database-user-guide-nfi)。

有任何问题或具体数据请求，请联系 sm.fs.treemaphelp@usda.gov。

## 覆盖范围与时间

- 覆盖范围：空间：美国本土（CONUS）；时间：2016 年至 2023 年；分辨率：30 米。
- 时间范围：2016-01-01 至 2023-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| ALSTK | 全部活树蓄积。样地内所有活树蓄积百分比值之和。 | 30 |  |
| BALIVE | 活树断面积。每英亩所有胸径/根径 ≥1.0 英寸的活树的断面积（平方英尺）。 | 30 |  |
| CANOPYPCT | 活冠层覆盖。源自森林植被模拟器。 | 30 |  |
| CARBON_D | 碳，直立枯死。按以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| CARBON_DWN | 碳，倒木枯死。地面上直径 >3 英寸的木质材料以及直径 >3 英寸的树桩及其根的碳（吨/英亩）。由基于地理区、森林类型与活树碳密度的模型估计（Smith 与 Heath 2008）。 | 30 |  |
| CARBON_L | 碳，活地上。按以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) / 2 /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| DRYBIO_D | 干重直立枯死树生物量，地上。按以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| DRYBIO_L | 干重活树生物量，地上。按以下 FIA 查询计算：Sum (DRYBIO_BOLE, DRYBIO_TOP, DRYBIO_STUMP, DRYBIO_SAPLING, DRYBIO_WDLD_SPP) /2000*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| FLDSZCD | 外业林分大小类别代码——外业指定的、样地内活树主导（基于蓄积）直径类别的分类。 | 30 |  |
| FLDTYPCD | 外业森林类型代码——由外业队伍指定的森林类型代码，基于构成全部活蓄积多数的树种或树种组。外业队伍除样地内采样的树种外，还基于样地周围英亩林地评估森林类型。 | 30 |  |
| FORTYPCD | 算法森林类型代码——用于报告的森林类型。主要使用计算机算法导出，除非样地采样某森林条件的比例低于 25% 或少数其他情形。 | 30 |  |
| GSSTK | 生长蓄积。样地内所有生长木蓄积百分比值之和。 | 30 |  |
| QMD | 林分二次平均直径。二次平均直径，即平均断面积树的直径，基于样地内胸径/根径 ≥1.0 英寸的活树。可用年份：2020、2022、2023。 | 30 |  |
| QMD_RMRS | 林分二次平均直径。落基山研究站。二次平均直径，即平均断面积树的直径，基于样地内胸径/根径 ≥1.0 英寸的活树。仅由某些 FIA 工作单元收集。可用年份：2016。空间可用性有限。 | 30 |  |
| SDIsum | 林分密度指数之和。林分密度指数（SDI）。样地内活树（胸径/根径 ≥1.0 英寸）林分密度的相对度量，表示为最大林分密度指数（SDI）之和。可用年份：2020、2022、2023。 | 30 |  |
| SDIPCT_RMRS | 林分密度指数。落基山研究站。样地内活树（胸径/根径 ≥1.0 英寸）林分密度的相对度量，表示为最大林分密度指数（SDI）的百分比。仅由某些 FIA 工作单元收集。可用年份：2016。空间可用性有限。 | 30 |  |
| STANDHT | 优势树高度。源自森林植被模拟器。 | 30 |  |
| STDSZCD | 算法林分大小类别代码——使用算法指定的、样地内活树主导（基于蓄积）直径类别的分类。 | 30 |  |
| TPA_DEAD | 每英亩枯死树数。直立枯死树每英亩数量（DIA >= 5”）。按以下 FIA 查询计算：Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| TPA_LIVE | 每英亩活树数。活树每英亩数量（DIA > 1”）。按以下 FIA 查询计算：Sum TREE.TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1) AND ((TREE.DIA)>=1)) | 30 |  |
| TM_ID | 原始 TreeMap 标识符数据集值。此数据集有助于查看单个建模样地值的空间分组。TM_ID 到 FIA 样地 id 的映射是每个数据年份特异的。TM_ID 属性图层不应跨年直接比较。若使用 TM_ID 从 FIA 数据计算附加属性，请使用年份特异的栅格属性表（RAT）将 TM_ID 映射到 PLT_CN。RAT 在 USFS 研究数据存档（RDA）与 USFS 栅格数据网关提供。 | 30 |  |
| Value | 原始 TreeMap 标识符数据集值。此数据集有助于查看单个建模样地值的空间分组。与 TM_ID 等价。见 TM_ID 到 FIA 样地 id 映射的说明。 | 30 |  |
| VOLBFNET_L | 材积，活（板英尺规则：国际 ¼ 英寸）。按以下 FIA 查询计算：Sum VOLBFNET * TPA_UNADJ WHERE (((TREE.TREECLCD)=2) AND ((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |
| VOLCFNET_D | 材积，直立枯死。按以下 FIA 查询计算：Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=2) AND ((TREE.DIA)>=5) AND ((TREE.STANDING_DEAD_CD)=1)) | 30 |  |
| VOLCFNET_L | 材积，活。按以下 FIA 查询计算：Sum VOLCFNET*TPA_UNADJ WHERE (((COND.COND_STATUS_CD)=1) AND ((TREE.STATUSCD)=1)) | 30 |  |

## 能拿来做什么

- 做美国森林特征制图。
- 估计森林生物量与碳储量。
- 为燃料处理与枯立木危险评估提供数据。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/gtac-data-publish/assets/TreeMap/Product_Version/2023-1');
```

- 数据集编号（Earth Engine ID）：`projects/gtac-data-publish/assets/TreeMap/Product_Version/2023-1`
- 提供方：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gtac-data-publish_assets_TreeMap_Product_Version_2023-1

## 许可与引用

- 许可：proprietary
- 关键词：aboveground, biomass, carbon, climate-change, conus, forest, forest-biomass, forest-inventory-and-analysis, forest-type, fsic-go, gtac, landcover, landfire, redcastle-resources, tree-cover, us, usda, usfs, vegetation
- 数据引用：TreeMap is updated periodically. To ensure scientific reproducibility, please 
cite the specific version(s) corresponding to the data year(s) used in your 
analysis. Individual citations for each TreeMap vintage are listed below.



> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [USFS Landscape Change Monitoring System  v2025-11 (CONUS and OCONUS)](/pages/29c30f03/)
- [USFS Tree Canopy Cover v2025-6 (CONUS and OCONUS)](/pages/cc82fb8c/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
