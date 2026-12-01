---
title: "Remote Sensing Change Detection Datasets"
date: 2021-11-27 05:36:10
---

# Remote Sensing Change Detection Datasets

## What this dataset is

This page collects nine remote sensing change detection datasets. Change detection means comparing remote sensing images acquired at different times to find out what has changed on the land surface (new buildings, new farmland, and so on), and determining the type, distribution and amount of the changes. The page first explains the factors that affect change detection (the remote sensing system, the environment, the atmosphere, soil moisture, phenology, etc.), and then introduces, one by one, the nine datasets — MtS-WH, the SZTAKI AirChange Benchmark set, AICD, Synthetic and real season-varying RS images, HRSCD, LEVIR-CD, the Google dataset, SECOND and S2MTCP — with a download address and a paper address for each.

## Coverage and time range

- MtS-WH: Hanyang District, Wuhan, China; the images were acquired in February 2002 and June 2009
- Google dataset: the suburbs of Guangzhou, China, photographed between 2006 and 2019
- SECOND: cities such as Hangzhou, Chengdu and Shanghai
- S2MTCP: distributed over all inhabited continents, mainly North America, Europe and Asia

## Resolution and specifications

- MtS-WH: two IKONOS images of 7200×6000, 1 m resolution, 4 bands
- SZTAKI AirChange: 13 pairs of aerial images, 952×640, 1.5 m/pixel, with hand-drawn change masks
- AICD: 1000 pairs of 800×600 images, ground resolution about 0.5 m
- LEVIR-CD: 637 Google Earth image pairs, 1024×1024 pixels, 0.5 m/px, 31,333 individual change instances in total
- SECOND: 4662 pairs of aerial images, 512×512, annotated at pixel level
- S2MTCP: 1520 image pairs; bands with spatial resolution finer than 10 m are resampled to 10 m and the images are cropped to about 600×600 pixels

## What you can use it for

- Training, validating and benchmarking remote sensing change detection algorithms
- Scene-level semantic change detection research (e.g. MtS-WH, SECOND)
- Building change detection (e.g. LEVIR-CD, the Google dataset)
- Self-supervised change detection training (e.g. S2MTCP)

The task of remote sensing change detection is to use multi-temporal remote sensing data and a variety of image processing and pattern recognition methods to extract change information, and to quantitatively analyse and determine the characteristics and processes of land surface change. It involves the type, distribution and amount of change: that is, it needs to determine the land types and boundaries before and after the change and the change trend, and then analyse the characteristics and causes of these dynamic changes.

**Factors affecting remote sensing change detection**:

- The influence of remote sensing system factors (temporal, spatial, spectral and radiometric resolution): different remote sensing systems have different temporal, spatial, spectral and radiometric resolutions. Before change detection, on the one hand it is necessary to investigate the main problems in the detection area and fully understand the spatial distribution characteristics, spectral reflectance and radiation characteristics, and temporal change characteristics of the detected objects; on the other hand it is necessary to fully understand the characteristics of the remote sensing data themselves, and connect the two, so as to select a suitable remote sensing data source. This is the prerequisite for successful change detection.
- The influence of environmental factors (atmosphere, soil moisture conditions, phenological characteristics): the remote sensing images used for change detection should as far as possible be free of clouds or dense water vapour. If the atmospheric conditions of the remote sensing images of different dates used for change detection differ obviously, and no substitute data can be found, an atmospheric radiative transfer model needs to be applied for processing, to eliminate the influence of atmospheric attenuation on the images.
- Soil moisture conditions have a great influence on the reflection characteristics of ground objects. In some change detection work, not only the soil moisture at the time the image was acquired needs to be detected, but also the rainfall records of the previous days or weeks, in order to determine the influence of soil moisture changes on the spectral characteristics. If the soil moisture differences in only some parts of the study area are obvious, those parts need to be processed with stratified classification of the soil.

