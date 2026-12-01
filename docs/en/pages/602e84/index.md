---
title: "Microsoft Global Building Footprints: 777 Million Buildings"
date: 2022-05-20 10:01:23
---

# Microsoft Global Building Footprints: 777 Million Buildings

## What this dataset is

This page introduces the **Global ML Building Footprints** dataset released by Microsoft's Bing Maps team. A building footprint is the planar outline (polygon) of a building on a map. Using deep learning and computer vision, the team automatically detected buildings in Bing Maps imagery (including Maxar and Airbus imagery from 2014–2021), obtaining the footprints of about 777 million buildings. The dataset was released worldwide on 17 May 2022 and can be downloaded and used for free on platforms such as ODbL and GitHub.

## Coverage and time range

- Spatial extent: global (China not included for now)
- Time scale: the year of an extracted building footprint depends on the year of the underlying imagery; the base imagery comes from Bing Maps and includes Maxar and Airbus imagery from 2014–2021
- Version history: US data were first released in July 2018, followed by Canada, Uganda and Tanzania, Australia, parts of South America, Nigeria and Kenya, and the Philippines, Indonesia and Malaysia; the May 2022 global release is a comprehensive supplement to all these earlier versions (see the text below for the building counts of each version)

## Resolution and specifications

- Coordinate reference: EPSG 4326 (WGS-84)
- Data format: GeoJSON
- Data size: 83.6 GB (compressed)
- Spatial resolution: not stated on the original page

## What you can use it for

- The purpose stated on the original page: to support the flourishing construction of the OpenStreetMap (OSM) system
- A base dataset of building distribution for urban, population and related analyses (summarised from the data content)

## Global building footprint data of 777 million buildings

## **1. Preface**

On 17 May 2022, Microsoft Bing Maps released open **global building footprint data (China not included for now)** to the world. Between 2014 and 2021, the team detected about 777 million buildings from Bing Maps imagery (including Maxar and Airbus imagery). This dataset can currently be downloaded and used for free on platforms such as ODbL and GitHub.

The **global building footprint dataset** released in May 2022 is a comprehensive supplement to the other versions released by the team between July 2018 and February 2022.



## **2. Data versions**

On 17 May 2022, the Microsoft Bing Maps team released the **Global ML Building Footprints, a global building footprint dataset containing 776,712,641 building footprints**.

Before that, the Microsoft Bing Maps team first released building footprint data for some countries and regions in July 2018.

In July 2018, the Microsoft Bing Maps team released the US Building Footprints dataset to the world for the first time — this dataset covers **all 50 US states** and contains 124,885,597 computer-generated building footprints.

In September 2019, it released the building footprint dataset for **all provinces and territories of Canada**, containing 11,842,186 building footprints.

In January 2020, it released the nationwide building footprint datasets for **Uganda and Tanzania**, containing 6,928,078 building footprints for Uganda and 11,014,267 for Tanzania.

In February 2020, it released the **nationwide building footprint dataset for Australia**, containing 11,334,866 building footprints.

In December 2021, it released the building footprint dataset for **parts of South America**, totalling 44,495,865 building footprints, including 3,427,787 in Argentina, 1,015,151 in Bolivia, 18,711,536 in Brazil, 2,208,744 in Chile, 6,083,821 in Colombia, 3,674,190 in Ecuador, 3,339 in Guyana, 990,756 in Paraguay, 1,710,431 in Peru, 2,656 in Uruguay and 6,572,969 in Venezuela.

In January 2022, it released the dataset of 50,516,194 building footprints for **Nigeria and Kenya**, including 35,767,509 in Nigeria and 14,748,685 in Kenya.

In February 2022, it released the dataset of 88,653,552 building footprints for **the Philippines, Indonesia and Malaysia**, including 63,947,880 in Indonesia, 17,421,764 in the Philippines and 7,283,908 in Malaysia.



## **3. Research method**

Microsoft has invested heavily in deep learning, computer vision and artificial intelligence, and these investments have been applied to map making. Over the past few years, the Bing Maps team has used the power of AI and computer vision to identify map features at scale and generate high-quality building footprints.

It relies on Microsoft's open-source CNTK unified toolkit. A deep neural network and ResNet34 are combined with RefineNet upsampling layers to detect building areas in Bing imagery.

