---
title: "AGLC 2000–2015: Annual Global Land Cover at 30 m"
date: 2022-01-28 09:39:47
---

# AGLC 2000–2015: Annual Global Land Cover at 30 m

## What this dataset is

The **AGLC-2000-2015** (Annual Global Land Cover 2000-2015) dataset introduced on this page is a year-by-year global land cover change dataset at 30 m resolution for 2000–2015. Researchers built it on the GEE (Google Earth Engine) platform, using several existing global land cover products, Landsat satellite imagery and a large number of manually interpreted samples, combined with multi-source data fusion, time-series change detection and machine learning methods.

Unlike products that give a "snapshot" for a single year, this dataset has a map for every year, making it suitable for watching how land cover changes over time. This page introduces its data sources and classification system (10 classes in total), production method, accuracy assessment (the benchmark-year product AGLC-2015 has an overall accuracy of 76.10%) and dynamic change analyses of three typical regions, and ends with the paper citation format and data access links.

## Coverage and time range

- Coverage: global
- Time range: 2000–2015, annual

## Resolution and specifications

- Spatial resolution: 30 m
- Classification system: cropland, forest, grassland, shrubland, wetland, water, tundra, impervious surface, bare land, and permanent snow and ice — 10 classes in total
- Benchmark-year product AGLC-2015: overall accuracy 76.10%, Kappa coefficient 0.72; the inter-annual classification model: overall accuracy 84.10%, Kappa coefficient 0.81

## What you can use it for

- Analysing year-by-year dynamics of global or regional land cover from 2000 to 2015
- Studying the effects of environmental change and human activities on land cover change (the original study takes the Serlin Co area of the Qinghai–Tibet Plateau, the Pearl River Delta and the southern Amazon rainforest as examples)
- Cross-comparison and validation against 30 m products such as GlobeLand30, FROM-GLC and GLC-FCS30

## 1. Overview of the data product

Using the Google Earth Engine platform, existing global land cover products, Landsat satellite imagery and a large number of manually visually interpreted samples, combined with methods such as multi-data fusion, time-series change detection and machine learning, researchers developed a year-by-year global land cover change dataset at 30 m resolution for 2000–2015, AGLC-2000-2015 (Annual Global Land Cover 2000-2015).

Based on the AGLC-2000-2015 dataset, this paper selectively analyses the inter-annual land cover changes of three typical regions for verification. The results show that the AGLC-2000-2015 dataset reaches a high level of accuracy: the overall accuracy of the benchmark-year product (AGLC-2015) is 76.10% with a Kappa coefficient of 0.72, significantly better than the existing 30 m global land cover products Globeland 30, FROM-GLC and GLC-FCS30; the overall accuracy and Kappa coefficient of the inter-annual classification model are 84.10% and 0.81 respectively, and the average overall accuracy on every continent exceeds 80.00%, indicating that the model performs well in multi-class global land cover classification.

## 2. Data sources and classification system

The land cover products used in this study include the following seven: the global land cover dataset Globeland30, the global land cover dataset FROM-GLC, the global fine surface cover product dataset GLC-FCS30, the global continuous-time urban land dynamic expansion and regreening dataset GAUD, the Global Forest Change data GFC, the global water dataset JRC GSW, and the global land cover dataset ESA CCI-LC.

The Landsat imagery comes from the surface reflectance data provided by the Google Earth Engine platform from the Landsat 5 TM (2000–2011), Landsat 7 ETM+ (2011–2013) and Landsat 8 OLI (2013–2015) sensors, after atmospheric and terrain correction.

The classification system used in this study is shown in the table below. Referring to existing land cover classification systems (Chen et al., 2016) and the actual situation, the land cover classification system of this paper includes 10 types: cropland, forest, grassland, shrubland, wetland, water, tundra, impervious surface, bare land and permanent snow and ice.

