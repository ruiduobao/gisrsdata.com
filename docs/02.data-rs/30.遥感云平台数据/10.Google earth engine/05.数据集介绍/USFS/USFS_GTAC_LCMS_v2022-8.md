---
title: "USFS 景观变化监测系统 v2022.8（CONUS 与 OCONUS）[已弃用]"
date: 2026-11-03 12:00:00
permalink: /pages/1a91d679/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "change"
  - "change-detection"
  - "forest"
  - "gtac"
  - "landcover"
  - "landsat-derived"
  - "landuse"
  - "landuse-landcover"
  - "lcms"
  - "redcastle-resources"
  - "rmrs"
  - "sentinel2-derived"
---

# USFS 景观变化监测系统 v2022.8（CONUS 与 OCONUS）[已弃用]

<!-- imgpipe:hero -->
![USFS 景观变化监测系统 v2022.8（CONUS 与 OCONUS）[已弃用] 示例图](/img/datasets/1a91d679.jpg)

*示例图来源：Google Earth Engine 官方数据目录（USFS/GTAC/LCMS/v2022-8），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：USFS Landscape Change Monitoring System v2022.8 (CONUS and OCONUS) [deprecated]

## 这是什么数据

本产品是景观变化监测系统（LCMS）数据套件的一部分。它显示每年的 LCMS 建模变化、土地覆盖与/或土地利用类别，覆盖美国本土（CONUS）与本土以外地区（OCONUS）。

LCMS 是一个基于遥感的系统，用于制图与监测全美的景观变化。其目标是开发一种一致的方法，使用最新技术与变化检测进展，生产景观变化的「最佳可用」图。

产出包括三个年度产品：变化、土地覆盖与土地利用。变化专门与植被覆盖相关，包括缓慢损失、快速损失（也包括淹没或干涸等水文变化）与增加。这些值针对 Landsat 时间序列的每一年预测，是 LCMS 的基础产品。土地覆盖与土地利用图描绘每一年的生活型级土地覆盖与大类级土地利用。

因为没有哪种算法在所有情况下都表现最好，LCMS 使用模型集合作为预测器，这提高了在一系列生态系统与变化过程中的制图精度（Healey 等，2018）。所得 LCMS 变化、土地覆盖与土地利用图套件，整体描绘了过去四十年全美的景观变化。

LCMS 模型的预测图层包括 LandTrendr 与 CCDC 变化检测算法的产出，以及地形信息。这些组成部分都使用 Google Earth Engine 访问与处理（Gorelick 等，2017）。

对 CCDC，美国地质调查局（USGS）Collection 2 Landsat Tier 1 地表反射率数据用于 CONUS，Landsat Tier 1 大气顶反射率数据用于 SEAK、PRUSVI 与 HI。为生产 LandTrendr 的年度合成，使用了 USGS Collection 2 Landsat Tier 1 与 Sentinel-2A、2B 的 1C 级大气顶反射率数据。cFmask 云掩膜算法（Foga 等，2017）是 Fmask 2.0（Zhu 与 Woodcock，2012）的实现（仅 Landsat），cloudScore（Chastain 等，2019）（仅 Landsat）与 s2cloudless（Sentinel-Hub，2021）（仅 Sentinel-2）用于掩膜云，TDOM（Chastain 等，2019）用于掩膜云影（Landsat 与 Sentinel-2）。对 LandTrendr，然后计算年度中值合成（medoid），将每年的无云与无云影值汇总为单个合成。

合成时间序列使用 LandTrendr 做时间分割（Kennedy 等，2010；Kennedy 等，2018；Cohen 等，2018）。

所有无云与无云影值也使用 CCDC 算法做时间分割（Zhu 与 Woodcock，2014）。

原始合成值、LandTrendr 拟合值、成对差异、段持续时间、变化幅度与斜率，以及 CCDC 的 9 月 1 日正弦与余弦系数（前 3 个谐波）、拟合值与成对差异，连同来自 10 米 USGS 三维高程计划（3DEP）数据（U.S. Geological Survey，2019）的高程、坡度、坡向正弦、坡向余弦与地形位置指数（Weiss，2001），被用作随机森林（Breiman，2001）模型的自变量预测器。