To ensure the best output, noise and suspicious data, such as false positives, are removed from the predictions. Then a polygonisation algorithm is applied to detect building edges and angles, in order to create appropriate building footprints.



Building extraction is done in two stages:

**(1) Semantic segmentation** — using a deep neural network (DNN) to identify building pixels in aerial imagery.

![](http://pics.landcover100.com/pics/20222220/6286f73c3acd3.jpg)

**(2) Polygonisation** — converting the building pixel detections into polygons.

![](http://pics.landcover100.com/pics/20222220/6286f85bd9b0d.jpg)



## **4. Data evaluation**

**(1) Evaluation metrics**

**precision:** the precision rate — among the samples predicted as positive, the probability that they are correctly predicted as positive;

**recall:** the recall rate — among the positive samples in the original samples, the probability that they are finally correctly predicted as positive;

![](http://pics.landcover100.com/pics/20222220/6286f8b5f0be6.png)

**IoU:** short for Intersection over Union, the most commonly used standard metric for measuring object overlap detection. It computes the ratio of the intersection to the union of the "predicted" and "true" bounding boxes, and is a standard metric for measuring label overlap quality;

**Rotation error:** the dominant-angle rotation error, used to measure polygon rotation deviation;

**Shape Distance:** shape distance, measuring polygon outline similarity;

**False positive ratio:** the proportion of all negative examples that are incorrectly predicted as positive; FPR = FP / (FP + TN).



(2) Evaluation results

![](http://pics.landcover100.com/pics/20222220/6286f95a36bb4.png)



## **5. Data information**

**Coordinate reference:** EPSG 4326 (WGS-84)

**Time scale:** The year of an extracted building footprint depends on the year of the underlying imagery. The base imagery comes from Bing Maps, which also includes Maxar and Airbus imagery data from 2014–2021.

**Spatial scale:** Global **(China not included for now)**

**Data size:** 83.6 GB (compressed)

**Data format:** GeoJSON

**Author team:** MicrosoftOpenSource, Andwoi, et al.

**Feedback:** opencode@microsoft.com

**Data use:** To support the flourishing construction of the OpenStreetMap (OSM) system.



## **6. Data coverage**

**Global coverage (regions supplemented on 2022.05.17)**

![country-overview.jpg](http://pics.landcover100.com/pics/20222219/6285a2c344f2c.jpg)

![图片](data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQImWNgYGBgAAAABQABh6FO1AAAAABJRU5ErkJggg==)

**United States region — 124,885,597 building footprints**

![](http://pics.landcover100.com/pics/20222220/6286f99e15ba3.png)

![](http://pics.landcover100.com/pics/20222220/6286f9b8c486f.png)

**South America region (1) — 44,495,865 building footprints**

![South America building distribution](http://pics.landcover100.com/pics/20222220/6286f9d4cbe4b.jpg)

![](http://pics.landcover100.com/pics/20222220/6286f9fe4e6ab.jpg)

![](http://pics.landcover100.com/pics/20222220/6286fa20131a6.jpg)

**Australia — 11,334,866 building footprints**

![](http://pics.landcover100.com/pics/20222220/6286fa4344d1f.jpg)

![](http://pics.landcover100.com/pics/20222220/6286fa61c47b4.jpg)

**Nigeria and Kenya — 50,516,194 building footprints**

![](http://pics.landcover100.com/pics/20222220/6286fa818d814.jpg)

![图片](data:image/gif;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVQImWNgYGBgAAAABQABh6FO1AAAAABJRU5ErkJggg==)

**Uganda and Tanzania — 6,928,078 building footprints**

![](http://pics.landcover100.com/pics/20222220/6286faa44f129.jpg)



## **7. Data access**

**GitHub download address by region:**

https://github.com/microsoft/GlobalMLBuildingFootprints

**Global compiled data (China not included for now)**



## Author

![](http://pics.landcover100.com/pics///624584e512ace.jpg)

## Related datasets

- [Open Buildings V3 Polygons](/en/pages/93c5617e/)
- [GHSL: Global Built-up Surface 1975–2030 (P2023A)](/en/pages/9724c860/)
- [Impervious Surface 1972–2019, 30 m Resolution](/en/pages/b39178/)
- [GHSL: Global Building Height 2018 (P2023A)](/en/pages/13e5cfe4/)
