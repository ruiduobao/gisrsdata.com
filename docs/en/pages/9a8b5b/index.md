---
title: "Vegetation Indices: A Complete Guide"
date: 2022-01-28 14:37:01
---

# Vegetation Indices: A Complete Guide

## What this dataset is

This page is a compilation of commonly used vegetation indices. A vegetation index is an important parameter for analysing crop growth: vegetation reflects different wavelengths with different strength, and combining the reflectance of several bands with a formula gives a quantitative measure of how vegetation is growing, which is why these indices are widely used in agriculture, forestry, ecology and the environment.

The page compiles 19 indices — NDVI, RECl, NDRE, MSAVI, GNDVI, NDWI, MNDWI, NDMI, SAVI, OSAVI, ARVI, EVI, VARI, LAI, NBR, SIPI, GCI, NDSI and ISTACK — and gives the formula, characteristics and best time to use each one, so you can look up the section you need. The original page also links to a list of common spectral indices covering 123 indices, and lists references at the end.

## What you can use it for

- Monitor crop growth and health (e.g. NDVI, EVI, GCI)
- Estimate chlorophyll, nitrogen content and vegetation water content (e.g. RECl, NDRE, NDMI)
- Extract water bodies and monitor flooded or irrigated farmland (e.g. NDWI, MNDWI)
- Extract burned areas and monitor vegetation recovery after fire (e.g. NBR)
- Detect snow cover and distinguish snow from clouds (e.g. NDSI)

## Common vegetation indices

Vegetation indices are important parameters for crop growth analysis. In remote sensing, because vegetation indices help observe the growth and development of crops, they are widely used in agriculture.

