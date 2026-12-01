---
title: "FABDEM: A Global DEM with Forests and Buildings Removed"
date: 2022-04-03 16:05:58
---

# FABDEM: A Global DEM with Forests and Buildings Removed

## What this dataset is

The dataset introduced on this page is **FABDEM (Forest And Buildings removed Copernicus DEM)**: a global digital elevation model with the heights of trees and buildings removed. Ordinary global DEMs often measure the height of tree canopies and rooftops rather than the ground, which introduces errors into applications that need accurate terrain height, such as flood modelling. This study used machine learning (a random forest regression model) to remove the building and forest height biases from the Copernicus Digital Elevation Model (COPDEM30), producing for the first time a global DEM at 30 m spatial resolution free of buildings and forests. The correction algorithm was trained on reference elevation data from 12 countries covering a wide range of climate zones and urban extents; according to the original page, the mean absolute vertical error was reduced from 1.61 m to 1.12 m in built-up areas and from 5.15 m to 2.88 m in forest areas. The data were released by the University of Bristol together with the paper; the paper and data links are in Section 7 of the text below.

## Coverage and time range

- Coverage: the global region between 60°S and 80°N
- Publication time of the data: 17 December 2021 (the "publisher/date" information in the original page); the paper was formally published in Environmental Research Letters in 2022

## Resolution and specifications

- Spatial resolution: 1 arc-second (about 30 m)
- Base data: Copernicus DEM GLO-30 (COPDEM30); all data were regridded to the COPDEM30 grid (EPSG 4326 projection, horizontal grid spacing of 1 arc-second)

## What you can use it for

- Flood inundation modelling: terrain is the key factor determining water flow and thus where flooding occurs, and the original page considers FABDEM to be of particular benefit to such applications
- Other applications and models that need accurate ground elevation without the heights of trees and buildings
- Accuracy comparison with global DEMs such as COPDEM30 and MERIT DEM (Sections 5 and 6 of the text below give the validation and visual assessment results)

## **1. Data overview**

Elevation data are the basis of many applications, especially in the Earth sciences. The latest global elevation data contain artefacts from forests and buildings, which limit their use in applications that require accurate terrain height, such as flood modelling.

In this study, by using machine learning to remove buildings and forests from the Copernicus Digital Elevation Model, a global digital elevation model dataset at 30 m spatial resolution without buildings and forests was produced for the first time. The study trained the correction algorithm on reference elevation data from 12 countries, covering a wide range of climate zones and urban extents; compared with previous DEMs trained on data from a single country, this approach has broader applicability. The algorithm reduced the mean absolute vertical error in building areas from 1.61 m to 1.12 m, and in forest areas from 5.15 m to 2.88 m. The new digital elevation model is more accurate than existing global digital elevation models and will better serve applications and models that need high-quality global terrain information.

## **2. Research status**

Global-scale or near-global-scale DEM data are mostly at a spatial resolution of 3 arc-seconds (about 90 m), and more recently 1 arc-second (about 30 m). Global DEMs with a 3 arc-second grid spacing include the widely used Shuttle Radar Topography Mission SRTM, as well as MERIT, TanDEM-X 90 and Copernicus GLO-90. The 1 arc-second products include ASTER GDEM V3, AW3D30 v3.2, SRTM, NASADEM and the recent Copernicus DEM GLO-30 (hereinafter COPDEM30).

The COPDEM30 and TanDEM-X data are the newest and most accurate DEM data. Most features can be accurately resolved with COPDEM30, and Guth and Geoffroy even said that COPDEM30 should become the "gold standard" for global DEMs. Therefore, COPDEM30 was selected as the basis of this work, for producing a global bare-earth DEM.

## **3. Production method**

Using the machine learning technique of a random forest regression model, this study removed the height biases of buildings and trees from COPDEM30 to create a new dataset called FABDEM (Forest And Buildings removed Copernicus DEM). The new dataset lies between 60∘S and 80∘N, with a grid spacing of 1 arc-second (about 30 m), and is the first digital elevation model dataset to remove both trees and buildings. It was validated with reference elevation data and compared with other global DEMs. The improved resolution and accuracy of FABDEM compared with existing global DEMs will benefit many applications where the representation of terrain is very important. This is especially true for flood inundation models, because terrain is the key factor determining water flow, and thus determining where flooding occurs.

