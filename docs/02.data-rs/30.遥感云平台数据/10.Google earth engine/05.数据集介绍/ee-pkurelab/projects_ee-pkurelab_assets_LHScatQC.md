---
title: "LHScat 质量控制"
date: 2026-11-03 12:00:00
permalink: /pages/0d341d16/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "ascat"
  - "c-bands"
  - "ers"
  - "ku-band"
  - "qscat"
  - "radar"
  - "satellite-imagery"
---

# LHScat 质量控制

<!-- imgpipe:hero -->
![LHScat 质量控制 示例图](/img/datasets/0d341d16.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/ee-pkurelab/assets/LHScatQC），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：LHScat Quality Control

## 这是什么数据

LHScat 数据集是第一个长期（自 1992 年起）、高分辨率（约 8.9 公里）的全球陆地区域月度 C 波段卫星雷达后向散射数据集。它整合了来自欧洲遥感卫星（ERS；1992–2001；C 波段；5.3 GHz）、快速散射计（QSCAT，1999–2009；Ku 波段；13.4 GHz）与高级散射计（ASCAT；自 2007 年起；C 波段；5.255 GHz）的信号。C 波段 ERS 与 ASCAT 之间的 6 年数据空白，通过在 1999–2009 年从 Ku 波段 QSCAT 信号与气候信息建模替代 C 波段信号填补。合并雷达信号的质量通过计算重叠年份（1999–2001 与 2007–2009）C 波段与校正 Ku 波段信号之间的 Pearson 相关系数（Pearson's r）与均方根误差（RMSE）评估。由于信号由多个传感器合并，Pearson's r 与 RMSE 值可用于选择数据合并质量高的像元。更详细信息请参阅描述 LHScat 数据集的论文 (https://essd.copernicus.org/articles/15/1577/2023/)。

## 覆盖范围与时间

- 覆盖范围：空间：全球陆地；时间：1992 年至 2021 年；分辨率：8,900 米。
- 时间范围：1992-04-01 至 2021-08-31

## 分辨率与规格

- 空间分辨率：约 8,900 米
- 数据类型：影像（Image），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| Pearsonr | 重叠年份月度 C 波段与校正 Ku 波段信号之间的 Pearson 相关系数（Pearson's r）。 | 8900 |  |
| RMSE | 重叠年份月度 C 波段与校正 Ku 波段信号之间的均方根误差（RMSE）。 | 8900 |  |

## 能拿来做什么

- 筛选高合并质量的雷达像元。
- 评估多传感器数据融合质量。
- 为后向散射分析提供质量控制。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.Image('projects/ee-pkurelab/assets/LHScatQC');
```

- 数据集编号（Earth Engine ID）：`projects/ee-pkurelab/assets/LHScatQC`
- 提供方：PKURELAB、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_ee-pkurelab_assets_LHScatQC

## 许可与引用

- 许可：CC-BY-NC-4.0
- 关键词：ascat, c-bands, ers, ku-band, qscat, radar, satellite-imagery
- 数据引用：Tao, S., Ao, Z., Wigneron, J.-P., Saatchi, S., Ciais, P., Chave, J., Le Toan, T., Frison, P.-L., Hu, X., Chen, C., Fan, L., Wang, M., Zhu, J., Zhao, X., Li, X., Liu, X., Su, Y., Hu, T., Guo, Q., Wang, Z., Tang, Z., Liu, Y. Y., and Fang, J.: A global long-term, high-resolution satellite radar backscatter data record (1992–2022+): merging C-band ERS/ASCAT and Ku-band QSCAT, Earth Syst. Sci. Data, 15, 1577-1596, [https://doi.org/10.5194/essd-15-1577-2023](https://doi.org/10.5194/essd-15-1577-2023), 2023.
                  Tao, S., Chave, J., Frison, P.-L., Le Toan, T., Ciais, P., Fang, J., Wigneron, J.-P., Santoro, M., Yang, H., Li, X., Labrière, N., and Saatchi, S.: Increasing and widespread vulnerability of intact tropical rainforests to repeated droughts, Proc. Natl. Acad. Sci. USA, 119, e2116626119, [https://doi.org/10.1073/pnas.2116626119](https://doi.org/10.1073/pnas.2116626119), 2022.

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [LHScat:A global long-term, high-resolution satellite radar backscatter datasets](/pages/c9ede575/)
- [2000 年格陵兰镶嵌影像——格陵兰冰制图项目（GIMP）](/pages/c8cdeaa2/)
- [ALOS AVNIR-2 正射影像（ORI）](/pages/d4abf354/)
- [ALOS-2 PALSAR-2 条带模式 2.1 级产品（2024 年 1 月能登地震应急观测）](/pages/b836b19e/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
