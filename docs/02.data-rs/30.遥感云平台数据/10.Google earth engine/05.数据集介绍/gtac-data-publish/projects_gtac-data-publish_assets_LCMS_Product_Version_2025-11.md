---
title: "USFS 景观变化监测系统 v2025-11（CONUS 与 OCONUS）"
date: 2026-11-03 12:00:00
permalink: /pages/29c30f03/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "change-detection"
  - "forest"
  - "fsic-go"
  - "gtac"
  - "landcover"
  - "landuse"
  - "landuse-landcover"
  - "redcastle-resources"
  - "usda"
  - "usfs"
---

# USFS 景观变化监测系统 v2025-11（CONUS 与 OCONUS）

<!-- imgpipe:hero -->
![USFS 景观变化监测系统 v2025-11（CONUS 与 OCONUS） 示例图](/img/datasets/29c30f03.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gtac-data-publish/assets/LCMS/Product_Version/2025-11），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS Landscape Change Monitoring System  v2025-11 (CONUS and OCONUS)

## 这是什么数据

此产品是景观变化监测系统（LCMS）数据套件的一部分。它显示每年 LCMS 建模的变化、土地覆盖和/或土地利用类别，覆盖美国本土（CONUS）以及 CONUS 以外地区（OCONUS），包括阿拉斯加（AK）、波多黎各-美属维尔京群岛（PRUSVI）与夏威夷（HI）。

LCMS 是一个基于遥感的系统，用于制图与监测全美景观变化。其目标是使用最新技术与变化检测进展开发一致的方法，生产景观变化的「最佳可用」图。完整的 LCMS 方法见 Housman 等（2026）。

**产品**

产出包括三个年度产品：变化、土地覆盖与土地利用。变化模型产出具体关联植被覆盖，包括缓慢损失、快速损失（也包括水文变化如淹没或干涸）与增益。这些值针对 Landsat 时间序列的每一年预测，构成 LCMS 的基础产品。我们应用基于辅助数据集的规则集创建最终变化产品，它是建模变化向 15 个类别的细化/重分类，明确提供景观变化的原因信息（如树木移除、野火、风）。土地覆盖与土地利用图描绘每年的生命形式级土地覆盖与大类级土地利用。

由于没有算法在所有情形下都表现最佳，LCMS 使用模型集成作为预测器，提高了跨一系列生态系统与变化过程的图精度（Healey 等，2018）。所得的 LCMS 变化、土地覆盖与土地利用图套件提供了自 1985 年以来全美景观变化的整体描绘。

**数据与方法**

LCMS 模型的预测图层包括 LandTrendr 与 CCDC 变化检测算法的产出以及地形信息。这些组成部分都使用 Google Earth Engine 访问与处理（Gorelick 等，2017）。

为 LandTrendr 生产年度合成，使用了 USGS Collection 2 Landsat Tier 1 与 Sentinel 2A、2B Level-1C 大气顶反射率数据。CFmask 云掩膜算法（Foga 等，2017），即 Fmask 2.0 的实现（Zhu 与 Woodcock，2012）（仅 Landsat）、cloudScore（Chastain 等，2019）（仅 Landsat）、s2cloudless（Sentinel-Hub，2021）与 Cloud Score+（Pasquarella 等，2023）（仅 Sentinel 2）用于掩膜云，而 TDOM（Chastain 等，2019）用于掩膜云影（Landsat 与 Sentinel 2）。对 LandTrendr，随后计算年度中值合成，将每年的无云与无云影值汇总为单个合成。对 CCDC，CONUS 使用 USGS Collection 2 Landsat Tier 1 地表反射率数据，AK、PRUSVI 与 HI 使用 Landsat Tier 1 大气顶反射率数据。

合成时间序列使用 LandTrendr 做时间分割（Kennedy 等，2010；Kennedy 等，2018；Cohen 等，2018）。

所有无云与无云影值也使用 CCDC 算法做时间分割（Zhu 与 Woodcock，2014）。

预测数据包括原始合成值、LandTrendr 拟合值、成对差值、段持续时间、变化幅度与斜率，以及 CCDC 正弦与余弦系数（前 3 谐波）、拟合值与成对差值，还有来自 10 米 USGS 三维高程计划（3DEP）数据（U.S. Geological Survey，2019）的高程、坡度、坡向正弦、坡向余弦与地形位置指数（Weiss，2001）。

参考数据使用 TimeSync 收集，这是一个基于 Web 的工具，帮助分析员可视化与解译 1984 年至今的 Landsat 数据记录（Cohen 等，2010）。

随机森林模型（Breiman，2001）使用 TimeSync 的参考数据与 LandTrendr、CCDC 与地形指数的预测数据训练，预测年度变化、土地覆盖与土地利用类别。建模之后，我们实施一系列概率阈值与使用辅助数据集的规则集，以改进定性图产出并减少误分与漏分。更多信息见说明中所含的 LCMS 方法简报与 Housman 等（2026）。

更多信息见 LCMS 方法简报与下文附加资源中所含的 LCMS 配套文章。

**附加资源**

* [LCMS 数据浏览器](https://apps.fs.usda.gov/lcms-viewer) 是一个基于 Web 的应用，为用户提供查看、分析、汇总与下载 LCMS 数据的能力。

* [LCMS 仪表盘](https://lcms-dashboard.fs2c.usda.gov/lcms) 允许用户快速汇总区域并下载报告。

* 关于方法与精度评估的更详细信息，请见 [LCMS 方法简报](https://data.fs.usda.gov/geodata/rastergateway/LCMS/LCMS_v2025-11_Methods.pdf) 与 [LCMS 配套文章](https://doi.org/10.1038/s41597-026-06743-0)（Housman 等，2026），或访问 [LCMS 地理数据交换站](https://data.fs.usda.gov/geodata/rastergateway/LCMS/index.php) 下载数据、元数据与支持文档。

有任何问题或具体数据请求，请联系 [SM.FS.lcms@usda.gov](mailto:SM.FS.lcms@usda.gov)。

## 覆盖范围与时间

- 覆盖范围：空间：美国（CONUS 与 OCONUS）；时间：1985 年至 2025 年（逐年）；分辨率：30 米。
- 时间范围：1985-01-01 至 2025-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Change | 最终专题 LCMS 变化产品。每年共制图 15 个变化类别。基础上，变化针对每个研究区用三个独立的二元随机森林模型建模：缓慢损失、快速损失与增益。每个像元被赋予概率最高且高于指定阈值的建模变化类别。没有任何值高于各类别阈值的像元被赋予稳定类别。在使用建模变化类别、辅助数据集（如 TCC、烧毁严重度监测趋势、昆虫与病害调查）与 LCMS 土地覆盖数据的规则集之后，每个像元被赋予 15 个细化的变化原因类别之一。规则集与所用辅助数据集的完整细节见说明中链接的 LCMS 方法简报。 | 30 |  |
| Land_Cover | 最终专题 LCMS 土地覆盖产品。每年共制图 14 个土地覆盖类别，使用 TimeSync 参考数据与源自 Landsat 影像的光谱信息。土地覆盖使用单个多类随机森林模型预测，产出每个类别概率的数组（随机森林模型中「选择」每个类别的树的比例）。最终类别赋予概率最高的类别（原文此处作 land use，应为土地覆盖）。在赋予概率最高的土地覆盖类别之前，根据研究区，应用了一到多个概率阈值与使用辅助数据集的规则集。概率阈值与规则集的更多信息见 LCMS 方法简报。七个土地覆盖类别表示单一土地覆盖，即该覆盖类型占据像元大部分面积且无其他类别覆盖超过像元的 10%。另有七个混合类别，表示附加土地覆盖类别至少覆盖像元 10% 的像元。 | 30 |  |
| Land_Use | 最终专题 LCMS 土地利用产品。每年共制图 5 个土地利用类别，使用 TimeSync 参考数据与源自 Landsat 影像的光谱信息。土地利用使用单个多类随机森林模型预测，产出每个类别概率的数组。最终类别赋予概率最高的土地利用。在赋予概率最高的土地利用类别之前，应用了一系列概率阈值与使用辅助数据集的规则集。概率阈值与规则集的更多信息见 LCMS 方法简报。 | 30 |  |
| Change_Raw_Probability_Slow_Loss | LCMS 建模的缓慢损失原始概率。缓慢损失包括 TimeSync 变化过程解译的以下类别：* 结构衰退——树木或其他木本植被被非人为或非机械因素带来的不利生长条件物理改变的土地。此类损失一般应在光谱信号中产生趋势（如 NDVI 下降、湿度下降、SWIR 上升等），但趋势可能微妙。结构衰退发生在木本植被环境，最可能源自昆虫、病害、干旱、酸雨等。结构衰退可包括不导致死亡的落叶事件，如舞毒蛾与云杉芽卷叶蛾侵染，可能在 1、2 年内恢复。* 光谱衰退——光谱信号在一个或多个波段或指数上显示趋势的地块（如 NDVI 下降、湿度下降、SWIR 上升等）。例子包括：a) 非森林/非木本植被显示暗示衰退的趋势，或 b) 木本植被显示与木本植被损失无关的衰退趋势，如成熟树冠闭合导致阴影增加、物种组成从针叶变为阔叶，或干期（相对于更强、更急的干旱）导致活力表面下降但无木本材料或叶面积损失。 | 30 |  |
| Change_Raw_Probability_Fast_Loss | LCMS 建模的快速损失原始概率。快速损失包括 TimeSync 变化过程解译的以下类别：* 火——被火改变的土地，无论点火原因（自然或人为）、严重度或土地利用。* 采伐——树木、灌木或其他植被被人为主地切断或移除的林地。例子包括皆伐、火烧或虫灾后的抢救采伐、间伐与其他森林经营处方（如伞伐/留母树采伐）。* 机械——树木、灌木或其他植被被链锯、刮除、灌木锯、推土等任何非森林植被移除方法机械切断或移除的非林地。* 风/冰——植被被飓风、龙卷风、风暴等严重天气事件的风（包括冻雨冰暴）改变的土地（无论用途）。* 水文——洪水显著改变木本覆盖或其他土地覆盖要素的土地（无论用途）（如洪水后河床内外的砾石与植被新混合）。* 碎屑——被与滑坡、雪崩、火山、泥石流等相关的自然物质运动改变的土地（无论用途）。* 其他——光谱趋势或其他支持证据表明发生了扰动或变化事件，但确切原因无法确定或变化类型不符合上述任何变化过程类别的土地（无论用途）。 | 30 |  |
| Change_Raw_Probability_Gain | LCMS 建模的增益原始概率。定义为：因一年或多年生长与演替表现出植被覆盖增加的土地。适用于任何可能表达与植被再生长相关的光谱变化的区域。在发达地区，生长可源自植被成熟和/或新铺设的草坪与景观。在森林中，生长包括从裸地的植被生长，以及中层与共优势树的上层超越和/或低层草与灌木。森林采伐后记录的生长/恢复段可能随森林再生而过渡到不同土地覆盖类别。要使这些变化被视为生长/恢复，光谱值应紧密遵循上升趋势线（如正斜率，若延伸到约 20 年，量级约 0.10 单位 NDVI）并持续数年。 | 30 |  |
| Land_Cover_Raw_Probability_Trees | LCMS 建模的树木原始概率。定义为：像元的大部分由活的或直立枯死的树木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Tall-Shrubs-and-Trees-Mix | LCMS 建模的高灌木与树木混合（仅 AK）原始概率。定义为：像元的大部分由高于 1 米的灌木，且至少 10% 活的或直立枯死的树木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Shrubs-and-Trees-Mix | LCMS 建模的灌木与树木混合原始概率。定义为：像元的大部分由灌木，且至少 10% 活的或直立枯死的树木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb-and-Trees-Mix | LCMS 建模的草/杂类草/草本与树木混合原始概率。定义为：像元的大部分由多年生草、杂类草或其他草本植被，且至少 10% 活的或直立枯死的树木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Trees-Mix | LCMS 建模的裸地与树木混合原始概率。定义为：像元的大部分由由扰动暴露的裸土（如机械清理或森林采伐暴露的土壤），以及常年裸露的区域如沙漠、干湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩。土路与砾石路也被视为裸地，且至少 10% 活的或直立枯死的树木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Tall-Shrubs | LCMS 建模的高灌木（仅 AK）原始概率。定义为：像元的大部分由高于 1 米的灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Shrubs | LCMS 建模的灌木原始概率。定义为：像元的大部分由灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb-and-Shrubs-Mix | LCMS 建模的草/杂类草/草本与灌木混合原始概率。定义为：像元的大部分由多年生草、杂类草或其他草本植被，且至少 10% 灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Shrubs-Mix | LCMS 建模的裸地与灌木混合原始概率。定义为：像元的大部分由由扰动暴露的裸土（如机械清理或森林采伐暴露的土壤），以及常年裸露的区域如沙漠、干湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩。土路与砾石路也被视为裸地，且至少 10% 灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb | LCMS 建模的草/杂类草/草本原始概率。定义为：像元的大部分由多年生草、杂类草或其他草本植被组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Grass-Forb-Herb-Mix | LCMS 建模的裸地与草/杂类草/草本混合原始概率。定义为：像元的大部分由由扰动暴露的裸土（如机械清理或森林采伐暴露的土壤），以及常年裸露的区域如沙漠、干湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩。土路与砾石路也被视为裸地，且至少 10% 多年生草、杂类草或其他草本植被组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-or-Impervious | LCMS 建模的裸地或不透水面原始概率。定义为：像元的大部分由1）由扰动暴露的裸土（如机械清理或森林采伐暴露的土壤），以及常年裸露的区域如沙漠、干湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩。土路与砾石路也被视为裸地或 2）水无法穿透的人造材料，如铺砌道路、屋顶与停车场组成。 | 30 |  |
| Land_Cover_Raw_Probability_Snow-or-Ice | LCMS 建模的雪或冰原始概率。定义为：像元的大部分由雪或冰组成。 | 30 |  |
| Land_Cover_Raw_Probability_Water | LCMS 建模的水原始概率。定义为：像元的大部分由水组成。 | 30 |  |
| Land_Use_Raw_Probability_Agriculture | LCMS 建模的农业原始概率。定义为：用于生产食物、纤维与燃料的土地，处于植被或非植被状态。包括但不限于耕种与未耕种的农田、干草地、果园、葡萄园、圈养牲畜经营，以及为生产水果、坚果或浆果而种植的区域。主要用于农业用途的道路（如不用于城镇间公共交通）被视为农业土地利用。 | 30 |  |
| Land_Use_Raw_Probability_Developed | LCMS 建模的开发原始概率。定义为：被人造结构覆盖的土地（如高密度住宅、商业、工业、采矿或交通），或植被（包括树木）与结构混合的土地（如低密度住宅、草坪、娱乐设施、墓地、交通与公用设施走廊等），包括任何被人类活动功能性改变的土地。 | 30 |  |
| Land_Use_Raw_Probability_Forest | LCMS 建模的森林原始概率。定义为：种植或自然植被、且在近期演替序列的某个时间含有（或可能含有）10% 或以上树冠覆盖的土地。可包括落叶、常绿和/或混交类的天然林、人工林与木本湿地。 | 30 |  |
| Land_Use_Raw_Probability_Other | LCMS 建模的其他原始概率。定义为：光谱趋势或其他支持证据表明发生了扰动或变化事件，但确切原因无法确定或变化类型不符合上述任何变化过程类别的土地（无论用途）。 | 30 |  |
| Land_Use_Raw_Probability_Rangeland-or-Pasture | LCMS 建模的牧场或草场原始概率。定义为：此类别包括任何 a）牧场（rangeland），植被为原生草、灌木、杂类草与草状植物的混合，主要由降雨、温度、高程与火等自然因素与过程产生，尽管有限的管理可包括计划烧除以及家畜与野生食草动物放牧；或 b）草场（pasture），植被可从混合的、大体天然的草、杂类草与草本，到已播种并管理以维持近单作的、以草种为主的更受管理的植被。 | 30 |  |
| QA_Bits | 关于年度 LCMS 产品产出值来源的辅助信息。 | 30 |  |

## 能拿来做什么

- 做美国景观变化监测。
- 分析土地覆盖与土地利用年度变化。
- 为森林管理提供变化原因归因。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/gtac-data-publish/assets/LCMS/Product_Version/2025-11');
```

- 数据集编号（Earth Engine ID）：`projects/gtac-data-publish/assets/LCMS/Product_Version/2025-11`
- 提供方：USDA Forest Service (USFS) Field Services and Innovation Center Geospatial Office (FSIC-GO)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gtac-data-publish_assets_LCMS_Product_Version_2025-11
* [A more detailed code example of using LCMS data](https://github.com/google/earthengine-community/blob/master/datasets/scripts/LCMS_Visualization.js).

## 许可与引用

- 许可：proprietary
- 关键词：change-detection, forest, fsic-go, gtac, landcover, landuse, landuse-landcover, redcastle-resources, usda, usfs
- 数据引用：USDA Forest Service. 2026. USFS Landscape Change Monitoring System
v2025.11 (Conterminous United States and  Outer Conterminous United States).
Salt Lake City, Utah.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [USFS Tree Canopy Cover v2025-6 (CONUS and OCONUS)](/pages/cc82fb8c/)
- [USFS TreeMap 2023-1](/pages/0e92aeb8/)
- [BigEarthNet v1（Sentinel-2 基准档案）](/pages/06aa410b/)
- [CSP 全球人类改造指数（gHM）](/pages/1227f44f/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
