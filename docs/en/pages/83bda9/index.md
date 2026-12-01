---
title: "Remote Sensing Scene Classification Datasets"
date: 2021-11-27 05:33:05
---

# Remote Sensing Scene Classification Datasets

## What this dataset is

This page collects five widely used datasets for remote sensing scene classification (scene recognition). Scene recognition means judging what kind of scene a whole remote sensing image shows (an airport, a beach, a residential area, and so on): building on object recognition, it uses context information to understand the image as a whole, and these sample datasets are the training basis for convolutional neural networks (CNNs) applied to remote sensing imagery.

For each of the five datasets — UC Merced, WHU-RS19, the SIRI-WHU Google image dataset, RSI-CB and BigEarthNet — the page surveys the data source, classes, image size, pixel resolution, scale, study area and download address, and for most of them also lists the main applications.

## Coverage and time range

- UC Merced: urban areas across the United States, released in October 2010
- WHU-RS19: urban areas in China, released in 2011
- SIRI-WHU: mainly urban areas in China, released in 2016
- RSI-CB: global coverage
- BigEarthNet: imagery acquired over 10 European countries (Austria, Belgium, Finland, Ireland, Kosovo, Lithuania, Luxembourg, Portugal, Serbia and Switzerland) between June 2017 and May 2018

## Resolution and specifications

- UC Merced: 256×256 pixels per image, 1-foot pixel resolution, 21 classes with 100 images each, 2100 images in total
- WHU-RS19: 600×600 pixels per image, 19 classes, 1005 images in total
- SIRI-WHU: 200×200 pixels per image, 2 m pixel resolution, 12 classes with 200 images each
- RSI-CB: two subsets of 256×256 and 128×128 pixels, 0.3–3 m pixel resolution, with 35 classes and over 24,000 images and 45 classes and over 36,000 images respectively
- BigEarthNet: 590,326 Sentinel-2 image patches; 120×120 pixels for the 10 m bands, 60×60 for the 20 m bands and 20×20 for the 60 m bands

## What you can use it for

- Validating and benchmarking remote sensing scene classification algorithms
- Pre-training deep learning models
- Land-use classification research on high-resolution remote sensing imagery

Scene recognition usually refers to the common semantic analysis and understanding of an image as a whole. It is one of the landmark tasks in the field of computer vision. Building on object recognition, scene recognition can combine context information to achieve accurate recognition of the main content of a scene. Since 2006, the learning ability of neural networks has been continuously improved and the difficulties in training continuously overcome, and efficient deep learning models based mainly on convolutional neural networks (CNNs) have been applied more and more to remote sensing imagery applications. Convolutional neural networks are the main means of scene recognition at present, and a remote sensing image sample dataset of a certain scale is the basis for model training. Therefore, in recent years many research institutions, experts and scholars have developed and released remote sensing image sample datasets based on various scenes. This page collects the datasets in the field of scene recognition among remote sensing image sample datasets, and surveys and analyses their data.

## 1. **UC Merced scene recognition dataset**

In October 2010, the Computer Vision Laboratory of the University of California, Merced released the UC Merced dataset.

### Data source

The imagery of the dataset was manually extracted from large images in the USGS (United States Geological Survey) National Map Urban Area Imagery collection. The images are of urban areas across the country.

### Dataset introduction

Data classes: 21 classes in total, including agricultural areas, airplanes, baseball fields, beaches, buildings, chaparral, dense residential, forests, freeways, golf courses, harbours, intersections, medium residential, mobile home parks, overpasses, parking lots, rivers, runways, sparse residential, storage tanks and tennis courts.

Image size: 256×256 pixels.

Pixel resolution: 1 foot.

Dataset scale: 100 image samples per class, 2100 images in total.