![1648973347250.png](http://pics.landcover100.com/pics///624956256e574.png)

The workflow for producing FABDEM includes three stages:

(1) Data preparation, including processing the predictor data and the reference DEMs;

(2) Random forest correction, removing forests and buildings separately;

(3) Post-processing, merging the corrected DEMs, filling unrealistic pits, and applying a smoothing filter.

## **4. Data basis**

All data used in the production of FABDEM were processed and regridded to the COPDEM30 grid (EPSG 4326 projection, horizontal grid spacing of 1 arc-second). The predictor data and reference DEMs were then compiled into the tabular data format used by the random forest model. Predictor data identified as useful for estimating anomalies in the DSM related to buildings and trees were selected. The key datasets describing forest height, forest cover and building footprints have resolutions similar to COPDEM30 (10–100 m), enabling them to provide grid-cell-level information.

A random forest model was used to predict the difference between the COPDEM30 elevation and the terrain elevation from the reference data (LiDAR) in forest areas. Variables are therefore needed to estimate forest height and forest canopy cover, because the way the radar signal used in COPDEM30 penetrates the canopy depends on the characteristics of the trees and the radar.

The predictor data for forest height were taken from the Global Forest Canopy Height 2019 dataset. Global Ecosystem Dynamics Investigation (GEDI) LiDAR data from the International Space Station have been integrated with Landsat GLAD ARD data to obtain forest canopy height at a 30 m grid spacing. For areas outside the 2019 Global Forest Canopy Height dataset (north of 52°N), we estimated canopy height using ICESat-2 L3A Land and Vegetation Height (v4.0) ATL-08 data.

A separate random forest model was built to predict the difference between the COPDEM30 elevation and the LiDAR terrain elevation in urban areas. Multiple predictor datasets were used for building removal, to characterise factors related to building height, such as building footprint area, population and socio-economic indicators. The predictor datasets include population density (WorldPop), travel time, night lights, urban building footprints (World Settlement Footprint), built-up area per capita, GDP and mean greenness GHS-UCDB R2019A.



## **5. Quality validation**

When building the random forest model, 75% of the data samples were used to train the model, and 25% of the data samples were held back and used only for validation.

For the urban correction, the mean absolute error (MAE) of the reference COPDEM30 data was 1.72 m; the prediction on the training samples reduced it to 0.94 m, and the MAE of the prediction on the validation samples was 1.35 m. For the forest model (south of 52°N), the split-sample validation results were: the MAE of the COPDEM30 data was 7.2 m, the prediction MAE on the training samples was 3.52 m, and the prediction MAE on the validation samples was 6.55 m. Finally, for the boreal forest model (north of 52°N), the split-sample validation results were: the MAE of the COPDEM30 data was 3.77 m, the prediction MAE on the training samples was 1.72 m, and the prediction MAE on the validation samples was 3.24 m.

In each case, the error of the validation samples was larger than that of the training samples, but was reduced compared with the COPDEM30 data. The split-sample validation results above are the errors of the random forest model predictions against the reference data, before any post-processing was applied.

![1648973406845.png](http://pics.landcover100.com/pics///6249566154d53.png)

Histograms comparing FABDEM with COPDEM30 and MERIT DEM against reference data. Each tile containing reference data was sampled at 1,000 grid cells. Note: the reference data used here are the same dataset as that used to train the machine learning model, but a different random sample.

Error statistics comparing COPDEM30, FABDEM and MERIT DEM with the reference DEM for each correction method. Only land cells to which the corresponding type of FABDEM correction was applied are compared. ME is the mean error, MAE is the mean absolute error, and RMSE is the root mean square error.

![1648973500007.png](http://pics.landcover100.com/pics///624956beac522.png)

Histograms comparing FABDEM with COPDEM30 and MERIT DEM against ICESat-2 elevation. 1,000 samples were drawn from 1,900 randomly selected tiles globally (10% of the tiles). (a) Comparison of all land cells. (b) Comparison of cells identified as floodplains in the GFPLAIN 250 m dataset.

![1648973519843.png](http://pics.landcover100.com/pics///624956d5a08b8.png)

Error statistics comparing COPDEM30, FABDEM and MERIT DEM with ICESat-2 elevation data for land points, floodplain points (defined by the GFPLAIN250m dataset), tree canopy cover and population density. ME is the mean error, MAE is the mean absolute error, and RMSE is the root mean square error.

## **6. Visual assessment**

To qualitatively determine the benefits of the corrections applied to FABDEM, we present spatial maps of reference data and five different global DEMs including FABDEM. Four locations are shown: Miami in the United States, compared with a reference DEM not included in the random forest model training; two locations in the Netherlands and Australia, included in the random forest model training; and one location in the Mekong Delta, where global DEMs are compared in the absence of a high-quality local DEM.

![1648973540063.png](http://pics.landcover100.com/pics///624956e6da62e.png)

Comparison of different DEMs in the Florida region of the United States (including Miami). Covering 80.5°–80°W, 25.7°–26°N. US_NED is the US National Elevation Dataset (some western extents of this image are not LiDAR).

![1648973574088.png](http://pics.landcover100.com/pics///62495709ae943.png)

Comparison of different DEMs in the Netherlands region. Covering 5.268°–5.582°E, 51.595°–51.934°N. AHN3 is the Netherlands national elevation dataset. Note: some water areas are masked and shown in grey in AHN3.

![1648973594173.png](http://pics.landcover100.com/pics///6249571d11a8e.png)

Comparison of different DEMs on the Fitzroy River at Rockhampton, Australia. The domain covers 150.25°–150.475°E, 23.3°-23°S. Note: above 20 m, Coastal DEM has not applied a correction.

![1648973611627.png](http://pics.landcover100.com/pics///6249572e88db3.png)

Comparison of different DEMs in part of the Mekong Delta. Covering 106°–106.8°E, 10°–10.35°N. Ground-truth LiDAR imagery cannot be accessed at this location for comparison.



## **7. Paper and data access**

**Citation format:**

Hawker L, Uhe P, Paulo L, et al. A 30 m global map of elevation with forests and buildings removed[J]. Environ. Res. Lett. 17(2022) 024016.

**Original paper link:**

https://doi.org/10.1088/1748-9326/ac4d4f

**Access link:**

https://data.bris.ac.uk/data/dataset/25wfy0f9ukoge2gs7a5mqpq2j7

**Publisher: University of Bristol**

**Publication time: 17.Dec.2021**

![geo地理数据研究所](http://pics.landcover100.com/pics///624584e512ace.jpg)

## License and citation

The data (FABDEM) were published by the University of Bristol together with the paper. When using them, cite the paper as given on the original page: Hawker L, Uhe P, Paulo L, et al. A 30 m global map of elevation with forests and buildings removed[J]. Environ. Res. Lett. 17(2022) 024016. https://doi.org/10.1088/1748-9326/ac4d4f

## Related datasets

- [ASTER Global DEM Download Guide](/en/pages/7306f8/)
- [Copernicus DEM GLO-30 (2024_1)](/en/pages/3bdccac6/)
- [NASA SRTM Digital Elevation 30 m](/en/pages/1d3261d4/)
- [ALOS AW3D30 DSM](/en/pages/b49874/)