With advances in sensors, Earth observation satellites have provided remote sensing specialists with new data to advance their research and improve existing analyses. Among these, remote sensing applications in agriculture require the use of various vegetation indices. To that end, a list of some common vegetation indices is compiled here, describing the characteristics and scope of application of each. To learn about more indices, please see the [list of common spectral indices](https://zhuanlan.zhihu.com/p/460823576), which contains 123 indices, including formulas and links to the original papers.

## Normalized Difference Vegetation Index (NDVI)

Because vegetation reflects strongly in the near-infrared band, where its reflectance is high, and absorbs strongly in the red band, where its reflectance is low, the Normalized Difference Vegetation Index (NDVI) quantifies vegetation growth by computing the difference between the near-infrared and red bands. This index reflects vegetation health and growth. Because it is simple to compute and highly indicative, it is widely used in agriculture, forestry, ecology and the environment; it is also an important input parameter for retrieving ecological and physical parameters, and is one of the most widely used vegetation indices today. Among the typical spectral vegetation indices, [NDVI](https://eos.com/make-an-analysis/ndvi/) is one of the indices best suited to monitoring crop growth dynamics, because it measures the photosynthetically active biomass in plants. However, this vegetation index is very sensitive to soil brightness and atmospheric effects, which are mitigated in other indices such as EVI, SAVI, ARVI, GCL or SIPI.

**Formula**:    
NDVI = (NIR – RED) / (NIR + RED)
**Characteristics**: NDVI is the most common vegetation index in remote sensing. It can be used throughout the crop production season, unless the vegetation cover is too sparse and its spectral reflectance is therefore too low.

**When to use**: NDVI values are most accurate in mid-season, during the most active stage of crop growth.

## Red-Edge Chlorophyll Vegetation Index (RECl)

The ReCI vegetation index responds to the chlorophyll content in nitrogen-nourished leaves. ReCI shows the photosynthetic activity of the canopy.

**Formula**:  

ReCI = (NIR / RED) - 1

**Characteristics**: Because the chlorophyll content depends directly on the nitrogen content in the plant — which is what makes a plant "green" — this vegetation index in remote sensing helps detect areas of yellowing or leaf loss.

**When to use**: ReCI values are most useful during the active development stage of vegetation, but are not suitable for the harvest season.

## Normalized Difference Red Edge Vegetation Index (NDRE)

NDRE [index](https://eos.com/industries/agriculture/ndre/) combines the near-infrared (NIR) spectral band with a specific band for the narrow range between visible red and the Red-NIR transition zone (the so-called red-edge region). For the best data accuracy, it is recommended to use NDRE together with NDVI.

**Formula**:  

NDRE = (NIR – RED EDGE) / (NIR + RED EDGE)

**Characteristics**: This vegetation index is suitable for high-density canopy cover.

**When to use**: NDRE is usually used to monitor crops that have reached the mature stage.

## Modified Soil Adjusted Vegetation Index (MSAVI)

The [MSAVI](https://eos.com/industries/agriculture/msavi/) vegetation index is designed to mitigate the influence of soil on crop monitoring results. It is therefore suitable for situations where NDVI cannot provide accurate values, especially where there is a **high proportion of bare soil, sparse vegetation, or low chlorophyll content in plants**.

**Formula**:  

MSAVI = (2 *NIR + 1 – sqrt ((2 * NIR + 1)2 – 8 * (NIR– RED))) / 2

**Characteristics**: Because MSAVI is adjusted for soil effects and is sensitive to early vegetation in the field, it works even when there is almost no crop cover on the ground.

**When to use**: MSAVI is useful at the very beginning of the crop production season — when the seedlings start to emerge.

## Green Normalized Difference Vegetation Index (GNDVI)

The GNDVI index is a modification of NDVI; it also uses the near-infrared band, but replaces the red band with the green band (540 to 570 nm).

**Formula**:  

GNDVI = (NIR – GREEN) / (NIR + GREEN)

**Characteristics**: GNDVI measures chlorophyll content more accurately than NDVI.

**When to use**: When there is no red band available; to detect withered or ageing crops and measure the nitrogen content in leaves; to monitor vegetation with dense canopies or at the mature stage.

## Normalized Difference Water Index (NDWI)

Based on the differences in spectral response between water bodies and other surface features, McFeeters proposed the Normalized Difference Water Index (NDWI), which uses the ratio of the difference between the green and near-infrared bands to enhance water information and suppress information from vegetation, soil, buildings and other features.

**Formula**:  

NDWI = (GREEN - NIR) / (GREEN + NIR)

**Characteristics**: The NDWI index is often confused with NDMI (Normalized Difference Moisture Index). This index has great advantages in extracting pure water bodies; however, it cannot suppress mountain shadows and the shadows of tall buildings very well.

**When to use**: Detect flooded farmland; allocate flood areas on site; detect irrigated farmland; allocate wetlands.

## Modified Normalized Difference Water Index (MNDWI)

To address the problem that NDWI cannot suppress the shadows of tall buildings well, Xu Hanqiu proposed the Modified Normalized Difference Water Index (MNDWI) on the basis of NDVI, replacing the near-infrared band with the mid-infrared band.

**Formula**:  

MNDWI = (GREEN - S1) / (GREEN + S1)

**Characteristics**: S1 is the surface reflectance of the mid-infrared 1 band. The MNDWI values computed for buildings with this formula become markedly smaller, so the shadows of tall buildings can be suppressed to a certain extent; however, it cannot remove the influence of snow and ice or mountain shadows very well.

**When to use**: Suitable for water bodies where shadows of tall buildings are present.

## Normalized Difference Moisture Index (NDMI)

The Normalized Difference Moisture Index (NDMI) was proposed by Hardisky et al.; it quantifies the water content of the vegetation canopy by computing the difference between the near-infrared and short-wave infrared bands.

**Formula**:  

NDMI = (NIR - S1) / (NIR + S1)

**Characteristics**: In satellite remote sensing data, because vegetation absorbs water strongly in the short-wave infrared band, the reflectance of vegetation in the short-wave infrared band is smaller than in the near-infrared band; NDMI is therefore highly correlated with canopy water content and can be used to estimate vegetation water content. NDMI also has a strong correlation with land surface temperature, so it is often used to analyse changes in land surface temperature as well.

**When to use**: Crop water content and changes in land surface temperature.

## Soil Adjusted Vegetation Index (SAVI)

In sparsely vegetated areas, exposed soil affects the reflectance values in the red and near-infrared bands, and thus affects the NDVI estimates. To eliminate the influence of the soil background, Huete proposed the Soil Adjusted Vegetation Index (SAVI), adding a soil adjustment factor L to NDVI:

**Formula**:  

SAVI = ((NIR - RED) / (NIR + RED + L)) * (1 + L)

**Characteristics**: L ranges from –1 to +1, depending on the density of green vegetation in the area in question. In areas of high green vegetation L=0, in which case SAVI is the same as NDVI. Conversely, for areas of low green vegetation, L = 1. Most typically, L is set [to 0.5 to suit most land cover](https://www.usgs.gov/landsat-missions/landsat-soil-adjusted-vegetation-index).

**When to use**: For analysing young seedlings; suitable for arid areas with sparse vegetation (less than 15% of the total area) and exposed soil surfaces.

## Optimized Soil Adjusted Vegetation Index (OSAVI)

The OSAVI vegetation index is a modified SAVI, and also uses reflectance in the NIR and red spectra. The difference between the two indices is that OSAVI uses the standard value (0.16) for the canopy background adjustment factor.

**Formula**:  

OSAVI = (NIR – RED) / (NIR + RED + 0.16)

**Characteristics**: When canopy cover is low, this adjustment allows OSAVI to vary more with soil than SAVI. OSAVI has better sensitivity for canopy cover above 50%.

**Where to use**: Low-density vegetation areas where bare soil is monitored through the canopy.

## Atmospherically Resistant Vegetation Index (ARVI)

This is the first vegetation index that is relatively insensitive to atmospheric factors (such as aerosols). As shown in the formula, Kaufman and Tanré corrected NDVI by doubling the red band measurement and adding the blue band, to mitigate atmospheric scattering effects.

**Formula**:  

ARVI = (NIR – (2 * RED) + BLUE) / (NIR + (2 * RED) + BLUE)

**Characteristics**: Compared with other indices, ARVI is insensitive to aerosols, and is particularly suitable for monitoring farmland where straw is burned and tropical mountain areas often covered by smoke and dust.

**When to use**: For areas with high atmospheric aerosol content (such as rain, fog, dust, smoke and air pollution).

## Enhanced Vegetation Index (EVI)

Because the NDVI index is easily disturbed by the soil background and the atmosphere, Liu et al. proposed the Enhanced Vegetation Index (EVI) to adjust the NDVI results against atmospheric and soil noise, especially in densely vegetated areas, and in most cases to mitigate [saturation.](https://www.usgs.gov/landsat-missions/landsat-enhanced-vegetation-index) EVI values range from –1 to +1, and for healthy vegetation they vary between 0.2 and 0.8.

**Formula**:  

EVI = 2.5 * ((NIR – RED) / ((NIR) + (C1 * RED) – (C2 * BLUE) + L))

**Characteristics**: EVI includes the coefficients C1 and C2, used to correct for aerosol scattering present in the atmosphere, and L, used to adjust for soil and canopy background. Beginner GIS analysts may be confused about which values to use and how to compute EVI for different satellite data. Traditionally, for NASA's [MODIS](https://eos.com/find-satellite/modis-mcd43a4/) sensor (for which the EVI vegetation index was developed) C1=6, C2=7.5 and L=1. If you want to know how to view the enhanced vegetation index using [Sentinel 2](https://eos.com/find-satellite/sentinel-2/) or [Landsat 8](https://eos.com/find-satellite/landsat-8/) data, use the same values or simply use crop monitoring, which also allows you to download the results. Building on NDVI, EVI introduces the background adjustment parameters C1 and C2 and the atmospheric correction parameter L, so compared with NDVI it has stronger resistance to atmospheric interference and noise, and is more suitable for weather conditions with high aerosol content, as well as for lush vegetation areas.

**When to use**: For analysing areas of the Earth with large amounts of chlorophyll (such as tropical rainforests), preferably in areas with minimal terrain influence (non-mountainous areas).

## Visible Atmospherically Resistant Index (VARI)

The VARI index is very suitable for RGB or colour images, because it applies to the entire visible part of the electromagnetic spectrum (including the red, green and blue bands). Its specific task is to enhance vegetation under strong atmospheric influence, while smoothing illumination variations. VARI can be used with the following satellite sensors: Sentinel-2, Landsat-8, GeoEye-1, [Pleiades-1](https://eos.com/find-satellite/pleiades-1/), Quickbird and IKONOS.

**Formula**:  

VARI = (GREEN – RED) / (GREEN + RED – BLUE

**Characteristics**: Because of its low sensitivity to atmospheric effects, the error of VARI in vegetation monitoring under different atmospheric thicknesses is less than 10%.

**When to use**: For crop condition assessment when the lowest sensitivity to atmospheric effects is needed.

## Leaf Area Index (LAI)

The LAI index is designed to analyse the leaf surface of the Earth and estimate the amount of leaves in a specific area. LAI is a dimensionless measure, computed as the ratio of the leaf area on one side (the illuminated side) to the soil surface it can cover. This vegetation index is very important for monitoring crop and forest health and environmental and climatic conditions. LAI can be scaled from a single plant, to a field crop, to an entire region.

**Formula**:  

LAI = leaf area (m2) / ground area (m2)

**Characteristics**: The LAI leaf vegetation index was introduced into remote sensing for the MODIS sensor to improve on NDVI data. Unlike the latter, it takes terrain features into account, and the spectral bands used for its computation are atmospherically corrected.

If LAI = 3, the leaves can cover the surface three times over. LAI values between 0 and 3.5 are considered high. However, its values saturate due to clouds and bright objects; for data accuracy, these objects should be masked out.

**When to use**: In vegetation health assessment, and as input data in productivity prediction models.

## Normalized Burn Ratio (NBR)

The Normalized Burn Ratio (NBR) was proposed by Lopez et al.; it enhances the characteristic information of burned areas by computing the ratio between the near-infrared and short-wave infrared bands. By definition, the normalized burn ratio is used to highlight burned areas after a fire. The NBR vegetation index equation includes measurements at NIR and SWIR wavelengths: healthy vegetation shows high reflectance in the NIR spectrum, while recently burned vegetation areas have high reflectance in the SWIR spectrum.

This vegetation index is computed from raster images with NIR and SWIR bands, for example from Landsat-7, Landsat-8 or MODIS. Its values range between +1 and –1.

**Formula**:  

NBR = (NIR – SWIR) / (NIR + SWIR)

**Characteristics**: The NBR index has become particularly important in recent years, because extreme weather conditions have led to a marked increase in [wildfires destroying forest biomass](https://eos.com/blog/natural-disasters-2021/) in recent times.

**When to use**: For extracting information on burned areas and monitoring vegetation recovery in burned regions.

## Structure Insensitive Pigment Index (SIPI)

The SIPI vegetation index is useful for analysing vegetation with a variable canopy structure. It estimates the ratio of carotenoids to chlorophyll: increased values indicate vegetation stress.

**Formula**:   
SIPI = (NIR – BLUE) / (NIR – RED)

**Characteristics**: Increased SIPI values (high carotenoids and low chlorophyll) may mean [crop disease](https://eos.com/blog/crop-diseases/), which usually leads to chlorophyll loss in vegetation.

**When to use**: For monitoring plant health in areas where canopy structure or LAI is highly variable, to identify early signs of crop disease or other causes of stress.

## Green Chlorophyll Index (GCI)

In [remote sensing](https://eos.com/blog/types-of-remote-sensing/), the GCI vegetation index is used to estimate the chlorophyll content in various plants. Chlorophyll content reflects the physiological state of vegetation; it decreases in stressed plants, so it can be used as a measure of vegetation health.

**Formula**:  

GCI = NIR / GREEN – 1

**Characteristics**: By using satellite sensors with broad NIR and green wavelengths, chlorophyll amounts can be better predicted with the GCI vegetation index.

**When to use**: To monitor the effects of seasonality, environmental stress or applied pesticides on vegetation health.

## Normalized Difference Snow Index (NDSI)

The [NDSI vegetation index](https://eos.com/make-an-analysis/ndsi/) is suitable for detecting snow cover with a combination of the visible (VIS) green band and the SWIR or NIR bands. The band selection is explained by the high reflectance of snow in SWIR and low reflectance in VIS, while clouds have high reflectance in these spectral regions. This property allows clouds and snow to be distinguished. The presence of snow is understood through the ratio of the difference between VIS and SWIR reflectance.

**Formula**:  

NDSI = (GREEN – SWIR1) / (GREEN + SWIR1)

**Characteristics**: NDSI is similar to fractional snow cover (FSC) in snow detection, but it provides more accurate data than the latter.

**When to use**: In snow mapping, to distinguish snow from clouds.

## Index Stack (ISTACK)

This is a combination of [three indices](https://eos.com/make-an-analysis/index-stack/) (NDVI, NDWI and NDSI) used to generate an image stack. In this merged image stack, specific surface features are assigned their specific conventional colours:

- Vegetation is green;
- Soil, rock and bare soil are shown in blue;
- Snow, clouds, ice and water are all purple.

**Formula**: It is a combination of NDSI, NDVI and NDWI, so the formula depends on the satellite the data comes from.

**Characteristics**: The index stack automatically distinguishes various landscape features and uses index values for image classification and quantitative analysis. By combining various vegetation indices, the potential of this type of analysis can be increased almost without limit. However, ISTACK has one drawback: the similar tones of snow, clouds, ice and water make their separation complicated.

**When to use**: Use NDVI, NDWI and NDSI to automatically distinguish different landscape features; generate image stacks for Landsat-4, 5 and 7; Sentinel-2; MODIS images.



References:

[1] Tian Qingjiu, Min Xiangjun. Research progress on vegetation indices [J]. Advances in Earth Science, 1998(04):10-16.

[2] Guo Ni. Vegetation indices and their research progress [J]. Arid Meteorology, 2003(04):71-75.

[3] Peng Yan, He Guojin, Zhang Zhaoming, Yin Ranyu. Landsat remote sensing index products for China [J]. Science Data Bank (Chinese and English online edition), 2020,5(04):83-90.

[[4] Vegetation Indices As A Satellite-Based Add-On For Agri Solutions (eos.com)](https://eos.com/blog/vegetation-indices/)

## Related datasets

- [GIMMS NDVI From AVHRR Sensors (3rd Generation)](/en/pages/07e994dd/)
- [MODIS Combined 16-Day NDVI [deprecated]](/en/pages/078c2d96/)
- [MOD15A2H.061: Terra Leaf Area Index/FPAR 8-Day Global 500m](/en/pages/07910c63/)
- [MOD16A2.061: Terra Net Evapotranspiration 8-Day Global 500m](/en/pages/040259df/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
