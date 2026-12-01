---
title: "China Energy Infrastructure Open-Source Map 2022"
date: 2022-04-09 11:55:56
---

# China Energy Infrastructure Open-Source Map 2022

## What this dataset is

This page presents the **China Energy Map (2022)** published by the Baker Institute: an online, interactive open-source map visualising China's key energy infrastructure, which has changed significantly and kept growing since the China oil map was first released by the Baker Institute in February 2019. Clicking each icon or line on the map shows facility-level information in a pop-up tooltip, including facility name, operator, status, online year, design capacity and other infrastructure details.

As of April 2022, the map contains layers for crude oil pipelines, refined product pipelines, refineries, oil storage facilities, oil ports, natural gas pipelines, LNG terminals, coal-fired power plants, nuclear power plants, natural gas power plants, EV battery factories and hydrogen facilities. The second half of this page also demonstrates how to find its back-end vector tile data connection and load the map in QGIS.

## Coverage and time range

- Coverage: China (for international pipelines, only the parts within China's borders are included)
- Time: data as of April 2022; the original page says the website's data is generally updated once a quarter

## Resolution and specifications

- Data form: online interactive map + Mapbox vector tiles (loadable in QGIS through the Data Source Manager)
- The coordinate accuracy of the layers varies: facilities such as oil ports, refineries and power plants have "very accurate" coordinates, while the pipeline layers have medium/descriptive positional accuracy and are best displayed at national and provincial levels

## What you can use it for

- Querying the distribution and facility-level information of China's energy infrastructure
- Thematic visualisation by infrastructure type
- Loading the vector tiles in QGIS for further analysis (note the original page's reminder: the loaded styles are incomplete, and not all data is fully displayed on the map)

## 0. Introduction

The data source is the Baker Institute. The China Energy Map provides an online, interactive and comprehensive visualisation of China's key energy infrastructure. Since the Baker Institute's China oil map was first released in February 2019, the map has changed significantly and kept growing.

Website: https://www.bakerinstitute.org/opensource-mapping-of-chinas-energy-infrastructure/

![China Energy Map (April 2022)](http://pics.landcover100.com/pics///625104cf0359f.png)

Authors: Elsie Hung, Research Manager at the Center for Energy Studies; Gabriel Collins, J.D., Baker Botts Fellow in Energy and Environmental Regulatory Affairs; and Dr. Michelle Michot Foss, Fellow in Energy and Minerals

## **1. Basic data situation**

By clicking each icon or line on the map, facility-level information is displayed in a pop-up tooltip, including facility name, operator, status, online year, design capacity and other infrastructure details. As of April 2022, the total coverage of the China Energy Map, by infrastructure type, is as follows:

*   Crude oil pipelines: 98 pipelines, with a total length of 25,430 km and a total throughput capacity of 23 million barrels per day (MBD);
*   Refined product pipelines: 89 pipelines, with a total network length of 28,686 km and a total throughput capacity of 7.9 MBD;
*   Refineries: 210 facilities, with a processing capacity of 22.4 MBD;
*   Oil storage facilities: 291 facilities, with a total storage capacity of about 1.15 billion barrels (crude oil: 76 facilities, capacity 790.6 million barrels; refined products: 215 facilities, capacity 361.1 million barrels);
*   Oil ports: 62 tanker docking facilities, with a total throughput of 15.5 MBD;
*   Natural gas pipelines: 405 pipelines, with a total length of 104,909 km and a total throughput capacity of 138 billion cubic feet per day (BCFD);
*   LNG terminals: 73 facilities, with a capacity of 220 MTPA. Currently 24 facilities are operating;
*   Coal-fired power plants: 3,468 plants, with a total installed capacity of 1,307 GW, of which 1,047 GW is in operation;
*   Nuclear power plants: 129 reactors, with a total installed capacity of 112 GW. 51 GW is in operation;
*   Natural gas power plants: 189 plants, with a total installed capacity of 138 GW. 99 GW is in operation;
*   EV battery factories: 285 factories, of which 220 are online, 50 are under construction (greenfield) and 15 have been announced. This means a total manufacturing capacity of 1,933 GWh, of which 844 GWh is in operation; and
*   Hydrogen facilities: 29 facilities, of which 18 are currently operating.

## **2. Description of the data layers in the China Energy Map**

![Data layers in the China Energy Map](http://pics.landcover100.com/pics///625104ef87b89.png)

**Oil Ports**

This layer shows planned, under-construction or currently operating oil terminals and docking facilities. The coordinates are very accurate.

**Oil Storage**

This layer includes crude oil and refined product storage facilities that were operating or under construction at the most recent update. The coordinates of 95% of the facilities in this layer are highly accurate. We hope to include tank failures in the future.

**Refineries**

This layer shows refineries that are currently operating. The coordinates of each refinery are very accurate.

**Crude Oil Pipelines**
This layer shows all crude oil pipelines that are operating or under construction. If international, only the parts within China's borders are included, such as the Russia–China and Myanmar–China crude oil pipelines. The positional accuracy of this layer is in the medium range. We delineated the pipeline routes by assigning and connecting each pumping station to specific city or town centres.

**Refined Product Pipelines**

This layer includes all refined product pipelines that are planned, under construction or currently operating. This layer uses the same mapping method as the crude oil pipelines, so its positional accuracy should be regarded as descriptive only, and it is best displayed at national and provincial levels.

**LNG Terminals**

This layer shows planned, under-construction or currently operating liquefied natural gas (LNG) terminals. The coordinates are very accurate. All terminals are import terminals. Facility-level details include berth and storage failures (if any).

**Natural Gas Pipelines**

This layer includes all natural gas pipelines that are planned, under construction or currently operating, including trunk lines and branch lines. This layer uses the same mapping method as the crude oil pipelines, so its positional accuracy should be regarded as descriptive only, and it is best displayed at national and provincial levels.

**Natural Gas Power Plants**

This layer shows planned, under-construction and operating natural gas power plants. For operating and under-construction facilities, the coordinates are very accurate. Facility-level details include plant capacity breakdowns and conversions (if any).

**Coal-Fired Power Plants**

This layer includes all announced, approved, under-construction and currently operating coal-fired power plants, broken down by individual unit. The coordinates of each unit are very accurate. The layer also includes power plant type data (subcritical, supercritical or ultra-supercritical).

**Nuclear Power Plants**

This layer shows planned, under-construction and operating nuclear power plants by reactor unit. The coordinates are very accurate. Facility-level details also include reactor technology.

**EV Battery Factories**

This layer includes factories producing electric vehicle batteries that are planned, under construction or currently operating. The coordinates of ninety-four percent of the facilities are highly accurate. Other information in this layer includes ownership structure (domestic, foreign or joint venture) and planned GWh capacity additions (if any).

**Hydrogen Production Facilities**

This layer includes planned, under-construction and operating hydrogen production projects. The coordinates are very accurate. Facility-level details currently include the type of hydrogen (grey, blue, green, etc.)

**Satellite Basemap**

The map uses the Mapbox satellite layer.

## **3. Loading in QGIS**

Open the website:

```html
https://eh32.web.rice.edu/ChinaOilMap.html
```

With the help of developer mode, find the back-end data connection; then open the QGIS software, find the Data Source Manager, vector tiles, and mainly set three places:

1. Name:

China Energy Map (v.2022)

2. URL:

```html
https://api.mapbox.com/v4/elsiehung.bs6pv5d3,elsiehung.9skxcu1s,elsiehung.bl0h5u9t,mapbox.mapbox-streets-v8,elsiehung.0aw0wjs6,elsiehung.c41goary,elsiehung.0gpg4mx5,elsiehung.6nyf6wz9,elsiehung.5bbpomi9,elsiehung.1lxzpnuf,elsiehung.2t2z7a5n,elsiehung.2eks8n6r,elsiehung.2p5aob2h,elsiehung.5yd5br3a/{z}/{x}/{y}.vector.pbf
```

3. Style URL:

```html
https://api.mapbox.com/styles/v1/elsiehung/ckaodl07e2dc81inqk7i0d6pj
```

![China Energy Infrastructure Open-Source Map](http://pics.landcover100.com/pics///62510585721d5.png)

After clicking Add, set the layer line width, background, etc. **Please note: the loaded styles are incomplete, and not all data is fully displayed on the map.**

![Energy Infrastructure Open-Source Map, China area](http://pics.landcover100.com/pics///6251059eab926.png)

Friends who need it can go and try it. The data resources of this website are generally updated once a quarter, and the overall data quality is still quite good.

![WeChat public account GISer Last](https://pics.landcover100.com/pics/image/202201281034183.png)

## Related datasets

- [Global Solar Atlas (with Downloadable China Data in GeoTIFF and AAIGRID)](/en/pages/40d1bc/)
- [National Mineral Deposit Database — Download and Application](/en/pages/60cf59/)
- [Harvard China Population Data, 1953–2010](/en/pages/13fc7a/)
- [Annual Global Terrestrial Human Footprint Dataset, 2000–2018](/en/pages/77e29c/)