参考数据使用 TimeSync 收集，这是一个基于网络的工具，帮助分析人员可视化与解译 1984 年至今的 Landsat 数据记录（Cohen 等，2010）。

**其他资源**

* [LCMS 数据浏览器](https://apps.fs.usda.gov/lcms-viewer)是一个基于网络的应用，提供用户查看、分析、汇总与下载 LCMS 数据的能力。

* 方法与精度评估的更详细信息请见 [LCMS 方法简报](https://data.fs.usda.gov/geodata/rastergateway/LCMS/LCMS_v2022-8_Methods.pdf)，数据下载、元数据与支持文档见 [LCMS 地理数据交换站](https://data.fs.usda.gov/geodata/rastergateway/LCMS/index.php)。

有任何问题或具体数据请求，请联系 [sm.fs.lcms@usda.gov]。

* **Breiman, L., 2001.**
Random Forests. In Machine Learning. *Springer*,
45: 5-32
[doi:10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)

* **Chastain, R., Housman, I., Goldstein, J., Finco, M., and Tenneson, K., 2019.**
Empirical cross sensor comparison of Sentinel-2A and 2B MSI, Landsat-8 OLI, and Landsat-7 ETM
top of atmosphere spectral characteristics over the conterminous United States. In Remote
Sensing of Environment. *Science Direct*,
221: 274-285
[doi:10.1016/j.rse.2018.11.012](https://doi.org/10.1016/j.rse.2018.11.012)

* **Cohen, W. B., Yang, Z., and Kennedy, R., 2010.**
Detecting trends in forest disturbance and recovery using yearly Landsat time series: 2.
TimeSync - Tools for calibration and validation. In Remote Sensing of Environment.
*Science Direct*,
114(12): 2911-2924
[doi:10.1016/j.rse.2010.07.010](https://doi.org/10.1016/j.rse.2010.07.010)

* **Cohen, W. B., Yang, Z., Healey, S. P., Kennedy, R. E., and Gorelick, N., 2018.**
A LandTrendr multispectral ensemble for forest disturbance detection. In Remote Sensing of
Environment. *Science Direct*,
205: 131-140
[doi:10.1016/j.rse.2017.11.015](https://doi.org/10.1016/j.rse.2017.11.015)

* **Foga, S., Scaramuzza, P.L., Guo, S., Zhu, Z., Dilley, R.D., Beckmann,
T., Schmidt, G.L., Dwyer, J.L., Hughes, M.J., Laue, B., 2017.** Cloud
detection algorithm comparison and validation for operational Landsat data
products. In Remote Sensing of Environment.  *Science Direct*, 194: 379-390
[doi:10.1016/j.rse.2017.03.026](http://doi.org/10.1016/j.rse.2017.03.026)

* **U.S. Geological Survey, 2019.** USGS 3D Elevation Program Digital Elevation
Model, accessed August 2022 at https://developers.google.com/earth-engine/datasets/catalog/USGS_3DEP_10m

* **Healey, S. P., Cohen, W. B., Yang, Z., Kenneth Brewer, C., Brooks, E. B.,
Gorelick, N., Hernandez, A. J., Huang, C., Joseph Hughes, M., Kennedy,
R. E., Loveland, T. R., Moisen, G. G., Schroeder, T. A., Stehman, S. V.,
Vogelmann, J. E., Woodcock, C. E., Yang, L., and Zhu, Z., 2018.**
Mapping forest change using stacked generalization: An ensemble approach. In Remote Sensing of
Environment. *Science Direct*,
204: 717-728
[doi:10.1016/j.rse.2017.09.029](https://doi.org/10.1016/j.rse.2017.09.029)

* **Kennedy, R. E., Yang, Z., and Cohen, W. B., 2010.**
Detecting trends in forest disturbance and recovery using yearly Landsat time series: 1.
LandTrendr - Temporal segmentation algorithms. In Remote Sensing of Environment.
*Science Direct*,
114(12): 2897-2910
[doi:10.1016/j.rse.2010.07.008](https://doi.org/10.1016/j.rse.2010.07.008)

* **Kennedy, R., Yang, Z., Gorelick, N., Braaten, J., Cavalcante, L., Cohen, W., and Healey, S., 2018.**
Implementation of the LandTrendr Algorithm on Google Earth Engine. In Remote Sensing. *MDPI*,
10(5): 691
[doi:10.3390/rs10050691](https://doi.org/10.3390/rs10050691)

* **Sentinel-Hub, 2021.**
Sentinel 2 Cloud Detector. [Online].
Available at: [https://github.com/sentinel-hub/sentinel2-cloud-detector](https://github.com/sentinel-hub/sentinel2-cloud-detector)

* **Weiss, A.D., 2001.**
Topographic position and landforms analysis Poster Presentation, ESRI Users Conference,
San Diego, CAZhu, Z., and Woodcock, C. E. (2012).
Object-based cloud and cloud shadow detection in Landsat imagery.
118: 83-94

* **Zhu, Z., and Woodcock, C. E., 2012.**
Object-based cloud and cloud shadow detection in Landsat imagery. In Remote Sensing of
Environment. *Science Direct*,
118: 83-94
[doi:10.1016/j.rse.2011.10.028](https://doi.org/10.1016/j.rse.2011.10.028)

* **Zhu, Z., and Woodcock, C. E., 2014.**
Continuous change detection and classification of land cover using all available Landsat data.
In Remote Sensing of Environment. *Science Direct*,
144: 152-171
[doi:10.1016/j.rse.2014.01.011](https://doi.org/10.1016/j.rse.2014.01.011)

## 覆盖范围与时间

- 覆盖范围：空间：美国本土与本土以外地区；时间：1985 年至 2022 年（逐年）；分辨率：30 米。
- 时间范围：1985-01-01 至 2022-12-31

## 分辨率与规格

- 空间分辨率：约 30 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Change | 最终专题 LCMS 变化产品。每年共制图三个变化类别（缓慢损失、快速损失与增加）。每个类别用单独的随机森林模型预测，输出像元属于该类别的概率（随机森林模型中树的比例）。因此，单个像元每年有三个不同的模型输出。最终类别被赋为概率最高且超过指定阈值的变化类别。没有任何值超过各类别各自阈值的像元被赋为稳定（Stable）类别。 | 30 |  |
| Land_Cover | 最终专题 LCMS 土地覆盖产品。每年共使用 TimeSync 参考数据与源自 Landsat 影像的光谱信息制图 14 个土地覆盖类别。每个类别用单独的随机森林模型预测，输出像元属于该类别的概率。因此，单个像元每年有 14 个不同的模型输出，最终类别被赋为概率最高的土地覆盖。14 个土地覆盖类别中 7 个指示单一土地覆盖，即该土地覆盖类型占据像元大部分面积且没有其他类别覆盖像元的 10% 以上。另有 7 个混合类别，表示像元中还有一种土地覆盖类别覆盖至少 10%。 | 30 |  |
| Land_Use | 最终专题 LCMS 土地利用产品。每年共使用 TimeSync 参考数据与源自 Landsat 影像的光谱信息制图 6 个土地利用类别。每个类别用单独的随机森林模型预测，输出像元属于该类别的概率。因此，单个像元每年有 6 个不同的模型输出，最终类别被赋为概率最高的土地利用。 | 30 |  |
| Change_Raw_Probability_Slow_Loss | LCMS 建模的缓慢损失原始概率。定义为：缓慢损失包括 TimeSync 变化过程解译中的以下类别——结构衰退：树木或其他木本植被被非人为或非机械因素带来的不利生长条件物理改变的土地。此类损失通常应在光谱信号中形成趋势（如 NDVI 下降、湿度下降、SWIR 上升等），但趋势可能微妙。结构衰退发生在木本植被环境中，最可能来自昆虫、疾病、干旱、酸雨等。结构衰退可包括不导致死亡的落叶事件，如舞毒蛾与云杉芽虫侵染，可能在 1、2 年内恢复。光谱衰退：地块的光谱信号在一个或多个光谱波段或指数上呈趋势（如 NDVI 下降、湿度下降、SWIR 上升等）。例子包括：a) 非森林/非木本植被呈提示衰退的趋势，或 b) 木本植被呈与木本植被损失无关的衰退趋势，如成熟树冠闭合导致阴影增加、物种组成从针叶变为阔叶，或干旱期（相对于更强、更急性的干旱）导致活力明显下降但无木质材料或叶面积损失。 | 30 |  |
| Change_Raw_Probability_Fast_Loss | LCMS 建模的快速损失原始概率。定义为：快速损失包括 TimeSync 变化过程解译中的以下类别——火：被火改变的土地，不论点火原因（自然或人为）、严重程度或土地利用。采伐：树木、灌木或其他植被被人为主段切断或移除的林地。例子包括皆伐、火或虫害后的抢救性采伐、间伐与其他森林经营处方（如伞伐/留母树采伐）。机械：树木、灌木或其他植被被链式、刮擦、刷锯、推土或其他非森林植被移除方法机械切断或移除的非林地。风/冰：植被被飓风、龙卷风、风暴等恶劣天气事件的风（包括冰暴的冻雨）改变的土地（不论用途）。水文：洪水显著改变木本覆盖或其他土地覆盖要素的土地（不论用途）（如洪水后河床内外的砾石与植被新混合物）。堆积：被与滑坡、雪崩、火山、泥石流等相关的自然物质运动改变的土地（不论用途）。其他：光谱趋势或其他支持证据提示已发生扰动或变化事件，但确切原因无法确定、或变化类型不符合上述任何变化过程类别的土地（不论用途）。 | 30 |  |
| Change_Raw_Probability_Gain | LCMS 建模的增加原始概率。定义为：因一年或多年生长与演替而植被覆盖增加的土地。适用于任何可能表达与植被再生长相关的光谱变化的区域。在建成区，生长可来自植被成熟与/或新铺设的草坪与景观。在森林中，生长包括从裸地起的植被生长，以及中间层与共优势树木的超越生长与/或低矮草与灌木。对这些变化被视为生长/恢复，光谱值应紧密遵循上升趋势线（如正斜率，若延伸至约 20 年，量级约为 0.10 个 NDVI 单位）并持续数年。 | 30 |  |
| Land_Cover_Raw_Probability_Trees | LCMS 建模的树木原始概率。定义为：像元大部分由活立木或站立枯死树组成。 | 30 |  |
| Land_Cover_Raw_Probability_Tall-Shrubs-and-Trees-Mix | LCMS 建模的高灌木与树木混合原始概率（仅 SEAK）。定义为：像元大部分由高度超过 1 米的灌木组成，且至少 10% 由活立木或站立枯死树组成。 | 30 |  |
| Land_Cover_Raw_Probability_Shrubs-and-Trees-Mix | LCMS 建模的灌木与树木混合原始概率。定义为：像元大部分由灌木组成，且至少 10% 由活立木或站立枯死树组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb-and-Trees-Mix | LCMS 建模的草/杂类草/草本与树木混合原始概率。定义为：像元大部分由多年生草、杂类草或其他草本植被组成，且至少 10% 由活立木或站立枯死树组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Trees-Mix | LCMS 建模的裸地与树木混合原始概率。定义为：像元大部分由扰动暴露的裸土（如机械清理或森林采伐揭露的土壤）以及沙漠、干盐湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩等常年裸地组成。土路与砾石路也被视为裸地，且至少 10% 由活立木或站立枯死树组成。 | 30 |  |
| Land_Cover_Raw_Probability_Tall-Shrubs | LCMS 建模的高灌木原始概率（仅 SEAK）。定义为：像元大部分由高度超过 1 米的灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Shrubs | LCMS 建模的灌木原始概率。定义为：像元大部分由灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb-and-Shrubs-Mix | LCMS 建模的草/杂类草/草本与灌木混合原始概率。定义为：像元大部分由多年生草、杂类草或其他草本植被组成，且至少 10% 由灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Shrubs-Mix | LCMS 建模的裸地与灌木混合原始概率。定义为：像元大部分由扰动暴露的裸土（如机械清理或森林采伐揭露的土壤）以及沙漠、干盐湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩等常年裸地组成。土路与砾石路也被视为裸地，且至少 10% 由灌木组成。 | 30 |  |
| Land_Cover_Raw_Probability_Grass-Forb-Herb | LCMS 建模的草/杂类草/草本原始概率。定义为：像元大部分由多年生草、杂类草或其他草本植被组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-and-Grass-Forb-Herb-Mix | LCMS 建模的裸地与草/杂类草/草本混合原始概率。定义为：像元大部分由扰动暴露的裸土（如机械清理或森林采伐揭露的土壤）以及沙漠、干盐湖、岩石露头（包括地表采矿活动暴露的矿物与其他地质材料）、沙丘、盐滩与海滩等常年裸地组成。土路与砾石路也被视为裸地，且至少 10% 由多年生草、杂类草或其他草本植被组成。 | 30 |  |
| Land_Cover_Raw_Probability_Barren-or-Impervious | LCMS 建模的裸地或不透水原始概率。定义为：像元大部分由 1) 扰动暴露的裸土以及沙漠、干盐湖、岩石露头、沙丘、盐滩与海滩等常年裸地（土路与砾石路也被视为裸地），或 2) 水不能渗透的人造材料，如铺砌道路、屋顶与停车场组成。 | 30 |  |
| Land_Cover_Raw_Probability_Snow-or-Ice | LCMS 建模的雪或冰原始概率。定义为：像元大部分由雪或冰组成。 | 30 |  |
| Land_Cover_Raw_Probability_Water | LCMS 建模的水体原始概率。定义为：像元大部分由水组成。 | 30 |  |
| Land_Use_Raw_Probability_Agriculture | LCMS 建模的农业原始概率。定义为：用于生产食物、纤维与燃料的土地，处于植被或非植被状态。包括但不限于耕作与未耕作农田、干草地、果园、葡萄园、集中式牲畜养殖场，以及种植用于生产水果、坚果或浆果的区域。主要用于农业用途的道路（即不用于城镇间公共交通的道路）被视为农业土地利用。 | 30 |  |
| Land_Use_Raw_Probability_Developed | LCMS 建模的建成原始概率。定义为：被人造结构覆盖的土地（如高密度住宅、商业、工业、采矿或交通），或植被（包括树木）与结构的混合（如低密度住宅、草坪、休闲设施、墓地、交通与公用设施走廊等），包括任何被人类活动功能性改变的土地。 | 30 |  |
| Land_Use_Raw_Probability_Forest | LCMS 建模的森林原始概率。定义为：被种植或自然植被覆盖、且在近期演替序列的某个时刻含有（或可能含有）10% 或以上树冠覆盖的土地。这可包括天然林的落叶、常绿与/或混交类别、人工林与木本湿地。 | 30 |  |
| Land_Use_Raw_Probability_Non-Forest-Wetland | LCMS 建模的非森林湿地原始概率。定义为：毗邻可见水位或位于其内（永久或季节性饱和）、以灌木或多年生挺水植物为主的土地。这些湿地可位于湖泊、河道或河口的向岸侧；在河流洪泛区；在孤立的集水区；或在坡地上。它们也可作为农业景观中的草原洼地、排水沟与牲畜池塘出现，也可作为湖泊或河流中央的岛屿出现。其他例子还包括沼泽（marshes、bogs、swamps）、泥沼、 muskeg、slough、fen 与 bayou。 | 30 |  |
| Land_Use_Raw_Probability_Other | LCMS 建模的其他原始概率。定义为：光谱趋势或其他支持证据提示已发生扰动或变化事件，但确切原因无法确定、或变化类型不符合上述任何变化过程类别的土地（不论用途）。 | 30 |  |
| Land_Use_Raw_Probability_Rangeland-or-Pasture | LCMS 建模的牧场或草场原始概率。定义为：此类包括以下任一区域：a) 牧场（rangeland），植被是原生草、灌木、杂类草与草类植物的混合，主要由降雨、温度、高程与火等自然因素与过程产生，有限管理可包括计划烧除以及家养与野生食草动物放牧；或 b) 草场（pasture），植被可从混合的、大体天然的草、杂类草与草本，到被播种与管理以维持近单一种植的、以草种为主的更受管理的植被。 | 30 |  |
| QA_Bits | 关于年度 LCMS 产品产出值来源的辅助信息。 | 30 |  |

## 能拿来做什么

- 做全美景观变化年度监测。
- 分析森林扰动与恢复轨迹。
- 为土地管理提供变化/覆盖/利用三套产品。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('USFS/GTAC/LCMS/v2022-8');
```

- 数据集编号（Earth Engine ID）：`USFS/GTAC/LCMS/v2022-8`
- 提供方：USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/USFS_GTAC_LCMS_v2022-8
* [A more detailed code example of using LCMS data](https://github.com/google/earthengine-community/blob/master/datasets/scripts/LCMS_Visualization.js).

## 许可与引用

- 许可：proprietary
- 关键词：change, change-detection, forest, gtac, landcover, landsat-derived, landuse, landuse-landcover, lcms, redcastle-resources, rmrs, sentinel2-derived, time-series, usda, usfs
- 数据引用：USDA Forest Service. 2023. USFS Landscape Change Monitoring System
v2022.8 (Conterminous United States and Southeastern Alaska).
Salt Lake City, Utah.


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 补充信息（官方核验补充）

- 精确空间范围：经度 -135.286° 至 -56.4463°，纬度 20.3838° 至 52.4594°。〔来源：STAC extent.spatial.bbox〕
- 时间范围（精确到日）：1985-01-01 至 2022-12-31。〔来源：STAC extent.temporal.interval〕
- 原生地面采样距离（GSD）：30 米（与金字塔名义像元大小口径可能不同，引用分辨率时请注明）。〔来源：STAC summaries.gsd〕
- 官方推荐可视化参数：ChangeViz（波段 Change，拉伸 1 – 5，调色板 3d4551, f39268, d54309, 00a398, 1b1716, b30088）；lcViz（波段 Land_Cover，拉伸 1 – 15，调色板 15 色）；luViz（波段 Land_Use，拉伸 1 – 7，调色板 3d4551, f39268, d54309, 00a398, 1b1716）。〔来源：STAC summaries.gee:visualizations〕
- 使用条款原文：The USDA Forest Service makes no warranty, expressed or implied, including the warranties of merchantability and fitness for a particular purpose, nor assumes any legal liability or responsibility for the accuracy, reliability, completeness or utility of these geospatial data, or for the improper or incorrect use of these geospatial data. These geospatial data and related maps or graphics are not legal documents and are not intended to be used as such. The data and maps may not be used to determine title, ownership, legal descriptions or boundaries, legal jurisdiction, or restrictions that may be in place on either public or private land. Natural hazards may or may not be depicted on the data and maps, and land users should exercise due caution. The data are dynamic and may change over time. The user is responsible to verify the limitations of the geospatial data and to use the data accordingly. These data were collected using funding from the U.S. Government and can be used without additional permissions or fees. If you use these data in a publication, presentation, or other research product please use the following citation: USDA Forest Service. 2023. USFS Landscape Change Monitoring System v2022.8 (Conterminous United States and Southeastern Alaska). Salt Lake City, Utah.（注：本页许可字段为 proprietary，系目录分类标签，实际使用以上述条款原文为准）〔来源：STAC gee:terms_of_use〕
- 弃用与版本信息：deprecated = true（已弃用）；gee:status = deprecated；version = v2022.8；latest-version: projects_gtac-data-publish_assets_LCMS_Product_Version_2025-11；predecessor-version: USFS_GTAC_LCMS_v2021-7；successor-version: USFS_GTAC_LCMS_v2023-9。〔来源：STAC deprecated / gee:status / version / links〕
- 提供方与角色：USDA Forest Service (USFS) Geospatial Technology and Applications Center (GTAC)（许可方、生产方）；Google Earth Engine（托管方）。〔来源：STAC providers〕

> 本节为充实回填新增，事实均来自 Earth Engine 官方 STAC 元数据（https://earthengine-stac.storage.googleapis.com/catalog/USFS/USFS_GTAC_LCMS_v2022-8.json），逐条标注了来源；与正文如有口径差异，以本节注明的来源为准。
## 同类数据

- [USFS Landscape Change Monitoring System  v2024-10 (CONUS and OCONUS) [deprecated]](/pages/fde64ac6/)
- [USFS Landscape Change Monitoring System v2020.5 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/b89ba2b0/)
- [USFS Landscape Change Monitoring System v2020.6 (Puerto Rico - US Virgin Islands only) [deprecated]](/pages/92ac8d46/)
- [USFS Landscape Change Monitoring System v2021.7 (Conterminous United States and Southeastern Alaska) [deprecated]](/pages/ff17e0cf/)

> **注意：该数据集已被官方标记为弃用（deprecated），请优先考虑其替代产品。**