![](http://pics.landcover100.com/pics//image/20220128085442.png)

## 3. Data production method

![](http://pics.landcover100.com/pics//image/20220128085511.png)
This paper implements long time-series global land cover mapping at 30 m resolution for 2000–2015 on the GEE platform. The basic idea is:

(1) Develop a high-accuracy land cover dataset for the benchmark year (2015);

(2) Detect the land cover change regions year by year through change detection methods;

(3) Build a reliable classification model to classify the land cover of the changed regions;

(4) Combine the benchmark-year land cover data with the classification results of the changed regions to generate the year-by-year data products.

## 4. Accuracy assessment of the data

Using a multi-source data fusion method based on D-S evidence theory, this study produced the 2015 global land cover product AGLC-2015. To understand the source composition of the fused data AGLC-2015, local areas are shown where the land cover classifications of AGLC-2015, Globeland30, FROM-GLC and GLC-FCS30 agree.

![](http://pics.landcover100.com/pics//image/20220128085558.png)
![](http://pics.landcover100.com/pics//image/20220128085618.png)
The global mapping results of AGLC-2015 show that the spatial pattern of land cover in AGLC-2015 is roughly the same as the actual situation and reflects the real land cover well. For example, southeastern China, the central United States, the region from the Hungarian Plain to the Siberian Plain, and most of India show high-density cropland distribution; forest is concentrated in the northern Eurasian continent, eastern North America, the Amazon Basin of South America and the equatorial region of Africa.

![](http://pics.landcover100.com/pics//image/20220128085636.png)
This study uses global validation samples to assess the accuracy of the AGLC-2015 product. The evaluation indicators include overall accuracy OA (Overall Accuracy), Kappa coefficient, producer's accuracy PA (Producer's Accuracy) and user's accuracy UA (User's Accuracy).

The validation results based on 38,025 global validation samples (Table 3) show that the overall accuracy of the AGLC-2015 product is 76.10% and the Kappa coefficient is 0.72. Among the classes, permanent snow and ice has the best classification accuracy, with both PA and UA above 87%. Water is the next best, with both PA and UA above 83%. Forest has a PA as high as 91.99%, but a UA of only 78.45%. Overall, the accuracy of the AGLC-2015 product is satisfactory and highly reliable.

![](http://pics.landcover100.com/pics//image/20220128085654.png)
This study also assessed the accuracy of the AGLC-2015 product on each continent of the world. The overall accuracy of Asia, Europe, Africa, North America and South America is all above 74%, with Kappa coefficients around 0.70, while Oceania has the lowest overall classification accuracy and poor agreement between the classification results and the validation samples. For individual land cover types, forest, cropland, impervious surface and permanent snow and ice have relatively high classification accuracy on all continents. The classification accuracy of cropland, forest and bare land is best in Europe, South America and Africa respectively.

![](http://pics.landcover100.com/pics//image/20220128085715.png)
This study also compared the AGLC-2015 classification results with Globeland30, FROM-GLC and GLC-FCS30. In terms of overall accuracy, the AGLC-2015 product (76.10%) is clearly higher than Globeland30 (63.49%), FROM-GLC (61.41%) and GLC-FCS30 (63.46%). In terms of Kappa coefficient, the AGLC-2015 product is the highest, with the best agreement with the validation samples. In the AGLC-2015 product, the PA of forest, water, impervious surface, bare land and permanent snow and ice is higher than in the other three products, and the PA of grassland and shrubland is lower only than FROM-GLC. In the AGLC-2015 product, the UA of grassland, shrubland, wetland and tundra is higher than in the other three products; the UA of water and impervious surface is lower only than FROM-GLC, and the UA of permanent snow and ice is lower only than GLC-FCS30. For grassland, shrubland and wetland, although the classification accuracy of the AGLC-2015 product is relatively low, its UA is still greatly improved compared with the other three products, effectively reducing the misclassification errors of these three classes. Overall, the classification results of the AGLC-2015 product are better than those of the other three products.

![](http://pics.landcover100.com/pics//image/20220128085739.png)
![](http://pics.landcover100.com/pics//image/20220128085802.png)

## 5. Land cover dynamics

To study the effects of environmental change and human activities on land cover change, this paper, based on the AGLC-2010-2015 dataset, selects the Serlin Co lake area of the Qinghai–Tibet Plateau, the Pearl River Delta region and the southern Amazon tropical rainforest region to study the dynamic land cover change processes and their driving factors.

![](http://pics.landcover100.com/pics//image/20220128085823.png)
![](http://pics.landcover100.com/pics//image/20220128085842.png)
![](http://pics.landcover100.com/pics//image/20220128085901.png)
![](http://pics.landcover100.com/pics//image/20220128085918.png)

## 6. Paper and data access

Paper citation format:

许晓聪，李冰洁，刘小平，黎夏，石茜.2021.全球2000年—2015年30 m分辨率逐年土地覆盖制图.遥感学报，25（9）：1896-1916 DOI：10.11834/jrs.20211261

Xu X C，Li B J，Liu X P，Li X and Shi Q. 2021. Mapping annual global land cover changes at a 30 m resolution from 2000 to 2015. National Remote Sensing Bulletin， 25（9）：1896-1916 DOI：10.11834/jrs.20211261

Link to the paper:

http://www.ygxb.ac.cn/thesisDetails#10.11834/jrs.20211261

Data access link:

https://code.earthengine.google.com/?asset=users/xxc/GLC_2000_2015

Public access address:

The benchmark-year land cover product of this paper, AGLC-2015:
https：//datapane. com/u/xiaocong/reports/glc/

## License and citation

Cite the source paper as given in section 6 above (Xu et al., 2021, National Remote Sensing Bulletin, DOI: 10.11834/jrs.20211261). The original page gives no separate licence terms.

## Related datasets

- [GlobeLand30 (GLC30) Global Land Cover at 30 m](/en/pages/d0563c/)
- [FROM-GLC 2017 10 m Land Cover](/en/pages/d288af/)
- [ESA Land Cover 1992–2020 at 300 m](/en/pages/90da87/)
- [Copernicus Global Land Cover Layers: CGLS-LC100 Collection 3](/en/pages/ab21afa1/)
