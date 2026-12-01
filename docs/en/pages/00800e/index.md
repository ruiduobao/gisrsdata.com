---
title: "Global 30 m Forest Cover and Change Dataset"
date: 2022-04-06 14:20:34
---

# Global 30 m Forest Cover and Change Dataset

## What this dataset is

This page presents the **global 30 m forest cover and change dataset (GFC30)**, produced by the "Global Ecological Environment Remote Sensing Monitoring 2019 Annual Report" work. The production method was: divide the globe into 43 forest cover zones and build a global zonal forest sample library; on that basis, combine machine learning algorithms with big data analysis, use multi-temporal Landsat data as the main data source, and use the random forest algorithm for large-sample learning and model training to generate global zonal classifiers, finally completing the production of the global forest cover product. The related data products can be downloaded for free from the National Comprehensive Earth Observation Data Sharing Platform.

The page also gives the accuracy evaluation results: the overall accuracy of the 2018 GFC30 product is 90.94%, and it was cross-validated against FROM-GLC10, the global forest height product and other products.

## Coverage and time range

- Coverage: global (produced in 43 forest cover zones)
- Time: the original page evaluates the accuracy of the 2018 product; other years are not stated on the original page

## Resolution and specifications

- Spatial resolution: 30 metres
- Forest definition: the FRA2020 definition is used — forest is land with an area greater than 0.5 hm², trees taller than 5 m and canopy cover greater than 10%, or land able to reach these thresholds, excluding land mainly used for agriculture and urban purposes

## What you can use it for

- Global forest cover mapping and change analysis
- Global ecological environment remote sensing monitoring
- Cross-comparison and validation with other global land cover / forest products

## **1. Data product definition**

In this project, forest follows the FRA2020 definition: forest refers to land with a cover area greater than 0.5 hm2, tree height above 5 m and cover greater than 10%, or land able to reach these conditions, excluding forest land mainly used for agricultural and urban purposes (FRA2020, Terms and Definitions).

## **2. Data product list**

All related data product sets can be downloaded for free from the National Comprehensive Earth Observation Data Sharing Platform. Download official website:
[http://www.chinageoss.cn/geoarc/2019/index.html](http://www.chinageoss.cn/geoarc/2019/index.html)
[https://www.chinageoss.cn/dsp/home/index.jsp](https://www.chinageoss.cn/dsp/home/index.jsp)

![Comparison of global forest cover datasets](http://pics.landcover100.com/pics///624d31c28894c.png)

## **3. Method**

The globe is divided into 43 forest cover zones, and a global zonal forest sample library is established. On this basis, machine learning algorithms are combined with big data analysis, multi-temporal Landsat data is used as the main data source, and the random forest algorithm is used for large-sample learning and model training to generate global zonal forest classifiers, finally completing the production of the global forest cover product.

## **4. Data product accuracy evaluation**

The accuracy of the global 30 m forest cover (30 meter Global Forest Cover, GFC30) product was evaluated by combining direct validation and cross-validation.

**(1) Direct validation**

A stratified random sampling scheme was used to obtain validation points for accuracy evaluation, and the validation points fully represent the various ecological types. The MODIS global vegetation product (MCD12, version 5) was used as the reference benchmark for land cover types, specifically including evergreen broadleaf forest (EBF), evergreen needleleaf forest (ENF), deciduous broadleaf forest (DBF), deciduous needleleaf forest (DNF) and mixed forest (MF); non-forest types include shrubland, grassland, cropland and water bodies. For each class, 1,500 points were randomly selected, and high-resolution imagery such as Google Earth/GF was used for manual inspection and checking, with reference to related data products from the United States, Japan and other countries, combined with part of the field survey data, to ensure the reliability of the validation points. In the end, 39,900 validation points were obtained globally; the spatial distribution of the validation points is shown in Figure A-4. The validation results show that the overall accuracy (OA) of the 2018 GFC30 product is 90.94%.

![Global distribution of validation points](http://pics.landcover100.com/pics///624d32dddf574.png)

**(2) Product cross-validation**

In addition to direct validation, related data products were collected as references to cross-validate the accuracy of the GFC30 product. The reference products include: the 2017 global 10 m land cover product (Finer Resolution Observation and Monitoring of Global Land Cover, 10 meter resolution, FROM-GLC10), the global forest height product, and the data of the Ninth National Forest Resources Inventory of China. Overall accuracy and the Kappa coefficient were chosen as the accuracy metrics.

FROM-GLC10 is the 2017 global 10 m land cover product developed by Gong et al. (2019) using Sentinel data; it is currently the global land cover remote sensing data product with the highest spatial resolution. By comparison, the overall Kappa coefficient is 0.76 and the overall accuracy is 88.31%, showing a high degree of consistency between the two products.

![Product comparison diagram](http://pics.landcover100.com/pics///624d32f86e872.png)

The global forest height product (Forest Canopy Height, FCH) (Wang et al., 2016) was further used as a reference to cross-validate the GFC30 product. Comparing the forest above 5 m in the forest height product (FCH), the overall Kappa coefficient is 0.55 and the overall accuracy is 78.11%.

![Product comparison diagram](http://pics.landcover100.com/pics///624d331d05c46.png)

## 5. **Data notes**

To provide data as accurate as possible, the unit used for the data is thousand hm2 (as in Table 2-1); to keep the report text concise, the unit used in the text is hundred million hm2. The conversion from thousand hm2 to hundred million hm2 is rounded to two decimal places.

Main measurement units

> - 1 hundred million hm2 = 1x 105 thousand hectares = one hundred million hectares
> - 1 Pg C yr-1 = 1×1015 g C yr-1 = one billion tonnes of carbon/year
> - 1 g C m-2 yr-1 = 1 gram of carbon/square metre/year
> - 1 t = 1 tonne

## **6. Data sources**

The data comes from the "Global Ecological Environment Remote Sensing Monitoring 2019 Annual Report" work. With the support of the Ministry of Science and Technology and the Ministry of Finance of the People's Republic of China, it was led by the National Remote Sensing Center, assisted in organisation by the State Key Laboratory of Remote Sensing Science, and specifically implemented and compiled by the Aerospace Information Research Institute of the Chinese Academy of Sciences, Sun Yat-sen University and the University of Electronic Science and Technology of China. This report integrates the related results of research projects including the Global Spatial Remote Sensing Information Submission and Annual Report special project (1061302600001), the National Key R&D Program project of the Ministry of Science and Technology (2016YFA0600302), the National Natural Science Foundation key project (61731022) and National Natural Science Foundation projects (41671361, 41801272).

## Related datasets

- [Common NPP and GPP Datasets — Introduction and Download Tutorials](/en/pages/4fdc2f/)
- [China Historical High-Resolution Eco-Environmental Quality Dataset (2001–2019)](/en/pages/302f69/)
- [Annual Global Terrestrial Human Footprint Dataset, 2000–2018](/en/pages/77e29c/)
- [Global GLIMS Glacier Database](/en/pages/e52602/)

## Author

![GEO Geographic Data Research Institute](http://pics.landcover100.com/pics///624d240524b01.jpg)
