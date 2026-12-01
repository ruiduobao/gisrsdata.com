---
title: "Remote Sensing Object Detection Datasets"
date: 2021-11-27 05:36:10
---

# Remote Sensing Object Detection Datasets

## What this dataset is

This page collects nine remote sensing object detection datasets. Object detection means finding all objects of interest in an image (aircraft, ships, vehicles, oil tanks, and so on) and determining their categories and locations. The page introduces, one by one, the nine datasets — LEVIR, DOTA, RSOD, ITCVD, xView, HRRSD, OpenSARship, SDD and VEDAI — with their sources, object classes, scales and annotation styles, and gives a download address for each, most of them with a paper address as well.

## Resolution and specifications

- LEVIR: 800×600 pixels, 0.2–1.0 m/pixel, more than 22k images, 11k bounding boxes over 3 object types
- DOTA: 2806 aerial images, about 800×800 to 4000×4000 pixels, 15 classes and 188,282 instances
- RSOD: 4 object types, annotated in PASCAL VOC format
- ITCVD: the nadir images have a ground sampling distance (GSD) of 10 cm
- xView: 60 object classes, more than one million bounding boxes
- HRRSD: 21,761 images, spatial resolution 0.15–1.2 m, 13 classes and 55,740 object instances
- VEDAI: an aerial-image vehicle detection dataset; each image has several spectral bands and resolutions

## What you can use it for

- Training and evaluating object detection algorithms on remote sensing imagery
- Detection research on typical objects such as aircraft, ships, oil tanks and vehicles
- Object detection and recognition on SAR imagery (e.g. OpenSARship)
- Object tracking and trajectory prediction on UAV imagery (e.g. SDD)

The task of object detection is to find all the objects of interest in an image and determine their categories and locations. It is one of the core problems in the field of computer vision. Because different kinds of objects have different appearances, shapes and postures, and because of interference from factors such as illumination and occlusion during imaging, object detection has always been one of the most challenging problems in computer vision.

At present, object detection based on remote sensing imagery is an important research direction in the field of remote sensing image processing. Traditional object detection and recognition methods are difficult to adapt to massive data: the feature expressions they rely on are designed manually, which is very poor, strongly depends on professional knowledge and the characteristics of the data themselves, and makes it hard to learn an effective classifier from massive data to fully mine the associations between data. The powerful ability of deep learning to represent and learn high-level (more abstract and semantic) features can provide an effective framework for extracting objects from imagery. Related research includes vehicle detection, ship detection, crop detection, and the detection of buildings and other ground objects.

## 01 The LEVIR dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090928.png)

The LEVIR dataset consists of a large number of high-resolution Google Earth images of 800 × 600 pixels and 0.2 m–1.0 m/pixel, and more than 22k images. The LEVIR dataset covers most types of ground features of human living environments, such as cities, villages, mountains and oceans. Extreme land environments such as glaciers, deserts and the Gobi are not considered in the dataset. There are 3 types of objects in the dataset: airplanes, ships (including offshore ships and seaward ships) and oil tanks. All the images are labelled with 11k independent bounding boxes in total, including 4,724 airplanes, 3,025 ships and 3,279 oil tanks. The average number of objects per image is 0.5.
Dataset download address:

[http://levir.buaa.edu.cn/Code.htm](http://levir.buaa.edu.cn/Code.htm)

Paper address:

[https://ieeexplore.ieee.org/document/8106808](https://ieeexplore.ieee.org/document/8106808)

## 02 The DOTA dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122090947.png)

DOTA is a large-scale dataset for object detection in aerial images. It can be used to develop and evaluate object detectors in aerial imagery. For the DOTA dataset, it contains 2806 aerial images from different sensors and platforms. Each image ranges in size from about 800×800 to 4000×4000 pixels, and contains objects of various scales, orientations and shapes. These DOTA images were classified by aerial image interpretation experts into 15 common object categories. The fully annotated DOTA images contain 188,282 instances, each instance labelled by an arbitrary (8 degrees of freedom) quadrilateral.
Dataset download address:

[https://captain-whu.github.io/DOTA/index.html](https://captain-whu.github.io/DOTA/index.html)

Paper address:

[https://arxiv.org/abs/1711.10398](https://arxiv.org/abs/1711.10398)

## 03 The RSOD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091001.png)

RSOD is an open object detection dataset for object detection in remote sensing images. The dataset contains airplanes, oil tanks, playgrounds and overpasses, annotated in the format of the PASCAL VOC dataset.
The dataset includes 4 folders, each folder containing one kind of object:
1. The airplane dataset: 4,993 airplanes in 446 images
2. Playgrounds: 191 playgrounds in 189 images.
3. Overpasses: 180 overpasses in 176 images.
4. Oil tanks: 1,586 oil tanks in 165 images.

Dataset download address:

[https://github.com/RSIA-LIESMARS-WHU/RSOD-Dataset-](https://github.com/RSIA-LIESMARS-WHU/RSOD-Dataset-)

Paper address:

[https://arxiv.org/abs/1909.00133?context=cs.CV](https://arxiv.org/abs/1909.00133?context=cs.CV)

## 04 The ITCVD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091017.png)

The images of the ITCVD dataset were taken from an aircraft platform. The images were taken by an aircraft flying over Enschede, the Netherlands, at an altitude of about 330 m, in nadir view and oblique view. The tilt angle of the oblique view is 45 degrees. The ground sampling distance (GSD) of the nadir images is 10 centimetres.

The dataset contains 135 images for training and 23,543 images for testing, and the remaining 38 images and 5,545 vehicles are used for testing. Each vehicle in the dataset is manually annotated with a bounding box, represented as (x, y, w, h), where (x, y) are the coordinates of the upper left corner of the box, and (w, h) are the width and height of the bounding box respectively.
Dataset download address:

[https://eostore.itc.utwente.nl:5001/fsdownload/zZYfgbB2X/ITCVD](https://eostore.itc.utwente.nl:5001/fsdownload/zZYfgbB2X/ITCVD)

Paper address:

[https://arxiv.org/abs/1801.07339](https://arxiv.org/abs/1801.07339)

## 05 The xView dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091027.png)

xView is one of the largest publicly available overhead image sets. It contains images from complex scenes around the world, annotated with more than one million bounding boxes representing different ranges of 60 object categories. Compared with other overhead image datasets, xView images have high resolution, are multispectral, and have a greater variety of object labels. The DIUx xView Challenge focuses on accelerating progress in four computer vision areas: reducing the minimum resolution of detection; improving learning efficiency; enabling the discovery of more object classes; and improving the detection of fine-grained classes. The DIUx xView Challenge follows in the footsteps of challenges such as Common Objects in Context (COCO), and tries to build on SpaceNet and the Functional Map of the World (FMoW) to apply computer vision to imagery available from space, so that we can understand the visual world in new ways and solve a series of important problems.
Dataset download address: [http://xviewdataset.org/](http://xviewdataset.org/)

Paper address: [https://arxiv.org/abs/1802.07856](https://arxiv.org/abs/1802.07856)

## 06 The HRRSD dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091039.png)

The HRRSD dataset is a dataset released by the University of Chinese Academy of Sciences in 2019. HRRSD contains 21,761 images obtained from Google Earth and Baidu Maps, with spatial resolutions from 0.15 m to 1.2 m. There are 55,740 object instances in HRRSD, about 4k in each category. HRRSD contains 13 classes of objects. The 13 categories are: airplanes, baseball fields, basketball courts, bridges, crossroads, ground track fields, harbours, parking lots, ships, storage tanks, T-junctions, tennis courts and cars.
The highlight of the database is that the sample sizes of the categories are relatively balanced, with about 4,000 samples in each category.
Dataset download link:

[https://github.com/CrazyStoneonRoad/TGRS-HRRSD-Dataset](https://github.com/CrazyStoneonRoad/TGRS-HRRSD-Dataset)

Paper address:

[https://ieeexplore.ieee.org/abstract/document/8676107](https://ieeexplore.ieee.org/abstract/document/8676107)

## 07 The OpenSARship dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091051.png)

OpenSAR is an open SAR image management and processing platform developed by the Advanced Sensor Technology (AST) centre of Shanghai Jiao Tong University, used for SAR image reading, processing, visualisation and algorithm testing. SAR image management and algorithm testing are the main tasks of OpenSAR.
OpenSAR supports importing various SAR data sources, such as TerraSAR-X, RADARSAT 1/2, COSMO-SkyMed, etc. Users can search for and view SAR image data through this platform. OpenSAR supports registering various algorithms, such as image denoising, scene classification, object detection, object recognition and change detection. Users can search for, configure and execute these algorithms through this platform, and a complete test report will also be provided to users.
Dataset download address:

[http://opensar.sjtu.edu.cn/](http://opensar.sjtu.edu.cn/)

Paper address:

[https://ieeexplore.ieee.org/abstract/document/8067489/](https://ieeexplore.ieee.org/abstract/document/8067489/)

## 08 SDD data

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091109.png)

SDD is the Stanford Drone Dataset. This dataset is mainly used for tasks such as object detection, object tracking or trajectory prediction, and collects images and videos of various types of objects (not only pedestrians, but also cyclists, skateboarders, cars, buses and golf carts). In the picture above, pedestrians are labelled in pink, cyclists in red, skateboarders in orange, cars in green.

Dataset download address:

[https://cvgl.stanford.edu/projects/uav_data/](https://cvgl.stanford.edu/projects/uav_data/)

## 09 The VEDAI dataset

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/20211122091119.png)

VEDAI is a dataset for vehicle detection in aerial images, which can serve as a tool for benchmarking automatic target recognition algorithms in unconstrained environments. The vehicles contained in the database, besides being small in size, also show different variations, such as multiple orientations, light/shadow changes, reflections or occlusions. In addition, each image has several spectral bands and resolutions. At the same time, a set of precise experimental protocols is given, ensuring that the experimental results of different people can be correctly reproduced and compared. We also give the performance of some baseline algorithms on this dataset, with different settings of these algorithms, to illustrate the difficulty of the task and to provide baseline comparisons.

Download address: [https://downloads.greyc.fr/vedai/](https://downloads.greyc.fr/vedai/)

Paper link: [https://downloads.greyc.fr/vedai/](https://downloads.greyc.fr/vedai/)

## Related datasets

- [Remote Sensing Scene Classification Datasets](/en/pages/83bda9/)
- [Remote Sensing Change Detection Datasets](/en/pages/aacd8a/)
- [Vegetation Indices: A Complete Guide](/en/pages/9a8b5b/)
- [Downloading a Sentinel-2 NDVI Time Series](/en/pages/396014/)

## Author

![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ截图20211120002727.png)
