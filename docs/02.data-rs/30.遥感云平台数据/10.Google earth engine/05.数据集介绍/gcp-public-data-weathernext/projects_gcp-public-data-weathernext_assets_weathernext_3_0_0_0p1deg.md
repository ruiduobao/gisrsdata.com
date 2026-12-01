---
title: "WeatherNext 3（0.1°）"
date: 2026-11-03 12:00:00
permalink: /pages/a0f281fd/
categories:
  - data-rs
  - 遥感云平台数据
  - Google earth engine
tags:
  - "flood"
  - "forecast"
  - "humidity"
  - "precipitation"
  - "temperature"
  - "weather"
  - "weather-and-climate"
  - "weathernext"
  - "wind"
---

# WeatherNext 3（0.1°）

<!-- imgpipe:hero -->
![WeatherNext 3（0.1°） 示例图](/img/datasets/a0f281fd.jpg)

*示例图来源：Google Earth Engine 官方数据目录（projects/gcp-public-data-weathernext/assets/weathernext_3_0_0_0p1deg），版权归数据提供方所有。*
<!-- /imgpipe:hero -->

英文原名：WeatherNext 3 (0.1&deg;)

## 这是什么数据

WeatherNext 3（0.1&deg;）数据集是一个全球中期**集合天气预报**的实验数据集，由 Google DeepMind 与 Google Research 提供，由下述模型的业务版本生产：[WeatherNext 3：用原始观测提高全球天气模型的分辨率与性能](https://arxiv.org/abs/2609.03582)。

**数据访问**

要请求访问实验数据集，请提交 [WeatherNext 数据请求表](https://docs.google.com/forms/d/e/1FAIpQLSeCf1JY8G78UDWzbm0ly9kJxfSjUIJT5WyMR_HiNqCm-IHIBg/viewform)。

**模型亮点**

* **高分辨率与快速刷新**：0.1&deg;（约 11 公里）全球空间分辨率、原生 1 小时预报时间步、每小时初始化，提前时间长达 15 天。* **实时观测基础**：将全球地球静止卫星镶嵌图直接整合到模型输入，实现当前天气模式的快速同化。* **校准的地表变量**：地表温度/露点对照地面气象站网络校准，降水对照卫星观测（IMERG）校准。* **太阳与能源导向场**：预测多层云量与向下、直接与晴空太阳辐照度，以支持可再生能源与环境建模。

此 Earth Engine 集合提供源自业务 WeatherNext 3 集合的集合汇总统计（均值与离散度），为地理空间分析优化。它包括 19 个 0.1&deg; 格网地表变量，跨六个预计算统计指标——具体为均值、p10、p25、p50、p75 与 p90（共 114 个波段）。

预报时效：

* **6 小时初始化（00、06、12、18 UTC）**：360 小时（15 天）时效。* **临时 1 小时初始化（01–05、07–11、13–17、19–23 UTC）**：48 小时时效。

了解 WeatherNext 的更多信息见 [此处](https://developers.google.com/weathernext/guides/models)。要访问完整的集合数据集与大气数据，去我们的 [Google Cloud Storage 桶](https://developers.google.com/weathernext/guides/gcs)。

**数据可用性**

实验数据集包括实时与历史数据：

* **实时实验数据**：与 1 小时前更新的时间相关的任何数据。* **历史实验数据**：与 1 小时前或更早的时间相关的任何数据。

**更多信息**

* **模型指南与规格**：WeatherNext 的更多细节，包括技术细节与规格，见 [WeatherNext 模型指南](https://developers.google.com/weathernext/guides/models) 与 [WeatherNext 开发者指南](https://developers.google.com/weathernext)。* **研究论文**：基础研究模型的更多信息见 [此处](https://arxiv.org/abs/2609.03582)。请注意，此业务模型的精度可能与研究模型报告的精度不直接对应，预报数据集中可能包括附加变量。* **联系**：问题或允许条款之外的使用，联系 weathernext@google.com。通过电子邮件收集的任何信息将按 [Google 的隐私政策](https://policies.google.com/privacy) 使用。

**发布时间表**

预报发布时间、预期交付窗口与跨平台延迟见 [WeatherNext 发布时间表](https://developers.google.com/weathernext/guides/dissemination)。

**致谢**

此实验数据集由一个使用欧洲中期天气预报中心（ECMWF）数据与产品以及附加第三方提供方数据的模型生成。完整的归因与致谢列表见我们的 [致谢页面](https://storage.googleapis.com/weathernext-public/weathernext-3-attributions-acknowledgements.pdf)。

## 覆盖范围与时间

- 覆盖范围：空间：全球；时间：2026 年（预报）；分辨率：11,132 米（0.1 度）。
- 时间范围：2026-01-01 至 2026-11-02

## 分辨率与规格

- 空间分辨率：约 11,132 米
- 数据类型：影像集合（ImageCollection），在 Google Earth Engine 中调用

| 波段 | 说明 | 分辨率（米） | 波长 |
| --- | --- | --- | --- |
| dewpoint_temperature_2m_mean | 2 米露点温度均值 | 11132 |  |
| dewpoint_temperature_2m_p10 | 2 米露点温度第 10 百分位 | 11132 |  |
| dewpoint_temperature_2m_p25 | 2 米露点温度第 25 百分位 | 11132 |  |
| dewpoint_temperature_2m_p50 | 2 米露点温度第 50 百分位 | 11132 |  |
| dewpoint_temperature_2m_p75 | 2 米露点温度第 75 百分位 | 11132 |  |
| dewpoint_temperature_2m_p90 | 2 米露点温度第 90 百分位 | 11132 |  |
| experimental_tp_1hr_mean | 实验性 1 小时总降水均值 | 11132 |  |
| experimental_tp_1hr_p10 | 实验性 1 小时总降水第 10 百分位 | 11132 |  |
| experimental_tp_1hr_p25 | 实验性 1 小时总降水第 25 百分位 | 11132 |  |
| experimental_tp_1hr_p50 | 实验性 1 小时总降水第 50 百分位 | 11132 |  |
| experimental_tp_1hr_p75 | 实验性 1 小时总降水第 75 百分位 | 11132 |  |
| experimental_tp_1hr_p90 | 实验性 1 小时总降水第 90 百分位 | 11132 |  |
| high_cloud_cover_mean | 高云量均值 | 11132 |  |
| high_cloud_cover_p10 | 高云量第 10 百分位 | 11132 |  |
| high_cloud_cover_p25 | 高云量第 25 百分位 | 11132 |  |
| high_cloud_cover_p50 | 高云量第 50 百分位 | 11132 |  |
| high_cloud_cover_p75 | 高云量第 75 百分位 | 11132 |  |
| high_cloud_cover_p90 | 高云量第 90 百分位 | 11132 |  |
| imerg_tp_1hr_mean | IMERG 1 小时总降水均值 | 11132 |  |
| imerg_tp_1hr_p10 | IMERG 1 小时总降水第 10 百分位 | 11132 |  |
| imerg_tp_1hr_p25 | IMERG 1 小时总降水第 25 百分位 | 11132 |  |
| imerg_tp_1hr_p50 | IMERG 1 小时总降水第 50 百分位 | 11132 |  |
| imerg_tp_1hr_p75 | IMERG 1 小时总降水第 75 百分位 | 11132 |  |
| imerg_tp_1hr_p90 | IMERG 1 小时总降水第 90 百分位 | 11132 |  |
| low_cloud_cover_mean | 低云量均值 | 11132 |  |
| low_cloud_cover_p10 | 低云量第 10 百分位 | 11132 |  |
| low_cloud_cover_p25 | 低云量第 25 百分位 | 11132 |  |
| low_cloud_cover_p50 | 低云量第 50 百分位 | 11132 |  |
| low_cloud_cover_p75 | 低云量第 75 百分位 | 11132 |  |
| low_cloud_cover_p90 | 低云量第 90 百分位 | 11132 |  |
| mean_sea_level_pressure_mean | 平均海平面气压均值 | 11132 |  |
| mean_sea_level_pressure_p10 | 平均海平面气压第 10 百分位 | 11132 |  |
| mean_sea_level_pressure_p25 | 平均海平面气压第 25 百分位 | 11132 |  |
| mean_sea_level_pressure_p50 | 平均海平面气压第 50 百分位 | 11132 |  |
| mean_sea_level_pressure_p75 | 平均海平面气压第 75 百分位 | 11132 |  |
| mean_sea_level_pressure_p90 | 平均海平面气压第 90 百分位 | 11132 |  |
| medium_cloud_cover_mean | 中云量均值 | 11132 |  |
| medium_cloud_cover_p10 | 中云量第 10 百分位 | 11132 |  |
| medium_cloud_cover_p25 | 中云量第 25 百分位 | 11132 |  |
| medium_cloud_cover_p50 | 中云量第 50 百分位 | 11132 |  |
| medium_cloud_cover_p75 | 中云量第 75 百分位 | 11132 |  |
| medium_cloud_cover_p90 | 中云量第 90 百分位 | 11132 |  |
| sea_surface_temperature_mean | 海表温度均值 | 11132 |  |
| sea_surface_temperature_p10 | 海表温度第 10 百分位 | 11132 |  |
| sea_surface_temperature_p25 | 海表温度第 25 百分位 | 11132 |  |
| sea_surface_temperature_p50 | 海表温度第 50 百分位 | 11132 |  |
| sea_surface_temperature_p75 | 海表温度第 75 百分位 | 11132 |  |
| sea_surface_temperature_p90 | 海表温度第 90 百分位 | 11132 |  |
| surface_solar_radiation_downwards_1hr_mean | 1 小时向下地表太阳辐射均值 | 11132 |  |
| surface_solar_radiation_downwards_1hr_p10 | 1 小时向下地表太阳辐射第 10 百分位 | 11132 |  |
| surface_solar_radiation_downwards_1hr_p25 | 1 小时向下地表太阳辐射第 25 百分位 | 11132 |  |
| surface_solar_radiation_downwards_1hr_p50 | 1 小时向下地表太阳辐射第 50 百分位 | 11132 |  |
| surface_solar_radiation_downwards_1hr_p75 | 1 小时向下地表太阳辐射第 75 百分位 | 11132 |  |
| surface_solar_radiation_downwards_1hr_p90 | 1 小时向下地表太阳辐射第 90 百分位 | 11132 |  |
| temperature_2m_mean | 2 米温度均值 | 11132 |  |
| temperature_2m_p10 | 2 米温度第 10 百分位 | 11132 |  |
| temperature_2m_p25 | 2 米温度第 25 百分位 | 11132 |  |
| temperature_2m_p50 | 2 米温度第 50 百分位 | 11132 |  |
| temperature_2m_p75 | 2 米温度第 75 百分位 | 11132 |  |
| temperature_2m_p90 | 2 米温度第 90 百分位 | 11132 |  |
| total_cloud_cover_mean | 总云量均值 | 11132 |  |
| total_cloud_cover_p10 | 总云量第 10 百分位 | 11132 |  |
| total_cloud_cover_p25 | 总云量第 25 百分位 | 11132 |  |
| total_cloud_cover_p50 | 总云量第 50 百分位 | 11132 |  |
| total_cloud_cover_p75 | 总云量第 75 百分位 | 11132 |  |
| total_cloud_cover_p90 | 总云量第 90 百分位 | 11132 |  |
| total_precipitation_1hr_mean | 1 小时总降水均值 | 11132 |  |
| total_precipitation_1hr_p10 | 1 小时总降水第 10 百分位 | 11132 |  |
| total_precipitation_1hr_p25 | 1 小时总降水第 25 百分位 | 11132 |  |
| total_precipitation_1hr_p50 | 1 小时总降水第 50 百分位 | 11132 |  |
| total_precipitation_1hr_p75 | 1 小时总降水第 75 百分位 | 11132 |  |
| total_precipitation_1hr_p90 | 1 小时总降水第 90 百分位 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_mean | 1 小时全天空地表直接太阳辐射均值 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_p10 | 1 小时全天空地表直接太阳辐射第 10 百分位 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_p25 | 1 小时全天空地表直接太阳辐射第 25 百分位 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_p50 | 1 小时全天空地表直接太阳辐射第 50 百分位 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_p75 | 1 小时全天空地表直接太阳辐射第 75 百分位 | 11132 |  |
| total_sky_direct_solar_radiation_at_surface_1hr_p90 | 1 小时全天空地表直接太阳辐射第 90 百分位 | 11132 |  |
| u_component_of_wind_100m_mean | 100 米 U 风分量均值 | 11132 |  |
| u_component_of_wind_100m_p10 | 100 米 U 风分量第 10 百分位 | 11132 |  |

## 能拿来做什么

- 做中期天气预报与集合预报分析。
- 为气象研究提供 AI 天气模型预报。
- 评估降水、温度与风预报。

## 怎么获取

在 Earth Engine 中调用：

```js
var dataset = ee.ImageCollection('projects/gcp-public-data-weathernext/assets/weathernext_3_0_0_0p1deg');
```

- 数据集编号（Earth Engine ID）：`projects/gcp-public-data-weathernext/assets/weathernext_3_0_0_0p1deg`
- 提供方：Google、Google Earth Engine
- 官方介绍：https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_weathernext_3_0_0_0p1deg

## 许可与引用

- 许可：proprietary
- 关键词：flood, forecast, humidity, precipitation, temperature, weather, weather-and-climate, weathernext, wind
- 数据引用：For Real-Time Experimental Data, please see the applicable Terms of Use
for citation requirements.

If you disclose findings arising from the Historical Data, you must cite
"&copy; 2026 DeepMind Technologies Limited's machine learning models used to
create the experimental data made available at
[https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_weathernext_3_0_0_0p1deg](https://developers.google.com/earth-engine/datasets/catalog/projects_gcp-public-data-weathernext_assets_weathernext_3_0_0_0p1deg)
under CC BY 4.0 licence terms. This data is intended for experimental
modelling only and is not intended, validated, or approved for real
world use."


> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。

## 同类数据

- [WeatherNext 3 (0.05&deg;)](/pages/d246c4f8/)
- [GFPLAIN250 米：全球 250 米洪泛区数据集](/pages/fcae03ea/)
- [GLCF：Landsat 全球内陆水体](/pages/500a347f/)
- [GRACE 月度质量格网版本 06 第 04 版 - 陆地](/pages/d281cddf/)

> 本页介绍整理自 Google Earth Engine 官方数据目录（STAC），文字与元数据的版权归数据提供方所有。
