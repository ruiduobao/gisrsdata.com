---
title: "Global Impervious Surface Area (GISA) 1972–2019 at 30 m"
date: 2022-05-09 10:44:25
---

# Global Impervious Surface Area (GISA) 1972–2019 at 30 m

## What this dataset is

Impervious surface area (ISA) usually refers to ground covered by artificial structures such as parking lots, roads and rooftops — the kind of surface rainwater cannot soak into. It is an important indicator of urban sprawl and ecological quality. This page introduces the production study of a global impervious surface dataset, **GISA 2.0**: existing global ISA products (GHSL, GAUD, GAIA, GISA 1.0) disagree with each other in places, and the researchers proposed an ensemble classification method based on the spatio-temporal consistency of the existing products, focusing precisely on the regions where the products "argue", in order to produce a more accurate and more consistent global ISA dataset.

This page introduces, in order, the research background and current status, the production workflow and method steps of GISA 2.0 (automatic mapping of consistent A-Grids, and strengthened classification of inconsistent M-Grids with manual samples), and the accuracy validation results (overall accuracy 97.89%, ISA F1 score 0.935). The end of the page gives the paper citation format, the link to the original paper and the data access links.

## Coverage and time range

- Coverage: global
- Time: 1972–2019 (per this page's title and its statement of the GISA 1.0 time span; the accuracy-validation samples in the main text were collected every five years between 1985 and 2018)

## Resolution and specifications

- Spatial resolution: 30 m
- Source data: medium-resolution Landsat satellite imagery, using the GEE platform
- Accuracy: overall accuracy 97.89%, ISA F1 score 0.935; validated additionally with ZiYuan-3 (ZY-3) test samples, overall accuracy 90.24%, F1 score 0.855

## What you can use it for

- Monitoring urban sprawl (urban expansion) and analysing the human impacts of urbanisation
- Ecological management applications such as water quality assessment and stormwater taxation (as stated in the original research background)
- Extracting artificial surface information in land use / cover change studies
- Comparison against existing products such as GHSL, GAUD, GAIA and GISA 1.0, with particular attention to the suburban and rural areas where products disagree

## **1. Research background**

Impervious surface area (ISA) usually refers to artificial structures such as parking lots, roads, rooftops and open spaces. As an important indicator of urban sprawl and ecological quality, ISA monitoring can not only provide information on human activities, but can also be used for ecological management, such as water quality assessment and stormwater taxation. In addition, it plays an important role in land use and cover change research and is of great value for urban infrastructure construction and sustainable development. Therefore, in order to better understand the human impacts related to urbanisation, it is crucial to record the accurate extent and dynamics of ISA.

## **2. Current status of research**

In general, medium-resolution Landsat imagery is still the most suitable data source for large-scale ISA dynamic monitoring. At the same time, the emergence and development of the Google Earth Engine (GEE) platform, with its powerful cloud computing and data storage capabilities, has greatly promoted large-scale ISA mapping. So far, several Landsat-derived global ISA datasets have been produced, including:

**1. Global Human Settlement Layer / GHSL:** the Joint Research Centre of the European Commission used symbolic machine learning to build a method for extracting training data from coarse-resolution datasets;

**2. Global Artificial Urban Dynamics map / GAUD (1985–2015):** in which urban dynamics were extracted using time segmentation from the annual Normalized Urban Areas Convergence Index (NUACI);

**3. Global Artificial Impervious Area / GAIA (1985-2018**): extracted using the Exclusion-Inclusion algorithm;

**4. Global ISA dataset / GISA1.0 (1972–2019)**: in which training samples were extracted from existing products and results obtained through an adaptive RF classifier. In particular, GISA1.0 records global ISA maps from before 1985, so it has a relatively longer time span (1972 to 2019) than other global datasets.

![全球ISA数据集](http://pics.landcover100.com/pics///627880fe17ac4.png)

Although these existing datasets show consistency to some extent, they show large differences. For example, the datasets agree more in urban core areas, but show relatively large divergence in suburban or rural areas. This can be attributed to differences in their mapping methods and training samples.

Therefore, the main goal of this paper is to generate a more accurate and consistent global ISA dataset (GISA2.0) by focusing on the inconsistent regions among these existing global ISA datasets. To this end, this study proposes a global ISA ensemble classification method based on the spatio-temporal consistency of existing products. Specifically, the novelties of this study include:

1. A new method designed to integrate existing global ISA datasets, to improve the accuracy of global ISA mapping.

2. An automatic mapping method that extracts and refines training samples from the consistent regions of existing datasets.

3. Different mapping strategies proposed by integrating automatically and manually generated samples.



## **3. Production workflow**

The production workflow of GISA2.0 is shown in the figure. First, consistent regions are extracted from the existing annual or multi-temporal global datasets, and the global land surface is divided into grids according to the degree of consistency. Mapping results are generated for each grid, with classification strategies differing in terms of the degree of consistency. Finally, GISA2.0 is evaluated with independent test samples and compared with existing datasets.

![GISA2.0的生产流程](http://pics.landcover100.com/pics///6278811bb7293.png)



## **4. Method steps**

### **1. Integration of existing datasets**

The core of this study is to generate a new global ISA dataset (GISA2.0) by focusing on the inconsistent regions of existing datasets, because consistent regions usually have high classification certainty and accuracy, while inconsistent regions often show classification uncertainty and errors. To this end, inconsistent grids were obtained from the existing global ISA datasets, and two different mapping methods were proposed for consistent grids and inconsistent grids respectively.

Specifically: considering that the swath width of Landsat imagery is 185 km, the global land surface was divided into square grids with a side length of 100 km (about half the swath length). The ISA density within each grid was calculated. Attention was paid to the top 10% of grids with the highest ISA density, and these grids were remapped and updated. Using the Jenks natural breaks classification method, the selected grids were further divided into seven levels according to ISA density. The degree of consistency between existing datasets was then calculated for each grid. Finally, according to different criteria, the grids within each level were divided into two classes, namely A-Grids and M-Grids: grids with a consistency value greater than the threshold were identified as M-Grids, showing high disagreement between existing datasets and thus being difficult to classify. For M-Grids, their classification was strengthened by introducing a large number of manually interpreted samples. On the other hand, grids with relatively large consistency were defined as A-Grids, and training samples were automatically extracted from consistent regions to adaptively improve the current results. (See the paper for details.)

### **2. Automatic ISA mapping of A-Grids**

Potential mapping regions were determined by extracting all pixels with inconsistent labels in a grid (in red in the figure). Specifically, ISA and non-ISA training samples were randomly selected within a 500 m buffer of the consistent regions of the existing global datasets (the white ring in the figure). Finally, possible outliers in the training samples were screened out through the spatio-temporal spectral method adopted in GISA 1.0.

![GISA 1.0中采用的时空谱方法](http://pics.landcover100.com/pics///627881883a6dc.png)

### **3. ISA mapping of M-Grids**

The inconsistent pixels (the same as for A-Grids) and the non-ISA areas in M-Grids were treated as mapping regions (in blue in the figure). To enhance the mapping accuracy of M-Grids, automatically generated and manually interpreted training samples were used. The manually added samples were mainly located in: (1) regions where ISA was omitted, and (2) regions of inconsistency between existing ISA datasets, in order to focus on the errors present in the current ISA datasets.

![](http://pics.landcover100.com/pics///6278821de7991.png)

## **5. Accuracy validation**

### **1. Accuracy validation method**



The accuracy of GISA2.0 was evaluated with 124,190 samples independent of the training samples. Cluster sampling was used to determine the locations of these test samples, involving 207 randomly selected grids. Sample collection was carried out every five years (i.e. 1985, 1990, 1995, 2000, 2005, 2010, 2015 and 2018).

At each stage, the grids used for accuracy assessment (A-grids and M-grids) were randomly selected. In particular, the selection of grids on each continent was stratified by population density. For example, the A-grids in Africa in 2015 were first sorted by population density, and one grid with a population density above the median and another below the median were randomly selected. In this way, samples were selected for validation from different city sizes and densities, not only from large urban areas. Subsequently, within each grid, 100 ISA samples and 500 non-ISA samples were visually interpreted by reference to Google Earth and Landsat imagery.

![](http://pics.landcover100.com/pics///62788242a559f.png)

The spatial distribution of the test samples and the ISA density around the ISA test samples (1 km buffer) are shown in the figure. It can be seen that the test samples involve not only high-density ISA samples in large cities, but also a large number of low-density samples in suburban and rural areas. In addition, the distance between samples should be greater than 1 km to ensure their spatial independence. In this way, 124,190 global test samples were produced.

The accuracy of GISA2.0 was evaluated by overall accuracy OA, user accuracy UA, producer (mapping) accuracy PA and the F1 score. The F1 score represents the balance between UA and PA. In addition, more than 110,000 test samples extracted from the ZiYuan-3 (ZY-3) global built-up dataset were used to evaluate the accuracy of GISA 2.0. Liu et al. (2019) proposed a multi-angle built-up index to extract built-up areas from 2 m high-resolution ZY-3 data of 45 global cities. Because this dataset has high overall accuracy and spatial resolution, this study used it as a test sample set.

If more than 80% of the area (30*30 m) was determined to be built up, an ISA test sample was defined, and when no built-up pixels were found, a non-ISA sample was selected. In addition, the distance between test samples should be greater than 300 m to ensure their spatial independence, and each sample was visually checked against high-resolution ZY-3 imagery. In this way, 39,477 ISA and 79,345 non-ISA test samples were obtained.

### **2. Spatio-temporal consistency analysis**

In this study, the spatio-temporal consistency between existing global ISA datasets was analysed. As shown in the figure, the consistency between existing datasets showed an upward trend from 1985 to 2018. This phenomenon can be attributed to the lower image quality and data availability in the early stages, and, with the launch of Landsat-7 and Landsat-8, the consistency between existing ISA datasets gradually improved.

![](http://pics.landcover100.com/pics///62788263ec7af.png)

The figure below shows the global distribution of M-Grids and A-Grids, with the colour of the grids representing the frequency of occurrence from 1985 to 2018. It can be seen that the inconsistent regions are widely distributed around the world, including rapidly urbanising regions (such as Asia) and developed regions (such as North America and Europe). In terms of grid type, M-Grids are more common in Asia and Africa, such as the North China Plain and the Gulf of Guinea, while A-Grids are more common in North America and Europe. M-Grids show large inconsistency between existing datasets and should be given attention in related research.

![](http://pics.landcover100.com/pics///627882872b299.png)



### **3. Accuracy assessment of GISA2.0**



The accuracy assessment is shown in the table. GISA2.0 achieved the highest overall accuracy of 97.89%, an increase of 1.29%, 5.93% and 3.63% compared with GISA1.0, GAIA and GAUD respectively. The ISA F1 score of GISA2.0 is 0.935, 0.041, 0.214 and 0.124 higher than GISA1.0, GAIA and GAUD respectively. It is worth noting that among these global ISA datasets, the UAs of ISA are basically similar, while in terms of ISA PA, GISA2.0 significantly outperforms GISA1.0, GAIA and GAUD by 4.58%, 28.35% and 17.48% respectively. This indicates that GISA2.0 is less affected by ISA omission.

![](http://pics.landcover100.com/pics///627882a710b8c.png)

Looking more closely at the figure below, GISA2.0 shows an expansion pattern broadly similar to the other datasets.

![](http://pics.landcover100.com/pics///627882c5013ee.png)

In M-Grids, the overall accuracy (OA) of GISA2.0 is 97.49%, with the highest ISA F1 score of 0.921, an increase of 0.053, 0.281 and 0.186 compared with GISA1.0, GAIA and GAUD respectively.

![](http://pics.landcover100.com/pics///627882e37b425.png)

In particular, the OA of GISA2.0 is higher than 97.5% in most years, and its F1 scores all exceed 0.9. Compared with other datasets, GISA2.0 has higher accuracy. This indicates that the proposed method and the generated dataset achieved satisfactory results in inconsistent regions (i.e. M-Grids). It also shows that classification performance can be effectively improved by improving the quality and quantity of training samples from inconsistent regions.

For A-Grids, considering the efficiency of global mapping, training samples were automatically collected from the consistent regions between existing datasets. In terms of test samples, compared with other datasets, GISA2.0 shows the highest and more stable OA in A-grids, which demonstrates the effectiveness of the proposed automatic mapping method for A-Grids.

![1652065019515.png](http://pics.landcover100.com/pics///627882fc79a48.png)

In the case of the ZY-3 test samples, the OA of GISA2.0 is 90.24%, still better than the existing datasets. In addition, compared with GISA1.0 (0.838), GAUD (0.809) and GAIA (0.821), GISA2.0 obtained the highest ISA F1 score (0.855).

![](http://pics.landcover100.com/pics///627883183d9bf.png)

### 3. Accuracy comparison of different methods.

![精度比较](http://pics.landcover100.com/pics///6278b8193abf6.png)![图片](data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQImWNgYGBgAAAABQABh6FO1AAAAABJRU5ErkJggg==)

### 4. Comparison of GISA2.0 with existing global datasets at (a) global and (b)–(f) continental scales.

![](http://pics.landcover100.com/pics///6278836348968.png)

### 5. Accuracy comparison of GISA2.0 with other existing global ISA datasets.

![](http://pics.landcover100.com/pics///627883761a5cb.png)

## **6. Other discussion**

1. The M-Method and A-Method are compared in two M-Grids in northern China and southern Africa respectively as examples, to demonstrate the effect of the proposed mapping strategies.

![](http://pics.landcover100.com/pics///62788336c1942.png)

2. Global ISA expansion changes observed from GISA2.0

![](http://pics.landcover100.com/pics///627883516a9c7.png)



## **7. Paper and data access**

**Citation format:**

Huang X,Song Y,Yang J,et al.Toward accurate mapping of 30-m time-series global impervious surface area (GISA)[J]. International Journal of Applied Earth Observation and Geoinformation,2022,109: 102787.

**Original paper link:**

https://doi.org/10.1016/j.jag.2022.102787

**Access link:**

http://irsip.whu.edu.cn/resources/dataweb_en.php

**Baidu Netdisk link:**

Link: https://pan.baidu.com/s/1msGb9PeseGR5cs-1Ri2EMA Extraction code: 6yxu 

**Journal:**

International Journal of Applied EarthObservations and Geoinformation

**Publication date:** 27.April.2022

![](http://pics.landcover100.com/pics///624584e512ace.jpg)

## License and citation

Huang X,Song Y,Yang J,et al.Toward accurate mapping of 30-m time-series global impervious surface area (GISA)[J]. International Journal of Applied Earth Observation and Geoinformation,2022,109: 102787. DOI: https://doi.org/10.1016/j.jag.2022.102787 (as given on the original page).

## Related datasets

- [World Settlement Footprint 2015](/en/pages/a545a891/)
- [Dynamic World: Google's Near-Real-Time 10 m Land Cover](/en/pages/df5a72/)
- [GlobeLand30 (GLC30) Global Land Cover at 30 m](/en/pages/d0563c/)
- [Land Cover Datasets — A Summary Table](/en/pages/37b67c/)