Every object on Earth changes over time, whether it is a natural ecosystem or a human phenomenon; only the speed and process of change differ. And the spectral characteristics of plants at different times also change. Therefore, only by understanding the phenological change characteristics of ground objects and selecting the time period corresponding to the greatest change of the target is it possible to select remote sensing data of a suitable time and obtain rich change information from them.

## 01 The MtS-WH dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090142.png)

The Multi-temp Scene Wuhan (MtS-WH) dataset is mainly used for theoretical research on, and verification of, scene change detection methods. Scene change detection is to detect and analyse, at the level of scene semantics, the changes in land-use attributes within a certain area.

This dataset mainly includes two VHR images obtained by the IKONOS sensor, large-size high-resolution remote sensing images of 7200 x 6000. The coverage is Hanyang District, Wuhan, China. The images were acquired in February 2002 and June 2009 respectively, fused with the GS algorithm, with a resolution of 1 m and 4 bands (blue, green, red and near-infrared).

The training samples and test samples of the whole dataset are selected from large-scale high-resolution remote sensing images. The training set of each time phase includes 190 images, and the test set includes 1920 images. The scene images of the training set and test set are divided into the following classes:

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090545.png)

Dataset download address:

[http://sigma.whu.edu.cn/newspage.php?q=2019_03_26](http://sigma.whu.edu.cn/newspage.php?q=2019_03_26)

Paper address:

[https://ieeexplore.ieee.org/document/7817860](https://ieeexplore.ieee.org/document/7817860)

## 02 The SZTAKI AirChange Benchmark set

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090224.png)

The SZTAKI AirChange Benchmark set contains 13 pairs of aerial images, of size 952x640 and resolution 1.5 m/pixel, together with binary change masks (drawn by hand). Each record contains a pair of preliminarily registered input images and a change mask. When generating the change masks, the dataset treats the following differences as relevant changes: (a) newly built urban areas (b) building construction (c) planting large numbers of trees (d) new farmland (e) foundation work before reconstruction. Please note that the ground truth does not contain change classification; it only labels each pixel as changed/unchanged. This is one of the most commonly used datasets.

Dataset download address:

[http://web.eee.sztaki.hu/remotesensing/airchange_benchmark.html](http://web.eee.sztaki.hu/remotesensing/airchange_benchmark.html)

Paper address:

[https://ieeexplore.ieee.org/document/5169964](https://ieeexplore.ieee.org/document/5169964)

## 03 The AICD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090240.png)

This dataset contains 1000 pairs of images of size 800×600 together with their corresponding pixel-level change labels; the ground resolution of the images is about 0.5 m. The dataset contains 100 different scenes, containing objects such as trees and buildings. In addition, in order to analyse the influence of viewpoint differences on detection performance, each scene was photographed from five different viewpoints. The figure below shows the viewpoint setup: the cameras shoot from five viewpoints at a height of about 250 metres, within a radius of 100 m, at intervals of 10°, with a fixed tilt angle of about -70 degrees.

Dataset download address:

[https://computervisiononline.com/dataset/1105138664](https://computervisiononline.com/dataset/1105138664)

Paper address:

[https://ieeexplore.ieee.org/document/6050150](https://ieeexplore.ieee.org/document/6050150)

## 04 Synthetic and real season-varying RS images

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090259.png)

This dataset has three types: synthetic images (no relative displacement of objects), synthetic images with small relative displacement of objects, and real season-varying remote sensing images (obtained from Google Earth). The real season-varying remote sensing images have 16,000 image sets, of image size 256x256 pixels (10,000 training sets and 3,000 test and validation sets), with a spatial resolution of 3 to 100 cm/px.

Dataset download address:

[https://drive.google.com/file/d/1GX656JqqOyBi_Ef0w65kDGVto-nHrNs9/edit](https://drive.google.com/file/d/1GX656JqqOyBi_Ef0w65kDGVto-nHrNs9/edit)

Paper address:

[https://www.int-arch-photogramm-remote-sens-spatial-inf-sci.net/XLII-2/565/2018/isprs-archives-XLII-2-565-2018.pdf](https://www.int-arch-photogramm-remote-sens-spatial-inf-sci.net/XLII-2/565/2018/isprs-archives-XLII-2-565-2018.pdf)

## 05 The HRSCD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090316.png)

This dataset contains 291 RGB aerial image pairs from the BD ORTHO database of IGS. The pixel-level change and land cover annotations were generated from the Urban Atlas 2006, the Urban Atlas 2012 and the Urban Atlas 2006-2012 mapping.

Dataset download address:

[https://ieee-dataport.org/open-access/hrscd-high-resolution-semantic-change-detection-dataset](https://ieee-dataport.org/open-access/hrscd-high-resolution-semantic-change-detection-dataset)

Paper address:

[https://www.sciencedirect.com/science/article/abs/pii/S1077314219300992](https://www.sciencedirect.com/science/article/abs/pii/S1077314219300992)

## 06 The LEVIR-CD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090353.png)

The dataset LEVIR-CD consists of 637 high-resolution (VHR, 0.5 m/px) Google Earth image pairs, of size 1024 × 1024 pixels. Their time spans are 5 to 14 years, and the image pairs show significant land-use changes, especially building increases. LEVIR-CD covers various types of buildings, such as villa residences, tall apartments, small garages and large warehouses. LEVIR-CD contains 31,333 individual change instances in total.

Dataset download link:

[https://justchenhao.github.io/LEVIR/](https://justchenhao.github.io/LEVIR/)

Paper address:

[https://www.sciencedirect.com/science/article/abs/pii/S1077314219300992](https://www.sciencedirect.com/science/article/abs/pii/S1077314219300992)

## 07 The Google dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090407.png)

This dataset was photographed between 2006 and 2019 and covers the suburbs of Guangzhou, China. In order to generate image pairs conveniently, through the BIGEMAP software, the Google Earth service produced 19 season-varying VHR image pairs, with three bands — red, green and blue — a spatial resolution of 0.55 metres, and sizes ranging from 1006×1168 pixels to 4936×5224 pixels. It focuses on buildings.

Dataset download address:

[https://github.com/daifeng2016/Change-Detection-Dataset-for-High-Resolution-Satellite-Imagery](https://github.com/daifeng2016/Change-Detection-Dataset-for-High-Resolution-Satellite-Imagery)

Paper address:

[https://ieeexplore.ieee.org/document/9161009](https://ieeexplore.ieee.org/document/9161009)

## 08 The SECOND dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090452.png)

A well-annotated semantic change detection dataset, collecting 4662 pairs of aerial images from multiple platforms and sensors. These image pairs are distributed in cities such as Hangzhou, Chengdu and Shanghai. Each image is 512 x 512 in size and is annotated at the pixel level. SECOND focuses on 6 main land cover classes, namely non-vegetated surface, trees, low vegetation, water, buildings and playgrounds, which are often related to natural and human-made geographic changes.

Dataset download address:

[http://www.captain-whu.com/PROJECT/SCD/](http://www.captain-whu.com/PROJECT/SCD/)

Paper address:

[https://arxiv.org/abs/2010.05687](https://arxiv.org/abs/2010.05687)

## 09 The S2MTCP dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090518.png)

The dataset S2MTCP contains N = 1520 image pairs, distributed over all inhabited continents; the image pairs are mainly concentrated in North America, Europe and Asia. Bands with spatial resolution finer than 10 m will be resampled to 10 m, and the images will be cropped to about 600x600 pixels. It was created for self-supervised training.

Download address:

[https://zenodo.org/record/4280482#.YB6q4jHitPZ](https://zenodo.org/record/4280482#.YB6q4jHitPZ)

Paper link:

[https://arxiv.org/abs/2101.08122](https://arxiv.org/abs/2101.08122)

## Related datasets

- [Remote Sensing Scene Classification Datasets](/en/pages/83bda9/)
- [Remote Sensing Object Detection Datasets](/en/pages/1c04a1/)
- [Vegetation Indices: A Complete Guide](/en/pages/9a8b5b/)
- [Downloading a Sentinel-2 NDVI Time Series](/en/pages/396014/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