![](https://i.loli.net/2021/11/19/6e4WuaKTx8SJbmU.png)

### Download address

[http://weegee.vision.ucmerced.edu/datasets/landuse.html](http://weegee.vision.ucmerced.edu/datasets/landuse.html)

### Main applications

As a classic scene recognition dataset, the UC Merced dataset is often used in algorithm verification and model pre-training. For example, Yi Yang & Shawn Newsam used this dataset to evaluate the bag-of-visual-words (BOVW) method and spatial extensions for land use in high-resolution orthophotos. Castelluccio Marco et al. used convolutional neural networks to classify land use in high-resolution remote sensing imagery.

 

## 2. **WHU-RS19 scene recognition dataset**

In 2011, Wuhan University released the WHU-RS19 scene recognition dataset.

### Data source

The imagery of the WHU-RS19 scene recognition dataset comes from remote sensing imagery obtained from Google satellite imagery.

### Dataset introduction

Data classes: 19 scene classes.

Image size: 600×600 pixels.

Dataset scale: 1005 images in total, with 50 images in each class.

Study area: urban areas in China.

![](https://i.loli.net/2021/11/19/gPTDa6fuN93BIlR.png)

Figure: Example images of the WHU-RS19 scene recognition dataset

### Download address

[http://www.captain-whu.com/repository.html](http://www.captain-whu.com/repository.html)

### Main applications

As a classic scene recognition dataset, the WHU-RS19 dataset is often used in algorithm verification and model pre-training. For example, Gui-Song Xia, Jingwen Hu, Fan Hu et al. used this dataset to comprehensively review the existing aerial scene classification techniques and the recently widely used deep learning methods.

## 3. **The SIRI-WHU Google image dataset**

In 2016, the State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing of Wuhan University released the SIRI-WHU Google image dataset.

### Data source

The dataset was obtained from Google Earth (Google Inc.) and mainly covers urban areas in China. The scene image dataset was designed by the RS_IDEA Group (SIRI-WHU) of Wuhan University.

### Dataset introduction

Data classes: mainly the following 12 classes: agriculture, commercial advertising, harbour, idle land, industry, meadow, overpass, park, pond, residential, river, water.

Image size: 200 × 200 pixels.

Pixel resolution: 2 m.

Dataset scale: a Google image dataset of 12 classes, with 200 images in each class.

Study area: urban areas in China.

 ![](https://i.loli.net/2021/11/19/bOLHfhgkBsyJGtU.png)

Figure: Example images of the SIRI-WHU Google image dataset

### Download address

[http://www.lmars.whu.edu.cn/prof_web/zhongyanfei/e-code.html](http://www.lmars.whu.edu.cn/prof_web/zhongyanfei/e-code.html)

### Main applications

As a classic scene recognition dataset, the SIRI-WHU Google image dataset is often used in algorithm verification and model pre-training.

 

## 4. **The RSI-CB dataset**

### Data source

This dataset is based on crowdsourced data such as OpenStreetMap (OSM) data. Points of interest, OSM vector data or other crowdsourced data can be used to effectively label the ground objects in remote sensing imagery, building a large-scale remote sensing image classification benchmark covering the whole world. Because different DCNNs need different image sizes, the benchmark has two sub-datasets, of 256×256 and 128×128.

### Dataset introduction

Data classes: the former contains 6 classes and 35 sub-classes; the latter contains 6 classes and 45 sub-classes. A strict object classification system was established according to the national land-use classification standard and the ImageNet hierarchy mechanism. The 6 classes are agricultural land, construction land and facilities, transportation and facilities, water conservancy facilities, forest land and other land.

Image size: 256×256 and 128×128 pixels.

Pixel resolution: 0.3-3 m.

Dataset scale: the former contains 35 classes and more than 24,000 images; the latter contains 45 classes and more than 36,000 images.

Study area: global.

 ![](https://i.loli.net/2021/11/19/TM1UvA67RPZyxHF.png)

Figure: Example images of the RSI-CB dataset

### Download address

[https://github.com/lehaifeng/RSI-CB](https://github.com/lehaifeng/RSI-CB)

## 5. **The BigEarthNet dataset**

### Data source

BigEarthNet is a new large-scale Sentinel-2 benchmark dataset, consisting of 590,326 Sentinel-2 image patches. To build the BigEarthNet dataset, 125 Sentinel-2 images were initially selected, acquired between June 2017 and May 2018 over 10 European countries (Austria, Belgium, Finland, Ireland, Kosovo, Lithuania, Luxembourg, Portugal, Serbia and Switzerland). All the image patches were atmospherically corrected by the generation and formatting tool (sen2cor) of the Sentinel-2 Level 2A products. They were then divided into 590,326 non-overlapping image patches. Each image patch is annotated with multiple land cover classes (i.e. multiple labels) provided by the CORINE Land Cover database of 2018 (CLC 2018).

### Dataset introduction

Data classes: divided into more than 40 classes according to the land cover classes.

Image size: i) 120×120 pixels for the 10 m bands; ii) 60×60 pixels for the 20 m bands; iii) 20×20 pixels for the 60 m bands.

Pixel resolution: 10-60 m.

Dataset scale: 590,326 images

Study area: global.

 ![](https://i.loli.net/2021/11/19/io4SPHWeAsFmaxN.png)

Figure: Example images of the BigEarthNet dataset

### Download address

[http://bigearth.net/](http://bigearth.net/)

### Paper address

[https://arxiv.org/abs/1902.06148](https://arxiv.org/abs/1902.06148)



Contributions of other scene classification datasets are welcome!!!

## Related datasets

- [Remote Sensing Change Detection Datasets](/en/pages/aacd8a/)
- [Remote Sensing Object Detection Datasets](/en/pages/1c04a1/)
- [Vegetation Indices: A Complete Guide](/en/pages/9a8b5b/)
- [Downloading a Sentinel-2 NDVI Time Series](/en/pages/396014/)

## Author

![](https://i.loli.net/2021/11/19/2VrN1UgjDTpLaPC.png)
