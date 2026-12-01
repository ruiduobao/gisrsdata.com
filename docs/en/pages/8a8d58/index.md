---
title: "Projected Coordinate Systems (PROJCS)"
date: 2022-04-13 00:00:00
---

# Projected Coordinate Systems (PROJCS)

## What this dataset is

This page is a parameter compilation of projected coordinate systems. Maps are flat and the Earth is round; a projection is what flattens the sphere onto the plane. A projected coordinate system is a geographic coordinate system plus a projection method: coordinates are no longer longitude/latitude but planar X and Y in metres, which makes measuring distances and areas straightforward — most everyday mapping and engineering surveying uses them.

The page tabulates the official parameters of 4,782 projected coordinate systems, grouped by 33 projection methods: EPSG ID, name, unit, latitude of origin, central meridian, scale factor, false easting and false northing, and more. Three bilingual glossary tables (projection methods, length units, parameter names) are provided at the top of the page.

## How to use this page

- Find the section for your projection method first, then use your browser's find function (Ctrl + F) within the section by name or EPSG code.
- Gauss-Kruger and UTM are both forms of Transverse Mercator and are listed as three sub-groups under that method — do not overlook them.
- All values are the official EPSG parameters and can be checked directly against a coordinate system definition in GIS software.
&emsp; This page introduces the basic parameters of projected coordinate systems (PROJCS) and tabulates 4,782 of them, with their official EPSG IDs, names, projection methods, length units and other parameters.

<!-- more -->

## Introduction

&emsp; The surface of the Earth's ellipsoid is curved, while the maps and measurement spaces of everyday life are two-dimensional planes, so mapping and linear measurement first have to turn the curved surface into a plane. A point on the sphere is located by geographic coordinates (λ, φ), while a point on the plane is located by rectangular coordinates (X, Y); transferring points from the Earth's surface to the plane therefore requires a method that fixes the relationship between geographic coordinates and plane rectangular (or polar) coordinates. That mathematical method, which establishes a point-to-point functional relationship between the sphere and the plane, is a map projection.

&emsp; A projected coordinate system locates points on the Earth with X and Y values. It is obtained by projecting the Earth's approximate ellipsoid and corresponds to some geographic coordinate system. A projected coordinate system (and its name) is mainly composed of a [geographic coordinate system](GEOGCS.html) and a [projection method](PROJCS.html#投影方法). Example: WGS 84 / UTM zone 50N (EPSG:32650) — geographic coordinate system WGS 84, projection UTM (a form of Transverse Mercator), zone 50N.

## Projection methods

&emsp; A map projection is the theory and method of converting the meridians and parallels of the Earth's surface onto a plane by mathematical rules. Because the Earth is an irregular pear-shaped spheroid — wider at the equator and flattened at the poles — its surface cannot be developed onto a plane, so any mathematical conversion produces errors and distortions; the various projection methods arose to keep those errors small for different needs.

&emsp; The table below lists the 33 projection methods mainly used by projected coordinate systems, for cross-reference with [Main coordinate parameters](PROJCS.html#主要坐标参数).

| Projection method                                  | Chinese name                                     |
| :---------------------------------------- | :------------------------------------------- |
| Transverse_Mercator                       | 横轴墨卡托投影                               |
| Oblique_Stereographic                     | 斜球面投影                                   |
| Transverse_Mercator_South_Orientated      | 横轴墨卡托投影（南向）                       |
| Hotine_Oblique_Mercator_Azimuth_Center    | 洪特尼斜轴墨卡托方位角中心投影               |
| Lambert_Conformal_Conic_1SP               | 兰伯特等角圆锥投影（1 标准纬线）              |
| Krovak                                    | 克罗瓦克投影                                 |
| Cassini_Soldner                           | 卡西尼-索尔德纳投影                          |
| Lambert_Conformal_Conic_2SP               | 兰伯特等角圆锥投影（2 标准纬线）              |
| Lambert_Azimuthal_Equal_Area              | 兰伯特斜轴等面积投影                         |
| Lambert_Conic_Conformal_(West_Orientated) | 兰伯特圆锥等角投影（西向）                   |
| Mercator_1SP                              | 墨卡托投影（1 标准纬线）                      |
| Bonne_(South_Orientated)                  | 博恩投影（南向）                             |
| Albers_Conic_Equal_Area                   | 阿尔伯斯圆锥等面积投影（正轴等积割圆锥投影） |
| Polar_Stereographic_(variant_C)           | 极球面投影（C 变体）                          |
| Polar_Stereographic                       | 极球面投影                                   |
| Hotine_Oblique_Mercator                   | 洪特尼斜轴墨卡托投影                         |
| Hyperbolic Cassini-Soldner                | 卡西尼-索尔德纳双曲线投影                    |
| Azimuthal_Equidistant                     | 等距离方位投影                               |
| Mercator_2SP                              | 墨卡托投影（2 标准纬线）                      |
| Cylindrical_Equal_Area                    | 圆柱等面积投影                               |
| Equirectangular                           | 球面投影                                     |
| Guam Projection                           | 关岛投影                                     |
| Krovak_Modified                           | 改良克洛瓦尔投影                             |
| Krovak_Modified_(North_Orientated)        | 改良克洛瓦尔投影（北向）                     |
| Polyconic                                 | 多圆锥投影                                   |
| Lambert Conic Conformal (2SP Michigan)    | 兰伯特圆锥等角投影（2 标准纬线，密歇根州）    |
| Colombia Urban                            | 哥伦比亚城市投影                             |
| Tunisia_Mapping_Grid                      | 突尼斯地图网格投影                           |
| Lambert_Conic_Near-Conformal              | 兰伯特圆锥近等角投影                         |
| New_Zealand_Map_Grid                      | 新西兰地图网格投影                           |
| Laborde_Oblique_Mercator                  | 拉伯德斜墨卡托投影                           |
| Lambert_Conformal_Conic_2SP_Belgium       | 兰伯特等角圆锥投影（2 标准纬线，比利时）      |
| Transverse_Mercator_Zoned_Grid_System     | 横向墨卡托分区网格投影系统                   |

## Length units

&emsp; The length units define the 16 length units used in projected coordinate systems and the length of each unit. The table below lists the length units involved, for cross-reference with the length unit column of [Main coordinate parameters](PROJCS.html#主要坐标参数).

| Unit  | Chinese name |   Length per unit (m) |
|:---|:---|:---|
| metre                                | 米                               |          1        | 
| Clarke's link                        | 克拉克令                    |          0.201166195164 |
| Gold Coast foot                      | 黄金海岸英尺          |          0.304799710181509   |
| US survey foot                       | 美国测量英尺           |          0.304800609601219  |
| foot                                 | 英尺                               |          0.3048   |
| Clarke's foot                        | 克拉克英尺                 |          0.3047972654 |
| link                                 | 令                                |          0.201168 |
| British chain (Sears 1922 truncated) | 英国测链（1922年废弃） |         20.116756   |
|Clarke's yard                        |     克拉克码 |         0.9143917962 | 
kilometre                            |      千米      |       1000        |
|Indian yard                          | 印度码 |         0.914398530744441 | 
|British chain (Benoit 1895 B)        |  英国测链（贝诺伊特1895 B）   |   20.1167824943759   |   
|British yard (Sears 1922)            | 英国码（希尔斯 1922） |         0.914398414616029 | 
|German legal metre                   |   德国法定米  |         1.0000135965  |   
|British chain (Sears 1922)           | 英国测链（希尔斯 1922） |20.1167651215526 | 
|British foot (Sears 1922)            |英国英尺（希尔斯 1922） |   0.304799471538676 | 


## Parameter reference

&emsp; The Chinese–English reference for all parameter names used by the projected coordinate systems is as follows.

| Parameter name                                   | Chinese name                 | Unit               |
| :--------------------------------------- | :----------------------- | ------------------------ |
| latitude of origin                       | 原点纬度                 | 度（°）          |
| central meridian                         | 中央子午线               | 度（°）        |
| scale factor                             | 比例因子                 | 1                |
| false easting                            | 东伪偏移                | 米（m）         |
| false northing                           | 北伪偏移             | 米（m）      |
| latitude of center                       |  中心经度           |  度（°）    |
| longitude of center                      | 中心纬度             | 度（°）      |
| azimuth                                  | 方位角                   | 度（°）            |
| rectified grid angle                     | 已校正栅格边角        | 度（°） |
| pseudo standard parallel 1               | 伪第一标准纬线           | 度（°）       |
| standard parallel 1                      | 第一标准纬线             | 度（°）         |
| standard parallel 2                      | 第二标准纬线       | 度（°）   |
| latitude of natural origin               | 自然原点纬度            | 度（°）        |
| longitude of natural origin              | 自然原点经度             | 度（°）         |
| scale factor at natural origin           | 自然原点的比例因子       | 1      |
| latitude of standard parallel            | 标准纬线纬度           | 度（°）       |
| longitude of origin                      | 原点经度                 | 度（°）             |
| easting at false origin                  | 伪原点东偏移             | 米（m）         |
| northing at false origin                 | 伪原点北偏移             | 米（m）         |
| latitude of projection centre            | 投影中心纬度             | 度（°）         |
| co-latitude of cone axis                 | 锥轴余纬度               | 度（°）           |
| latitude of pseudo standard parallel     | 伪标准纬线纬度         | 度（°）     |
| scale factor on pseudo standard parallel | 标准纬线上的比例因子 | 1 |
| latitude of false origin                 | 伪原点纬度               | 度（°）           |
| longitude of false origin                | 伪原点经度               | 度（°）           |
| latitude of 1st standard parallel        | 第一标准纬线纬度       | 度（°）   |
| latitude of 2nd standard parallel        | 第二标准纬线纬度      | 度（°）  |
| ellipsoid scaling factor                 | 椭球体比例因子           | 1          |
| projection plane origin height           | 投影平面原点高度        | 米（m）    |
| initial longitude                        | 初始经度                | 度（°）            |
| zone width                               | 区域宽度                | 度（°）            |

## Main coordinate parameters

&emsp; This section lists the parameters of the 4,782 projected coordinate systems, grouped by the 33 projection methods.

### Transverse Mercator

&emsp; Because many coordinate systems are based on the Transverse Mercator projection, this section lists them in three groups: Gauss-Kruger, UTM (Universal Transverse Mercator) and others.

#### Gauss-Kruger

| EPSG ID    | CRS name                                            | Unit   |   Latitude of origin（°） |   Central meridian（°） |   Scale factor |   False easting（m） |   False northing（m） |
|:-----------|:------------------------------------------------------|:-------|:-----------|:-------------|:-----------|:-----------|:-----------|
| EPSG:2044  | Hanoi 1972 / Gauss-Kruger zone 18                     | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:2045  | Hanoi 1972 / Gauss-Kruger zone 19                     | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:2091  | South Yemen / Gauss-Kruger zone 8                     | metre  |     0      |     45       |          1 |    8500000 |          0 |
| EPSG:2092  | South Yemen / Gauss-Kruger zone 9                     | metre  |     0      |     51       |          1 |    9500000 |          0 |
| EPSG:2166  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 3       | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:2167  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 4       | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:2168  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 5       | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:2169  | Luxembourg 1930 / Gauss                               | metre  |    49.8333 |      6.16667 |          1 |      80000 |     100000 |
| EPSG:2199  | Albanian 1987 / Gauss-Kruger zone 4                   | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:2206  | ED50 / 3-degree Gauss-Kruger zone 9                   | metre  |     0      |     27       |          1 |    9500000 |          0 |
| EPSG:2207  | ED50 / 3-degree Gauss-Kruger zone 10                  | metre  |     0      |     30       |          1 |   10500000 |          0 |
| EPSG:2208  | ED50 / 3-degree Gauss-Kruger zone 11                  | metre  |     0      |     33       |          1 |   11500000 |          0 |
| EPSG:2209  | ED50 / 3-degree Gauss-Kruger zone 12                  | metre  |     0      |     36       |          1 |   12500000 |          0 |
| EPSG:2210  | ED50 / 3-degree Gauss-Kruger zone 13                  | metre  |     0      |     39       |          1 |   13500000 |          0 |
| EPSG:2211  | ED50 / 3-degree Gauss-Kruger zone 14                  | metre  |     0      |     42       |          1 |   14500000 |          0 |
| EPSG:2212  | ED50 / 3-degree Gauss-Kruger zone 15                  | metre  |     0      |     45       |          1 |   15500000 |          0 |
| EPSG:2327  | Xian 1980 / Gauss-Kruger zone 13                      | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:2328  | Xian 1980 / Gauss-Kruger zone 14                      | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:2329  | Xian 1980 / Gauss-Kruger zone 15                      | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:2330  | Xian 1980 / Gauss-Kruger zone 16                      | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:2331  | Xian 1980 / Gauss-Kruger zone 17                      | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:2332  | Xian 1980 / Gauss-Kruger zone 18                      | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:2333  | Xian 1980 / Gauss-Kruger zone 19                      | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:2334  | Xian 1980 / Gauss-Kruger zone 20                      | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:2335  | Xian 1980 / Gauss-Kruger zone 21                      | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:2336  | Xian 1980 / Gauss-Kruger zone 22                      | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:2337  | Xian 1980 / Gauss-Kruger zone 23                      | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:2338  | Xian 1980 / Gauss-Kruger CM 75E                       | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2339  | Xian 1980 / Gauss-Kruger CM 81E                       | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2340  | Xian 1980 / Gauss-Kruger CM 87E                       | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2341  | Xian 1980 / Gauss-Kruger CM 93E                       | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2342  | Xian 1980 / Gauss-Kruger CM 99E                       | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2343  | Xian 1980 / Gauss-Kruger CM 105E                      | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2344  | Xian 1980 / Gauss-Kruger CM 111E                      | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2345  | Xian 1980 / Gauss-Kruger CM 117E                      | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2346  | Xian 1980 / Gauss-Kruger CM 123E                      | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2347  | Xian 1980 / Gauss-Kruger CM 129E                      | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2348  | Xian 1980 / Gauss-Kruger CM 135E                      | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2349  | Xian 1980 / 3-degree Gauss-Kruger zone 25             | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:2350  | Xian 1980 / 3-degree Gauss-Kruger zone 26             | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:2351  | Xian 1980 / 3-degree Gauss-Kruger zone 27             | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:2352  | Xian 1980 / 3-degree Gauss-Kruger zone 28             | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:2353  | Xian 1980 / 3-degree Gauss-Kruger zone 29             | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:2354  | Xian 1980 / 3-degree Gauss-Kruger zone 30             | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:2355  | Xian 1980 / 3-degree Gauss-Kruger zone 31             | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:2356  | Xian 1980 / 3-degree Gauss-Kruger zone 32             | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:2357  | Xian 1980 / 3-degree Gauss-Kruger zone 33             | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:2358  | Xian 1980 / 3-degree Gauss-Kruger zone 34             | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:2359  | Xian 1980 / 3-degree Gauss-Kruger zone 35             | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:2360  | Xian 1980 / 3-degree Gauss-Kruger zone 36             | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:2361  | Xian 1980 / 3-degree Gauss-Kruger zone 37             | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:2362  | Xian 1980 / 3-degree Gauss-Kruger zone 38             | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:2363  | Xian 1980 / 3-degree Gauss-Kruger zone 39             | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:2364  | Xian 1980 / 3-degree Gauss-Kruger zone 40             | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:2365  | Xian 1980 / 3-degree Gauss-Kruger zone 41             | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:2366  | Xian 1980 / 3-degree Gauss-Kruger zone 42             | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:2367  | Xian 1980 / 3-degree Gauss-Kruger zone 43             | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:2368  | Xian 1980 / 3-degree Gauss-Kruger zone 44             | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:2369  | Xian 1980 / 3-degree Gauss-Kruger zone 45             | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:2370  | Xian 1980 / 3-degree Gauss-Kruger CM 75E              | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2371  | Xian 1980 / 3-degree Gauss-Kruger CM 78E              | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:2372  | Xian 1980 / 3-degree Gauss-Kruger CM 81E              | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2373  | Xian 1980 / 3-degree Gauss-Kruger CM 84E              | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:2374  | Xian 1980 / 3-degree Gauss-Kruger CM 87E              | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2375  | Xian 1980 / 3-degree Gauss-Kruger CM 90E              | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:2376  | Xian 1980 / 3-degree Gauss-Kruger CM 93E              | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2377  | Xian 1980 / 3-degree Gauss-Kruger CM 96E              | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:2378  | Xian 1980 / 3-degree Gauss-Kruger CM 99E              | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2379  | Xian 1980 / 3-degree Gauss-Kruger CM 102E             | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:2380  | Xian 1980 / 3-degree Gauss-Kruger CM 105E             | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2381  | Xian 1980 / 3-degree Gauss-Kruger CM 108E             | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:2382  | Xian 1980 / 3-degree Gauss-Kruger CM 111E             | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2383  | Xian 1980 / 3-degree Gauss-Kruger CM 114E             | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:2384  | Xian 1980 / 3-degree Gauss-Kruger CM 117E             | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2385  | Xian 1980 / 3-degree Gauss-Kruger CM 120E             | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:2386  | Xian 1980 / 3-degree Gauss-Kruger CM 123E             | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2387  | Xian 1980 / 3-degree Gauss-Kruger CM 126E             | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:2388  | Xian 1980 / 3-degree Gauss-Kruger CM 129E             | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2389  | Xian 1980 / 3-degree Gauss-Kruger CM 132E             | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:2390  | Xian 1980 / 3-degree Gauss-Kruger CM 135E             | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2395  | South Yemen / Gauss-Kruger zone 8                     | metre  |     0      |     45       |          1 |    8500000 |          0 |
| EPSG:2396  | South Yemen / Gauss-Kruger zone 9                     | metre  |     0      |     51       |          1 |    9500000 |          0 |
| EPSG:2397  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 3       | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:2398  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 4       | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:2399  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 5       | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:2401  | Beijing 1954 / 3-degree Gauss-Kruger zone 25          | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:2402  | Beijing 1954 / 3-degree Gauss-Kruger zone 26          | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:2403  | Beijing 1954 / 3-degree Gauss-Kruger zone 27          | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:2404  | Beijing 1954 / 3-degree Gauss-Kruger zone 28          | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:2405  | Beijing 1954 / 3-degree Gauss-Kruger zone 29          | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:2406  | Beijing 1954 / 3-degree Gauss-Kruger zone 30          | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:2407  | Beijing 1954 / 3-degree Gauss-Kruger zone 31          | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:2408  | Beijing 1954 / 3-degree Gauss-Kruger zone 32          | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:2409  | Beijing 1954 / 3-degree Gauss-Kruger zone 33          | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:2410  | Beijing 1954 / 3-degree Gauss-Kruger zone 34          | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:2411  | Beijing 1954 / 3-degree Gauss-Kruger zone 35          | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:2412  | Beijing 1954 / 3-degree Gauss-Kruger zone 36          | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:2413  | Beijing 1954 / 3-degree Gauss-Kruger zone 37          | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:2414  | Beijing 1954 / 3-degree Gauss-Kruger zone 38          | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:2415  | Beijing 1954 / 3-degree Gauss-Kruger zone 39          | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:2416  | Beijing 1954 / 3-degree Gauss-Kruger zone 40          | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:2417  | Beijing 1954 / 3-degree Gauss-Kruger zone 41          | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:2418  | Beijing 1954 / 3-degree Gauss-Kruger zone 42          | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:2419  | Beijing 1954 / 3-degree Gauss-Kruger zone 43          | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:2420  | Beijing 1954 / 3-degree Gauss-Kruger zone 44          | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:2421  | Beijing 1954 / 3-degree Gauss-Kruger zone 45          | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:2422  | Beijing 1954 / 3-degree Gauss-Kruger CM 75E           | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2423  | Beijing 1954 / 3-degree Gauss-Kruger CM 78E           | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:2424  | Beijing 1954 / 3-degree Gauss-Kruger CM 81E           | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2425  | Beijing 1954 / 3-degree Gauss-Kruger CM 84E           | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:2426  | Beijing 1954 / 3-degree Gauss-Kruger CM 87E           | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2427  | Beijing 1954 / 3-degree Gauss-Kruger CM 90E           | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:2428  | Beijing 1954 / 3-degree Gauss-Kruger CM 93E           | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2429  | Beijing 1954 / 3-degree Gauss-Kruger CM 96E           | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:2430  | Beijing 1954 / 3-degree Gauss-Kruger CM 99E           | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2431  | Beijing 1954 / 3-degree Gauss-Kruger CM 102E          | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:2432  | Beijing 1954 / 3-degree Gauss-Kruger CM 105E          | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2433  | Beijing 1954 / 3-degree Gauss-Kruger CM 108E          | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:2434  | Beijing 1954 / 3-degree Gauss-Kruger CM 111E          | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2435  | Beijing 1954 / 3-degree Gauss-Kruger CM 114E          | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:2436  | Beijing 1954 / 3-degree Gauss-Kruger CM 117E          | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2437  | Beijing 1954 / 3-degree Gauss-Kruger CM 120E          | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:2438  | Beijing 1954 / 3-degree Gauss-Kruger CM 123E          | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2439  | Beijing 1954 / 3-degree Gauss-Kruger CM 126E          | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:2440  | Beijing 1954 / 3-degree Gauss-Kruger CM 129E          | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2441  | Beijing 1954 / 3-degree Gauss-Kruger CM 132E          | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:2442  | Beijing 1954 / 3-degree Gauss-Kruger CM 135E          | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2462  | Albanian 1987 / Gauss-Kruger zone 4                   | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:2463  | Pulkovo 1995 / Gauss-Kruger CM 21E                    | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:2464  | Pulkovo 1995 / Gauss-Kruger CM 27E                    | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:2465  | Pulkovo 1995 / Gauss-Kruger CM 33E                    | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:2466  | Pulkovo 1995 / Gauss-Kruger CM 39E                    | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:2467  | Pulkovo 1995 / Gauss-Kruger CM 45E                    | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:2468  | Pulkovo 1995 / Gauss-Kruger CM 51E                    | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:2469  | Pulkovo 1995 / Gauss-Kruger CM 57E                    | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:2470  | Pulkovo 1995 / Gauss-Kruger CM 63E                    | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:2471  | Pulkovo 1995 / Gauss-Kruger CM 69E                    | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:2472  | Pulkovo 1995 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2473  | Pulkovo 1995 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2474  | Pulkovo 1995 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2475  | Pulkovo 1995 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2476  | Pulkovo 1995 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2477  | Pulkovo 1995 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2478  | Pulkovo 1995 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2479  | Pulkovo 1995 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2480  | Pulkovo 1995 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2481  | Pulkovo 1995 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2482  | Pulkovo 1995 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2483  | Pulkovo 1995 / Gauss-Kruger CM 141E                   | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:2484  | Pulkovo 1995 / Gauss-Kruger CM 147E                   | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:2485  | Pulkovo 1995 / Gauss-Kruger CM 153E                   | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:2486  | Pulkovo 1995 / Gauss-Kruger CM 159E                   | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:2487  | Pulkovo 1995 / Gauss-Kruger CM 165E                   | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:2488  | Pulkovo 1995 / Gauss-Kruger CM 171E                   | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:2489  | Pulkovo 1995 / Gauss-Kruger CM 177E                   | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:2490  | Pulkovo 1995 / Gauss-Kruger CM 177W                   | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:2491  | Pulkovo 1995 / Gauss-Kruger CM 171W                   | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:2492  | Pulkovo 1942 / Gauss-Kruger CM 9E                     | metre  |     0      |      9       |          1 |     500000 |          0 |
| EPSG:2493  | Pulkovo 1942 / Gauss-Kruger CM 15E                    | metre  |     0      |     15       |          1 |     500000 |          0 |
| EPSG:2494  | Pulkovo 1942 / Gauss-Kruger CM 21E                    | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:2495  | Pulkovo 1942 / Gauss-Kruger CM 27E                    | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:2496  | Pulkovo 1942 / Gauss-Kruger CM 33E                    | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:2497  | Pulkovo 1942 / Gauss-Kruger CM 39E                    | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:2498  | Pulkovo 1942 / Gauss-Kruger CM 45E                    | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:2499  | Pulkovo 1942 / Gauss-Kruger CM 51E                    | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:2500  | Pulkovo 1942 / Gauss-Kruger CM 57E                    | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:2501  | Pulkovo 1942 / Gauss-Kruger CM 63E                    | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:2502  | Pulkovo 1942 / Gauss-Kruger CM 69E                    | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:2503  | Pulkovo 1942 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2504  | Pulkovo 1942 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2505  | Pulkovo 1942 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2506  | Pulkovo 1942 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2507  | Pulkovo 1942 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2508  | Pulkovo 1942 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2509  | Pulkovo 1942 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2510  | Pulkovo 1942 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2511  | Pulkovo 1942 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2512  | Pulkovo 1942 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2513  | Pulkovo 1942 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2514  | Pulkovo 1942 / Gauss-Kruger CM 141E                   | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:2515  | Pulkovo 1942 / Gauss-Kruger CM 147E                   | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:2516  | Pulkovo 1942 / Gauss-Kruger CM 153E                   | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:2517  | Pulkovo 1942 / Gauss-Kruger CM 159E                   | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:2518  | Pulkovo 1942 / Gauss-Kruger CM 165E                   | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:2519  | Pulkovo 1942 / Gauss-Kruger CM 171E                   | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:2520  | Pulkovo 1942 / Gauss-Kruger CM 177E                   | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:2521  | Pulkovo 1942 / Gauss-Kruger CM 177W                   | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:2522  | Pulkovo 1942 / Gauss-Kruger CM 171W                   | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:2523  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 7           | metre  |     0      |     21       |          1 |    7500000 |          0 |
| EPSG:2524  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 8           | metre  |     0      |     24       |          1 |    8500000 |          0 |
| EPSG:2525  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 9           | metre  |     0      |     27       |          1 |    9500000 |          0 |
| EPSG:2526  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 10          | metre  |     0      |     30       |          1 |   10500000 |          0 |
| EPSG:2527  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 11          | metre  |     0      |     33       |          1 |   11500000 |          0 |
| EPSG:2528  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 12          | metre  |     0      |     36       |          1 |   12500000 |          0 |
| EPSG:2529  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 13          | metre  |     0      |     39       |          1 |   13500000 |          0 |
| EPSG:2530  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 14          | metre  |     0      |     42       |          1 |   14500000 |          0 |
| EPSG:2531  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 15          | metre  |     0      |     45       |          1 |   15500000 |          0 |
| EPSG:2532  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 16          | metre  |     0      |     48       |          1 |   16500000 |          0 |
| EPSG:2533  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 17          | metre  |     0      |     51       |          1 |   17500000 |          0 |
| EPSG:2534  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 18          | metre  |     0      |     54       |          1 |   18500000 |          0 |
| EPSG:2535  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 19          | metre  |     0      |     57       |          1 |   19500000 |          0 |
| EPSG:2536  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 20          | metre  |     0      |     60       |          1 |   20500000 |          0 |
| EPSG:2537  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 21          | metre  |     0      |     63       |          1 |   21500000 |          0 |
| EPSG:2538  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 22          | metre  |     0      |     66       |          1 |   22500000 |          0 |
| EPSG:2539  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 23          | metre  |     0      |     69       |          1 |   23500000 |          0 |
| EPSG:2540  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 24          | metre  |     0      |     72       |          1 |   24500000 |          0 |
| EPSG:2541  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 25          | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:2542  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 26          | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:2543  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 27          | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:2544  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 28          | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:2545  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 29          | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:2546  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 30          | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:2547  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 31          | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:2548  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 32          | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:2549  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 33          | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:2551  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 34          | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:2552  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 35          | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:2553  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 36          | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:2554  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 37          | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:2555  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 38          | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:2556  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 39          | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:2557  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 40          | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:2558  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 41          | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:2559  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 42          | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:2560  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 43          | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:2561  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 44          | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:2562  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 45          | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:2563  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 46          | metre  |     0      |    138       |          1 |   46500000 |          0 |
| EPSG:2564  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 47          | metre  |     0      |    141       |          1 |   47500000 |          0 |
| EPSG:2565  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 48          | metre  |     0      |    144       |          1 |   48500000 |          0 |
| EPSG:2566  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 49          | metre  |     0      |    147       |          1 |   49500000 |          0 |
| EPSG:2567  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 50          | metre  |     0      |    150       |          1 |   50500000 |          0 |
| EPSG:2568  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 51          | metre  |     0      |    153       |          1 |   51500000 |          0 |
| EPSG:2569  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 52          | metre  |     0      |    156       |          1 |   52500000 |          0 |
| EPSG:2570  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 53          | metre  |     0      |    159       |          1 |   53500000 |          0 |
| EPSG:2571  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 54          | metre  |     0      |    162       |          1 |   54500000 |          0 |
| EPSG:2572  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 55          | metre  |     0      |    165       |          1 |   55500000 |          0 |
| EPSG:2573  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 56          | metre  |     0      |    168       |          1 |   56500000 |          0 |
| EPSG:2574  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 57          | metre  |     0      |    171       |          1 |   57500000 |          0 |
| EPSG:2575  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 58          | metre  |     0      |    174       |          1 |   58500000 |          0 |
| EPSG:2576  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 59          | metre  |     0      |    177       |          1 |   59500000 |          0 |
| EPSG:2577  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 60          | metre  |     0      |    180       |          1 |   60500000 |          0 |
| EPSG:2578  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 61          | metre  |     0      |   -177       |          1 |   61500000 |          0 |
| EPSG:2579  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 62          | metre  |     0      |   -174       |          1 |   62500000 |          0 |
| EPSG:2580  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 63          | metre  |     0      |   -171       |          1 |   63500000 |          0 |
| EPSG:2581  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 64          | metre  |     0      |   -168       |          1 |   64500000 |          0 |
| EPSG:2582  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 21E           | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:2583  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 24E           | metre  |     0      |     24       |          1 |     500000 |          0 |
| EPSG:2584  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 27E           | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:2585  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 30E           | metre  |     0      |     30       |          1 |     500000 |          0 |
| EPSG:2586  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 33E           | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:2587  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 36E           | metre  |     0      |     36       |          1 |     500000 |          0 |
| EPSG:2588  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 39E           | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:2589  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 42E           | metre  |     0      |     42       |          1 |     500000 |          0 |
| EPSG:2590  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 45E           | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:2591  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 48E           | metre  |     0      |     48       |          1 |     500000 |          0 |
| EPSG:2592  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 51E           | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:2593  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 54E           | metre  |     0      |     54       |          1 |     500000 |          0 |
| EPSG:2594  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 57E           | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:2595  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 60E           | metre  |     0      |     60       |          1 |     500000 |          0 |
| EPSG:2596  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 63E           | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:2597  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 66E           | metre  |     0      |     66       |          1 |     500000 |          0 |
| EPSG:2598  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 69E           | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:2599  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 72E           | metre  |     0      |     72       |          1 |     500000 |          0 |
| EPSG:2601  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 75E           | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2602  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 78E           | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:2603  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 81E           | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2604  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 84E           | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:2605  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 87E           | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2606  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 90E           | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:2607  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 93E           | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2608  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 96E           | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:2609  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 99E           | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2610  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 102E          | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:2611  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 105E          | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2612  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 108E          | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:2613  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 111E          | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2614  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 114E          | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:2615  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 117E          | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2616  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 120E          | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:2617  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 123E          | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2618  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 126E          | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:2619  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 129E          | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2620  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 132E          | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:2621  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 135E          | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2622  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 138E          | metre  |     0      |    138       |          1 |     500000 |          0 |
| EPSG:2623  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 141E          | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:2624  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 144E          | metre  |     0      |    144       |          1 |     500000 |          0 |
| EPSG:2625  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 147E          | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:2626  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 150E          | metre  |     0      |    150       |          1 |     500000 |          0 |
| EPSG:2627  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 153E          | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:2628  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 156E          | metre  |     0      |    156       |          1 |     500000 |          0 |
| EPSG:2629  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 159E          | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:2630  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 162E          | metre  |     0      |    162       |          1 |     500000 |          0 |
| EPSG:2631  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 165E          | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:2632  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 168E          | metre  |     0      |    168       |          1 |     500000 |          0 |
| EPSG:2633  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 171E          | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:2634  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 174E          | metre  |     0      |    174       |          1 |     500000 |          0 |
| EPSG:2635  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 177E          | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:2636  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 180E          | metre  |     0      |    180       |          1 |     500000 |          0 |
| EPSG:2637  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 177W          | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:2638  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 174W          | metre  |     0      |   -174       |          1 |     500000 |          0 |
| EPSG:2639  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 171W          | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:2640  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 168W          | metre  |     0      |   -168       |          1 |     500000 |          0 |
| EPSG:2641  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 7           | metre  |     0      |     21       |          1 |    7500000 |          0 |
| EPSG:2642  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 8           | metre  |     0      |     24       |          1 |    8500000 |          0 |
| EPSG:2643  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 9           | metre  |     0      |     27       |          1 |    9500000 |          0 |
| EPSG:2644  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 10          | metre  |     0      |     30       |          1 |   10500000 |          0 |
| EPSG:2645  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 11          | metre  |     0      |     33       |          1 |   11500000 |          0 |
| EPSG:2646  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 12          | metre  |     0      |     36       |          1 |   12500000 |          0 |
| EPSG:2647  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 13          | metre  |     0      |     39       |          1 |   13500000 |          0 |
| EPSG:2648  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 14          | metre  |     0      |     42       |          1 |   14500000 |          0 |
| EPSG:2649  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 15          | metre  |     0      |     45       |          1 |   15500000 |          0 |
| EPSG:2650  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 16          | metre  |     0      |     48       |          1 |   16500000 |          0 |
| EPSG:2651  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 17          | metre  |     0      |     51       |          1 |   17500000 |          0 |
| EPSG:2652  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 18          | metre  |     0      |     54       |          1 |   18500000 |          0 |
| EPSG:2653  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 19          | metre  |     0      |     57       |          1 |   19500000 |          0 |
| EPSG:2654  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 20          | metre  |     0      |     60       |          1 |   20500000 |          0 |
| EPSG:2655  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 21          | metre  |     0      |     63       |          1 |   21500000 |          0 |
| EPSG:2656  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 22          | metre  |     0      |     66       |          1 |   22500000 |          0 |
| EPSG:2657  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 23          | metre  |     0      |     69       |          1 |   23500000 |          0 |
| EPSG:2658  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 24          | metre  |     0      |     72       |          1 |   24500000 |          0 |
| EPSG:2659  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 25          | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:2660  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 26          | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:2661  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 27          | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:2662  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 28          | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:2663  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 29          | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:2664  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 30          | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:2665  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 31          | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:2666  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 32          | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:2667  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 33          | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:2668  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 34          | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:2669  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 35          | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:2670  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 36          | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:2671  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 37          | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:2672  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 38          | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:2673  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 39          | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:2674  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 40          | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:2675  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 41          | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:2676  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 42          | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:2677  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 43          | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:2678  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 44          | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:2679  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 45          | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:2680  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 46          | metre  |     0      |    138       |          1 |   46500000 |          0 |
| EPSG:2681  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 47          | metre  |     0      |    141       |          1 |   47500000 |          0 |
| EPSG:2682  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 48          | metre  |     0      |    144       |          1 |   48500000 |          0 |
| EPSG:2683  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 49          | metre  |     0      |    147       |          1 |   49500000 |          0 |
| EPSG:2684  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 50          | metre  |     0      |    150       |          1 |   50500000 |          0 |
| EPSG:2685  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 51          | metre  |     0      |    153       |          1 |   51500000 |          0 |
| EPSG:2686  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 52          | metre  |     0      |    156       |          1 |   52500000 |          0 |
| EPSG:2687  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 53          | metre  |     0      |    159       |          1 |   53500000 |          0 |
| EPSG:2688  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 54          | metre  |     0      |    162       |          1 |   54500000 |          0 |
| EPSG:2689  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 55          | metre  |     0      |    165       |          1 |   55500000 |          0 |
| EPSG:2690  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 56          | metre  |     0      |    168       |          1 |   56500000 |          0 |
| EPSG:2691  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 57          | metre  |     0      |    171       |          1 |   57500000 |          0 |
| EPSG:2692  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 58          | metre  |     0      |    174       |          1 |   58500000 |          0 |
| EPSG:2693  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 59          | metre  |     0      |    177       |          1 |   59500000 |          0 |
| EPSG:2694  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 60          | metre  |     0      |    180       |          1 |   60500000 |          0 |
| EPSG:2695  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 61          | metre  |     0      |   -177       |          1 |   61500000 |          0 |
| EPSG:2696  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 62          | metre  |     0      |   -174       |          1 |   62500000 |          0 |
| EPSG:2697  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 63          | metre  |     0      |   -171       |          1 |   63500000 |          0 |
| EPSG:2698  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 64          | metre  |     0      |   -168       |          1 |   64500000 |          0 |
| EPSG:2699  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 21E           | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:2700  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 24E           | metre  |     0      |     24       |          1 |     500000 |          0 |
| EPSG:2701  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 27E           | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:2702  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 30E           | metre  |     0      |     30       |          1 |     500000 |          0 |
| EPSG:2703  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 33E           | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:2704  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 36E           | metre  |     0      |     36       |          1 |     500000 |          0 |
| EPSG:2705  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 39E           | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:2706  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 42E           | metre  |     0      |     42       |          1 |     500000 |          0 |
| EPSG:2707  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 45E           | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:2708  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 48E           | metre  |     0      |     48       |          1 |     500000 |          0 |
| EPSG:2709  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 51E           | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:2710  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 54E           | metre  |     0      |     54       |          1 |     500000 |          0 |
| EPSG:2711  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 57E           | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:2712  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 60E           | metre  |     0      |     60       |          1 |     500000 |          0 |
| EPSG:2713  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 63E           | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:2714  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 66E           | metre  |     0      |     66       |          1 |     500000 |          0 |
| EPSG:2715  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 69E           | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:2716  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 72E           | metre  |     0      |     72       |          1 |     500000 |          0 |
| EPSG:2717  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 75E           | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:2718  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 78E           | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:2719  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 81E           | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:2720  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 84E           | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:2721  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 87E           | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:2722  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 90E           | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:2723  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 93E           | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:2724  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 96E           | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:2725  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 99E           | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:2726  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 102E          | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:2727  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 105E          | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:2728  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 108E          | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:2729  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 111E          | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:2730  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 114E          | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:2731  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 117E          | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:2732  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 120E          | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:2733  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 123E          | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:2734  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 126E          | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:2735  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 129E          | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:2738  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 132E          | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:2739  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 135E          | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:2740  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 138E          | metre  |     0      |    138       |          1 |     500000 |          0 |
| EPSG:2741  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 141E          | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:2742  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 144E          | metre  |     0      |    144       |          1 |     500000 |          0 |
| EPSG:2743  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 147E          | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:2744  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 150E          | metre  |     0      |    150       |          1 |     500000 |          0 |
| EPSG:2745  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 153E          | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:2746  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 156E          | metre  |     0      |    156       |          1 |     500000 |          0 |
| EPSG:2747  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 159E          | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:2748  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 162E          | metre  |     0      |    162       |          1 |     500000 |          0 |
| EPSG:2749  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 165E          | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:2750  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 168E          | metre  |     0      |    168       |          1 |     500000 |          0 |
| EPSG:2751  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 171E          | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:2752  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 174E          | metre  |     0      |    174       |          1 |     500000 |          0 |
| EPSG:2753  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 177E          | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:2754  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 180E          | metre  |     0      |    180       |          1 |     500000 |          0 |
| EPSG:2755  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 177W          | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:2756  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 174W          | metre  |     0      |   -174       |          1 |     500000 |          0 |
| EPSG:2757  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 171W          | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:2758  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 168W          | metre  |     0      |   -168       |          1 |     500000 |          0 |
| EPSG:3146  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 6           | metre  |     0      |     18       |          1 |    6500000 |          0 |
| EPSG:3147  | Pulkovo 1942 / 3-degree Gauss-Kruger CM 18E           | metre  |     0      |     18       |          1 |     500000 |          0 |
| EPSG:3150  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 6           | metre  |     0      |     18       |          1 |    6500000 |          0 |
| EPSG:3151  | Pulkovo 1995 / 3-degree Gauss-Kruger CM 18E           | metre  |     0      |     18       |          1 |     500000 |          0 |
| EPSG:3329  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 5       | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:3330  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 6       | metre  |     0      |     18       |          1 |    6500000 |          0 |
| EPSG:3331  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 7       | metre  |     0      |     21       |          1 |    7500000 |          0 |
| EPSG:3332  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 8       | metre  |     0      |     24       |          1 |    8500000 |          0 |
| EPSG:3333  | Pulkovo 1942(58) / Gauss-Kruger zone 3                | metre  |     0      |     15       |          1 |    3500000 |          0 |
| EPSG:3334  | Pulkovo 1942(58) / Gauss-Kruger zone 4                | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:3335  | Pulkovo 1942(58) / Gauss-Kruger zone 5                | metre  |     0      |     27       |          1 |    5500000 |          0 |
| EPSG:3389  | Pulkovo 1942 / 3-degree Gauss-Kruger zone 60          | metre  |     0      |    180       |          1 |   60500000 |          0 |
| EPSG:3390  | Pulkovo 1995 / 3-degree Gauss-Kruger zone 60          | metre  |     0      |    180       |          1 |   60500000 |          0 |
| EPSG:3396  | PD/83 / 3-degree Gauss-Kruger zone 3                  | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:3397  | PD/83 / 3-degree Gauss-Kruger zone 4                  | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:3398  | RD/83 / 3-degree Gauss-Kruger zone 4                  | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:3399  | RD/83 / 3-degree Gauss-Kruger zone 5                  | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:3833  | Pulkovo 1942(58) / Gauss-Kruger zone 2                | metre  |     0      |      9       |          1 |    2500000 |          0 |
| EPSG:3834  | Pulkovo 1942(83) / Gauss-Kruger zone 2                | metre  |     0      |      9       |          1 |    2500000 |          0 |
| EPSG:3835  | Pulkovo 1942(83) / Gauss-Kruger zone 3                | metre  |     0      |     15       |          1 |    3500000 |          0 |
| EPSG:3836  | Pulkovo 1942(83) / Gauss-Kruger zone 4                | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:3837  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 3       | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:3838  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 4       | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:3839  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 9       | metre  |     0      |     27       |          1 |    9500000 |          0 |
| EPSG:3840  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 10      | metre  |     0      |     30       |          1 |   10500000 |          0 |
| EPSG:3841  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 6       | metre  |     0      |     18       |          1 |    6500000 |          0 |
| EPSG:3842  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 7       | metre  |     0      |     21       |          1 |    7500000 |          0 |
| EPSG:3843  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 8       | metre  |     0      |     24       |          1 |    8500000 |          0 |
| EPSG:3986  | Katanga 1955 / Katanga Gauss zone A                   | metre  |    -9      |     30       |          1 |     200000 |     500000 |
| EPSG:3987  | Katanga 1955 / Katanga Gauss zone B                   | metre  |    -9      |     28       |          1 |     200000 |     500000 |
| EPSG:3988  | Katanga 1955 / Katanga Gauss zone C                   | metre  |    -9      |     26       |          1 |     200000 |     500000 |
| EPSG:3989  | Katanga 1955 / Katanga Gauss zone D                   | metre  |    -9      |     24       |          1 |     200000 |     500000 |
| EPSG:4417  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 7       | metre  |     0      |     21       |          1 |    7500000 |          0 |
| EPSG:4434  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 8       | metre  |     0      |     24       |          1 |    8500000 |          0 |
| EPSG:4491  | CGCS2000 / Gauss-Kruger zone 13                       | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:4492  | CGCS2000 / Gauss-Kruger zone 14                       | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:4493  | CGCS2000 / Gauss-Kruger zone 15                       | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:4494  | CGCS2000 / Gauss-Kruger zone 16                       | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:4495  | CGCS2000 / Gauss-Kruger zone 17                       | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:4496  | CGCS2000 / Gauss-Kruger zone 18                       | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:4497  | CGCS2000 / Gauss-Kruger zone 19                       | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:4498  | CGCS2000 / Gauss-Kruger zone 20                       | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:4499  | CGCS2000 / Gauss-Kruger zone 21                       | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:4500  | CGCS2000 / Gauss-Kruger zone 22                       | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:4501  | CGCS2000 / Gauss-Kruger zone 23                       | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:4502  | CGCS2000 / Gauss-Kruger CM 75E                        | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:4503  | CGCS2000 / Gauss-Kruger CM 81E                        | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:4504  | CGCS2000 / Gauss-Kruger CM 87E                        | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:4505  | CGCS2000 / Gauss-Kruger CM 93E                        | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:4506  | CGCS2000 / Gauss-Kruger CM 99E                        | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:4507  | CGCS2000 / Gauss-Kruger CM 105E                       | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:4508  | CGCS2000 / Gauss-Kruger CM 111E                       | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:4509  | CGCS2000 / Gauss-Kruger CM 117E                       | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:4510  | CGCS2000 / Gauss-Kruger CM 123E                       | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:4511  | CGCS2000 / Gauss-Kruger CM 129E                       | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:4512  | CGCS2000 / Gauss-Kruger CM 135E                       | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:4513  | CGCS2000 / 3-degree Gauss-Kruger zone 25              | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:4514  | CGCS2000 / 3-degree Gauss-Kruger zone 26              | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:4515  | CGCS2000 / 3-degree Gauss-Kruger zone 27              | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:4516  | CGCS2000 / 3-degree Gauss-Kruger zone 28              | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:4517  | CGCS2000 / 3-degree Gauss-Kruger zone 29              | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:4518  | CGCS2000 / 3-degree Gauss-Kruger zone 30              | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:4519  | CGCS2000 / 3-degree Gauss-Kruger zone 31              | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:4520  | CGCS2000 / 3-degree Gauss-Kruger zone 32              | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:4521  | CGCS2000 / 3-degree Gauss-Kruger zone 33              | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:4522  | CGCS2000 / 3-degree Gauss-Kruger zone 34              | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:4523  | CGCS2000 / 3-degree Gauss-Kruger zone 35              | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:4524  | CGCS2000 / 3-degree Gauss-Kruger zone 36              | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:4525  | CGCS2000 / 3-degree Gauss-Kruger zone 37              | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:4526  | CGCS2000 / 3-degree Gauss-Kruger zone 38              | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:4527  | CGCS2000 / 3-degree Gauss-Kruger zone 39              | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:4528  | CGCS2000 / 3-degree Gauss-Kruger zone 40              | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:4529  | CGCS2000 / 3-degree Gauss-Kruger zone 41              | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:4530  | CGCS2000 / 3-degree Gauss-Kruger zone 42              | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:4531  | CGCS2000 / 3-degree Gauss-Kruger zone 43              | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:4532  | CGCS2000 / 3-degree Gauss-Kruger zone 44              | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:4533  | CGCS2000 / 3-degree Gauss-Kruger zone 45              | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:4534  | CGCS2000 / 3-degree Gauss-Kruger CM 75E               | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:4535  | CGCS2000 / 3-degree Gauss-Kruger CM 78E               | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:4536  | CGCS2000 / 3-degree Gauss-Kruger CM 81E               | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:4537  | CGCS2000 / 3-degree Gauss-Kruger CM 84E               | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:4538  | CGCS2000 / 3-degree Gauss-Kruger CM 87E               | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:4539  | CGCS2000 / 3-degree Gauss-Kruger CM 90E               | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:4540  | CGCS2000 / 3-degree Gauss-Kruger CM 93E               | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:4541  | CGCS2000 / 3-degree Gauss-Kruger CM 96E               | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:4542  | CGCS2000 / 3-degree Gauss-Kruger CM 99E               | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:4543  | CGCS2000 / 3-degree Gauss-Kruger CM 102E              | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:4544  | CGCS2000 / 3-degree Gauss-Kruger CM 105E              | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:4545  | CGCS2000 / 3-degree Gauss-Kruger CM 108E              | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:4546  | CGCS2000 / 3-degree Gauss-Kruger CM 111E              | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:4547  | CGCS2000 / 3-degree Gauss-Kruger CM 114E              | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:4548  | CGCS2000 / 3-degree Gauss-Kruger CM 117E              | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:4549  | CGCS2000 / 3-degree Gauss-Kruger CM 120E              | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:4550  | CGCS2000 / 3-degree Gauss-Kruger CM 123E              | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:4551  | CGCS2000 / 3-degree Gauss-Kruger CM 126E              | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:4552  | CGCS2000 / 3-degree Gauss-Kruger CM 129E              | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:4553  | CGCS2000 / 3-degree Gauss-Kruger CM 132E              | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:4554  | CGCS2000 / 3-degree Gauss-Kruger CM 135E              | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:4568  | New Beijing / Gauss-Kruger zone 13                    | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:4569  | New Beijing / Gauss-Kruger zone 14                    | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:4570  | New Beijing / Gauss-Kruger zone 15                    | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:4571  | New Beijing / Gauss-Kruger zone 16                    | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:4572  | New Beijing / Gauss-Kruger zone 17                    | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:4573  | New Beijing / Gauss-Kruger zone 18                    | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:4574  | New Beijing / Gauss-Kruger zone 19                    | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:4575  | New Beijing / Gauss-Kruger zone 20                    | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:4576  | New Beijing / Gauss-Kruger zone 21                    | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:4577  | New Beijing / Gauss-Kruger zone 22                    | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:4578  | New Beijing / Gauss-Kruger zone 23                    | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:4579  | New Beijing / Gauss-Kruger CM 75E                     | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:4580  | New Beijing / Gauss-Kruger CM 81E                     | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:4581  | New Beijing / Gauss-Kruger CM 87E                     | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:4582  | New Beijing / Gauss-Kruger CM 93E                     | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:4583  | New Beijing / Gauss-Kruger CM 99E                     | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:4584  | New Beijing / Gauss-Kruger CM 105E                    | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:4585  | New Beijing / Gauss-Kruger CM 111E                    | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:4586  | New Beijing / Gauss-Kruger CM 117E                    | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:4587  | New Beijing / Gauss-Kruger CM 123E                    | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:4588  | New Beijing / Gauss-Kruger CM 129E                    | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:4589  | New Beijing / Gauss-Kruger CM 135E                    | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:4652  | New Beijing / 3-degree Gauss-Kruger zone 25           | metre  |     0      |     75       |          1 |   25500000 |          0 |
| EPSG:4653  | New Beijing / 3-degree Gauss-Kruger zone 26           | metre  |     0      |     78       |          1 |   26500000 |          0 |
| EPSG:4654  | New Beijing / 3-degree Gauss-Kruger zone 27           | metre  |     0      |     81       |          1 |   27500000 |          0 |
| EPSG:4655  | New Beijing / 3-degree Gauss-Kruger zone 28           | metre  |     0      |     84       |          1 |   28500000 |          0 |
| EPSG:4656  | New Beijing / 3-degree Gauss-Kruger zone 29           | metre  |     0      |     87       |          1 |   29500000 |          0 |
| EPSG:4766  | New Beijing / 3-degree Gauss-Kruger zone 30           | metre  |     0      |     90       |          1 |   30500000 |          0 |
| EPSG:4767  | New Beijing / 3-degree Gauss-Kruger zone 31           | metre  |     0      |     93       |          1 |   31500000 |          0 |
| EPSG:4768  | New Beijing / 3-degree Gauss-Kruger zone 32           | metre  |     0      |     96       |          1 |   32500000 |          0 |
| EPSG:4769  | New Beijing / 3-degree Gauss-Kruger zone 33           | metre  |     0      |     99       |          1 |   33500000 |          0 |
| EPSG:4770  | New Beijing / 3-degree Gauss-Kruger zone 34           | metre  |     0      |    102       |          1 |   34500000 |          0 |
| EPSG:4771  | New Beijing / 3-degree Gauss-Kruger zone 35           | metre  |     0      |    105       |          1 |   35500000 |          0 |
| EPSG:4772  | New Beijing / 3-degree Gauss-Kruger zone 36           | metre  |     0      |    108       |          1 |   36500000 |          0 |
| EPSG:4773  | New Beijing / 3-degree Gauss-Kruger zone 37           | metre  |     0      |    111       |          1 |   37500000 |          0 |
| EPSG:4774  | New Beijing / 3-degree Gauss-Kruger zone 38           | metre  |     0      |    114       |          1 |   38500000 |          0 |
| EPSG:4775  | New Beijing / 3-degree Gauss-Kruger zone 39           | metre  |     0      |    117       |          1 |   39500000 |          0 |
| EPSG:4776  | New Beijing / 3-degree Gauss-Kruger zone 40           | metre  |     0      |    120       |          1 |   40500000 |          0 |
| EPSG:4777  | New Beijing / 3-degree Gauss-Kruger zone 41           | metre  |     0      |    123       |          1 |   41500000 |          0 |
| EPSG:4778  | New Beijing / 3-degree Gauss-Kruger zone 42           | metre  |     0      |    126       |          1 |   42500000 |          0 |
| EPSG:4779  | New Beijing / 3-degree Gauss-Kruger zone 43           | metre  |     0      |    129       |          1 |   43500000 |          0 |
| EPSG:4780  | New Beijing / 3-degree Gauss-Kruger zone 44           | metre  |     0      |    132       |          1 |   44500000 |          0 |
| EPSG:4781  | New Beijing / 3-degree Gauss-Kruger zone 45           | metre  |     0      |    135       |          1 |   45500000 |          0 |
| EPSG:4782  | New Beijing / 3-degree Gauss-Kruger CM 75E            | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:4783  | New Beijing / 3-degree Gauss-Kruger CM 78E            | metre  |     0      |     78       |          1 |     500000 |          0 |
| EPSG:4784  | New Beijing / 3-degree Gauss-Kruger CM 81E            | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:4785  | New Beijing / 3-degree Gauss-Kruger CM 84E            | metre  |     0      |     84       |          1 |     500000 |          0 |
| EPSG:4786  | New Beijing / 3-degree Gauss-Kruger CM 87E            | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:4787  | New Beijing / 3-degree Gauss-Kruger CM 90E            | metre  |     0      |     90       |          1 |     500000 |          0 |
| EPSG:4788  | New Beijing / 3-degree Gauss-Kruger CM 93E            | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:4789  | New Beijing / 3-degree Gauss-Kruger CM 96E            | metre  |     0      |     96       |          1 |     500000 |          0 |
| EPSG:4790  | New Beijing / 3-degree Gauss-Kruger CM 99E            | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:4791  | New Beijing / 3-degree Gauss-Kruger CM 102E           | metre  |     0      |    102       |          1 |     500000 |          0 |
| EPSG:4792  | New Beijing / 3-degree Gauss-Kruger CM 105E           | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:4793  | New Beijing / 3-degree Gauss-Kruger CM 108E           | metre  |     0      |    108       |          1 |     500000 |          0 |
| EPSG:4794  | New Beijing / 3-degree Gauss-Kruger CM 111E           | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:4795  | New Beijing / 3-degree Gauss-Kruger CM 114E           | metre  |     0      |    114       |          1 |     500000 |          0 |
| EPSG:4796  | New Beijing / 3-degree Gauss-Kruger CM 117E           | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:4797  | New Beijing / 3-degree Gauss-Kruger CM 120E           | metre  |     0      |    120       |          1 |     500000 |          0 |
| EPSG:4798  | New Beijing / 3-degree Gauss-Kruger CM 123E           | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:4799  | New Beijing / 3-degree Gauss-Kruger CM 126E           | metre  |     0      |    126       |          1 |     500000 |          0 |
| EPSG:4800  | New Beijing / 3-degree Gauss-Kruger CM 129E           | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:4812  | New Beijing / 3-degree Gauss-Kruger CM 132E           | metre  |     0      |    132       |          1 |     500000 |          0 |
| EPSG:4822  | New Beijing / 3-degree Gauss-Kruger CM 135E           | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:5269  | TUREF / 3-degree Gauss-Kruger zone 9                  | metre  |     0      |     27       |          1 |    9500000 |          0 |
| EPSG:5270  | TUREF / 3-degree Gauss-Kruger zone 10                 | metre  |     0      |     30       |          1 |   10500000 |          0 |
| EPSG:5271  | TUREF / 3-degree Gauss-Kruger zone 11                 | metre  |     0      |     33       |          1 |   11500000 |          0 |
| EPSG:5272  | TUREF / 3-degree Gauss-Kruger zone 12                 | metre  |     0      |     36       |          1 |   12500000 |          0 |
| EPSG:5273  | TUREF / 3-degree Gauss-Kruger zone 13                 | metre  |     0      |     39       |          1 |   13500000 |          0 |
| EPSG:5274  | TUREF / 3-degree Gauss-Kruger zone 14                 | metre  |     0      |     42       |          1 |   14500000 |          0 |
| EPSG:5275  | TUREF / 3-degree Gauss-Kruger zone 15                 | metre  |     0      |     45       |          1 |   15500000 |          0 |
| EPSG:5520  | DHDN / 3-degree Gauss-Kruger zone 1                   | metre  |     0      |      3       |          1 |    1500000 |          0 |
| EPSG:5562  | UCS-2000 / Gauss-Kruger zone 4                        | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:5563  | UCS-2000 / Gauss-Kruger zone 5                        | metre  |     0      |     27       |          1 |    5500000 |          0 |
| EPSG:5564  | UCS-2000 / Gauss-Kruger zone 6                        | metre  |     0      |     33       |          1 |    6500000 |          0 |
| EPSG:5565  | UCS-2000 / Gauss-Kruger zone 7                        | metre  |     0      |     39       |          1 |    7500000 |          0 |
| EPSG:5566  | UCS-2000 / Gauss-Kruger CM 21E                        | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:5567  | UCS-2000 / Gauss-Kruger CM 27E                        | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:5568  | UCS-2000 / Gauss-Kruger CM 33E                        | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:5569  | UCS-2000 / Gauss-Kruger CM 39E                        | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:5631  | Pulkovo 1942(58) / Gauss-Kruger zone 2 (E-N)          | metre  |     0      |      9       |          1 |    2500000 |          0 |
| EPSG:5663  | Pulkovo 1942(58) / Gauss-Kruger zone 3 (E-N)          | metre  |     0      |     15       |          1 |    3500000 |          0 |
| EPSG:5664  | Pulkovo 1942(83) / Gauss-Kruger zone 2 (E-N)          | metre  |     0      |      9       |          1 |    2500000 |          0 |
| EPSG:5665  | Pulkovo 1942(83) / Gauss-Kruger zone 3 (E-N)          | metre  |     0      |     15       |          1 |    3500000 |          0 |
| EPSG:5666  | PD/83 / 3-degree Gauss-Kruger zone 3 (E-N)            | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:5667  | PD/83 / 3-degree Gauss-Kruger zone 4 (E-N)            | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5668  | RD/83 / 3-degree Gauss-Kruger zone 4 (E-N)            | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5669  | RD/83 / 3-degree Gauss-Kruger zone 5 (E-N)            | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:5670  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 3 (E-N) | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:5671  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 4 (E-N) | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5672  | Pulkovo 1942(58) / 3-degree Gauss-Kruger zone 5 (E-N) | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:5673  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 3 (E-N) | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:5674  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 4 (E-N) | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5675  | Pulkovo 1942(83) / 3-degree Gauss-Kruger zone 5 (E-N) | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:5676  | DHDN / 3-degree Gauss-Kruger zone 2 (E-N)             | metre  |     0      |      6       |          1 |    2500000 |          0 |
| EPSG:5677  | DHDN / 3-degree Gauss-Kruger zone 3 (E-N)             | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:5678  | DHDN / 3-degree Gauss-Kruger zone 4 (E-N)             | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5679  | DHDN / 3-degree Gauss-Kruger zone 5 (E-N)             | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:5680  | DHDN / 3-degree Gauss-Kruger zone 1 (E-N)             | metre  |     0      |      3       |          1 |    1500000 |          0 |
| EPSG:5682  | DB_REF / 3-degree Gauss-Kruger zone 2 (E-N)           | metre  |     0      |      6       |          1 |    2500000 |          0 |
| EPSG:5683  | DB_REF / 3-degree Gauss-Kruger zone 3 (E-N)           | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:5684  | DB_REF / 3-degree Gauss-Kruger zone 4 (E-N)           | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:5685  | DB_REF / 3-degree Gauss-Kruger zone 5 (E-N)           | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:20004 | Pulkovo 1995 / Gauss-Kruger zone 4                    | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:20005 | Pulkovo 1995 / Gauss-Kruger zone 5                    | metre  |     0      |     27       |          1 |    5500000 |          0 |
| EPSG:20006 | Pulkovo 1995 / Gauss-Kruger zone 6                    | metre  |     0      |     33       |          1 |    6500000 |          0 |
| EPSG:20007 | Pulkovo 1995 / Gauss-Kruger zone 7                    | metre  |     0      |     39       |          1 |    7500000 |          0 |
| EPSG:20008 | Pulkovo 1995 / Gauss-Kruger zone 8                    | metre  |     0      |     45       |          1 |    8500000 |          0 |
| EPSG:20009 | Pulkovo 1995 / Gauss-Kruger zone 9                    | metre  |     0      |     51       |          1 |    9500000 |          0 |
| EPSG:20010 | Pulkovo 1995 / Gauss-Kruger zone 10                   | metre  |     0      |     57       |          1 |   10500000 |          0 |
| EPSG:20011 | Pulkovo 1995 / Gauss-Kruger zone 11                   | metre  |     0      |     63       |          1 |   11500000 |          0 |
| EPSG:20012 | Pulkovo 1995 / Gauss-Kruger zone 12                   | metre  |     0      |     69       |          1 |   12500000 |          0 |
| EPSG:20013 | Pulkovo 1995 / Gauss-Kruger zone 13                   | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:20014 | Pulkovo 1995 / Gauss-Kruger zone 14                   | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:20015 | Pulkovo 1995 / Gauss-Kruger zone 15                   | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:20016 | Pulkovo 1995 / Gauss-Kruger zone 16                   | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:20017 | Pulkovo 1995 / Gauss-Kruger zone 17                   | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:20018 | Pulkovo 1995 / Gauss-Kruger zone 18                   | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:20019 | Pulkovo 1995 / Gauss-Kruger zone 19                   | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:20020 | Pulkovo 1995 / Gauss-Kruger zone 20                   | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:20021 | Pulkovo 1995 / Gauss-Kruger zone 21                   | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:20022 | Pulkovo 1995 / Gauss-Kruger zone 22                   | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:20023 | Pulkovo 1995 / Gauss-Kruger zone 23                   | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:20024 | Pulkovo 1995 / Gauss-Kruger zone 24                   | metre  |     0      |    141       |          1 |   24500000 |          0 |
| EPSG:20025 | Pulkovo 1995 / Gauss-Kruger zone 25                   | metre  |     0      |    147       |          1 |   25500000 |          0 |
| EPSG:20026 | Pulkovo 1995 / Gauss-Kruger zone 26                   | metre  |     0      |    153       |          1 |   26500000 |          0 |
| EPSG:20027 | Pulkovo 1995 / Gauss-Kruger zone 27                   | metre  |     0      |    159       |          1 |   27500000 |          0 |
| EPSG:20028 | Pulkovo 1995 / Gauss-Kruger zone 28                   | metre  |     0      |    165       |          1 |   28500000 |          0 |
| EPSG:20029 | Pulkovo 1995 / Gauss-Kruger zone 29                   | metre  |     0      |    171       |          1 |   29500000 |          0 |
| EPSG:20030 | Pulkovo 1995 / Gauss-Kruger zone 30                   | metre  |     0      |    177       |          1 |   30500000 |          0 |
| EPSG:20031 | Pulkovo 1995 / Gauss-Kruger zone 31                   | metre  |     0      |   -177       |          1 |   31500000 |          0 |
| EPSG:20032 | Pulkovo 1995 / Gauss-Kruger zone 32                   | metre  |     0      |   -171       |          1 |   32500000 |          0 |
| EPSG:20064 | Pulkovo 1995 / Gauss-Kruger CM 21E                    | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:20065 | Pulkovo 1995 / Gauss-Kruger CM 27E                    | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:20066 | Pulkovo 1995 / Gauss-Kruger CM 33E                    | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:20067 | Pulkovo 1995 / Gauss-Kruger CM 39E                    | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:20068 | Pulkovo 1995 / Gauss-Kruger CM 45E                    | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:20069 | Pulkovo 1995 / Gauss-Kruger CM 51E                    | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:20070 | Pulkovo 1995 / Gauss-Kruger CM 57E                    | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:20071 | Pulkovo 1995 / Gauss-Kruger CM 63E                    | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:20072 | Pulkovo 1995 / Gauss-Kruger CM 69E                    | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:20073 | Pulkovo 1995 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:20074 | Pulkovo 1995 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:20075 | Pulkovo 1995 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:20076 | Pulkovo 1995 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:20077 | Pulkovo 1995 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:20078 | Pulkovo 1995 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:20079 | Pulkovo 1995 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:20080 | Pulkovo 1995 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:20081 | Pulkovo 1995 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:20082 | Pulkovo 1995 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:20083 | Pulkovo 1995 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:20084 | Pulkovo 1995 / Gauss-Kruger CM 141E                   | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:20085 | Pulkovo 1995 / Gauss-Kruger CM 147E                   | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:20086 | Pulkovo 1995 / Gauss-Kruger CM 153E                   | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:20087 | Pulkovo 1995 / Gauss-Kruger CM 159E                   | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:20088 | Pulkovo 1995 / Gauss-Kruger CM 165E                   | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:20089 | Pulkovo 1995 / Gauss-Kruger CM 171E                   | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:20090 | Pulkovo 1995 / Gauss-Kruger CM 177E                   | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:20091 | Pulkovo 1995 / Gauss-Kruger CM 177W                   | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:20092 | Pulkovo 1995 / Gauss-Kruger CM 171W                   | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:21413 | Beijing 1954 / Gauss-Kruger zone 13                   | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:21414 | Beijing 1954 / Gauss-Kruger zone 14                   | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:21415 | Beijing 1954 / Gauss-Kruger zone 15                   | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:21416 | Beijing 1954 / Gauss-Kruger zone 16                   | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:21417 | Beijing 1954 / Gauss-Kruger zone 17                   | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:21418 | Beijing 1954 / Gauss-Kruger zone 18                   | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:21419 | Beijing 1954 / Gauss-Kruger zone 19                   | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:21420 | Beijing 1954 / Gauss-Kruger zone 20                   | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:21421 | Beijing 1954 / Gauss-Kruger zone 21                   | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:21422 | Beijing 1954 / Gauss-Kruger zone 22                   | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:21423 | Beijing 1954 / Gauss-Kruger zone 23                   | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:21453 | Beijing 1954 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:21454 | Beijing 1954 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:21455 | Beijing 1954 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:21456 | Beijing 1954 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:21457 | Beijing 1954 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:21458 | Beijing 1954 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:21459 | Beijing 1954 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:21460 | Beijing 1954 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:21461 | Beijing 1954 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:21462 | Beijing 1954 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:21463 | Beijing 1954 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:21473 | Beijing 1954 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:21474 | Beijing 1954 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:21475 | Beijing 1954 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:21476 | Beijing 1954 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:21477 | Beijing 1954 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:21478 | Beijing 1954 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:21479 | Beijing 1954 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:21480 | Beijing 1954 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:21481 | Beijing 1954 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:21482 | Beijing 1954 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:21483 | Beijing 1954 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:28402 | Pulkovo 1942(58) / Gauss-Kruger zone 2                | metre  |     0      |      9       |          1 |    2500000 |          0 |
| EPSG:28403 | Pulkovo 1942(58) / Gauss-Kruger zone 3                | metre  |     0      |     15       |          1 |    3500000 |          0 |
| EPSG:28404 | Pulkovo 1942 / Gauss-Kruger zone 4                    | metre  |     0      |     21       |          1 |    4500000 |          0 |
| EPSG:28405 | Pulkovo 1942 / Gauss-Kruger zone 5                    | metre  |     0      |     27       |          1 |    5500000 |          0 |
| EPSG:28406 | Pulkovo 1942 / Gauss-Kruger zone 6                    | metre  |     0      |     33       |          1 |    6500000 |          0 |
| EPSG:28407 | Pulkovo 1942 / Gauss-Kruger zone 7                    | metre  |     0      |     39       |          1 |    7500000 |          0 |
| EPSG:28408 | Pulkovo 1942 / Gauss-Kruger zone 8                    | metre  |     0      |     45       |          1 |    8500000 |          0 |
| EPSG:28409 | Pulkovo 1942 / Gauss-Kruger zone 9                    | metre  |     0      |     51       |          1 |    9500000 |          0 |
| EPSG:28410 | Pulkovo 1942 / Gauss-Kruger zone 10                   | metre  |     0      |     57       |          1 |   10500000 |          0 |
| EPSG:28411 | Pulkovo 1942 / Gauss-Kruger zone 11                   | metre  |     0      |     63       |          1 |   11500000 |          0 |
| EPSG:28412 | Pulkovo 1942 / Gauss-Kruger zone 12                   | metre  |     0      |     69       |          1 |   12500000 |          0 |
| EPSG:28413 | Pulkovo 1942 / Gauss-Kruger zone 13                   | metre  |     0      |     75       |          1 |   13500000 |          0 |
| EPSG:28414 | Pulkovo 1942 / Gauss-Kruger zone 14                   | metre  |     0      |     81       |          1 |   14500000 |          0 |
| EPSG:28415 | Pulkovo 1942 / Gauss-Kruger zone 15                   | metre  |     0      |     87       |          1 |   15500000 |          0 |
| EPSG:28416 | Pulkovo 1942 / Gauss-Kruger zone 16                   | metre  |     0      |     93       |          1 |   16500000 |          0 |
| EPSG:28417 | Pulkovo 1942 / Gauss-Kruger zone 17                   | metre  |     0      |     99       |          1 |   17500000 |          0 |
| EPSG:28418 | Pulkovo 1942 / Gauss-Kruger zone 18                   | metre  |     0      |    105       |          1 |   18500000 |          0 |
| EPSG:28419 | Pulkovo 1942 / Gauss-Kruger zone 19                   | metre  |     0      |    111       |          1 |   19500000 |          0 |
| EPSG:28420 | Pulkovo 1942 / Gauss-Kruger zone 20                   | metre  |     0      |    117       |          1 |   20500000 |          0 |
| EPSG:28421 | Pulkovo 1942 / Gauss-Kruger zone 21                   | metre  |     0      |    123       |          1 |   21500000 |          0 |
| EPSG:28422 | Pulkovo 1942 / Gauss-Kruger zone 22                   | metre  |     0      |    129       |          1 |   22500000 |          0 |
| EPSG:28423 | Pulkovo 1942 / Gauss-Kruger zone 23                   | metre  |     0      |    135       |          1 |   23500000 |          0 |
| EPSG:28424 | Pulkovo 1942 / Gauss-Kruger zone 24                   | metre  |     0      |    141       |          1 |   24500000 |          0 |
| EPSG:28425 | Pulkovo 1942 / Gauss-Kruger zone 25                   | metre  |     0      |    147       |          1 |   25500000 |          0 |
| EPSG:28426 | Pulkovo 1942 / Gauss-Kruger zone 26                   | metre  |     0      |    153       |          1 |   26500000 |          0 |
| EPSG:28427 | Pulkovo 1942 / Gauss-Kruger zone 27                   | metre  |     0      |    159       |          1 |   27500000 |          0 |
| EPSG:28428 | Pulkovo 1942 / Gauss-Kruger zone 28                   | metre  |     0      |    165       |          1 |   28500000 |          0 |
| EPSG:28429 | Pulkovo 1942 / Gauss-Kruger zone 29                   | metre  |     0      |    171       |          1 |   29500000 |          0 |
| EPSG:28430 | Pulkovo 1942 / Gauss-Kruger zone 30                   | metre  |     0      |    177       |          1 |   30500000 |          0 |
| EPSG:28431 | Pulkovo 1942 / Gauss-Kruger zone 31                   | metre  |     0      |   -177       |          1 |   31500000 |          0 |
| EPSG:28432 | Pulkovo 1942 / Gauss-Kruger zone 32                   | metre  |     0      |   -171       |          1 |   32500000 |          0 |
| EPSG:28462 | Pulkovo 1942 / Gauss-Kruger CM 9E                     | metre  |     0      |      9       |          1 |     500000 |          0 |
| EPSG:28463 | Pulkovo 1942 / Gauss-Kruger CM 15E                    | metre  |     0      |     15       |          1 |     500000 |          0 |
| EPSG:28464 | Pulkovo 1942 / Gauss-Kruger CM 21E                    | metre  |     0      |     21       |          1 |     500000 |          0 |
| EPSG:28465 | Pulkovo 1942 / Gauss-Kruger CM 27E                    | metre  |     0      |     27       |          1 |     500000 |          0 |
| EPSG:28466 | Pulkovo 1942 / Gauss-Kruger CM 33E                    | metre  |     0      |     33       |          1 |     500000 |          0 |
| EPSG:28467 | Pulkovo 1942 / Gauss-Kruger CM 39E                    | metre  |     0      |     39       |          1 |     500000 |          0 |
| EPSG:28468 | Pulkovo 1942 / Gauss-Kruger CM 45E                    | metre  |     0      |     45       |          1 |     500000 |          0 |
| EPSG:28469 | Pulkovo 1942 / Gauss-Kruger CM 51E                    | metre  |     0      |     51       |          1 |     500000 |          0 |
| EPSG:28470 | Pulkovo 1942 / Gauss-Kruger CM 57E                    | metre  |     0      |     57       |          1 |     500000 |          0 |
| EPSG:28471 | Pulkovo 1942 / Gauss-Kruger CM 63E                    | metre  |     0      |     63       |          1 |     500000 |          0 |
| EPSG:28472 | Pulkovo 1942 / Gauss-Kruger CM 69E                    | metre  |     0      |     69       |          1 |     500000 |          0 |
| EPSG:28473 | Pulkovo 1942 / Gauss-Kruger CM 75E                    | metre  |     0      |     75       |          1 |     500000 |          0 |
| EPSG:28474 | Pulkovo 1942 / Gauss-Kruger CM 81E                    | metre  |     0      |     81       |          1 |     500000 |          0 |
| EPSG:28475 | Pulkovo 1942 / Gauss-Kruger CM 87E                    | metre  |     0      |     87       |          1 |     500000 |          0 |
| EPSG:28476 | Pulkovo 1942 / Gauss-Kruger CM 93E                    | metre  |     0      |     93       |          1 |     500000 |          0 |
| EPSG:28477 | Pulkovo 1942 / Gauss-Kruger CM 99E                    | metre  |     0      |     99       |          1 |     500000 |          0 |
| EPSG:28478 | Pulkovo 1942 / Gauss-Kruger CM 105E                   | metre  |     0      |    105       |          1 |     500000 |          0 |
| EPSG:28479 | Pulkovo 1942 / Gauss-Kruger CM 111E                   | metre  |     0      |    111       |          1 |     500000 |          0 |
| EPSG:28480 | Pulkovo 1942 / Gauss-Kruger CM 117E                   | metre  |     0      |    117       |          1 |     500000 |          0 |
| EPSG:28481 | Pulkovo 1942 / Gauss-Kruger CM 123E                   | metre  |     0      |    123       |          1 |     500000 |          0 |
| EPSG:28482 | Pulkovo 1942 / Gauss-Kruger CM 129E                   | metre  |     0      |    129       |          1 |     500000 |          0 |
| EPSG:28483 | Pulkovo 1942 / Gauss-Kruger CM 135E                   | metre  |     0      |    135       |          1 |     500000 |          0 |
| EPSG:28484 | Pulkovo 1942 / Gauss-Kruger CM 141E                   | metre  |     0      |    141       |          1 |     500000 |          0 |
| EPSG:28485 | Pulkovo 1942 / Gauss-Kruger CM 147E                   | metre  |     0      |    147       |          1 |     500000 |          0 |
| EPSG:28486 | Pulkovo 1942 / Gauss-Kruger CM 153E                   | metre  |     0      |    153       |          1 |     500000 |          0 |
| EPSG:28487 | Pulkovo 1942 / Gauss-Kruger CM 159E                   | metre  |     0      |    159       |          1 |     500000 |          0 |
| EPSG:28488 | Pulkovo 1942 / Gauss-Kruger CM 165E                   | metre  |     0      |    165       |          1 |     500000 |          0 |
| EPSG:28489 | Pulkovo 1942 / Gauss-Kruger CM 171E                   | metre  |     0      |    171       |          1 |     500000 |          0 |
| EPSG:28490 | Pulkovo 1942 / Gauss-Kruger CM 177E                   | metre  |     0      |    177       |          1 |     500000 |          0 |
| EPSG:28491 | Pulkovo 1942 / Gauss-Kruger CM 177W                   | metre  |     0      |   -177       |          1 |     500000 |          0 |
| EPSG:28492 | Pulkovo 1942 / Gauss-Kruger CM 171W                   | metre  |     0      |   -171       |          1 |     500000 |          0 |
| EPSG:31461 | DHDN / 3-degree Gauss zone 1                          | metre  |     0      |      3       |          1 |    1500000 |          0 |
| EPSG:31462 | DHDN / 3-degree Gauss-Kruger zone 2                   | metre  |     0      |      6       |          1 |    2500000 |          0 |
| EPSG:31463 | DHDN / 3-degree Gauss-Kruger zone 3                   | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:31464 | DHDN / 3-degree Gauss-Kruger zone 4                   | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:31465 | DHDN / 3-degree Gauss-Kruger zone 5                   | metre  |     0      |     15       |          1 |    5500000 |          0 |
| EPSG:31466 | DHDN / 3-degree Gauss-Kruger zone 2                   | metre  |     0      |      6       |          1 |    2500000 |          0 |
| EPSG:31467 | DHDN / 3-degree Gauss-Kruger zone 3                   | metre  |     0      |      9       |          1 |    3500000 |          0 |
| EPSG:31468 | DHDN / 3-degree Gauss-Kruger zone 4                   | metre  |     0      |     12       |          1 |    4500000 |          0 |
| EPSG:31469 | DHDN / 3-degree Gauss-Kruger zone 5                   | metre  |     0      |     15       |          1 |    5500000 |          0 |

#### UTM

| EPSG ID    | CRS name                                   | Unit   |   Latitude of origin（°） |   Central meridian（°） |   Scale factor |   False easting（m） |   False northing（m） |
|:-----------|:---------------------------------------------|:-------|:-----------|:-------------|:-----------|:-----------|:-----------|
| EPSG:2027  | NAD27(76) / UTM zone 15N                     | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:2028  | NAD27(76) / UTM zone 16N                     | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:2029  | NAD27(76) / UTM zone 17N                     | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:2030  | NAD27(76) / UTM zone 18N                     | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:2031  | NAD27(CGQ77) / UTM zone 17N                  | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:2032  | NAD27(CGQ77) / UTM zone 18N                  | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:2033  | NAD27(CGQ77) / UTM zone 19N                  | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:2034  | NAD27(CGQ77) / UTM zone 20N                  | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2035  | NAD27(CGQ77) / UTM zone 21N                  | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:2037  | NAD83(CSRS) / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:2038  | NAD83(CSRS) / UTM zone 20N                   | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2040  | Locodjo 1965 / UTM zone 30N                  | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:2041  | Abidjan 1987 / UTM zone 30N                  | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:2042  | Locodjo 1965 / UTM zone 29N                  | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:2043  | Abidjan 1987 / UTM zone 29N                  | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:2058  | ED50(ED77) / UTM zone 38N                    | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:2059  | ED50(ED77) / UTM zone 39N                    | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:2060  | ED50(ED77) / UTM zone 40N                    | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:2061  | ED50(ED77) / UTM zone 41N                    | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:2063  | Dabola 1981 / UTM zone 28N                   | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2064  | Dabola 1981 / UTM zone 29N                   | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:2067  | Naparima 1955 / UTM zone 20N                 | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2077  | ELD79 / UTM zone 32N                         | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:2078  | ELD79 / UTM zone 33N                         | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:2079  | ELD79 / UTM zone 34N                         | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:2080  | ELD79 / UTM zone 35N                         | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:2084  | Hito XVIII 1963 / UTM zone 19S               | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:2089  | Yemen NGN96 / UTM zone 38N                   | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:2090  | Yemen NGN96 / UTM zone 39N                   | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:2095  | Bissau / UTM zone 28N                        | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2133  | NZGD2000 / UTM zone 58S                      | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2134  | NZGD2000 / UTM zone 59S                      | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:2135  | NZGD2000 / UTM zone 60S                      | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |
| EPSG:2148  | NAD83(CSRS) / UTM zone 21N                   | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:2149  | NAD83(CSRS) / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:2150  | NAD83(CSRS) / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:2151  | NAD83(CSRS) / UTM zone 13N                   | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:2152  | NAD83(CSRS) / UTM zone 12N                   | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:2153  | NAD83(CSRS) / UTM zone 11N                   | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:2156  | NAD83(HARN) / UTM zone 2S                    | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:2158  | IRENET95 / UTM zone 29N                      | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:2161  | Sierra Leone 1968 / UTM zone 28N             | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2162  | Sierra Leone 1968 / UTM zone 29N             | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:2188  | Azores Occidental 1939 / UTM zone 25N        | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:2189  | Azores Central 1948 / UTM zone 26N           | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:2190  | Azores Oriental 1940 / UTM zone 26N          | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:2191  | Madeira 1936 / UTM zone 28N                  | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2195  | NAD83(HARN) / UTM zone 2S                    | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:2201  | REGVEN / UTM zone 18N                        | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:2202  | REGVEN / UTM zone 19N                        | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:2203  | REGVEN / UTM zone 20N                        | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2215  | Manoca 1962 / UTM zone 32N                   | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:2216  | Qornoq 1927 / UTM zone 22N                   | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:2217  | Qornoq 1927 / UTM zone 23N                   | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:2219  | ATS77 / UTM zone 19N                         | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:2220  | ATS77 / UTM zone 20N                         | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2312  | Garoua / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:2313  | Kousseri / UTM zone 33N                      | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:2315  | Campo Inchauspe / UTM zone 19S               | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:2316  | Campo Inchauspe / UTM zone 20S               | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:2550  | Segara / UTM zone 50S                        | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:2736  | Tete / UTM zone 36S                          | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:2737  | Tete / UTM zone 37S                          | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:2933  | Segara / UTM zone 50S                        | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:2942  | Porto Santo / UTM zone 28N                   | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2943  | Selvagem Grande / UTM zone 28N               | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:2955  | NAD83(CSRS) / UTM zone 11N                   | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:2956  | NAD83(CSRS) / UTM zone 12N                   | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:2957  | NAD83(CSRS) / UTM zone 13N                   | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:2958  | NAD83(CSRS) / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:2959  | NAD83(CSRS) / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:2960  | NAD83(CSRS) / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:2961  | NAD83(CSRS) / UTM zone 20N                   | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2962  | NAD83(CSRS) / UTM zone 21N                   | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:2969  | Fort Marigot / UTM zone 20N                  | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2970  | Guadeloupe 1948 / UTM zone 20N               | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2971  | CSG67 / UTM zone 22N                         | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:2972  | RGFG95 / UTM zone 22N                        | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:2973  | Martinique 1938 / UTM zone 20N               | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2975  | RGR92 / UTM zone 40S                         | metre  |          0 |           57 |     0.9996 |     500000 |   10000000 |
| EPSG:2976  | Tahiti 52 / UTM zone 6S                      | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:2977  | Tahaa 54 / UTM zone 5S                       | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:2978  | IGN72 Nuku Hiva / UTM zone 7S                | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:2979  | IGN 1962 Kerguelen / UTM zone 42S            | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:2980  | Combani 1950 / UTM zone 38S                  | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:2981  | IGN56 Lifou / UTM zone 58S                   | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2982  | IGN72 Grande Terre / UTM zone 58S            | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2983  | ST87 Ouvea / UTM zone 58S                    | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2987  | Saint Pierre et Miquelon 1950 / UTM zone 21N | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:2988  | MOP78 / UTM zone 1S                          | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:2989  | RRAF 1991 / UTM zone 20N                     | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:2995  | IGN53 Mare / UTM zone 58S                    | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2996  | ST84 Ile des Pins / UTM zone 58S             | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2997  | ST71 Belep / UTM zone 58S                    | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2998  | NEA74 Noumea / UTM zone 58S                  | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:2999  | Grand Comoros / UTM zone 38S                 | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:3036  | Moznet / UTM zone 36S                        | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:3037  | Moznet / UTM zone 37S                        | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:3040  | ETRS89 / UTM zone 28N (N-E)                  | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3041  | ETRS89 / UTM zone 29N (N-E)                  | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3042  | ETRS89 / UTM zone 30N (N-E)                  | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:3043  | ETRS89 / UTM zone 31N (N-E)                  | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:3044  | ETRS89 / UTM zone 32N (N-E)                  | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:3045  | ETRS89 / UTM zone 33N (N-E)                  | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:3046  | ETRS89 / UTM zone 34N (N-E)                  | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:3047  | ETRS89 / UTM zone 35N (N-E)                  | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:3048  | ETRS89 / UTM zone 36N (N-E)                  | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:3049  | ETRS89 / UTM zone 37N (N-E)                  | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:3054  | Hjorsey 1955 / UTM zone 26N                  | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:3055  | Hjorsey 1955 / UTM zone 27N                  | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:3056  | Hjorsey 1955 / UTM zone 28N                  | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3060  | IGN72 Grande Terre / UTM zone 58S            | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:3061  | Porto Santo 1995 / UTM zone 28N              | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3062  | Azores Oriental 1995 / UTM zone 26N          | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:3063  | Azores Central 1995 / UTM zone 26N           | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:3064  | IGM95 / UTM zone 32N                         | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:3065  | IGM95 / UTM zone 33N                         | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:3092  | Tokyo / UTM zone 51N                         | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:3093  | Tokyo / UTM zone 52N                         | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:3094  | Tokyo / UTM zone 53N                         | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:3095  | Tokyo / UTM zone 54N                         | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:3096  | Tokyo / UTM zone 55N                         | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:3097  | JGD2000 / UTM zone 51N                       | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:3098  | JGD2000 / UTM zone 52N                       | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:3099  | JGD2000 / UTM zone 53N                       | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:3100  | JGD2000 / UTM zone 54N                       | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:3101  | JGD2000 / UTM zone 55N                       | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:3103  | Mauritania 1999 / UTM zone 28N               | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3104  | Mauritania 1999 / UTM zone 29N               | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3105  | Mauritania 1999 / UTM zone 30N               | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:3141  | Fiji 1956 / UTM zone 60S                     | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |
| EPSG:3142  | Fiji 1956 / UTM zone 1S                      | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:3148  | Indian 1960 / UTM zone 48N                   | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:3149  | Indian 1960 / UTM zone 49N                   | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:3154  | NAD83(CSRS) / UTM zone 7N                    | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:3155  | NAD83(CSRS) / UTM zone 8N                    | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:3156  | NAD83(CSRS) / UTM zone 9N                    | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:3157  | NAD83(CSRS) / UTM zone 10N                   | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:3158  | NAD83(CSRS) / UTM zone 14N                   | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:3159  | NAD83(CSRS) / UTM zone 15N                   | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:3160  | NAD83(CSRS) / UTM zone 16N                   | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:3164  | ST87 Ouvea / UTM zone 58S                    | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:3169  | RGNC91-93 / UTM zone 57S                     | metre  |          0 |          159 |     0.9996 |     500000 |   10000000 |
| EPSG:3170  | RGNC91-93 / UTM zone 58S                     | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:3171  | RGNC91-93 / UTM zone 59S                     | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:3172  | IGN53 Mare / UTM zone 59S                    | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:3178  | GR96 / UTM zone 18N                          | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:3179  | GR96 / UTM zone 19N                          | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:3180  | GR96 / UTM zone 20N                          | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:3181  | GR96 / UTM zone 21N                          | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:3182  | GR96 / UTM zone 22N                          | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:3183  | GR96 / UTM zone 23N                          | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:3184  | GR96 / UTM zone 24N                          | metre  |          0 |          -39 |     0.9996 |     500000 |          0 |
| EPSG:3185  | GR96 / UTM zone 25N                          | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:3186  | GR96 / UTM zone 26N                          | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:3187  | GR96 / UTM zone 27N                          | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:3188  | GR96 / UTM zone 28N                          | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3189  | GR96 / UTM zone 29N                          | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3199  | LGD2006 / UTM zone 32N                       | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:3201  | LGD2006 / UTM zone 33N                       | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:3202  | LGD2006 / UTM zone 34N                       | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:3203  | LGD2006 / UTM zone 35N                       | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:3296  | RGPF / UTM zone 5S                           | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:3297  | RGPF / UTM zone 6S                           | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:3298  | RGPF / UTM zone 7S                           | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:3299  | RGPF / UTM zone 8S                           | metre  |          0 |         -135 |     0.9996 |     500000 |   10000000 |
| EPSG:3302  | IGN63 Hiva Oa / UTM zone 7S                  | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:3303  | Fatu Iva 72 / UTM zone 7S                    | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:3304  | Tahiti 79 / UTM zone 6S                      | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:3305  | Moorea 87 / UTM zone 6S                      | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:3306  | Maupiti 83 / UTM zone 5S                     | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:3307  | Nakhl-e Ghanem / UTM zone 39N                | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:3312  | CSG67 / UTM zone 21N                         | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:3313  | RGFG95 / UTM zone 21N                        | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:3336  | IGN 1962 Kerguelen / UTM zone 42S            | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:3342  | IGCB 1955 / UTM zone 33S                     | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:3343  | Mauritania 1999 / UTM zone 28N               | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3344  | Mauritania 1999 / UTM zone 29N               | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3345  | Mauritania 1999 / UTM zone 30N               | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:3353  | Mhast (onshore) / UTM zone 32S               | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:3354  | Mhast (offshore) / UTM zone 32S              | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:3367  | IGN Astro 1960 / UTM zone 28N                | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3368  | IGN Astro 1960 / UTM zone 29N                | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3369  | IGN Astro 1960 / UTM zone 30N                | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:3370  | NAD27 / UTM zone 59N                         | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:3371  | NAD27 / UTM zone 60N                         | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:3372  | NAD83 / UTM zone 59N                         | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:3373  | NAD83 / UTM zone 60N                         | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:3374  | FD54 / UTM zone 29N                          | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3391  | Karbala 1979 / UTM zone 37N                  | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:3392  | Karbala 1979 / UTM zone 38N                  | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:3393  | Karbala 1979 / UTM zone 39N                  | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:3405  | VN-2000 / UTM zone 48N                       | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:3406  | VN-2000 / UTM zone 49N                       | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:3439  | PSD93 / UTM zone 39N                         | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:3440  | PSD93 / UTM zone 40N                         | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:3449  | JAD2001 / UTM zone 17N                       | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:3450  | JAD2001 / UTM zone 18N                       | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:3461  | Dabola 1981 / UTM zone 28N                   | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:3462  | Dabola 1981 / UTM zone 29N                   | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:3706  | NAD83(NSRS2007) / UTM zone 59N               | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:3707  | NAD83(NSRS2007) / UTM zone 60N               | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:3708  | NAD83(NSRS2007) / UTM zone 1N                | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:3709  | NAD83(NSRS2007) / UTM zone 2N                | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:3710  | NAD83(NSRS2007) / UTM zone 3N                | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:3711  | NAD83(NSRS2007) / UTM zone 4N                | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:3712  | NAD83(NSRS2007) / UTM zone 5N                | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:3713  | NAD83(NSRS2007) / UTM zone 6N                | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:3714  | NAD83(NSRS2007) / UTM zone 7N                | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:3715  | NAD83(NSRS2007) / UTM zone 8N                | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:3716  | NAD83(NSRS2007) / UTM zone 9N                | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:3717  | NAD83(NSRS2007) / UTM zone 10N               | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:3718  | NAD83(NSRS2007) / UTM zone 11N               | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:3719  | NAD83(NSRS2007) / UTM zone 12N               | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:3720  | NAD83(NSRS2007) / UTM zone 13N               | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:3721  | NAD83(NSRS2007) / UTM zone 14N               | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:3722  | NAD83(NSRS2007) / UTM zone 15N               | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:3723  | NAD83(NSRS2007) / UTM zone 16N               | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:3724  | NAD83(NSRS2007) / UTM zone 17N               | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:3725  | NAD83(NSRS2007) / UTM zone 18N               | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:3726  | NAD83(NSRS2007) / UTM zone 19N               | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:3740  | NAD83(HARN) / UTM zone 10N                   | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:3741  | NAD83(HARN) / UTM zone 11N                   | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:3742  | NAD83(HARN) / UTM zone 12N                   | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:3743  | NAD83(HARN) / UTM zone 13N                   | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:3744  | NAD83(HARN) / UTM zone 14N                   | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:3745  | NAD83(HARN) / UTM zone 15N                   | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:3746  | NAD83(HARN) / UTM zone 16N                   | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:3747  | NAD83(HARN) / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:3748  | NAD83(HARN) / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:3749  | NAD83(HARN) / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:3750  | NAD83(HARN) / UTM zone 4N                    | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:3751  | NAD83(HARN) / UTM zone 5N                    | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:3761  | NAD83(CSRS) / UTM zone 22N                   | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:3767  | HTRS96 / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:3768  | HTRS96 / UTM zone 34N                        | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:3769  | Bermuda 1957 / UTM zone 20N                  | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:3784  | Pitcairn 1967 / UTM zone 9S                  | metre  |          0 |         -129 |     0.9996 |     500000 |   10000000 |
| EPSG:3829  | Hu Tzu Shan 1950 / UTM zone 51N              | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:3890  | IGRS / UTM zone 37N                          | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:3891  | IGRS / UTM zone 38N                          | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:3892  | IGRS / UTM zone 39N                          | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:3920  | Puerto Rico / UTM zone 20N                   | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:4061  | RGRDC 2005 / UTM zone 33S                    | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:4062  | RGRDC 2005 / UTM zone 34S                    | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:4063  | RGRDC 2005 / UTM zone 35S                    | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:4071  | Chua / UTM zone 23S                          | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:4082  | REGCAN95 / UTM zone 27N                      | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:4083  | REGCAN95 / UTM zone 28N                      | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:4467  | RGSPM06 / UTM zone 21N                       | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:4471  | RGM04 / UTM zone 38S                         | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:4474  | Cadastre 1997 / UTM zone 38S                 | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:4484  | Mexico ITRF92 / UTM zone 11N                 | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:4485  | Mexico ITRF92 / UTM zone 12N                 | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:4486  | Mexico ITRF92 / UTM zone 13N                 | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:4487  | Mexico ITRF92 / UTM zone 14N                 | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:4488  | Mexico ITRF92 / UTM zone 15N                 | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:4489  | Mexico ITRF92 / UTM zone 16N                 | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:4559  | RRAF 1991 / UTM zone 20N                     | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:4647  | ETRS89 / UTM zone 32N (zE-N)                 | metre  |          0 |            9 |     0.9996 |   32500000 |          0 |
| EPSG:5014  | PTRA08 / UTM zone 25N                        | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:5015  | PTRA08 / UTM zone 26N                        | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:5016  | PTRA08 / UTM zone 28N                        | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:5337  | Aratu / UTM zone 25S                         | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:5355  | MARGEN / UTM zone 20S                        | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:5356  | MARGEN / UTM zone 19S                        | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:5357  | MARGEN / UTM zone 21S                        | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:5361  | SIRGAS-Chile 2002 / UTM zone 19S             | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:5362  | SIRGAS-Chile 2002 / UTM zone 18S             | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:5382  | SIRGAS-ROU98 / UTM zone 21S                  | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:5383  | SIRGAS-ROU98 / UTM zone 22S                  | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:5387  | Peru96 / UTM zone 18S                        | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:5388  | Peru96 / UTM zone 17S                        | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:5389  | Peru96 / UTM zone 19S                        | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:5396  | SIRGAS 2000 / UTM zone 26S                   | metre  |          0 |          -27 |     0.9996 |     500000 |   10000000 |
| EPSG:5463  | SAD69 / UTM zone 17N                         | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:5490  | RGAF09 / UTM zone 20N                        | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:5531  | SAD69(96) / UTM zone 21S                     | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:5532  | SAD69(96) / UTM zone 22S                     | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:5533  | SAD69(96) / UTM zone 23S                     | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:5534  | SAD69(96) / UTM zone 24S                     | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:5535  | SAD69(96) / UTM zone 25S                     | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:5536  | Corrego Alegre 1961 / UTM zone 21S           | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:5537  | Corrego Alegre 1961 / UTM zone 22S           | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:5538  | Corrego Alegre 1961 / UTM zone 23S           | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:5539  | Corrego Alegre 1961 / UTM zone 24S           | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:5629  | Moznet / UTM zone 38S                        | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:5644  | RGR92 / UTM zone 39S                         | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:5649  | ETRS89 / UTM zone 31N (zE-N)                 | metre  |          0 |            3 |     0.9996 |   31500000 |          0 |
| EPSG:5650  | ETRS89 / UTM zone 33N (zE-N)                 | metre  |          0 |           15 |     0.9996 |   33500000 |          0 |
| EPSG:5651  | ETRS89 / UTM zone 31N (N-zE)                 | metre  |          0 |            3 |     0.9996 |   31500000 |          0 |
| EPSG:5652  | ETRS89 / UTM zone 32N (N-zE)                 | metre  |          0 |            9 |     0.9996 |   32500000 |          0 |
| EPSG:5653  | ETRS89 / UTM zone 33N (N-zE)                 | metre  |          0 |           15 |     0.9996 |   33500000 |          0 |
| EPSG:5700  | NZGD2000 / UTM zone 1S                       | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:5836  | Yemen NGN96 / UTM zone 37N                   | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:5837  | Yemen NGN96 / UTM zone 40N                   | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:5839  | Peru96 / UTM zone 17S                        | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:5858  | SAD69(96) / UTM zone 22S                     | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:5875  | SAD69(96) / UTM zone 18S                     | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:5876  | SAD69(96) / UTM zone 19S                     | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:5877  | SAD69(96) / UTM zone 20S                     | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:5879  | Cadastre 1997 / UTM zone 38S                 | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:6210  | SIRGAS 2000 / UTM zone 23N                   | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:6211  | SIRGAS 2000 / UTM zone 24N                   | metre  |          0 |          -39 |     0.9996 |     500000 |          0 |
| EPSG:6328  | NAD83(2011) / UTM zone 59N                   | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:6329  | NAD83(2011) / UTM zone 60N                   | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:6330  | NAD83(2011) / UTM zone 1N                    | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:6331  | NAD83(2011) / UTM zone 2N                    | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:6332  | NAD83(2011) / UTM zone 3N                    | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:6333  | NAD83(2011) / UTM zone 4N                    | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:6334  | NAD83(2011) / UTM zone 5N                    | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:6335  | NAD83(2011) / UTM zone 6N                    | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:6336  | NAD83(2011) / UTM zone 7N                    | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:6337  | NAD83(2011) / UTM zone 8N                    | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:6338  | NAD83(2011) / UTM zone 9N                    | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:6339  | NAD83(2011) / UTM zone 10N                   | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:6340  | NAD83(2011) / UTM zone 11N                   | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:6341  | NAD83(2011) / UTM zone 12N                   | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:6342  | NAD83(2011) / UTM zone 13N                   | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:6343  | NAD83(2011) / UTM zone 14N                   | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:6344  | NAD83(2011) / UTM zone 15N                   | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:6345  | NAD83(2011) / UTM zone 16N                   | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:6346  | NAD83(2011) / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:6347  | NAD83(2011) / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:6348  | NAD83(2011) / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:6366  | Mexico ITRF2008 / UTM zone 11N               | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:6367  | Mexico ITRF2008 / UTM zone 12N               | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:6368  | Mexico ITRF2008 / UTM zone 13N               | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:6369  | Mexico ITRF2008 / UTM zone 14N               | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:6370  | Mexico ITRF2008 / UTM zone 15N               | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:6371  | Mexico ITRF2008 / UTM zone 16N               | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:6634  | NAD83(PA11) / UTM zone 4N                    | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:6635  | NAD83(PA11) / UTM zone 5N                    | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:6636  | NAD83(PA11) / UTM zone 2S                    | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:6688  | JGD2011 / UTM zone 51N                       | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:6689  | JGD2011 / UTM zone 52N                       | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:6690  | JGD2011 / UTM zone 53N                       | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:6691  | JGD2011 / UTM zone 54N                       | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:6692  | JGD2011 / UTM zone 55N                       | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:6707  | RDN2008 / UTM zone 32N (N-E)                 | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:6708  | RDN2008 / UTM zone 33N (N-E)                 | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:6709  | RDN2008 / UTM zone 34N (N-E)                 | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:6915  | South East Island 1943 / UTM zone 40N        | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:7005  | Nahrwan 1934 / UTM zone 37N                  | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:7006  | Nahrwan 1934 / UTM zone 38N                  | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:7007  | Nahrwan 1934 / UTM zone 39N                  | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:7074  | RGTAAF07 / UTM zone 37S                      | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:7075  | RGTAAF07 / UTM zone 38S                      | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:7076  | RGTAAF07 / UTM zone 39S                      | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:7077  | RGTAAF07 / UTM zone 40S                      | metre  |          0 |           57 |     0.9996 |     500000 |   10000000 |
| EPSG:7078  | RGTAAF07 / UTM zone 41S                      | metre  |          0 |           63 |     0.9996 |     500000 |   10000000 |
| EPSG:7079  | RGTAAF07 / UTM zone 42S                      | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:7080  | RGTAAF07 / UTM zone 43S                      | metre  |          0 |           75 |     0.9996 |     500000 |   10000000 |
| EPSG:7081  | RGTAAF07 / UTM zone 44S                      | metre  |          0 |           81 |     0.9996 |     500000 |   10000000 |
| EPSG:7374  | ONGD14 / UTM zone 39N                        | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:7375  | ONGD14 / UTM zone 40N                        | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:7376  | ONGD14 / UTM zone 41N                        | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:7791  | RDN2008 / UTM zone 32N                       | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:7792  | RDN2008 / UTM zone 33N                       | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:7793  | RDN2008 / UTM zone 34N                       | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:7799  | BGS2005 / UTM zone 34N (N-E)                 | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:7800  | BGS2005 / UTM zone 35N (N-E)                 | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:7803  | BGS2005 / UTM zone 34N                       | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:7804  | BGS2005 / UTM zone 35N                       | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:7805  | BGS2005 / UTM zone 36N                       | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:7878  | Astro DOS 71 / UTM zone 30S                  | metre  |          0 |           -3 |     0.9996 |     500000 |   10000000 |
| EPSG:7883  | St. Helena Tritan / UTM zone 30S             | metre  |          0 |           -3 |     0.9996 |     500000 |   10000000 |
| EPSG:20135 | Adindan / UTM zone 35N                       | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:20136 | Adindan / UTM zone 36N                       | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:20137 | Adindan / UTM zone 37N                       | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:20138 | Adindan / UTM zone 38N                       | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:20436 | Ain el Abd / UTM zone 36N                    | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:20437 | Ain el Abd / UTM zone 37N                    | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:20438 | Ain el Abd / UTM zone 38N                    | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:20439 | Ain el Abd / UTM zone 39N                    | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:20440 | Ain el Abd / UTM zone 40N                    | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:20538 | Afgooye / UTM zone 38N                       | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:20539 | Afgooye / UTM zone 39N                       | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:20822 | Aratu / UTM zone 22S                         | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:20823 | Aratu / UTM zone 23S                         | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:20824 | Aratu / UTM zone 24S                         | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:20934 | Arc 1950 / UTM zone 34S                      | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:20935 | Arc 1950 / UTM zone 35S                      | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:20936 | Arc 1950 / UTM zone 36S                      | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:21035 | Arc 1960 / UTM zone 35S                      | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:21036 | Arc 1960 / UTM zone 36S                      | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:21037 | Arc 1960 / UTM zone 37S                      | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:21095 | Arc 1960 / UTM zone 35N                      | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:21096 | Arc 1960 / UTM zone 36N                      | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:21097 | Arc 1960 / UTM zone 37N                      | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:21148 | Batavia / UTM zone 48S                       | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:21149 | Batavia / UTM zone 49S                       | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:21150 | Batavia / UTM zone 50S                       | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:21817 | Bogota 1975 / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:21818 | Bogota 1975 / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:22032 | Camacupa 1948 / UTM zone 32S                 | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:22033 | Camacupa 1948 / UTM zone 33S                 | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:22234 | Cape / UTM zone 34S                          | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:22235 | Cape / UTM zone 35S                          | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:22236 | Cape / UTM zone 36S                          | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:22332 | Carthage / UTM zone 32N                      | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:22521 | Corrego Alegre 1970-72 / UTM zone 21S        | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:22522 | Corrego Alegre 1970-72 / UTM zone 22S        | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:22523 | Corrego Alegre 1970-72 / UTM zone 23S        | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:22524 | Corrego Alegre 1970-72 / UTM zone 24S        | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:22525 | Corrego Alegre 1970-72 / UTM zone 25S        | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:23028 | ED50 / UTM zone 28N                          | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:23029 | ED50 / UTM zone 29N                          | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:23030 | ED50 / UTM zone 30N                          | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:23031 | ED50 / UTM zone 31N                          | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:23032 | ED50 / UTM zone 32N                          | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:23033 | ED50 / UTM zone 33N                          | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:23034 | ED50 / UTM zone 34N                          | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:23035 | ED50 / UTM zone 35N                          | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:23036 | ED50 / UTM zone 36N                          | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:23037 | ED50 / UTM zone 37N                          | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:23038 | ED50 / UTM zone 38N                          | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:23239 | Fahud / UTM zone 39N                         | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:23240 | Fahud / UTM zone 40N                         | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:23433 | Garoua / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:23846 | ID74 / UTM zone 46N                          | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:23847 | ID74 / UTM zone 47N                          | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:23848 | ID74 / UTM zone 48N                          | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:23849 | ID74 / UTM zone 49N                          | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:23850 | ID74 / UTM zone 50N                          | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:23851 | ID74 / UTM zone 51N                          | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:23852 | ID74 / UTM zone 52N                          | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:23853 | ID74 / UTM zone 53N                          | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:23866 | DGN95 / UTM zone 46N                         | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:23867 | DGN95 / UTM zone 47N                         | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:23868 | DGN95 / UTM zone 48N                         | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:23869 | DGN95 / UTM zone 49N                         | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:23870 | DGN95 / UTM zone 50N                         | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:23871 | DGN95 / UTM zone 51N                         | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:23872 | DGN95 / UTM zone 52N                         | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:23877 | DGN95 / UTM zone 47S                         | metre  |          0 |           99 |     0.9996 |     500000 |   10000000 |
| EPSG:23878 | DGN95 / UTM zone 48S                         | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:23879 | DGN95 / UTM zone 49S                         | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:23880 | DGN95 / UTM zone 50S                         | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:23881 | DGN95 / UTM zone 51S                         | metre  |          0 |          123 |     0.9996 |     500000 |   10000000 |
| EPSG:23882 | DGN95 / UTM zone 52S                         | metre  |          0 |          129 |     0.9996 |     500000 |   10000000 |
| EPSG:23883 | DGN95 / UTM zone 53S                         | metre  |          0 |          135 |     0.9996 |     500000 |   10000000 |
| EPSG:23884 | DGN95 / UTM zone 54S                         | metre  |          0 |          141 |     0.9996 |     500000 |   10000000 |
| EPSG:23886 | ID74 / UTM zone 46S                          | metre  |          0 |           93 |     0.9996 |     500000 |   10000000 |
| EPSG:23887 | ID74 / UTM zone 47S                          | metre  |          0 |           99 |     0.9996 |     500000 |   10000000 |
| EPSG:23888 | ID74 / UTM zone 48S                          | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:23889 | ID74 / UTM zone 49S                          | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:23890 | ID74 / UTM zone 50S                          | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:23891 | ID74 / UTM zone 51S                          | metre  |          0 |          123 |     0.9996 |     500000 |   10000000 |
| EPSG:23892 | ID74 / UTM zone 52S                          | metre  |          0 |          129 |     0.9996 |     500000 |   10000000 |
| EPSG:23893 | ID74 / UTM zone 53S                          | metre  |          0 |          135 |     0.9996 |     500000 |   10000000 |
| EPSG:23894 | ID74 / UTM zone 54S                          | metre  |          0 |          141 |     0.9996 |     500000 |   10000000 |
| EPSG:23946 | Indian 1954 / UTM zone 46N                   | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:23947 | Indian 1954 / UTM zone 47N                   | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:23948 | Indian 1954 / UTM zone 48N                   | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:24047 | Indian 1975 / UTM zone 47N                   | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:24048 | Indian 1975 / UTM zone 48N                   | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:24305 | Kalianpur 1937 / UTM zone 45N                | metre  |          0 |           87 |     0.9996 |     500000 |          0 |
| EPSG:24306 | Kalianpur 1937 / UTM zone 46N                | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:24311 | Kalianpur 1962 / UTM zone 41N                | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:24312 | Kalianpur 1962 / UTM zone 42N                | metre  |          0 |           69 |     0.9996 |     500000 |          0 |
| EPSG:24313 | Kalianpur 1962 / UTM zone 43N                | metre  |          0 |           75 |     0.9996 |     500000 |          0 |
| EPSG:24342 | Kalianpur 1975 / UTM zone 42N                | metre  |          0 |           69 |     0.9996 |     500000 |          0 |
| EPSG:24343 | Kalianpur 1975 / UTM zone 43N                | metre  |          0 |           75 |     0.9996 |     500000 |          0 |
| EPSG:24344 | Kalianpur 1975 / UTM zone 44N                | metre  |          0 |           81 |     0.9996 |     500000 |          0 |
| EPSG:24345 | Kalianpur 1975 / UTM zone 45N                | metre  |          0 |           87 |     0.9996 |     500000 |          0 |
| EPSG:24346 | Kalianpur 1975 / UTM zone 46N                | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:24347 | Kalianpur 1975 / UTM zone 47N                | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:24547 | Kertau 1968 / UTM zone 47N                   | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:24548 | Kertau 1968 / UTM zone 48N                   | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:24718 | La Canoa / UTM zone 18N                      | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:24719 | La Canoa / UTM zone 19N                      | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:24720 | La Canoa / UTM zone 20N                      | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:24817 | PSAD56 / UTM zone 17N                        | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:24818 | PSAD56 / UTM zone 18N                        | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:24819 | PSAD56 / UTM zone 19N                        | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:24820 | PSAD56 / UTM zone 20N                        | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:24821 | PSAD56 / UTM zone 21N                        | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:24877 | PSAD56 / UTM zone 17S                        | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:24878 | PSAD56 / UTM zone 18S                        | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:24879 | PSAD56 / UTM zone 19S                        | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:24880 | PSAD56 / UTM zone 20S                        | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:24881 | PSAD56 / UTM zone 21S                        | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:24882 | PSAD56 / UTM zone 22S                        | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:25231 | Lome / UTM zone 31N                          | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:25828 | ETRS89 / UTM zone 28N                        | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:25829 | ETRS89 / UTM zone 29N                        | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:25830 | ETRS89 / UTM zone 30N                        | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:25831 | ETRS89 / UTM zone 31N                        | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:25832 | ETRS89 / UTM zone 32N                        | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:25833 | ETRS89 / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:25834 | ETRS89 / UTM zone 34N                        | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:25835 | ETRS89 / UTM zone 35N                        | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:25836 | ETRS89 / UTM zone 36N                        | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:25837 | ETRS89 / UTM zone 37N                        | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:25838 | ETRS89 / UTM zone 38N                        | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:25932 | Malongo 1987 / UTM zone 32S                  | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:26237 | Massawa / UTM zone 37N                       | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:26331 | Minna / UTM zone 31N                         | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:26332 | Minna / UTM zone 32N                         | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:26432 | Mhast / UTM zone 32S                         | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:26632 | M'poraloko / UTM zone 32N                    | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:26692 | M'poraloko / UTM zone 32S                    | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:26701 | NAD27 / UTM zone 1N                          | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:26702 | NAD27 / UTM zone 2N                          | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:26703 | NAD27 / UTM zone 3N                          | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:26704 | NAD27 / UTM zone 4N                          | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:26705 | NAD27 / UTM zone 5N                          | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:26706 | NAD27 / UTM zone 6N                          | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:26707 | NAD27 / UTM zone 7N                          | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:26708 | NAD27 / UTM zone 8N                          | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:26709 | NAD27 / UTM zone 9N                          | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:26710 | NAD27 / UTM zone 10N                         | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:26711 | NAD27 / UTM zone 11N                         | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:26712 | NAD27 / UTM zone 12N                         | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:26713 | NAD27 / UTM zone 13N                         | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:26714 | NAD27 / UTM zone 14N                         | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:26715 | NAD27 / UTM zone 15N                         | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:26716 | NAD27 / UTM zone 16N                         | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:26717 | NAD27 / UTM zone 17N                         | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:26718 | NAD27 / UTM zone 18N                         | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:26719 | NAD27 / UTM zone 19N                         | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:26720 | NAD27 / UTM zone 20N                         | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:26721 | NAD27 / UTM zone 21N                         | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:26722 | NAD27 / UTM zone 22N                         | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:26901 | NAD83 / UTM zone 1N                          | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:26902 | NAD83 / UTM zone 2N                          | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:26903 | NAD83 / UTM zone 3N                          | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:26904 | NAD83 / UTM zone 4N                          | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:26905 | NAD83 / UTM zone 5N                          | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:26906 | NAD83 / UTM zone 6N                          | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:26907 | NAD83 / UTM zone 7N                          | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:26908 | NAD83 / UTM zone 8N                          | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:26909 | NAD83 / UTM zone 9N                          | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:26910 | NAD83 / UTM zone 10N                         | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:26911 | NAD83 / UTM zone 11N                         | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:26912 | NAD83 / UTM zone 12N                         | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:26913 | NAD83 / UTM zone 13N                         | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:26914 | NAD83 / UTM zone 14N                         | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:26915 | NAD83 / UTM zone 15N                         | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:26916 | NAD83 / UTM zone 16N                         | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:26917 | NAD83 / UTM zone 17N                         | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:26918 | NAD83 / UTM zone 18N                         | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:26919 | NAD83 / UTM zone 19N                         | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:26920 | NAD83 / UTM zone 20N                         | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:26921 | NAD83 / UTM zone 21N                         | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:26922 | NAD83 / UTM zone 22N                         | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:26923 | NAD83 / UTM zone 23N                         | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:27037 | Nahrwan 1934 / UTM zone 37N                  | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:27038 | Nahrwan 1934 / UTM zone 38N                  | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:27039 | Nahrwan 1967 / UTM zone 39N                  | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:27040 | Nahrwan 1967 / UTM zone 40N                  | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:27120 | Naparima 1972 / UTM zone 20N                 | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:27258 | NZGD49 / UTM zone 58S                        | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:27259 | NZGD49 / UTM zone 59S                        | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:27260 | NZGD49 / UTM zone 60S                        | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |
| EPSG:27429 | Datum 73 / UTM zone 29N                      | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:28232 | Pointe Noire / UTM zone 32S                  | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:29118 | SAD69 / UTM zone 18N                         | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:29119 | SAD69 / UTM zone 19N                         | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:29120 | SAD69 / UTM zone 20N                         | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:29121 | SAD69 / UTM zone 21N                         | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:29122 | SAD69 / UTM zone 22N                         | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:29168 | SAD69 / UTM zone 18N                         | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:29169 | SAD69 / UTM zone 19N                         | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:29170 | SAD69 / UTM zone 20N                         | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:29171 | SAD69 / UTM zone 21N                         | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:29172 | SAD69 / UTM zone 22N                         | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:29177 | SAD69 / UTM zone 17S                         | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:29178 | SAD69 / UTM zone 18S                         | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:29179 | SAD69 / UTM zone 19S                         | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:29180 | SAD69 / UTM zone 20S                         | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:29181 | SAD69 / UTM zone 21S                         | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:29182 | SAD69 / UTM zone 22S                         | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:29183 | SAD69 / UTM zone 23S                         | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:29184 | SAD69 / UTM zone 24S                         | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:29185 | SAD69 / UTM zone 25S                         | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:29187 | SAD69 / UTM zone 17S                         | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:29188 | SAD69 / UTM zone 18S                         | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:29189 | SAD69 / UTM zone 19S                         | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:29190 | SAD69 / UTM zone 20S                         | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:29191 | SAD69 / UTM zone 21S                         | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:29192 | SAD69 / UTM zone 22S                         | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:29193 | SAD69 / UTM zone 23S                         | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:29194 | SAD69 / UTM zone 24S                         | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:29195 | SAD69 / UTM zone 25S                         | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:29220 | Sapper Hill 1943 / UTM zone 20S              | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:29221 | Sapper Hill 1943 / UTM zone 21S              | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:29333 | Schwarzeck / UTM zone 33S                    | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:29635 | Adindan / UTM zone 35N                       | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:29636 | Adindan / UTM zone 36N                       | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:29738 | Tananarive / UTM zone 38S                    | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:29739 | Tananarive / UTM zone 39S                    | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:29849 | Timbalai 1948 / UTM zone 49N                 | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:29850 | Timbalai 1948 / UTM zone 50N                 | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:30339 | TC(1948) / UTM zone 39N                      | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:30340 | TC(1948) / UTM zone 40N                      | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:30729 | Nord Sahara 1959 / UTM zone 29N              | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:30730 | Nord Sahara 1959 / UTM zone 30N              | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:30731 | Nord Sahara 1959 / UTM zone 31N              | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:30732 | Nord Sahara 1959 / UTM zone 32N              | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:31028 | Yoff / UTM zone 28N                          | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:31121 | Zanderij / UTM zone 21N                      | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:31528 | Conakry 1905 / UTM zone 28N                  | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:31529 | Conakry 1905 / UTM zone 29N                  | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:31838 | NGN / UTM zone 38N                           | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:31839 | NGN / UTM zone 39N                           | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:31965 | SIRGAS 2000 / UTM zone 11N                   | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:31966 | SIRGAS 2000 / UTM zone 12N                   | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:31967 | SIRGAS 2000 / UTM zone 13N                   | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:31968 | SIRGAS 2000 / UTM zone 14N                   | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:31969 | SIRGAS 2000 / UTM zone 15N                   | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:31970 | SIRGAS 2000 / UTM zone 16N                   | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:31971 | SIRGAS 2000 / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:31972 | SIRGAS 2000 / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:31973 | SIRGAS 2000 / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:31974 | SIRGAS 2000 / UTM zone 20N                   | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:31975 | SIRGAS 2000 / UTM zone 21N                   | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:31976 | SIRGAS 2000 / UTM zone 22N                   | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:31977 | SIRGAS 2000 / UTM zone 17S                   | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:31978 | SIRGAS 2000 / UTM zone 18S                   | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:31979 | SIRGAS 2000 / UTM zone 19S                   | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:31980 | SIRGAS 2000 / UTM zone 20S                   | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:31981 | SIRGAS 2000 / UTM zone 21S                   | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:31982 | SIRGAS 2000 / UTM zone 22S                   | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:31983 | SIRGAS 2000 / UTM zone 23S                   | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:31984 | SIRGAS 2000 / UTM zone 24S                   | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:31985 | SIRGAS 2000 / UTM zone 25S                   | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:31986 | SIRGAS 1995 / UTM zone 17N                   | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:31987 | SIRGAS 1995 / UTM zone 18N                   | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:31988 | SIRGAS 1995 / UTM zone 19N                   | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:31989 | SIRGAS 1995 / UTM zone 20N                   | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:31990 | SIRGAS 1995 / UTM zone 21N                   | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:31991 | SIRGAS 1995 / UTM zone 22N                   | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:31992 | SIRGAS 1995 / UTM zone 17S                   | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:31993 | SIRGAS 1995 / UTM zone 18S                   | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:31994 | SIRGAS 1995 / UTM zone 19S                   | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:31995 | SIRGAS 1995 / UTM zone 20S                   | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:31996 | SIRGAS 1995 / UTM zone 21S                   | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:31997 | SIRGAS 1995 / UTM zone 22S                   | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:31998 | SIRGAS 1995 / UTM zone 23S                   | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:31999 | SIRGAS 1995 / UTM zone 24S                   | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:32000 | SIRGAS 1995 / UTM zone 25S                   | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:32201 | WGS 72 / UTM zone 1N                         | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:32202 | WGS 72 / UTM zone 2N                         | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:32203 | WGS 72 / UTM zone 3N                         | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:32204 | WGS 72 / UTM zone 4N                         | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:32205 | WGS 72 / UTM zone 5N                         | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:32206 | WGS 72 / UTM zone 6N                         | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:32207 | WGS 72 / UTM zone 7N                         | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:32208 | WGS 72 / UTM zone 8N                         | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:32209 | WGS 72 / UTM zone 9N                         | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:32210 | WGS 72 / UTM zone 10N                        | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:32211 | WGS 72 / UTM zone 11N                        | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:32212 | WGS 72 / UTM zone 12N                        | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:32213 | WGS 72 / UTM zone 13N                        | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:32214 | WGS 72 / UTM zone 14N                        | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:32215 | WGS 72 / UTM zone 15N                        | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:32216 | WGS 72 / UTM zone 16N                        | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:32217 | WGS 72 / UTM zone 17N                        | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:32218 | WGS 72 / UTM zone 18N                        | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:32219 | WGS 72 / UTM zone 19N                        | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:32220 | WGS 72 / UTM zone 20N                        | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:32221 | WGS 72 / UTM zone 21N                        | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:32222 | WGS 72 / UTM zone 22N                        | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:32223 | WGS 72 / UTM zone 23N                        | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:32224 | WGS 72 / UTM zone 24N                        | metre  |          0 |          -39 |     0.9996 |     500000 |          0 |
| EPSG:32225 | WGS 72 / UTM zone 25N                        | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:32226 | WGS 72 / UTM zone 26N                        | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:32227 | WGS 72 / UTM zone 27N                        | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:32228 | WGS 72 / UTM zone 28N                        | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:32229 | WGS 72 / UTM zone 29N                        | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:32230 | WGS 72 / UTM zone 30N                        | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:32231 | WGS 72 / UTM zone 31N                        | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:32232 | WGS 72 / UTM zone 32N                        | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:32233 | WGS 72 / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:32234 | WGS 72 / UTM zone 34N                        | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:32235 | WGS 72 / UTM zone 35N                        | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:32236 | WGS 72 / UTM zone 36N                        | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:32237 | WGS 72 / UTM zone 37N                        | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:32238 | WGS 72 / UTM zone 38N                        | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:32239 | WGS 72 / UTM zone 39N                        | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:32240 | WGS 72 / UTM zone 40N                        | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:32241 | WGS 72 / UTM zone 41N                        | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:32242 | WGS 72 / UTM zone 42N                        | metre  |          0 |           69 |     0.9996 |     500000 |          0 |
| EPSG:32243 | WGS 72 / UTM zone 43N                        | metre  |          0 |           75 |     0.9996 |     500000 |          0 |
| EPSG:32244 | WGS 72 / UTM zone 44N                        | metre  |          0 |           81 |     0.9996 |     500000 |          0 |
| EPSG:32245 | WGS 72 / UTM zone 45N                        | metre  |          0 |           87 |     0.9996 |     500000 |          0 |
| EPSG:32246 | WGS 72 / UTM zone 46N                        | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:32247 | WGS 72 / UTM zone 47N                        | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:32248 | WGS 72 / UTM zone 48N                        | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:32249 | WGS 72 / UTM zone 49N                        | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:32250 | WGS 72 / UTM zone 50N                        | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:32251 | WGS 72 / UTM zone 51N                        | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:32252 | WGS 72 / UTM zone 52N                        | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:32253 | WGS 72 / UTM zone 53N                        | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:32254 | WGS 72 / UTM zone 54N                        | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:32255 | WGS 72 / UTM zone 55N                        | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:32256 | WGS 72 / UTM zone 56N                        | metre  |          0 |          153 |     0.9996 |     500000 |          0 |
| EPSG:32257 | WGS 72 / UTM zone 57N                        | metre  |          0 |          159 |     0.9996 |     500000 |          0 |
| EPSG:32258 | WGS 72 / UTM zone 58N                        | metre  |          0 |          165 |     0.9996 |     500000 |          0 |
| EPSG:32259 | WGS 72 / UTM zone 59N                        | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:32260 | WGS 72 / UTM zone 60N                        | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:32301 | WGS 72 / UTM zone 1S                         | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:32302 | WGS 72 / UTM zone 2S                         | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:32303 | WGS 72 / UTM zone 3S                         | metre  |          0 |         -165 |     0.9996 |     500000 |   10000000 |
| EPSG:32304 | WGS 72 / UTM zone 4S                         | metre  |          0 |         -159 |     0.9996 |     500000 |   10000000 |
| EPSG:32305 | WGS 72 / UTM zone 5S                         | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:32306 | WGS 72 / UTM zone 6S                         | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:32307 | WGS 72 / UTM zone 7S                         | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:32308 | WGS 72 / UTM zone 8S                         | metre  |          0 |         -135 |     0.9996 |     500000 |   10000000 |
| EPSG:32309 | WGS 72 / UTM zone 9S                         | metre  |          0 |         -129 |     0.9996 |     500000 |   10000000 |
| EPSG:32310 | WGS 72 / UTM zone 10S                        | metre  |          0 |         -123 |     0.9996 |     500000 |   10000000 |
| EPSG:32311 | WGS 72 / UTM zone 11S                        | metre  |          0 |         -117 |     0.9996 |     500000 |   10000000 |
| EPSG:32312 | WGS 72 / UTM zone 12S                        | metre  |          0 |         -111 |     0.9996 |     500000 |   10000000 |
| EPSG:32313 | WGS 72 / UTM zone 13S                        | metre  |          0 |         -105 |     0.9996 |     500000 |   10000000 |
| EPSG:32314 | WGS 72 / UTM zone 14S                        | metre  |          0 |          -99 |     0.9996 |     500000 |   10000000 |
| EPSG:32315 | WGS 72 / UTM zone 15S                        | metre  |          0 |          -93 |     0.9996 |     500000 |   10000000 |
| EPSG:32316 | WGS 72 / UTM zone 16S                        | metre  |          0 |          -87 |     0.9996 |     500000 |   10000000 |
| EPSG:32317 | WGS 72 / UTM zone 17S                        | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:32318 | WGS 72 / UTM zone 18S                        | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:32319 | WGS 72 / UTM zone 19S                        | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:32320 | WGS 72 / UTM zone 20S                        | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:32321 | WGS 72 / UTM zone 21S                        | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:32322 | WGS 72 / UTM zone 22S                        | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:32323 | WGS 72 / UTM zone 23S                        | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:32324 | WGS 72 / UTM zone 24S                        | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:32325 | WGS 72 / UTM zone 25S                        | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:32326 | WGS 72 / UTM zone 26S                        | metre  |          0 |          -27 |     0.9996 |     500000 |   10000000 |
| EPSG:32327 | WGS 72 / UTM zone 27S                        | metre  |          0 |          -21 |     0.9996 |     500000 |   10000000 |
| EPSG:32328 | WGS 72 / UTM zone 28S                        | metre  |          0 |          -15 |     0.9996 |     500000 |   10000000 |
| EPSG:32329 | WGS 72 / UTM zone 29S                        | metre  |          0 |           -9 |     0.9996 |     500000 |   10000000 |
| EPSG:32330 | WGS 72 / UTM zone 30S                        | metre  |          0 |           -3 |     0.9996 |     500000 |   10000000 |
| EPSG:32331 | WGS 72 / UTM zone 31S                        | metre  |          0 |            3 |     0.9996 |     500000 |   10000000 |
| EPSG:32332 | WGS 72 / UTM zone 32S                        | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:32333 | WGS 72 / UTM zone 33S                        | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:32334 | WGS 72 / UTM zone 34S                        | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:32335 | WGS 72 / UTM zone 35S                        | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:32336 | WGS 72 / UTM zone 36S                        | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:32337 | WGS 72 / UTM zone 37S                        | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:32338 | WGS 72 / UTM zone 38S                        | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:32339 | WGS 72 / UTM zone 39S                        | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:32340 | WGS 72 / UTM zone 40S                        | metre  |          0 |           57 |     0.9996 |     500000 |   10000000 |
| EPSG:32341 | WGS 72 / UTM zone 41S                        | metre  |          0 |           63 |     0.9996 |     500000 |   10000000 |
| EPSG:32342 | WGS 72 / UTM zone 42S                        | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:32343 | WGS 72 / UTM zone 43S                        | metre  |          0 |           75 |     0.9996 |     500000 |   10000000 |
| EPSG:32344 | WGS 72 / UTM zone 44S                        | metre  |          0 |           81 |     0.9996 |     500000 |   10000000 |
| EPSG:32345 | WGS 72 / UTM zone 45S                        | metre  |          0 |           87 |     0.9996 |     500000 |   10000000 |
| EPSG:32346 | WGS 72 / UTM zone 46S                        | metre  |          0 |           93 |     0.9996 |     500000 |   10000000 |
| EPSG:32347 | WGS 72 / UTM zone 47S                        | metre  |          0 |           99 |     0.9996 |     500000 |   10000000 |
| EPSG:32348 | WGS 72 / UTM zone 48S                        | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:32349 | WGS 72 / UTM zone 49S                        | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:32350 | WGS 72 / UTM zone 50S                        | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:32351 | WGS 72 / UTM zone 51S                        | metre  |          0 |          123 |     0.9996 |     500000 |   10000000 |
| EPSG:32352 | WGS 72 / UTM zone 52S                        | metre  |          0 |          129 |     0.9996 |     500000 |   10000000 |
| EPSG:32353 | WGS 72 / UTM zone 53S                        | metre  |          0 |          135 |     0.9996 |     500000 |   10000000 |
| EPSG:32354 | WGS 72 / UTM zone 54S                        | metre  |          0 |          141 |     0.9996 |     500000 |   10000000 |
| EPSG:32355 | WGS 72 / UTM zone 55S                        | metre  |          0 |          147 |     0.9996 |     500000 |   10000000 |
| EPSG:32356 | WGS 72 / UTM zone 56S                        | metre  |          0 |          153 |     0.9996 |     500000 |   10000000 |
| EPSG:32357 | WGS 72 / UTM zone 57S                        | metre  |          0 |          159 |     0.9996 |     500000 |   10000000 |
| EPSG:32358 | WGS 72 / UTM zone 58S                        | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:32359 | WGS 72 / UTM zone 59S                        | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:32360 | WGS 72 / UTM zone 60S                        | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |
| EPSG:32401 | WGS 72BE / UTM zone 1N                       | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:32402 | WGS 72BE / UTM zone 2N                       | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:32403 | WGS 72BE / UTM zone 3N                       | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:32404 | WGS 72BE / UTM zone 4N                       | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:32405 | WGS 72BE / UTM zone 5N                       | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:32406 | WGS 72BE / UTM zone 6N                       | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:32407 | WGS 72BE / UTM zone 7N                       | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:32408 | WGS 72BE / UTM zone 8N                       | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:32409 | WGS 72BE / UTM zone 9N                       | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:32410 | WGS 72BE / UTM zone 10N                      | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:32411 | WGS 72BE / UTM zone 11N                      | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:32412 | WGS 72BE / UTM zone 12N                      | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:32413 | WGS 72BE / UTM zone 13N                      | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:32414 | WGS 72BE / UTM zone 14N                      | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:32415 | WGS 72BE / UTM zone 15N                      | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:32416 | WGS 72BE / UTM zone 16N                      | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:32417 | WGS 72BE / UTM zone 17N                      | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:32418 | WGS 72BE / UTM zone 18N                      | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:32419 | WGS 72BE / UTM zone 19N                      | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:32420 | WGS 72BE / UTM zone 20N                      | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:32421 | WGS 72BE / UTM zone 21N                      | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:32422 | WGS 72BE / UTM zone 22N                      | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:32423 | WGS 72BE / UTM zone 23N                      | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:32424 | WGS 72BE / UTM zone 24N                      | metre  |          0 |          -39 |     0.9996 |     500000 |          0 |
| EPSG:32425 | WGS 72BE / UTM zone 25N                      | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:32426 | WGS 72BE / UTM zone 26N                      | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:32427 | WGS 72BE / UTM zone 27N                      | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:32428 | WGS 72BE / UTM zone 28N                      | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:32429 | WGS 72BE / UTM zone 29N                      | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:32430 | WGS 72BE / UTM zone 30N                      | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:32431 | WGS 72BE / UTM zone 31N                      | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:32432 | WGS 72BE / UTM zone 32N                      | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:32433 | WGS 72BE / UTM zone 33N                      | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:32434 | WGS 72BE / UTM zone 34N                      | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:32435 | WGS 72BE / UTM zone 35N                      | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:32436 | WGS 72BE / UTM zone 36N                      | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:32437 | WGS 72BE / UTM zone 37N                      | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:32438 | WGS 72BE / UTM zone 38N                      | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:32439 | WGS 72BE / UTM zone 39N                      | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:32440 | WGS 72BE / UTM zone 40N                      | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:32441 | WGS 72BE / UTM zone 41N                      | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:32442 | WGS 72BE / UTM zone 42N                      | metre  |          0 |           69 |     0.9996 |     500000 |          0 |
| EPSG:32443 | WGS 72BE / UTM zone 43N                      | metre  |          0 |           75 |     0.9996 |     500000 |          0 |
| EPSG:32444 | WGS 72BE / UTM zone 44N                      | metre  |          0 |           81 |     0.9996 |     500000 |          0 |
| EPSG:32445 | WGS 72BE / UTM zone 45N                      | metre  |          0 |           87 |     0.9996 |     500000 |          0 |
| EPSG:32446 | WGS 72BE / UTM zone 46N                      | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:32447 | WGS 72BE / UTM zone 47N                      | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:32448 | WGS 72BE / UTM zone 48N                      | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:32449 | WGS 72BE / UTM zone 49N                      | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:32450 | WGS 72BE / UTM zone 50N                      | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:32451 | WGS 72BE / UTM zone 51N                      | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:32452 | WGS 72BE / UTM zone 52N                      | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:32453 | WGS 72BE / UTM zone 53N                      | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:32454 | WGS 72BE / UTM zone 54N                      | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:32455 | WGS 72BE / UTM zone 55N                      | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:32456 | WGS 72BE / UTM zone 56N                      | metre  |          0 |          153 |     0.9996 |     500000 |          0 |
| EPSG:32457 | WGS 72BE / UTM zone 57N                      | metre  |          0 |          159 |     0.9996 |     500000 |          0 |
| EPSG:32458 | WGS 72BE / UTM zone 58N                      | metre  |          0 |          165 |     0.9996 |     500000 |          0 |
| EPSG:32459 | WGS 72BE / UTM zone 59N                      | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:32460 | WGS 72BE / UTM zone 60N                      | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:32501 | WGS 72BE / UTM zone 1S                       | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:32502 | WGS 72BE / UTM zone 2S                       | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:32503 | WGS 72BE / UTM zone 3S                       | metre  |          0 |         -165 |     0.9996 |     500000 |   10000000 |
| EPSG:32504 | WGS 72BE / UTM zone 4S                       | metre  |          0 |         -159 |     0.9996 |     500000 |   10000000 |
| EPSG:32505 | WGS 72BE / UTM zone 5S                       | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:32506 | WGS 72BE / UTM zone 6S                       | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:32507 | WGS 72BE / UTM zone 7S                       | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:32508 | WGS 72BE / UTM zone 8S                       | metre  |          0 |         -135 |     0.9996 |     500000 |   10000000 |
| EPSG:32509 | WGS 72BE / UTM zone 9S                       | metre  |          0 |         -129 |     0.9996 |     500000 |   10000000 |
| EPSG:32510 | WGS 72BE / UTM zone 10S                      | metre  |          0 |         -123 |     0.9996 |     500000 |   10000000 |
| EPSG:32511 | WGS 72BE / UTM zone 11S                      | metre  |          0 |         -117 |     0.9996 |     500000 |   10000000 |
| EPSG:32512 | WGS 72BE / UTM zone 12S                      | metre  |          0 |         -111 |     0.9996 |     500000 |   10000000 |
| EPSG:32513 | WGS 72BE / UTM zone 13S                      | metre  |          0 |         -105 |     0.9996 |     500000 |   10000000 |
| EPSG:32514 | WGS 72BE / UTM zone 14S                      | metre  |          0 |          -99 |     0.9996 |     500000 |   10000000 |
| EPSG:32515 | WGS 72BE / UTM zone 15S                      | metre  |          0 |          -93 |     0.9996 |     500000 |   10000000 |
| EPSG:32516 | WGS 72BE / UTM zone 16S                      | metre  |          0 |          -87 |     0.9996 |     500000 |   10000000 |
| EPSG:32517 | WGS 72BE / UTM zone 17S                      | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:32518 | WGS 72BE / UTM zone 18S                      | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:32519 | WGS 72BE / UTM zone 19S                      | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:32520 | WGS 72BE / UTM zone 20S                      | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:32521 | WGS 72BE / UTM zone 21S                      | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:32522 | WGS 72BE / UTM zone 22S                      | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:32523 | WGS 72BE / UTM zone 23S                      | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:32524 | WGS 72BE / UTM zone 24S                      | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:32525 | WGS 72BE / UTM zone 25S                      | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:32526 | WGS 72BE / UTM zone 26S                      | metre  |          0 |          -27 |     0.9996 |     500000 |   10000000 |
| EPSG:32527 | WGS 72BE / UTM zone 27S                      | metre  |          0 |          -21 |     0.9996 |     500000 |   10000000 |
| EPSG:32528 | WGS 72BE / UTM zone 28S                      | metre  |          0 |          -15 |     0.9996 |     500000 |   10000000 |
| EPSG:32529 | WGS 72BE / UTM zone 29S                      | metre  |          0 |           -9 |     0.9996 |     500000 |   10000000 |
| EPSG:32530 | WGS 72BE / UTM zone 30S                      | metre  |          0 |           -3 |     0.9996 |     500000 |   10000000 |
| EPSG:32531 | WGS 72BE / UTM zone 31S                      | metre  |          0 |            3 |     0.9996 |     500000 |   10000000 |
| EPSG:32532 | WGS 72BE / UTM zone 32S                      | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:32533 | WGS 72BE / UTM zone 33S                      | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:32534 | WGS 72BE / UTM zone 34S                      | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:32535 | WGS 72BE / UTM zone 35S                      | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:32536 | WGS 72BE / UTM zone 36S                      | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:32537 | WGS 72BE / UTM zone 37S                      | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:32538 | WGS 72BE / UTM zone 38S                      | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:32539 | WGS 72BE / UTM zone 39S                      | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:32540 | WGS 72BE / UTM zone 40S                      | metre  |          0 |           57 |     0.9996 |     500000 |   10000000 |
| EPSG:32541 | WGS 72BE / UTM zone 41S                      | metre  |          0 |           63 |     0.9996 |     500000 |   10000000 |
| EPSG:32542 | WGS 72BE / UTM zone 42S                      | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:32543 | WGS 72BE / UTM zone 43S                      | metre  |          0 |           75 |     0.9996 |     500000 |   10000000 |
| EPSG:32544 | WGS 72BE / UTM zone 44S                      | metre  |          0 |           81 |     0.9996 |     500000 |   10000000 |
| EPSG:32545 | WGS 72BE / UTM zone 45S                      | metre  |          0 |           87 |     0.9996 |     500000 |   10000000 |
| EPSG:32546 | WGS 72BE / UTM zone 46S                      | metre  |          0 |           93 |     0.9996 |     500000 |   10000000 |
| EPSG:32547 | WGS 72BE / UTM zone 47S                      | metre  |          0 |           99 |     0.9996 |     500000 |   10000000 |
| EPSG:32548 | WGS 72BE / UTM zone 48S                      | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:32549 | WGS 72BE / UTM zone 49S                      | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:32550 | WGS 72BE / UTM zone 50S                      | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:32551 | WGS 72BE / UTM zone 51S                      | metre  |          0 |          123 |     0.9996 |     500000 |   10000000 |
| EPSG:32552 | WGS 72BE / UTM zone 52S                      | metre  |          0 |          129 |     0.9996 |     500000 |   10000000 |
| EPSG:32553 | WGS 72BE / UTM zone 53S                      | metre  |          0 |          135 |     0.9996 |     500000 |   10000000 |
| EPSG:32554 | WGS 72BE / UTM zone 54S                      | metre  |          0 |          141 |     0.9996 |     500000 |   10000000 |
| EPSG:32555 | WGS 72BE / UTM zone 55S                      | metre  |          0 |          147 |     0.9996 |     500000 |   10000000 |
| EPSG:32556 | WGS 72BE / UTM zone 56S                      | metre  |          0 |          153 |     0.9996 |     500000 |   10000000 |
| EPSG:32557 | WGS 72BE / UTM zone 57S                      | metre  |          0 |          159 |     0.9996 |     500000 |   10000000 |
| EPSG:32558 | WGS 72BE / UTM zone 58S                      | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:32559 | WGS 72BE / UTM zone 59S                      | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:32560 | WGS 72BE / UTM zone 60S                      | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |
| EPSG:32601 | WGS 84 / UTM zone 1N                         | metre  |          0 |         -177 |     0.9996 |     500000 |          0 |
| EPSG:32602 | WGS 84 / UTM zone 2N                         | metre  |          0 |         -171 |     0.9996 |     500000 |          0 |
| EPSG:32603 | WGS 84 / UTM zone 3N                         | metre  |          0 |         -165 |     0.9996 |     500000 |          0 |
| EPSG:32604 | WGS 84 / UTM zone 4N                         | metre  |          0 |         -159 |     0.9996 |     500000 |          0 |
| EPSG:32605 | WGS 84 / UTM zone 5N                         | metre  |          0 |         -153 |     0.9996 |     500000 |          0 |
| EPSG:32606 | WGS 84 / UTM zone 6N                         | metre  |          0 |         -147 |     0.9996 |     500000 |          0 |
| EPSG:32607 | WGS 84 / UTM zone 7N                         | metre  |          0 |         -141 |     0.9996 |     500000 |          0 |
| EPSG:32608 | WGS 84 / UTM zone 8N                         | metre  |          0 |         -135 |     0.9996 |     500000 |          0 |
| EPSG:32609 | WGS 84 / UTM zone 9N                         | metre  |          0 |         -129 |     0.9996 |     500000 |          0 |
| EPSG:32610 | WGS 84 / UTM zone 10N                        | metre  |          0 |         -123 |     0.9996 |     500000 |          0 |
| EPSG:32611 | WGS 84 / UTM zone 11N                        | metre  |          0 |         -117 |     0.9996 |     500000 |          0 |
| EPSG:32612 | WGS 84 / UTM zone 12N                        | metre  |          0 |         -111 |     0.9996 |     500000 |          0 |
| EPSG:32613 | WGS 84 / UTM zone 13N                        | metre  |          0 |         -105 |     0.9996 |     500000 |          0 |
| EPSG:32614 | WGS 84 / UTM zone 14N                        | metre  |          0 |          -99 |     0.9996 |     500000 |          0 |
| EPSG:32615 | WGS 84 / UTM zone 15N                        | metre  |          0 |          -93 |     0.9996 |     500000 |          0 |
| EPSG:32616 | WGS 84 / UTM zone 16N                        | metre  |          0 |          -87 |     0.9996 |     500000 |          0 |
| EPSG:32617 | WGS 84 / UTM zone 17N                        | metre  |          0 |          -81 |     0.9996 |     500000 |          0 |
| EPSG:32618 | WGS 84 / UTM zone 18N                        | metre  |          0 |          -75 |     0.9996 |     500000 |          0 |
| EPSG:32619 | WGS 84 / UTM zone 19N                        | metre  |          0 |          -69 |     0.9996 |     500000 |          0 |
| EPSG:32620 | WGS 84 / UTM zone 20N                        | metre  |          0 |          -63 |     0.9996 |     500000 |          0 |
| EPSG:32621 | WGS 84 / UTM zone 21N                        | metre  |          0 |          -57 |     0.9996 |     500000 |          0 |
| EPSG:32622 | WGS 84 / UTM zone 22N                        | metre  |          0 |          -51 |     0.9996 |     500000 |          0 |
| EPSG:32623 | WGS 84 / UTM zone 23N                        | metre  |          0 |          -45 |     0.9996 |     500000 |          0 |
| EPSG:32624 | WGS 84 / UTM zone 24N                        | metre  |          0 |          -39 |     0.9996 |     500000 |          0 |
| EPSG:32625 | WGS 84 / UTM zone 25N                        | metre  |          0 |          -33 |     0.9996 |     500000 |          0 |
| EPSG:32626 | WGS 84 / UTM zone 26N                        | metre  |          0 |          -27 |     0.9996 |     500000 |          0 |
| EPSG:32627 | WGS 84 / UTM zone 27N                        | metre  |          0 |          -21 |     0.9996 |     500000 |          0 |
| EPSG:32628 | WGS 84 / UTM zone 28N                        | metre  |          0 |          -15 |     0.9996 |     500000 |          0 |
| EPSG:32629 | WGS 84 / UTM zone 29N                        | metre  |          0 |           -9 |     0.9996 |     500000 |          0 |
| EPSG:32630 | WGS 84 / UTM zone 30N                        | metre  |          0 |           -3 |     0.9996 |     500000 |          0 |
| EPSG:32631 | WGS 84 / UTM zone 31N                        | metre  |          0 |            3 |     0.9996 |     500000 |          0 |
| EPSG:32632 | WGS 84 / UTM zone 32N                        | metre  |          0 |            9 |     0.9996 |     500000 |          0 |
| EPSG:32633 | WGS 84 / UTM zone 33N                        | metre  |          0 |           15 |     0.9996 |     500000 |          0 |
| EPSG:32634 | WGS 84 / UTM zone 34N                        | metre  |          0 |           21 |     0.9996 |     500000 |          0 |
| EPSG:32635 | WGS 84 / UTM zone 35N                        | metre  |          0 |           27 |     0.9996 |     500000 |          0 |
| EPSG:32636 | WGS 84 / UTM zone 36N                        | metre  |          0 |           33 |     0.9996 |     500000 |          0 |
| EPSG:32637 | WGS 84 / UTM zone 37N                        | metre  |          0 |           39 |     0.9996 |     500000 |          0 |
| EPSG:32638 | WGS 84 / UTM zone 38N                        | metre  |          0 |           45 |     0.9996 |     500000 |          0 |
| EPSG:32639 | WGS 84 / UTM zone 39N                        | metre  |          0 |           51 |     0.9996 |     500000 |          0 |
| EPSG:32640 | WGS 84 / UTM zone 40N                        | metre  |          0 |           57 |     0.9996 |     500000 |          0 |
| EPSG:32641 | WGS 84 / UTM zone 41N                        | metre  |          0 |           63 |     0.9996 |     500000 |          0 |
| EPSG:32642 | WGS 84 / UTM zone 42N                        | metre  |          0 |           69 |     0.9996 |     500000 |          0 |
| EPSG:32643 | WGS 84 / UTM zone 43N                        | metre  |          0 |           75 |     0.9996 |     500000 |          0 |
| EPSG:32644 | WGS 84 / UTM zone 44N                        | metre  |          0 |           81 |     0.9996 |     500000 |          0 |
| EPSG:32645 | WGS 84 / UTM zone 45N                        | metre  |          0 |           87 |     0.9996 |     500000 |          0 |
| EPSG:32646 | WGS 84 / UTM zone 46N                        | metre  |          0 |           93 |     0.9996 |     500000 |          0 |
| EPSG:32647 | WGS 84 / UTM zone 47N                        | metre  |          0 |           99 |     0.9996 |     500000 |          0 |
| EPSG:32648 | WGS 84 / UTM zone 48N                        | metre  |          0 |          105 |     0.9996 |     500000 |          0 |
| EPSG:32649 | WGS 84 / UTM zone 49N                        | metre  |          0 |          111 |     0.9996 |     500000 |          0 |
| EPSG:32650 | WGS 84 / UTM zone 50N                        | metre  |          0 |          117 |     0.9996 |     500000 |          0 |
| EPSG:32651 | WGS 84 / UTM zone 51N                        | metre  |          0 |          123 |     0.9996 |     500000 |          0 |
| EPSG:32652 | WGS 84 / UTM zone 52N                        | metre  |          0 |          129 |     0.9996 |     500000 |          0 |
| EPSG:32653 | WGS 84 / UTM zone 53N                        | metre  |          0 |          135 |     0.9996 |     500000 |          0 |
| EPSG:32654 | WGS 84 / UTM zone 54N                        | metre  |          0 |          141 |     0.9996 |     500000 |          0 |
| EPSG:32655 | WGS 84 / UTM zone 55N                        | metre  |          0 |          147 |     0.9996 |     500000 |          0 |
| EPSG:32656 | WGS 84 / UTM zone 56N                        | metre  |          0 |          153 |     0.9996 |     500000 |          0 |
| EPSG:32657 | WGS 84 / UTM zone 57N                        | metre  |          0 |          159 |     0.9996 |     500000 |          0 |
| EPSG:32658 | WGS 84 / UTM zone 58N                        | metre  |          0 |          165 |     0.9996 |     500000 |          0 |
| EPSG:32659 | WGS 84 / UTM zone 59N                        | metre  |          0 |          171 |     0.9996 |     500000 |          0 |
| EPSG:32660 | WGS 84 / UTM zone 60N                        | metre  |          0 |          177 |     0.9996 |     500000 |          0 |
| EPSG:32701 | WGS 84 / UTM zone 1S                         | metre  |          0 |         -177 |     0.9996 |     500000 |   10000000 |
| EPSG:32702 | WGS 84 / UTM zone 2S                         | metre  |          0 |         -171 |     0.9996 |     500000 |   10000000 |
| EPSG:32703 | WGS 84 / UTM zone 3S                         | metre  |          0 |         -165 |     0.9996 |     500000 |   10000000 |
| EPSG:32704 | WGS 84 / UTM zone 4S                         | metre  |          0 |         -159 |     0.9996 |     500000 |   10000000 |
| EPSG:32705 | WGS 84 / UTM zone 5S                         | metre  |          0 |         -153 |     0.9996 |     500000 |   10000000 |
| EPSG:32706 | WGS 84 / UTM zone 6S                         | metre  |          0 |         -147 |     0.9996 |     500000 |   10000000 |
| EPSG:32707 | WGS 84 / UTM zone 7S                         | metre  |          0 |         -141 |     0.9996 |     500000 |   10000000 |
| EPSG:32708 | WGS 84 / UTM zone 8S                         | metre  |          0 |         -135 |     0.9996 |     500000 |   10000000 |
| EPSG:32709 | WGS 84 / UTM zone 9S                         | metre  |          0 |         -129 |     0.9996 |     500000 |   10000000 |
| EPSG:32710 | WGS 84 / UTM zone 10S                        | metre  |          0 |         -123 |     0.9996 |     500000 |   10000000 |
| EPSG:32711 | WGS 84 / UTM zone 11S                        | metre  |          0 |         -117 |     0.9996 |     500000 |   10000000 |
| EPSG:32712 | WGS 84 / UTM zone 12S                        | metre  |          0 |         -111 |     0.9996 |     500000 |   10000000 |
| EPSG:32713 | WGS 84 / UTM zone 13S                        | metre  |          0 |         -105 |     0.9996 |     500000 |   10000000 |
| EPSG:32714 | WGS 84 / UTM zone 14S                        | metre  |          0 |          -99 |     0.9996 |     500000 |   10000000 |
| EPSG:32715 | WGS 84 / UTM zone 15S                        | metre  |          0 |          -93 |     0.9996 |     500000 |   10000000 |
| EPSG:32716 | WGS 84 / UTM zone 16S                        | metre  |          0 |          -87 |     0.9996 |     500000 |   10000000 |
| EPSG:32717 | WGS 84 / UTM zone 17S                        | metre  |          0 |          -81 |     0.9996 |     500000 |   10000000 |
| EPSG:32718 | WGS 84 / UTM zone 18S                        | metre  |          0 |          -75 |     0.9996 |     500000 |   10000000 |
| EPSG:32719 | WGS 84 / UTM zone 19S                        | metre  |          0 |          -69 |     0.9996 |     500000 |   10000000 |
| EPSG:32720 | WGS 84 / UTM zone 20S                        | metre  |          0 |          -63 |     0.9996 |     500000 |   10000000 |
| EPSG:32721 | WGS 84 / UTM zone 21S                        | metre  |          0 |          -57 |     0.9996 |     500000 |   10000000 |
| EPSG:32722 | WGS 84 / UTM zone 22S                        | metre  |          0 |          -51 |     0.9996 |     500000 |   10000000 |
| EPSG:32723 | WGS 84 / UTM zone 23S                        | metre  |          0 |          -45 |     0.9996 |     500000 |   10000000 |
| EPSG:32724 | WGS 84 / UTM zone 24S                        | metre  |          0 |          -39 |     0.9996 |     500000 |   10000000 |
| EPSG:32725 | WGS 84 / UTM zone 25S                        | metre  |          0 |          -33 |     0.9996 |     500000 |   10000000 |
| EPSG:32726 | WGS 84 / UTM zone 26S                        | metre  |          0 |          -27 |     0.9996 |     500000 |   10000000 |
| EPSG:32727 | WGS 84 / UTM zone 27S                        | metre  |          0 |          -21 |     0.9996 |     500000 |   10000000 |
| EPSG:32728 | WGS 84 / UTM zone 28S                        | metre  |          0 |          -15 |     0.9996 |     500000 |   10000000 |
| EPSG:32729 | WGS 84 / UTM zone 29S                        | metre  |          0 |           -9 |     0.9996 |     500000 |   10000000 |
| EPSG:32730 | WGS 84 / UTM zone 30S                        | metre  |          0 |           -3 |     0.9996 |     500000 |   10000000 |
| EPSG:32731 | WGS 84 / UTM zone 31S                        | metre  |          0 |            3 |     0.9996 |     500000 |   10000000 |
| EPSG:32732 | WGS 84 / UTM zone 32S                        | metre  |          0 |            9 |     0.9996 |     500000 |   10000000 |
| EPSG:32733 | WGS 84 / UTM zone 33S                        | metre  |          0 |           15 |     0.9996 |     500000 |   10000000 |
| EPSG:32734 | WGS 84 / UTM zone 34S                        | metre  |          0 |           21 |     0.9996 |     500000 |   10000000 |
| EPSG:32735 | WGS 84 / UTM zone 35S                        | metre  |          0 |           27 |     0.9996 |     500000 |   10000000 |
| EPSG:32736 | WGS 84 / UTM zone 36S                        | metre  |          0 |           33 |     0.9996 |     500000 |   10000000 |
| EPSG:32737 | WGS 84 / UTM zone 37S                        | metre  |          0 |           39 |     0.9996 |     500000 |   10000000 |
| EPSG:32738 | WGS 84 / UTM zone 38S                        | metre  |          0 |           45 |     0.9996 |     500000 |   10000000 |
| EPSG:32739 | WGS 84 / UTM zone 39S                        | metre  |          0 |           51 |     0.9996 |     500000 |   10000000 |
| EPSG:32740 | WGS 84 / UTM zone 40S                        | metre  |          0 |           57 |     0.9996 |     500000 |   10000000 |
| EPSG:32741 | WGS 84 / UTM zone 41S                        | metre  |          0 |           63 |     0.9996 |     500000 |   10000000 |
| EPSG:32742 | WGS 84 / UTM zone 42S                        | metre  |          0 |           69 |     0.9996 |     500000 |   10000000 |
| EPSG:32743 | WGS 84 / UTM zone 43S                        | metre  |          0 |           75 |     0.9996 |     500000 |   10000000 |
| EPSG:32744 | WGS 84 / UTM zone 44S                        | metre  |          0 |           81 |     0.9996 |     500000 |   10000000 |
| EPSG:32745 | WGS 84 / UTM zone 45S                        | metre  |          0 |           87 |     0.9996 |     500000 |   10000000 |
| EPSG:32746 | WGS 84 / UTM zone 46S                        | metre  |          0 |           93 |     0.9996 |     500000 |   10000000 |
| EPSG:32747 | WGS 84 / UTM zone 47S                        | metre  |          0 |           99 |     0.9996 |     500000 |   10000000 |
| EPSG:32748 | WGS 84 / UTM zone 48S                        | metre  |          0 |          105 |     0.9996 |     500000 |   10000000 |
| EPSG:32749 | WGS 84 / UTM zone 49S                        | metre  |          0 |          111 |     0.9996 |     500000 |   10000000 |
| EPSG:32750 | WGS 84 / UTM zone 50S                        | metre  |          0 |          117 |     0.9996 |     500000 |   10000000 |
| EPSG:32751 | WGS 84 / UTM zone 51S                        | metre  |          0 |          123 |     0.9996 |     500000 |   10000000 |
| EPSG:32752 | WGS 84 / UTM zone 52S                        | metre  |          0 |          129 |     0.9996 |     500000 |   10000000 |
| EPSG:32753 | WGS 84 / UTM zone 53S                        | metre  |          0 |          135 |     0.9996 |     500000 |   10000000 |
| EPSG:32754 | WGS 84 / UTM zone 54S                        | metre  |          0 |          141 |     0.9996 |     500000 |   10000000 |
| EPSG:32755 | WGS 84 / UTM zone 55S                        | metre  |          0 |          147 |     0.9996 |     500000 |   10000000 |
| EPSG:32756 | WGS 84 / UTM zone 56S                        | metre  |          0 |          153 |     0.9996 |     500000 |   10000000 |
| EPSG:32757 | WGS 84 / UTM zone 57S                        | metre  |          0 |          159 |     0.9996 |     500000 |   10000000 |
| EPSG:32758 | WGS 84 / UTM zone 58S                        | metre  |          0 |          165 |     0.9996 |     500000 |   10000000 |
| EPSG:32759 | WGS 84 / UTM zone 59S                        | metre  |          0 |          171 |     0.9996 |     500000 |   10000000 |
| EPSG:32760 | WGS 84 / UTM zone 60S                        | metre  |          0 |          177 |     0.9996 |     500000 |   10000000 |

#### Others

| EPSG ID    | CRS name                                                                | Unit                      |    Latitude of origin（°） |   Central meridian（°） |   Scale factor |         False easting（m） |          False northing（m） |
|:-----------|:--------------------------------------------------------------------------|:--------------------------|:------------|:-------------|:-----------|:-----------------|:------------------|
| EPSG:2000  | Anguilla 1957 / British West Indies Grid                                  | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2001  | Antigua 1943 / British West Indies Grid                                   | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2002  | Dominica 1945 / British West Indies Grid                                  | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2003  | Grenada 1953 / British West Indies Grid                                   | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2004  | Montserrat 1958 / British West Indies Grid                                | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2005  | St. Kitts 1955 / British West Indies Grid                                 | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2006  | St. Lucia 1955 / British West Indies Grid                                 | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2007  | St. Vincent 45 / British West Indies Grid                                 | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:2008  | NAD27(CGQ77) / SCoPQ zone 2                                               | metre                     |   0         |    -55.5     |   0.9999   | 304800           |       0           |
| EPSG:2009  | NAD27(CGQ77) / SCoPQ zone 3                                               | metre                     |   0         |    -58.5     |   0.9999   | 304800           |       0           |
| EPSG:2010  | NAD27(CGQ77) / SCoPQ zone 4                                               | metre                     |   0         |    -61.5     |   0.9999   | 304800           |       0           |
| EPSG:2011  | NAD27(CGQ77) / SCoPQ zone 5                                               | metre                     |   0         |    -64.5     |   0.9999   | 304800           |       0           |
| EPSG:2012  | NAD27(CGQ77) / SCoPQ zone 6                                               | metre                     |   0         |    -67.5     |   0.9999   | 304800           |       0           |
| EPSG:2013  | NAD27(CGQ77) / SCoPQ zone 7                                               | metre                     |   0         |    -70.5     |   0.9999   | 304800           |       0           |
| EPSG:2014  | NAD27(CGQ77) / SCoPQ zone 8                                               | metre                     |   0         |    -73.5     |   0.9999   | 304800           |       0           |
| EPSG:2015  | NAD27(CGQ77) / SCoPQ zone 9                                               | metre                     |   0         |    -76.5     |   0.9999   | 304800           |       0           |
| EPSG:2016  | NAD27(CGQ77) / SCoPQ zone 10                                              | metre                     |   0         |    -79.5     |   0.9999   | 304800           |       0           |
| EPSG:2017  | NAD27(76) / MTM zone 8                                                    | metre                     |   0         |    -73.5     |   0.9999   | 304800           |       0           |
| EPSG:2018  | NAD27(76) / MTM zone 9                                                    | metre                     |   0         |    -76.5     |   0.9999   | 304800           |       0           |
| EPSG:2019  | NAD27(76) / MTM zone 10                                                   | metre                     |   0         |    -79.5     |   0.9999   | 304800           |       0           |
| EPSG:2020  | NAD27(76) / MTM zone 11                                                   | metre                     |   0         |    -82.5     |   0.9999   | 304800           |       0           |
| EPSG:2021  | NAD27(76) / MTM zone 12                                                   | metre                     |   0         |    -81       |   0.9999   | 304800           |       0           |
| EPSG:2022  | NAD27(76) / MTM zone 13                                                   | metre                     |   0         |    -84       |   0.9999   | 304800           |       0           |
| EPSG:2023  | NAD27(76) / MTM zone 14                                                   | metre                     |   0         |    -87       |   0.9999   | 304800           |       0           |
| EPSG:2024  | NAD27(76) / MTM zone 15                                                   | metre                     |   0         |    -90       |   0.9999   | 304800           |       0           |
| EPSG:2025  | NAD27(76) / MTM zone 16                                                   | metre                     |   0         |    -93       |   0.9999   | 304800           |       0           |
| EPSG:2026  | NAD27(76) / MTM zone 17                                                   | metre                     |   0         |    -96       |   0.9999   | 304800           |       0           |
| EPSG:2039  | Israel 1993 / Israeli TM Grid                                             | metre                     |  31.7344    |     35.2045  |   1.00001  | 219530           |  626907           |
| EPSG:2068  | ELD79 / Libya zone 5                                                      | metre                     |   0         |      9       |   0.9999   | 200000           |       0           |
| EPSG:2069  | ELD79 / Libya zone 6                                                      | metre                     |   0         |     11       |   0.9999   | 200000           |       0           |
| EPSG:2070  | ELD79 / Libya zone 7                                                      | metre                     |   0         |     13       |   0.9999   | 200000           |       0           |
| EPSG:2071  | ELD79 / Libya zone 8                                                      | metre                     |   0         |     15       |   0.9999   | 200000           |       0           |
| EPSG:2072  | ELD79 / Libya zone 9                                                      | metre                     |   0         |     17       |   0.9999   | 200000           |       0           |
| EPSG:2073  | ELD79 / Libya zone 10                                                     | metre                     |   0         |     19       |   0.9999   | 200000           |       0           |
| EPSG:2074  | ELD79 / Libya zone 11                                                     | metre                     |   0         |     21       |   0.9999   | 200000           |       0           |
| EPSG:2075  | ELD79 / Libya zone 12                                                     | metre                     |   0         |     23       |   0.9999   | 200000           |       0           |
| EPSG:2076  | ELD79 / Libya zone 13                                                     | metre                     |   0         |     25       |   0.9999   | 200000           |       0           |
| EPSG:2081  | Chos Malal 1914 / Argentina 2                                             | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:2082  | Pampa del Castillo / Argentina 2                                          | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:2083  | Hito XVIII 1963 / Argentina 2                                             | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:2087  | ELD79 / TM 12 NE                                                          | metre                     |   0         |     12       |   0.9996   | 500000           |       0           |
| EPSG:2088  | Carthage / TM 11 NE                                                       | metre                     |   0         |     11       |   0.9996   | 500000           |       0           |
| EPSG:2093  | Hanoi 1972 / GK 106 NE                                                    | metre                     |   0         |    106       |   1        | 500000           |       0           |
| EPSG:2094  | WGS 72BE / TM 106 NE                                                      | metre                     |   0         |    106       |   0.9996   | 500000           |       0           |
| EPSG:2096  | Korean 1985 / East Belt                                                   | metre                     |  38         |    129       |   1        | 200000           |  500000           |
| EPSG:2097  | Korean 1985 / Central Belt                                                | metre                     |  38         |    127       |   1        | 200000           |  500000           |
| EPSG:2098  | Korean 1985 / West Belt                                                   | metre                     |  38         |    125       |   1        | 200000           |  500000           |
| EPSG:2100  | GGRS87 / Greek Grid                                                       | metre                     |   0         |     24       |   0.9996   | 500000           |       0           |
| EPSG:2105  | NZGD2000 / Mount Eden 2000                                                | metre                     | -36.8797    |    174.764   |   0.9999   | 400000           |  800000           |
| EPSG:2106  | NZGD2000 / Bay of Plenty 2000                                             | metre                     | -37.7611    |    176.466   |   1        | 400000           |  800000           |
| EPSG:2107  | NZGD2000 / Poverty Bay 2000                                               | metre                     | -38.6244    |    177.886   |   1        | 400000           |  800000           |
| EPSG:2108  | NZGD2000 / Hawkes Bay 2000                                                | metre                     | -39.6508    |    176.674   |   1        | 400000           |  800000           |
| EPSG:2109  | NZGD2000 / Taranaki 2000                                                  | metre                     | -39.1356    |    174.228   |   1        | 400000           |  800000           |
| EPSG:2110  | NZGD2000 / Tuhirangi 2000                                                 | metre                     | -39.5122    |    175.64    |   1        | 400000           |  800000           |
| EPSG:2111  | NZGD2000 / Wanganui 2000                                                  | metre                     | -40.2419    |    175.488   |   1        | 400000           |  800000           |
| EPSG:2112  | NZGD2000 / Wairarapa 2000                                                 | metre                     | -40.9253    |    175.647   |   1        | 400000           |  800000           |
| EPSG:2113  | NZGD2000 / Wellington 2000                                                | metre                     | -41.3011    |    174.776   |   1        | 400000           |  800000           |
| EPSG:2114  | NZGD2000 / Collingwood 2000                                               | metre                     | -40.7147    |    172.672   |   1        | 400000           |  800000           |
| EPSG:2115  | NZGD2000 / Nelson 2000                                                    | metre                     | -41.2744    |    173.299   |   1        | 400000           |  800000           |
| EPSG:2116  | NZGD2000 / Karamea 2000                                                   | metre                     | -41.2897    |    172.109   |   1        | 400000           |  800000           |
| EPSG:2117  | NZGD2000 / Buller 2000                                                    | metre                     | -41.8106    |    171.581   |   1        | 400000           |  800000           |
| EPSG:2118  | NZGD2000 / Grey 2000                                                      | metre                     | -42.3336    |    171.55    |   1        | 400000           |  800000           |
| EPSG:2119  | NZGD2000 / Amuri 2000                                                     | metre                     | -42.6889    |    173.01    |   1        | 400000           |  800000           |
| EPSG:2120  | NZGD2000 / Marlborough 2000                                               | metre                     | -41.5444    |    173.802   |   1        | 400000           |  800000           |
| EPSG:2121  | NZGD2000 / Hokitika 2000                                                  | metre                     | -42.8861    |    170.98    |   1        | 400000           |  800000           |
| EPSG:2122  | NZGD2000 / Okarito 2000                                                   | metre                     | -43.11      |    170.261   |   1        | 400000           |  800000           |
| EPSG:2123  | NZGD2000 / Jacksons Bay 2000                                              | metre                     | -43.9778    |    168.606   |   1        | 400000           |  800000           |
| EPSG:2124  | NZGD2000 / Mount Pleasant 2000                                            | metre                     | -43.5906    |    172.727   |   1        | 400000           |  800000           |
| EPSG:2125  | NZGD2000 / Gawler 2000                                                    | metre                     | -43.7486    |    171.361   |   1        | 400000           |  800000           |
| EPSG:2126  | NZGD2000 / Timaru 2000                                                    | metre                     | -44.4019    |    171.057   |   1        | 400000           |  800000           |
| EPSG:2127  | NZGD2000 / Lindis Peak 2000                                               | metre                     | -44.735     |    169.468   |   1        | 400000           |  800000           |
| EPSG:2128  | NZGD2000 / Mount Nicholas 2000                                            | metre                     | -45.1328    |    168.399   |   1        | 400000           |  800000           |
| EPSG:2129  | NZGD2000 / Mount York 2000                                                | metre                     | -45.5636    |    167.739   |   1        | 400000           |  800000           |
| EPSG:2130  | NZGD2000 / Observation Point 2000                                         | metre                     | -45.8161    |    170.628   |   1        | 400000           |  800000           |
| EPSG:2131  | NZGD2000 / North Taieri 2000                                              | metre                     | -45.8614    |    170.282   |   0.99996  | 400000           |  800000           |
| EPSG:2132  | NZGD2000 / Bluff 2000                                                     | metre                     | -46.6       |    168.343   |   1        | 400000           |  800000           |
| EPSG:2136  | Accra / Ghana National Grid                                               | Gold Coast foot           |   4.66667   |     -1       |   0.99975  | 274320           |       0           |
| EPSG:2137  | Accra / TM 1 NW                                                           | metre                     |   0         |     -1       |   0.9996   | 500000           |       0           |
| EPSG:2139  | NAD83(CSRS) / SCoPQ zone 2                                                | metre                     |   0         |    -55.5     |   0.9999   | 304800           |       0           |
| EPSG:2140  | NAD83(CSRS) / MTM zone 3                                                  | metre                     |   0         |    -58.5     |   0.9999   | 304800           |       0           |
| EPSG:2141  | NAD83(CSRS) / MTM zone 4                                                  | metre                     |   0         |    -61.5     |   0.9999   | 304800           |       0           |
| EPSG:2142  | NAD83(CSRS) / MTM zone 5                                                  | metre                     |   0         |    -64.5     |   0.9999   | 304800           |       0           |
| EPSG:2143  | NAD83(CSRS) / MTM zone 6                                                  | metre                     |   0         |    -67.5     |   0.9999   | 304800           |       0           |
| EPSG:2144  | NAD83(CSRS) / MTM zone 7                                                  | metre                     |   0         |    -70.5     |   0.9999   | 304800           |       0           |
| EPSG:2145  | NAD83(CSRS) / MTM zone 8                                                  | metre                     |   0         |    -73.5     |   0.9999   | 304800           |       0           |
| EPSG:2146  | NAD83(CSRS) / MTM zone 9                                                  | metre                     |   0         |    -76.5     |   0.9999   | 304800           |       0           |
| EPSG:2147  | NAD83(CSRS) / MTM zone 10                                                 | metre                     |   0         |    -79.5     |   0.9999   | 304800           |       0           |
| EPSG:2157  | IRENET95 / Irish Transverse Mercator                                      | metre                     |  53.5       |     -8       |   0.99982  | 600000           |  750000           |
| EPSG:2159  | Sierra Leone 1924 / New Colony Grid                                       | Gold Coast foot           |   6.66667   |    -12       |   1        | 152400           |       0           |
| EPSG:2160  | Sierra Leone 1924 / New War Office Grid                                   | Gold Coast foot           |   6.66667   |    -12       |   1        | 243840           |  182880           |
| EPSG:2164  | Locodjo 1965 / TM 5 NW                                                    | metre                     |   0         |     -5       |   0.9996   | 500000           |       0           |
| EPSG:2165  | Abidjan 1987 / TM 5 NW                                                    | metre                     |   0         |     -5       |   0.9996   | 500000           |       0           |
| EPSG:2170  | MGI 1901 / Slovenia Grid                                                  | metre                     |   0         |     15       |   0.9999   | 500000           |       0           |
| EPSG:2175  | Pulkovo 1942(58) / Poland zone V                                          | metre                     |   0         |     18.9583  |   0.999983 | 237000           |      -4.7e+06     |
| EPSG:2176  | ETRF2000-PL / CS2000/15                                                   | metre                     |   0         |     15       |   0.999923 |      5.5e+06     |       0           |
| EPSG:2177  | ETRF2000-PL / CS2000/18                                                   | metre                     |   0         |     18       |   0.999923 |      6.5e+06     |       0           |
| EPSG:2178  | ETRF2000-PL / CS2000/21                                                   | metre                     |   0         |     21       |   0.999923 |      7.5e+06     |       0           |
| EPSG:2179  | ETRF2000-PL / CS2000/24                                                   | metre                     |   0         |     24       |   0.999923 |      8.5e+06     |       0           |
| EPSG:2180  | ETRF2000-PL / CS92                                                        | metre                     |   0         |     19       |   0.9993   | 500000           |      -5.3e+06     |
| EPSG:2193  | NZGD2000 / New Zealand Transverse Mercator 2000                           | metre                     |   0         |    173       |   0.9996   |      1.6e+06     |       1e+07       |
| EPSG:2196  | ETRS89 / Kp2000 Jutland                                                   | metre                     |   0         |      9.5     |   0.99995  | 200000           |       0           |
| EPSG:2197  | ETRS89 / Kp2000 Zealand                                                   | metre                     |   0         |     12       |   0.99995  | 500000           |       0           |
| EPSG:2198  | ETRS89 / Kp2000 Bornholm                                                  | metre                     |   0         |     15       |   1        | 900000           |       0           |
| EPSG:2213  | ETRS89 / TM 30 NE                                                         | metre                     |   0         |     30       |   0.9996   | 500000           |       0           |
| EPSG:2214  | Douala 1948 / AEF west                                                    | metre                     |   0         |     10.5     |   0.999    |      1e+06       |       1e+06       |
| EPSG:2222  | NAD83 / Arizona East (ft)                                                 | foot                      |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:2223  | NAD83 / Arizona Central (ft)                                              | foot                      |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:2224  | NAD83 / Arizona West (ft)                                                 | foot                      |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:2235  | NAD83 / Delaware (ftUS)                                                   | US survey foot            |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:2236  | NAD83 / Florida East (ftUS)                                               | US survey foot            |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:2237  | NAD83 / Florida West (ftUS)                                               | US survey foot            |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:2239  | NAD83 / Georgia East (ftUS)                                               | US survey foot            |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:2240  | NAD83 / Georgia West (ftUS)                                               | US survey foot            |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:2241  | NAD83 / Idaho East (ftUS)                                                 | US survey foot            |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:2242  | NAD83 / Idaho Central (ftUS)                                              | US survey foot            |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:2243  | NAD83 / Idaho West (ftUS)                                                 | US survey foot            |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:2244  | NAD83 / Indiana East (ftUS)                                               | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:2245  | NAD83 / Indiana West (ftUS)                                               | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:2254  | NAD83 / Mississippi East (ftUS)                                           | US survey foot            |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:2255  | NAD83 / Mississippi West (ftUS)                                           | US survey foot            |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:2257  | NAD83 / New Mexico East (ftUS)                                            | US survey foot            |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:2258  | NAD83 / New Mexico Central (ftUS)                                         | US survey foot            |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:2259  | NAD83 / New Mexico West (ftUS)                                            | US survey foot            |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:2260  | NAD83 / New York East (ftUS)                                              | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:2261  | NAD83 / New York Central (ftUS)                                           | US survey foot            |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:2262  | NAD83 / New York West (ftUS)                                              | US survey foot            |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:2294  | ATS77 / MTM Nova Scotia zone 4                                            | metre                     |   0         |    -61.5     |   0.9999   |      4.5e+06     |       0           |
| EPSG:2295  | ATS77 / MTM Nova Scotia zone 5                                            | metre                     |   0         |    -64.5     |   0.9999   |      5.5e+06     |       0           |
| EPSG:2308  | Batavia / TM 109 SE                                                       | metre                     |   0         |    109       |   0.9996   | 500000           |       1e+07       |
| EPSG:2309  | WGS 84 / TM 116 SE                                                        | metre                     |   0         |    116       |   0.9996   | 500000           |       1e+07       |
| EPSG:2310  | WGS 84 / TM 132 SE                                                        | metre                     |   0         |    132       |   0.9996   | 500000           |       1e+07       |
| EPSG:2311  | WGS 84 / TM 6 NE                                                          | metre                     |   0         |      6       |   0.9996   | 500000           |       0           |
| EPSG:2319  | ED50 / TM27                                                               | metre                     |   0         |     27       |   1        | 500000           |       0           |
| EPSG:2320  | ED50 / TM30                                                               | metre                     |   0         |     30       |   1        | 500000           |       0           |
| EPSG:2321  | ED50 / TM33                                                               | metre                     |   0         |     33       |   1        | 500000           |       0           |
| EPSG:2322  | ED50 / TM36                                                               | metre                     |   0         |     36       |   1        | 500000           |       0           |
| EPSG:2323  | ED50 / TM39                                                               | metre                     |   0         |     39       |   1        | 500000           |       0           |
| EPSG:2324  | ED50 / TM42                                                               | metre                     |   0         |     42       |   1        | 500000           |       0           |
| EPSG:2325  | ED50 / TM45                                                               | metre                     |   0         |     45       |   1        | 500000           |       0           |
| EPSG:2326  | Hong Kong 1980 Grid System                                                | metre                     |  22.3121    |    114.179   |   1        | 836694           |  819070           |
| EPSG:2391  | KKJ / Finland zone 1                                                      | metre                     |   0         |     21       |   1        |      1.5e+06     |       0           |
| EPSG:2392  | KKJ / Finland zone 2                                                      | metre                     |   0         |     24       |   1        |      2.5e+06     |       0           |
| EPSG:2393  | KKJ / Finland Uniform Coordinate System                                   | metre                     |   0         |     27       |   1        |      3.5e+06     |       0           |
| EPSG:2394  | KKJ / Finland zone 4                                                      | metre                     |   0         |     30       |   1        |      4.5e+06     |       0           |
| EPSG:2400  | RT90 2.5 gon V                                                            | metre                     |   0         |     15.8083  |   1        |      1.5e+06     |       0           |
| EPSG:2443  | JGD2000 / Japan Plane Rectangular CS I                                    | metre                     |  33         |    129.5     |   0.9999   |      0           |       0           |
| EPSG:2444  | JGD2000 / Japan Plane Rectangular CS II                                   | metre                     |  33         |    131       |   0.9999   |      0           |       0           |
| EPSG:2445  | JGD2000 / Japan Plane Rectangular CS III                                  | metre                     |  36         |    132.167   |   0.9999   |      0           |       0           |
| EPSG:2446  | JGD2000 / Japan Plane Rectangular CS IV                                   | metre                     |  33         |    133.5     |   0.9999   |      0           |       0           |
| EPSG:2447  | JGD2000 / Japan Plane Rectangular CS V                                    | metre                     |  36         |    134.333   |   0.9999   |      0           |       0           |
| EPSG:2448  | JGD2000 / Japan Plane Rectangular CS VI                                   | metre                     |  36         |    136       |   0.9999   |      0           |       0           |
| EPSG:2449  | JGD2000 / Japan Plane Rectangular CS VII                                  | metre                     |  36         |    137.167   |   0.9999   |      0           |       0           |
| EPSG:2450  | JGD2000 / Japan Plane Rectangular CS VIII                                 | metre                     |  36         |    138.5     |   0.9999   |      0           |       0           |
| EPSG:2451  | JGD2000 / Japan Plane Rectangular CS IX                                   | metre                     |  36         |    139.833   |   0.9999   |      0           |       0           |
| EPSG:2452  | JGD2000 / Japan Plane Rectangular CS X                                    | metre                     |  40         |    140.833   |   0.9999   |      0           |       0           |
| EPSG:2453  | JGD2000 / Japan Plane Rectangular CS XI                                   | metre                     |  44         |    140.25    |   0.9999   |      0           |       0           |
| EPSG:2454  | JGD2000 / Japan Plane Rectangular CS XII                                  | metre                     |  44         |    142.25    |   0.9999   |      0           |       0           |
| EPSG:2455  | JGD2000 / Japan Plane Rectangular CS XIII                                 | metre                     |  44         |    144.25    |   0.9999   |      0           |       0           |
| EPSG:2456  | JGD2000 / Japan Plane Rectangular CS XIV                                  | metre                     |  26         |    142       |   0.9999   |      0           |       0           |
| EPSG:2457  | JGD2000 / Japan Plane Rectangular CS XV                                   | metre                     |  26         |    127.5     |   0.9999   |      0           |       0           |
| EPSG:2458  | JGD2000 / Japan Plane Rectangular CS XVI                                  | metre                     |  26         |    124       |   0.9999   |      0           |       0           |
| EPSG:2459  | JGD2000 / Japan Plane Rectangular CS XVII                                 | metre                     |  26         |    131       |   0.9999   |      0           |       0           |
| EPSG:2460  | JGD2000 / Japan Plane Rectangular CS XVIII                                | metre                     |  20         |    136       |   0.9999   |      0           |       0           |
| EPSG:2461  | JGD2000 / Japan Plane Rectangular CS XIX                                  | metre                     |  26         |    154       |   0.9999   |      0           |       0           |
| EPSG:2600  | LKS94 / Lithuania TM                                                      | metre                     |   0         |     24       |   0.9998   | 500000           |       0           |
| EPSG:2759  | NAD83(HARN) / Alabama East                                                | metre                     |  30.5       |    -85.8333  |   0.99996  | 200000           |       0           |
| EPSG:2760  | NAD83(HARN) / Alabama West                                                | metre                     |  30         |    -87.5     |   0.999933 | 600000           |       0           |
| EPSG:2761  | NAD83(HARN) / Arizona East                                                | metre                     |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:2762  | NAD83(HARN) / Arizona Central                                             | metre                     |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:2763  | NAD83(HARN) / Arizona West                                                | metre                     |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:2776  | NAD83(HARN) / Delaware                                                    | metre                     |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:2777  | NAD83(HARN) / Florida East                                                | metre                     |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:2778  | NAD83(HARN) / Florida West                                                | metre                     |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:2780  | NAD83(HARN) / Georgia East                                                | metre                     |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:2781  | NAD83(HARN) / Georgia West                                                | metre                     |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:2782  | NAD83(HARN) / Hawaii zone 1                                               | metre                     |  18.8333    |   -155.5     |   0.999967 | 500000           |       0           |
| EPSG:2783  | NAD83(HARN) / Hawaii zone 2                                               | metre                     |  20.3333    |   -156.667   |   0.999967 | 500000           |       0           |
| EPSG:2784  | NAD83(HARN) / Hawaii zone 3                                               | metre                     |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:2785  | NAD83(HARN) / Hawaii zone 4                                               | metre                     |  21.8333    |   -159.5     |   0.99999  | 500000           |       0           |
| EPSG:2786  | NAD83(HARN) / Hawaii zone 5                                               | metre                     |  21.6667    |   -160.167   |   1        | 500000           |       0           |
| EPSG:2787  | NAD83(HARN) / Idaho East                                                  | metre                     |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:2788  | NAD83(HARN) / Idaho Central                                               | metre                     |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:2789  | NAD83(HARN) / Idaho West                                                  | metre                     |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:2790  | NAD83(HARN) / Illinois East                                               | metre                     |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:2791  | NAD83(HARN) / Illinois West                                               | metre                     |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:2792  | NAD83(HARN) / Indiana East                                                | metre                     |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:2793  | NAD83(HARN) / Indiana West                                                | metre                     |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:2802  | NAD83(HARN) / Maine East                                                  | metre                     |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:2803  | NAD83(HARN) / Maine West                                                  | metre                     |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:2813  | NAD83(HARN) / Mississippi East                                            | metre                     |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:2814  | NAD83(HARN) / Mississippi West                                            | metre                     |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:2815  | NAD83(HARN) / Missouri East                                               | metre                     |  35.8333    |    -90.5     |   0.999933 | 250000           |       0           |
| EPSG:2816  | NAD83(HARN) / Missouri Central                                            | metre                     |  35.8333    |    -92.5     |   0.999933 | 500000           |       0           |
| EPSG:2817  | NAD83(HARN) / Missouri West                                               | metre                     |  36.1667    |    -94.5     |   0.999941 | 850000           |       0           |
| EPSG:2820  | NAD83(HARN) / Nevada East                                                 | metre                     |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:2821  | NAD83(HARN) / Nevada Central                                              | metre                     |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:2822  | NAD83(HARN) / Nevada West                                                 | metre                     |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:2823  | NAD83(HARN) / New Hampshire                                               | metre                     |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:2824  | NAD83(HARN) / New Jersey                                                  | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:2825  | NAD83(HARN) / New Mexico East                                             | metre                     |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:2826  | NAD83(HARN) / New Mexico Central                                          | metre                     |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:2827  | NAD83(HARN) / New Mexico West                                             | metre                     |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:2828  | NAD83(HARN) / New York East                                               | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:2829  | NAD83(HARN) / New York Central                                            | metre                     |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:2830  | NAD83(HARN) / New York West                                               | metre                     |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:2840  | NAD83(HARN) / Rhode Island                                                | metre                     |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:2852  | NAD83(HARN) / Vermont                                                     | metre                     |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:2862  | NAD83(HARN) / Wyoming East                                                | metre                     |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:2863  | NAD83(HARN) / Wyoming East Central                                        | metre                     |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:2864  | NAD83(HARN) / Wyoming West Central                                        | metre                     |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:2865  | NAD83(HARN) / Wyoming West                                                | metre                     |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:2867  | NAD83(HARN) / Arizona East (ft)                                           | foot                      |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:2868  | NAD83(HARN) / Arizona Central (ft)                                        | foot                      |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:2869  | NAD83(HARN) / Arizona West (ft)                                           | foot                      |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:2880  | NAD83(HARN) / Delaware (ftUS)                                             | US survey foot            |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:2881  | NAD83(HARN) / Florida East (ftUS)                                         | US survey foot            |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:2882  | NAD83(HARN) / Florida West (ftUS)                                         | US survey foot            |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:2884  | NAD83(HARN) / Georgia East (ftUS)                                         | US survey foot            |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:2885  | NAD83(HARN) / Georgia West (ftUS)                                         | US survey foot            |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:2886  | NAD83(HARN) / Idaho East (ftUS)                                           | US survey foot            |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:2887  | NAD83(HARN) / Idaho Central (ftUS)                                        | US survey foot            |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:2888  | NAD83(HARN) / Idaho West (ftUS)                                           | US survey foot            |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:2889  | NAD83(HARN) / Indiana East (ftUS)                                         | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:2890  | NAD83(HARN) / Indiana West (ftUS)                                         | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:2899  | NAD83(HARN) / Mississippi East (ftUS)                                     | US survey foot            |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:2900  | NAD83(HARN) / Mississippi West (ftUS)                                     | US survey foot            |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:2902  | NAD83(HARN) / New Mexico East (ftUS)                                      | US survey foot            |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:2903  | NAD83(HARN) / New Mexico Central (ftUS)                                   | US survey foot            |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:2904  | NAD83(HARN) / New Mexico West (ftUS)                                      | US survey foot            |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:2905  | NAD83(HARN) / New York East (ftUS)                                        | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:2906  | NAD83(HARN) / New York Central (ftUS)                                     | US survey foot            |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:2907  | NAD83(HARN) / New York West (ftUS)                                        | US survey foot            |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:2931  | Beduaram / TM 13 NE                                                       | metre                     |   0         |     13       |   0.9996   | 500000           |       0           |
| EPSG:2932  | QND95 / Qatar National Grid                                               | metre                     |  24.45      |     51.2167  |   0.99999  | 200000           |  300000           |
| EPSG:2935  | Pulkovo 1942 / CS63 zone A1                                               | metre                     |   0.116667  |     41.5333  |   1        |      1.3e+06     |       0           |
| EPSG:2936  | Pulkovo 1942 / CS63 zone A2                                               | metre                     |   0.116667  |     44.5333  |   1        |      2.3e+06     |       0           |
| EPSG:2937  | Pulkovo 1942 / CS63 zone A3                                               | metre                     |   0.116667  |     47.5333  |   1        |      3.3e+06     |       0           |
| EPSG:2938  | Pulkovo 1942 / CS63 zone A4                                               | metre                     |   0.116667  |     50.5333  |   1        |      4.3e+06     |       0           |
| EPSG:2939  | Pulkovo 1942 / CS63 zone K2                                               | metre                     |   0.133333  |     50.7667  |   1        |      2.3e+06     |       0           |
| EPSG:2940  | Pulkovo 1942 / CS63 zone K3                                               | metre                     |   0.133333  |     53.7667  |   1        |      3.3e+06     |       0           |
| EPSG:2941  | Pulkovo 1942 / CS63 zone K4                                               | metre                     |   0.133333  |     56.7667  |   1        |      4.3e+06     |       0           |
| EPSG:2944  | NAD83(CSRS) / SCoPQ zone 2                                                | metre                     |   0         |    -55.5     |   0.9999   | 304800           |       0           |
| EPSG:2945  | NAD83(CSRS) / MTM zone 3                                                  | metre                     |   0         |    -58.5     |   0.9999   | 304800           |       0           |
| EPSG:2946  | NAD83(CSRS) / MTM zone 4                                                  | metre                     |   0         |    -61.5     |   0.9999   | 304800           |       0           |
| EPSG:2947  | NAD83(CSRS) / MTM zone 5                                                  | metre                     |   0         |    -64.5     |   0.9999   | 304800           |       0           |
| EPSG:2948  | NAD83(CSRS) / MTM zone 6                                                  | metre                     |   0         |    -67.5     |   0.9999   | 304800           |       0           |
| EPSG:2949  | NAD83(CSRS) / MTM zone 7                                                  | metre                     |   0         |    -70.5     |   0.9999   | 304800           |       0           |
| EPSG:2950  | NAD83(CSRS) / MTM zone 8                                                  | metre                     |   0         |    -73.5     |   0.9999   | 304800           |       0           |
| EPSG:2951  | NAD83(CSRS) / MTM zone 9                                                  | metre                     |   0         |    -76.5     |   0.9999   | 304800           |       0           |
| EPSG:2952  | NAD83(CSRS) / MTM zone 10                                                 | metre                     |   0         |    -79.5     |   0.9999   | 304800           |       0           |
| EPSG:2965  | NAD83 / Indiana East (ftUS)                                               | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:2966  | NAD83 / Indiana West (ftUS)                                               | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:2967  | NAD83(HARN) / Indiana East (ftUS)                                         | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:2968  | NAD83(HARN) / Indiana West (ftUS)                                         | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:2990  | Reunion 1947 / TM Reunion                                                 | metre                     | -21.1167    |     55.5333  |   1        | 160000           |   50000           |
| EPSG:3003  | Monte Mario / Italy zone 1                                                | metre                     |   0         |      9       |   0.9996   |      1.5e+06     |       0           |
| EPSG:3004  | Monte Mario / Italy zone 2                                                | metre                     |   0         |     15       |   0.9996   |      2.52e+06    |       0           |
| EPSG:3006  | SWEREF99 TM                                                               | metre                     |   0         |     15       |   0.9996   | 500000           |       0           |
| EPSG:3007  | SWEREF99 12 00                                                            | metre                     |   0         |     12       |   1        | 150000           |       0           |
| EPSG:3008  | SWEREF99 13 30                                                            | metre                     |   0         |     13.5     |   1        | 150000           |       0           |
| EPSG:3009  | SWEREF99 15 00                                                            | metre                     |   0         |     15       |   1        | 150000           |       0           |
| EPSG:3010  | SWEREF99 16 30                                                            | metre                     |   0         |     16.5     |   1        | 150000           |       0           |
| EPSG:3011  | SWEREF99 18 00                                                            | metre                     |   0         |     18       |   1        | 150000           |       0           |
| EPSG:3012  | SWEREF99 14 15                                                            | metre                     |   0         |     14.25    |   1        | 150000           |       0           |
| EPSG:3013  | SWEREF99 15 45                                                            | metre                     |   0         |     15.75    |   1        | 150000           |       0           |
| EPSG:3014  | SWEREF99 17 15                                                            | metre                     |   0         |     17.25    |   1        | 150000           |       0           |
| EPSG:3015  | SWEREF99 18 45                                                            | metre                     |   0         |     18.75    |   1        | 150000           |       0           |
| EPSG:3016  | SWEREF99 20 15                                                            | metre                     |   0         |     20.25    |   1        | 150000           |       0           |
| EPSG:3017  | SWEREF99 21 45                                                            | metre                     |   0         |     21.75    |   1        | 150000           |       0           |
| EPSG:3018  | SWEREF99 23 15                                                            | metre                     |   0         |     23.25    |   1        | 150000           |       0           |
| EPSG:3019  | RT90 7.5 gon V                                                            | metre                     |   0         |     11.3083  |   1        |      1.5e+06     |       0           |
| EPSG:3020  | RT90 5 gon V                                                              | metre                     |   0         |     13.5583  |   1        |      1.5e+06     |       0           |
| EPSG:3021  | RT90 2.5 gon V                                                            | metre                     |   0         |     15.8083  |   1        |      1.5e+06     |       0           |
| EPSG:3022  | RT90 0 gon                                                                | metre                     |   0         |     18.0583  |   1        |      1.5e+06     |       0           |
| EPSG:3023  | RT90 2.5 gon O                                                            | metre                     |   0         |     20.3083  |   1        |      1.5e+06     |       0           |
| EPSG:3024  | RT90 5 gon O                                                              | metre                     |   0         |     22.5583  |   1        |      1.5e+06     |       0           |
| EPSG:3025  | RT38 7.5 gon V                                                            | metre                     |   0         |     11.3083  |   1        |      1.5e+06     |       0           |
| EPSG:3026  | RT38 5 gon V                                                              | metre                     |   0         |     13.5583  |   1        |      1.5e+06     |       0           |
| EPSG:3027  | RT38 2.5 gon V                                                            | metre                     |   0         |     15.8083  |   1        |      1.5e+06     |       0           |
| EPSG:3028  | RT38 0 gon                                                                | metre                     |   0         |     18.0583  |   1        |      1.5e+06     |       0           |
| EPSG:3029  | RT38 2.5 gon O                                                            | metre                     |   0         |     20.3083  |   1        |      1.5e+06     |       0           |
| EPSG:3030  | RT38 5 gon O                                                              | metre                     |   0         |     22.5583  |   1        |      1.5e+06     |       0           |
| EPSG:3038  | ETRS89 / TM26                                                             | metre                     |   0         |    -27       |   0.9996   | 500000           |       0           |
| EPSG:3039  | ETRS89 / TM27                                                             | metre                     |   0         |    -21       |   0.9996   | 500000           |       0           |
| EPSG:3050  | ETRS89 / TM38                                                             | metre                     |   0         |     45       |   0.9996   | 500000           |       0           |
| EPSG:3051  | ETRS89 / TM39                                                             | metre                     |   0         |     51       |   0.9996   | 500000           |       0           |
| EPSG:3058  | Helle 1954 / Jan Mayen Grid                                               | metre                     |   0         |     -8.5     |   1        |  50000           |      -7.8e+06     |
| EPSG:3059  | LKS92 / Latvia TM                                                         | metre                     |   0         |     24       |   0.9996   | 500000           |      -6e+06       |
| EPSG:3066  | ED50 / Jordan TM                                                          | metre                     |   0         |     37       |   0.9998   | 500000           |      -3e+06       |
| EPSG:3067  | ETRS89 / TM35FIN(E,N)                                                     | metre                     |   0         |     27       |   0.9996   | 500000           |       0           |
| EPSG:3069  | NAD27 / Wisconsin Transverse Mercator                                     | metre                     |   0         |    -90       |   0.9996   | 500000           |      -4.5e+06     |
| EPSG:3070  | NAD83 / Wisconsin Transverse Mercator                                     | metre                     |   0         |    -90       |   0.9996   | 520000           |      -4.48e+06    |
| EPSG:3071  | NAD83(HARN) / Wisconsin Transverse Mercator                               | metre                     |   0         |    -90       |   0.9996   | 520000           |      -4.48e+06    |
| EPSG:3072  | NAD83 / Maine CS2000 East                                                 | metre                     |  43.8333    |    -67.875   |   0.99998  | 700000           |       0           |
| EPSG:3073  | NAD83 / Maine CS2000 Central                                              | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:3074  | NAD83 / Maine CS2000 West                                                 | metre                     |  42.8333    |    -70.375   |   0.99998  | 300000           |       0           |
| EPSG:3075  | NAD83(HARN) / Maine CS2000 East                                           | metre                     |  43.8333    |    -67.875   |   0.99998  | 700000           |       0           |
| EPSG:3076  | NAD83(HARN) / Maine CS2000 Central                                        | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:3077  | NAD83(HARN) / Maine CS2000 West                                           | metre                     |  42.8333    |    -70.375   |   0.99998  | 300000           |       0           |
| EPSG:3106  | Gulshan 303 / TM 90 NE                                                    | metre                     |   0         |     90       |   0.9996   | 500000           |       0           |
| EPSG:3108  | ETRS89 / Guernsey Grid                                                    | metre                     |  49.5       |     -2.41667 |   0.999997 |  47000           |   50000           |
| EPSG:3109  | ETRS89 / Jersey Transverse Mercator                                       | metre                     |  49.225     |     -2.135   |   1        |  40000           |   70000           |
| EPSG:3113  | GDA94 / BCSG02                                                            | metre                     | -28         |    153       |   0.99999  |  50000           |  100000           |
| EPSG:3114  | MAGNA-SIRGAS / Colombia Far West zone                                     | metre                     |   4.5962    |    -80.0775  |   1        |      1e+06       |       1e+06       |
| EPSG:3115  | MAGNA-SIRGAS / Colombia West zone                                         | metre                     |   4.5962    |    -77.0775  |   1        |      1e+06       |       1e+06       |
| EPSG:3116  | MAGNA-SIRGAS / Colombia Bogota zone                                       | metre                     |   4.5962    |    -74.0775  |   1        |      1e+06       |       1e+06       |
| EPSG:3117  | MAGNA-SIRGAS / Colombia East Central zone                                 | metre                     |   4.5962    |    -71.0775  |   1        |      1e+06       |       1e+06       |
| EPSG:3118  | MAGNA-SIRGAS / Colombia East zone                                         | metre                     |   4.5962    |    -68.0775  |   1        |      1e+06       |       1e+06       |
| EPSG:3119  | Douala 1948 / AEF west                                                    | metre                     |   0         |     10.5     |   0.999    |      1e+06       |       1e+06       |
| EPSG:3121  | PRS92 / Philippines zone 1                                                | metre                     |   0         |    117       |   0.99995  | 500000           |       0           |
| EPSG:3122  | PRS92 / Philippines zone 2                                                | metre                     |   0         |    119       |   0.99995  | 500000           |       0           |
| EPSG:3123  | PRS92 / Philippines zone 3                                                | metre                     |   0         |    121       |   0.99995  | 500000           |       0           |
| EPSG:3124  | PRS92 / Philippines zone 4                                                | metre                     |   0         |    123       |   0.99995  | 500000           |       0           |
| EPSG:3125  | PRS92 / Philippines zone 5                                                | metre                     |   0         |    125       |   0.99995  | 500000           |       0           |
| EPSG:3126  | ETRS89 / ETRS-GK19FIN                                                     | metre                     |   0         |     19       |   1        | 500000           |       0           |
| EPSG:3127  | ETRS89 / ETRS-GK20FIN                                                     | metre                     |   0         |     20       |   1        | 500000           |       0           |
| EPSG:3128  | ETRS89 / ETRS-GK21FIN                                                     | metre                     |   0         |     21       |   1        | 500000           |       0           |
| EPSG:3129  | ETRS89 / ETRS-GK22FIN                                                     | metre                     |   0         |     22       |   1        | 500000           |       0           |
| EPSG:3130  | ETRS89 / ETRS-GK23FIN                                                     | metre                     |   0         |     23       |   1        | 500000           |       0           |
| EPSG:3131  | ETRS89 / ETRS-GK24FIN                                                     | metre                     |   0         |     24       |   1        | 500000           |       0           |
| EPSG:3132  | ETRS89 / ETRS-GK25FIN                                                     | metre                     |   0         |     25       |   1        | 500000           |       0           |
| EPSG:3133  | ETRS89 / ETRS-GK26FIN                                                     | metre                     |   0         |     26       |   1        | 500000           |       0           |
| EPSG:3134  | ETRS89 / ETRS-GK27FIN                                                     | metre                     |   0         |     27       |   1        | 500000           |       0           |
| EPSG:3135  | ETRS89 / ETRS-GK28FIN                                                     | metre                     |   0         |     28       |   1        | 500000           |       0           |
| EPSG:3136  | ETRS89 / ETRS-GK29FIN                                                     | metre                     |   0         |     29       |   1        | 500000           |       0           |
| EPSG:3137  | ETRS89 / ETRS-GK30FIN                                                     | metre                     |   0         |     30       |   1        | 500000           |       0           |
| EPSG:3138  | ETRS89 / ETRS-GK31FIN                                                     | metre                     |   0         |     31       |   1        | 500000           |       0           |
| EPSG:3143  | Fiji 1986 / Fiji Map Grid                                                 | metre                     | -17         |    178.75    |   0.99985  |      2e+06       |       4e+06       |
| EPSG:3152  | ST74                                                                      | metre                     |   0         |     18.0578  |   0.999994 | 100178           |      -6.50061e+06 |
| EPSG:3176  | Indian 1960 / TM 106 NE                                                   | metre                     |   0         |    106       |   0.9996   | 500000           |       0           |
| EPSG:3177  | LGD2006 / Libya TM                                                        | metre                     |   0         |     17       |   0.9965   |      1e+06       |       0           |
| EPSG:3190  | LGD2006 / Libya TM zone 5                                                 | metre                     |   0         |      9       |   0.99995  | 200000           |       0           |
| EPSG:3191  | LGD2006 / Libya TM zone 6                                                 | metre                     |   0         |     11       |   0.99995  | 200000           |       0           |
| EPSG:3192  | LGD2006 / Libya TM zone 7                                                 | metre                     |   0         |     13       |   0.99995  | 200000           |       0           |
| EPSG:3193  | LGD2006 / Libya TM zone 8                                                 | metre                     |   0         |     15       |   0.99995  | 200000           |       0           |
| EPSG:3194  | LGD2006 / Libya TM zone 9                                                 | metre                     |   0         |     17       |   0.99995  | 200000           |       0           |
| EPSG:3195  | LGD2006 / Libya TM zone 10                                                | metre                     |   0         |     19       |   0.99995  | 200000           |       0           |
| EPSG:3196  | LGD2006 / Libya TM zone 11                                                | metre                     |   0         |     21       |   0.99995  | 200000           |       0           |
| EPSG:3197  | LGD2006 / Libya TM zone 12                                                | metre                     |   0         |     23       |   0.99995  | 200000           |       0           |
| EPSG:3198  | LGD2006 / Libya TM zone 13                                                | metre                     |   0         |     25       |   0.99995  | 200000           |       0           |
| EPSG:3315  | Katanga 1955 / Katanga TM                                                 | metre                     |  -9         |     26       |   0.9998   |      0           |       0           |
| EPSG:3316  | Kasai 1953 / Congo TM zone 22                                             | metre                     |   0         |     22       |   0.9999   | 500000           |       1e+07       |
| EPSG:3317  | Kasai 1953 / Congo TM zone 24                                             | metre                     |   0         |     24       |   0.9999   | 500000           |       1e+07       |
| EPSG:3318  | IGC 1962 / Congo TM zone 12                                               | metre                     |   0         |     12       |   0.9999   | 500000           |       1e+07       |
| EPSG:3319  | IGC 1962 / Congo TM zone 14                                               | metre                     |   0         |     14       |   0.9999   | 500000           |       1e+07       |
| EPSG:3320  | IGC 1962 / Congo TM zone 16                                               | metre                     |   0         |     16       |   0.9999   | 500000           |       1e+07       |
| EPSG:3321  | IGC 1962 / Congo TM zone 18                                               | metre                     |   0         |     18       |   0.9999   | 500000           |       1e+07       |
| EPSG:3322  | IGC 1962 / Congo TM zone 20                                               | metre                     |   0         |     20       |   0.9999   | 500000           |       1e+07       |
| EPSG:3323  | IGC 1962 / Congo TM zone 22                                               | metre                     |   0         |     22       |   0.9999   | 500000           |       1e+07       |
| EPSG:3324  | IGC 1962 / Congo TM zone 24                                               | metre                     |   0         |     24       |   0.9999   | 500000           |       1e+07       |
| EPSG:3325  | IGC 1962 / Congo TM zone 26                                               | metre                     |   0         |     26       |   0.9999   | 500000           |       1e+07       |
| EPSG:3326  | IGC 1962 / Congo TM zone 28                                               | metre                     |   0         |     28       |   0.9999   | 500000           |       1e+07       |
| EPSG:3327  | IGC 1962 / Congo TM zone 30                                               | metre                     |   0         |     30       |   0.9999   | 500000           |       1e+07       |
| EPSG:3339  | IGCB 1955 / Congo TM zone 12                                              | metre                     |   0         |     12       |   0.9999   | 500000           |       1e+07       |
| EPSG:3340  | IGCB 1955 / Congo TM zone 14                                              | metre                     |   0         |     14       |   0.9999   | 500000           |       1e+07       |
| EPSG:3341  | IGCB 1955 / Congo TM zone 16                                              | metre                     |   0         |     16       |   0.9999   | 500000           |       1e+07       |
| EPSG:3346  | LKS94 / Lithuania TM                                                      | metre                     |   0         |     24       |   0.9998   | 500000           |       0           |
| EPSG:3350  | Pulkovo 1942 / CS63 zone C0                                               | metre                     |   0.1       |     21.95    |   1        | 250000           |       0           |
| EPSG:3351  | Pulkovo 1942 / CS63 zone C1                                               | metre                     |   0.1       |     24.95    |   1        |      1.25e+06    |       0           |
| EPSG:3352  | Pulkovo 1942 / CS63 zone C2                                               | metre                     |   0.1       |     27.95    |   1        |      2.25e+06    |       0           |
| EPSG:3355  | Egypt Gulf of Suez S-650 TL / Red Belt                                    | metre                     |  30         |     31       |   1        | 615000           |  810000           |
| EPSG:3356  | Grand Cayman National Grid 1959                                           | foot                      |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:3357  | Sister Islands National Grid 1961                                         | foot                      |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:3386  | KKJ / Finland zone 0                                                      | metre                     |   0         |     18       |   1        | 500000           |       0           |
| EPSG:3387  | KKJ / Finland zone 5                                                      | metre                     |   0         |     33       |   1        |      5.5e+06     |       0           |
| EPSG:3400  | NAD83 / Alberta 10-TM (Forest)                                            | metre                     |   0         |   -115       |   0.9992   | 500000           |       0           |
| EPSG:3401  | NAD83 / Alberta 10-TM (Resource)                                          | metre                     |   0         |   -115       |   0.9992   |      0           |       0           |
| EPSG:3402  | NAD83(CSRS) / Alberta 10-TM (Forest)                                      | metre                     |   0         |   -115       |   0.9992   | 500000           |       0           |
| EPSG:3403  | NAD83(CSRS) / Alberta 10-TM (Resource)                                    | metre                     |   0         |   -115       |   0.9992   |      0           |       0           |
| EPSG:3414  | SVY21 / Singapore TM                                                      | metre                     |   1.36667   |    103.833   |   1        |  28001.6         |   38744.6         |
| EPSG:3421  | NAD83 / Nevada East (ftUS)                                                | US survey foot            |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:3422  | NAD83 / Nevada Central (ftUS)                                             | US survey foot            |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:3423  | NAD83 / Nevada West (ftUS)                                                | US survey foot            |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:3424  | NAD83 / New Jersey (ftUS)                                                 | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3429  | NAD83(HARN) / Nevada East (ftUS)                                          | US survey foot            |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:3430  | NAD83(HARN) / Nevada Central (ftUS)                                       | US survey foot            |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:3431  | NAD83(HARN) / Nevada West (ftUS)                                          | US survey foot            |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:3432  | NAD83(HARN) / New Jersey (ftUS)                                           | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3435  | NAD83 / Illinois East (ftUS)                                              | US survey foot            |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:3436  | NAD83 / Illinois West (ftUS)                                              | US survey foot            |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:3437  | NAD83 / New Hampshire (ftUS)                                              | US survey foot            |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:3438  | NAD83 / Rhode Island (ftUS)                                               | US survey foot            |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:3443  | NAD83(HARN) / Illinois East (ftUS)                                        | US survey foot            |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:3444  | NAD83(HARN) / Illinois West (ftUS)                                        | US survey foot            |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:3445  | NAD83(HARN) / New Hampshire (ftUS)                                        | US survey foot            |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:3446  | NAD83(HARN) / Rhode Island (ftUS)                                         | US survey foot            |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:3460  | Fiji 1986 / Fiji Map Grid                                                 | metre                     | -17         |    178.75    |   0.99985  |      2e+06       |       4e+06       |
| EPSG:3463  | NAD83 / Maine CS2000 Central                                              | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:3464  | NAD83(HARN) / Maine CS2000 Central                                        | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:3465  | NAD83(NSRS2007) / Alabama East                                            | metre                     |  30.5       |    -85.8333  |   0.99996  | 200000           |       0           |
| EPSG:3466  | NAD83(NSRS2007) / Alabama West                                            | metre                     |  30         |    -87.5     |   0.999933 | 600000           |       0           |
| EPSG:3469  | NAD83(NSRS2007) / Alaska zone 2                                           | metre                     |  54         |   -142       |   0.9999   | 500000           |       0           |
| EPSG:3470  | NAD83(NSRS2007) / Alaska zone 3                                           | metre                     |  54         |   -146       |   0.9999   | 500000           |       0           |
| EPSG:3471  | NAD83(NSRS2007) / Alaska zone 4                                           | metre                     |  54         |   -150       |   0.9999   | 500000           |       0           |
| EPSG:3472  | NAD83(NSRS2007) / Alaska zone 5                                           | metre                     |  54         |   -154       |   0.9999   | 500000           |       0           |
| EPSG:3473  | NAD83(NSRS2007) / Alaska zone 6                                           | metre                     |  54         |   -158       |   0.9999   | 500000           |       0           |
| EPSG:3474  | NAD83(NSRS2007) / Alaska zone 7                                           | metre                     |  54         |   -162       |   0.9999   | 500000           |       0           |
| EPSG:3475  | NAD83(NSRS2007) / Alaska zone 8                                           | metre                     |  54         |   -166       |   0.9999   | 500000           |       0           |
| EPSG:3476  | NAD83(NSRS2007) / Alaska zone 9                                           | metre                     |  54         |   -170       |   0.9999   | 500000           |       0           |
| EPSG:3478  | NAD83(NSRS2007) / Arizona Central                                         | metre                     |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:3479  | NAD83(NSRS2007) / Arizona Central (ft)                                    | foot                      |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:3480  | NAD83(NSRS2007) / Arizona East                                            | metre                     |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:3481  | NAD83(NSRS2007) / Arizona East (ft)                                       | foot                      |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:3482  | NAD83(NSRS2007) / Arizona West                                            | metre                     |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:3483  | NAD83(NSRS2007) / Arizona West (ft)                                       | foot                      |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:3509  | NAD83(NSRS2007) / Delaware                                                | metre                     |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:3510  | NAD83(NSRS2007) / Delaware (ftUS)                                         | US survey foot            |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:3511  | NAD83(NSRS2007) / Florida East                                            | metre                     |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:3512  | NAD83(NSRS2007) / Florida East (ftUS)                                     | US survey foot            |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:3516  | NAD83(NSRS2007) / Florida West                                            | metre                     |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:3517  | NAD83(NSRS2007) / Florida West (ftUS)                                     | US survey foot            |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:3518  | NAD83(NSRS2007) / Georgia East                                            | metre                     |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:3519  | NAD83(NSRS2007) / Georgia East (ftUS)                                     | US survey foot            |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:3520  | NAD83(NSRS2007) / Georgia West                                            | metre                     |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:3521  | NAD83(NSRS2007) / Georgia West (ftUS)                                     | US survey foot            |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:3522  | NAD83(NSRS2007) / Idaho Central                                           | metre                     |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:3523  | NAD83(NSRS2007) / Idaho Central (ftUS)                                    | US survey foot            |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:3524  | NAD83(NSRS2007) / Idaho East                                              | metre                     |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:3525  | NAD83(NSRS2007) / Idaho East (ftUS)                                       | US survey foot            |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:3526  | NAD83(NSRS2007) / Idaho West                                              | metre                     |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:3527  | NAD83(NSRS2007) / Idaho West (ftUS)                                       | US survey foot            |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:3528  | NAD83(NSRS2007) / Illinois East                                           | metre                     |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:3529  | NAD83(NSRS2007) / Illinois East (ftUS)                                    | US survey foot            |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:3530  | NAD83(NSRS2007) / Illinois West                                           | metre                     |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:3531  | NAD83(NSRS2007) / Illinois West (ftUS)                                    | US survey foot            |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:3532  | NAD83(NSRS2007) / Indiana East                                            | metre                     |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:3533  | NAD83(NSRS2007) / Indiana East (ftUS)                                     | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:3534  | NAD83(NSRS2007) / Indiana West                                            | metre                     |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:3535  | NAD83(NSRS2007) / Indiana West (ftUS)                                     | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:3554  | NAD83(NSRS2007) / Maine CS2000 Central                                    | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:3555  | NAD83(NSRS2007) / Maine CS2000 East                                       | metre                     |  43.8333    |    -67.875   |   0.99998  | 700000           |       0           |
| EPSG:3556  | NAD83(NSRS2007) / Maine CS2000 West                                       | metre                     |  42.8333    |    -70.375   |   0.99998  | 300000           |       0           |
| EPSG:3557  | NAD83(NSRS2007) / Maine East                                              | metre                     |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:3558  | NAD83(NSRS2007) / Maine West                                              | metre                     |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:3561  | Old Hawaiian / Hawaii zone 1                                              | US survey foot            |  18.8333    |   -155.5     |   0.999967 | 152400           |       0           |
| EPSG:3562  | Old Hawaiian / Hawaii zone 2                                              | US survey foot            |  20.3333    |   -156.667   |   0.999967 | 152400           |       0           |
| EPSG:3563  | Old Hawaiian / Hawaii zone 3                                              | US survey foot            |  21.1667    |   -158       |   0.99999  | 152400           |       0           |
| EPSG:3564  | Old Hawaiian / Hawaii zone 4                                              | US survey foot            |  21.8333    |   -159.5     |   0.99999  | 152400           |       0           |
| EPSG:3565  | Old Hawaiian / Hawaii zone 5                                              | US survey foot            |  21.6667    |   -160.167   |   1        | 152400           |       0           |
| EPSG:3597  | NAD83(NSRS2007) / Mississippi East                                        | metre                     |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:3598  | NAD83(NSRS2007) / Mississippi East (ftUS)                                 | US survey foot            |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:3599  | NAD83(NSRS2007) / Mississippi West                                        | metre                     |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:3600  | NAD83(NSRS2007) / Mississippi West (ftUS)                                 | US survey foot            |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:3601  | NAD83(NSRS2007) / Missouri Central                                        | metre                     |  35.8333    |    -92.5     |   0.999933 | 500000           |       0           |
| EPSG:3602  | NAD83(NSRS2007) / Missouri East                                           | metre                     |  35.8333    |    -90.5     |   0.999933 | 250000           |       0           |
| EPSG:3603  | NAD83(NSRS2007) / Missouri West                                           | metre                     |  36.1667    |    -94.5     |   0.999941 | 850000           |       0           |
| EPSG:3607  | NAD83(NSRS2007) / Nevada Central                                          | metre                     |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:3608  | NAD83(NSRS2007) / Nevada Central (ftUS)                                   | US survey foot            |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:3609  | NAD83(NSRS2007) / Nevada East                                             | metre                     |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:3610  | NAD83(NSRS2007) / Nevada East (ftUS)                                      | US survey foot            |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:3611  | NAD83(NSRS2007) / Nevada West                                             | metre                     |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:3612  | NAD83(NSRS2007) / Nevada West (ftUS)                                      | US survey foot            |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:3613  | NAD83(NSRS2007) / New Hampshire                                           | metre                     |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:3614  | NAD83(NSRS2007) / New Hampshire (ftUS)                                    | US survey foot            |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:3615  | NAD83(NSRS2007) / New Jersey                                              | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3616  | NAD83(NSRS2007) / New Jersey (ftUS)                                       | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3617  | NAD83(NSRS2007) / New Mexico Central                                      | metre                     |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:3618  | NAD83(NSRS2007) / New Mexico Central (ftUS)                               | US survey foot            |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:3619  | NAD83(NSRS2007) / New Mexico East                                         | metre                     |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:3620  | NAD83(NSRS2007) / New Mexico East (ftUS)                                  | US survey foot            |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:3621  | NAD83(NSRS2007) / New Mexico West                                         | metre                     |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:3622  | NAD83(NSRS2007) / New Mexico West (ftUS)                                  | US survey foot            |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:3623  | NAD83(NSRS2007) / New York Central                                        | metre                     |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:3624  | NAD83(NSRS2007) / New York Central (ftUS)                                 | US survey foot            |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:3625  | NAD83(NSRS2007) / New York East                                           | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3626  | NAD83(NSRS2007) / New York East (ftUS)                                    | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:3629  | NAD83(NSRS2007) / New York West                                           | metre                     |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:3630  | NAD83(NSRS2007) / New York West (ftUS)                                    | US survey foot            |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:3653  | NAD83(NSRS2007) / Rhode Island                                            | metre                     |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:3654  | NAD83(NSRS2007) / Rhode Island (ftUS)                                     | US survey foot            |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:3684  | NAD83(NSRS2007) / Vermont                                                 | metre                     |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:3701  | NAD83(NSRS2007) / Wisconsin Transverse Mercator                           | metre                     |   0         |    -90       |   0.9996   | 520000           |      -4.48e+06    |
| EPSG:3702  | NAD83(NSRS2007) / Wyoming East                                            | metre                     |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:3703  | NAD83(NSRS2007) / Wyoming East Central                                    | metre                     |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:3704  | NAD83(NSRS2007) / Wyoming West Central                                    | metre                     |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:3705  | NAD83(NSRS2007) / Wyoming West                                            | metre                     |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:3727  | Reunion 1947 / TM Reunion                                                 | metre                     | -21.1167    |     55.5333  |   1        | 160000           |   50000           |
| EPSG:3730  | NAD83(NSRS2007) / Wyoming East (ftUS)                                     | US survey foot            |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:3731  | NAD83(NSRS2007) / Wyoming East Central (ftUS)                             | US survey foot            |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:3732  | NAD83(NSRS2007) / Wyoming West Central (ftUS)                             | US survey foot            |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:3733  | NAD83(NSRS2007) / Wyoming West (ftUS)                                     | US survey foot            |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:3736  | NAD83 / Wyoming East (ftUS)                                               | US survey foot            |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:3737  | NAD83 / Wyoming East Central (ftUS)                                       | US survey foot            |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:3738  | NAD83 / Wyoming West Central (ftUS)                                       | US survey foot            |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:3739  | NAD83 / Wyoming West (ftUS)                                               | US survey foot            |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:3755  | NAD83(HARN) / Wyoming East (ftUS)                                         | US survey foot            |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:3756  | NAD83(HARN) / Wyoming East Central (ftUS)                                 | US survey foot            |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:3757  | NAD83(HARN) / Wyoming West Central (ftUS)                                 | US survey foot            |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:3758  | NAD83(HARN) / Wyoming West (ftUS)                                         | US survey foot            |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:3759  | NAD83 / Hawaii zone 3 (ftUS)                                              | US survey foot            |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:3760  | NAD83(HARN) / Hawaii zone 3 (ftUS)                                        | US survey foot            |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:3763  | ETRS89 / Portugal TM06                                                    | metre                     |  39.6683    |     -8.13311 |   1        |      0           |       0           |
| EPSG:3764  | NZGD2000 / Chatham Island Circuit 2000                                    | metre                     | -44         |   -176.5     |   1        | 400000           |  800000           |
| EPSG:3765  | HTRS96 / Croatia TM                                                       | metre                     |   0         |     16.5     |   0.9999   | 500000           |       0           |
| EPSG:3770  | BDA2000 / Bermuda 2000 National Grid                                      | metre                     |  32         |    -64.75    |   1        | 550000           |  100000           |
| EPSG:3771  | NAD27 / Alberta 3TM ref merid 111 W                                       | metre                     |   0         |   -111       |   0.9999   |      0           |       0           |
| EPSG:3772  | NAD27 / Alberta 3TM ref merid 114 W                                       | metre                     |   0         |   -114       |   0.9999   |      0           |       0           |
| EPSG:3773  | NAD27 / Alberta 3TM ref merid 117 W                                       | metre                     |   0         |   -117       |   0.9999   |      0           |       0           |
| EPSG:3774  | NAD27 / Alberta 3TM ref merid 120 W                                       | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3775  | NAD83 / Alberta 3TM ref merid 111 W                                       | metre                     |   0         |   -111       |   0.9999   |      0           |       0           |
| EPSG:3776  | NAD83 / Alberta 3TM ref merid 114 W                                       | metre                     |   0         |   -114       |   0.9999   |      0           |       0           |
| EPSG:3777  | NAD83 / Alberta 3TM ref merid 117 W                                       | metre                     |   0         |   -117       |   0.9999   |      0           |       0           |
| EPSG:3778  | NAD83 / Alberta 3TM ref merid 120 W                                       | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3779  | NAD83(CSRS) / Alberta 3TM ref merid 111 W                                 | metre                     |   0         |   -111       |   0.9999   |      0           |       0           |
| EPSG:3780  | NAD83(CSRS) / Alberta 3TM ref merid 114 W                                 | metre                     |   0         |   -114       |   0.9999   |      0           |       0           |
| EPSG:3781  | NAD83(CSRS) / Alberta 3TM ref merid 117 W                                 | metre                     |   0         |   -117       |   0.9999   |      0           |       0           |
| EPSG:3782  | NAD83(CSRS) / Alberta 3TM ref merid 120 W                                 | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3783  | Pitcairn 2006 / Pitcairn TM 2006                                          | metre                     | -25.0686    |   -130.113   |   1        |  14200           |   15500           |
| EPSG:3787  | MGI 1901 / Slovene National Grid                                          | metre                     |   0         |     15       |   0.9999   | 500000           |      -5e+06       |
| EPSG:3788  | NZGD2000 / Auckland Islands TM 2000                                       | metre                     |   0         |    166       |   1        |      3.5e+06     |       1e+07       |
| EPSG:3789  | NZGD2000 / Campbell Island TM 2000                                        | metre                     |   0         |    169       |   1        |      3.5e+06     |       1e+07       |
| EPSG:3790  | NZGD2000 / Antipodes Islands TM 2000                                      | metre                     |   0         |    179       |   1        |      3.5e+06     |       1e+07       |
| EPSG:3791  | NZGD2000 / Raoul Island TM 2000                                           | metre                     |   0         |   -178       |   1        |      3.5e+06     |       1e+07       |
| EPSG:3793  | NZGD2000 / Chatham Islands TM 2000                                        | metre                     |   0         |   -176.5     |   1        |      3.5e+06     |       1e+07       |
| EPSG:3794  | Slovenia 1996 / Slovene National Grid                                     | metre                     |   0         |     15       |   0.9999   | 500000           |      -5e+06       |
| EPSG:3800  | NAD27 / Alberta 3TM ref merid 120 W                                       | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3801  | NAD83 / Alberta 3TM ref merid 120 W                                       | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3802  | NAD83(CSRS) / Alberta 3TM ref merid 120 W                                 | metre                     |   0         |   -120       |   0.9999   |      0           |       0           |
| EPSG:3814  | NAD83 / Mississippi TM                                                    | metre                     |  32.5       |    -89.75    |   0.999834 | 500000           |       1.3e+06     |
| EPSG:3815  | NAD83(HARN) / Mississippi TM                                              | metre                     |  32.5       |    -89.75    |   0.999834 | 500000           |       1.3e+06     |
| EPSG:3816  | NAD83(NSRS2007) / Mississippi TM                                          | metre                     |  32.5       |    -89.75    |   0.999834 | 500000           |       1.3e+06     |
| EPSG:3825  | TWD97 / TM2 zone 119                                                      | metre                     |   0         |    119       |   0.9999   | 250000           |       0           |
| EPSG:3826  | TWD97 / TM2 zone 121                                                      | metre                     |   0         |    121       |   0.9999   | 250000           |       0           |
| EPSG:3827  | TWD67 / TM2 zone 119                                                      | metre                     |   0         |    119       |   0.9999   | 250000           |       0           |
| EPSG:3828  | TWD67 / TM2 zone 121                                                      | metre                     |   0         |    121       |   0.9999   | 250000           |       0           |
| EPSG:3845  | SWEREF99 / RT90 7.5 gon V emulation                                       | metre                     |   0         |     11.3063  |   1.00001  |      1.50003e+06 |    -667.282       |
| EPSG:3846  | SWEREF99 / RT90 5 gon V emulation                                         | metre                     |   0         |     13.5563  |   1.00001  |      1.50004e+06 |    -667.13        |
| EPSG:3847  | SWEREF99 / RT90 2.5 gon V emulation                                       | metre                     |   0         |     15.8063  |   1.00001  |      1.50006e+06 |    -667.711       |
| EPSG:3848  | SWEREF99 / RT90 0 gon emulation                                           | metre                     |   0         |     18.0563  |   1.00001  |      1.50008e+06 |    -668.844       |
| EPSG:3849  | SWEREF99 / RT90 2.5 gon O emulation                                       | metre                     |   0         |     20.3063  |   1.00001  |      1.5001e+06  |    -670.706       |
| EPSG:3850  | SWEREF99 / RT90 5 gon O emulation                                         | metre                     |   0         |     22.5563  |   1        |      1.50012e+06 |    -672.557       |
| EPSG:3854  | County ST74                                                               | metre                     |   0         |     18.0579  |   0.999995 | 100183           |      -6.50062e+06 |
| EPSG:3873  | ETRS89 / GK19FIN                                                          | metre                     |   0         |     19       |   1        |      1.95e+07    |       0           |
| EPSG:3874  | ETRS89 / GK20FIN                                                          | metre                     |   0         |     20       |   1        |      2.05e+07    |       0           |
| EPSG:3875  | ETRS89 / GK21FIN                                                          | metre                     |   0         |     21       |   1        |      2.15e+07    |       0           |
| EPSG:3876  | ETRS89 / GK22FIN                                                          | metre                     |   0         |     22       |   1        |      2.25e+07    |       0           |
| EPSG:3877  | ETRS89 / GK23FIN                                                          | metre                     |   0         |     23       |   1        |      2.35e+07    |       0           |
| EPSG:3878  | ETRS89 / GK24FIN                                                          | metre                     |   0         |     24       |   1        |      2.45e+07    |       0           |
| EPSG:3879  | ETRS89 / GK25FIN                                                          | metre                     |   0         |     25       |   1        |      2.55e+07    |       0           |
| EPSG:3880  | ETRS89 / GK26FIN                                                          | metre                     |   0         |     26       |   1        |      2.65e+07    |       0           |
| EPSG:3881  | ETRS89 / GK27FIN                                                          | metre                     |   0         |     27       |   1        |      2.75e+07    |       0           |
| EPSG:3882  | ETRS89 / GK28FIN                                                          | metre                     |   0         |     28       |   1        |      2.85e+07    |       0           |
| EPSG:3883  | ETRS89 / GK29FIN                                                          | metre                     |   0         |     29       |   1        |      2.95e+07    |       0           |
| EPSG:3884  | ETRS89 / GK30FIN                                                          | metre                     |   0         |     30       |   1        |      3.05e+07    |       0           |
| EPSG:3885  | ETRS89 / GK31FIN                                                          | metre                     |   0         |     31       |   1        |      3.15e+07    |       0           |
| EPSG:3893  | ED50 / Iraq National Grid                                                 | metre                     |  29.0263    |     46.5     |   0.9994   | 800000           |       0           |
| EPSG:3907  | MGI 1901 / Balkans zone 5                                                 | metre                     |   0         |     15       |   0.9999   |      5.5e+06     |       0           |
| EPSG:3908  | MGI 1901 / Balkans zone 6                                                 | metre                     |   0         |     18       |   0.9999   |      6.5e+06     |       0           |
| EPSG:3909  | MGI 1901 / Balkans zone 7                                                 | metre                     |   0         |     21       |   0.9999   |      7.5e+06     |       0           |
| EPSG:3910  | MGI 1901 / Balkans zone 8                                                 | metre                     |   0         |     24       |   0.9999   |      8.5e+06     |       0           |
| EPSG:3911  | MGI 1901 / Slovenia Grid                                                  | metre                     |   0         |     15       |   0.9999   | 500000           |       0           |
| EPSG:3912  | MGI 1901 / Slovene National Grid                                          | metre                     |   0         |     15       |   0.9999   | 500000           |      -5e+06       |
| EPSG:3997  | WGS 84 / Dubai Local TM                                                   | metre                     |   0         |     55.3333  |   1        | 500000           |       0           |
| EPSG:4026  | MOLDREF99 / Moldova TM                                                    | metre                     |   0         |     28.4     |   0.99994  | 200000           |      -5e+06       |
| EPSG:4037  | WGS 84 / TMzn35N                                                          | metre                     |   0         |     27       |   0.9996   | 500000           |       0           |
| EPSG:4038  | WGS 84 / TMzn36N                                                          | metre                     |   0         |     33       |   0.9996   | 500000           |       0           |
| EPSG:4048  | RGRDC 2005 / Congo TM zone 12                                             | metre                     |   0         |     12       |   0.9999   | 500000           |       1e+07       |
| EPSG:4049  | RGRDC 2005 / Congo TM zone 14                                             | metre                     |   0         |     14       |   0.9999   | 500000           |       1e+07       |
| EPSG:4050  | RGRDC 2005 / Congo TM zone 16                                             | metre                     |   0         |     16       |   0.9999   | 500000           |       1e+07       |
| EPSG:4051  | RGRDC 2005 / Congo TM zone 18                                             | metre                     |   0         |     18       |   0.9999   | 500000           |       1e+07       |
| EPSG:4056  | RGRDC 2005 / Congo TM zone 20                                             | metre                     |   0         |     20       |   0.9999   | 500000           |       1e+07       |
| EPSG:4057  | RGRDC 2005 / Congo TM zone 22                                             | metre                     |   0         |     22       |   0.9999   | 500000           |       1e+07       |
| EPSG:4058  | RGRDC 2005 / Congo TM zone 24                                             | metre                     |   0         |     24       |   0.9999   | 500000           |       1e+07       |
| EPSG:4059  | RGRDC 2005 / Congo TM zone 26                                             | metre                     |   0         |     26       |   0.9999   | 500000           |       1e+07       |
| EPSG:4060  | RGRDC 2005 / Congo TM zone 28                                             | metre                     |   0         |     28       |   0.9999   | 500000           |       1e+07       |
| EPSG:4093  | ETRS89 / DKTM1                                                            | metre                     |   0         |      9       |   0.99998  | 200000           |      -5e+06       |
| EPSG:4094  | ETRS89 / DKTM2                                                            | metre                     |   0         |     10       |   0.99998  | 400000           |      -5e+06       |
| EPSG:4095  | ETRS89 / DKTM3                                                            | metre                     |   0         |     11.75    |   0.99998  | 600000           |      -5e+06       |
| EPSG:4096  | ETRS89 / DKTM4                                                            | metre                     |   0         |     15       |   1        | 800000           |      -5e+06       |
| EPSG:4217  | NAD83 / BLM 59N (ftUS)                                                    | US survey foot            |   0         |    171       |   0.9996   | 500000           |       0           |
| EPSG:4399  | NAD27 / BLM 59N (ftUS)                                                    | US survey foot            |   0         |    171       |   0.9996   | 500000           |       0           |
| EPSG:4400  | NAD27 / BLM 60N (ftUS)                                                    | US survey foot            |   0         |    177       |   0.9996   | 500000           |       0           |
| EPSG:4401  | NAD27 / BLM 1N (ftUS)                                                     | US survey foot            |   0         |   -177       |   0.9996   | 500000           |       0           |
| EPSG:4402  | NAD27 / BLM 2N (ftUS)                                                     | US survey foot            |   0         |   -171       |   0.9996   | 500000           |       0           |
| EPSG:4403  | NAD27 / BLM 3N (ftUS)                                                     | US survey foot            |   0         |   -165       |   0.9996   | 500000           |       0           |
| EPSG:4404  | NAD27 / BLM 4N (ftUS)                                                     | US survey foot            |   0         |   -159       |   0.9996   | 500000           |       0           |
| EPSG:4405  | NAD27 / BLM 5N (ftUS)                                                     | US survey foot            |   0         |   -153       |   0.9996   | 500000           |       0           |
| EPSG:4406  | NAD27 / BLM 6N (ftUS)                                                     | US survey foot            |   0         |   -147       |   0.9996   | 500000           |       0           |
| EPSG:4407  | NAD27 / BLM 7N (ftUS)                                                     | US survey foot            |   0         |   -141       |   0.9996   | 500000           |       0           |
| EPSG:4408  | NAD27 / BLM 8N (ftUS)                                                     | US survey foot            |   0         |   -135       |   0.9996   | 500000           |       0           |
| EPSG:4409  | NAD27 / BLM 9N (ftUS)                                                     | US survey foot            |   0         |   -129       |   0.9996   | 500000           |       0           |
| EPSG:4410  | NAD27 / BLM 10N (ftUS)                                                    | US survey foot            |   0         |   -123       |   0.9996   | 500000           |       0           |
| EPSG:4411  | NAD27 / BLM 11N (ftUS)                                                    | US survey foot            |   0         |   -117       |   0.9996   | 500000           |       0           |
| EPSG:4412  | NAD27 / BLM 12N (ftUS)                                                    | US survey foot            |   0         |   -111       |   0.9996   | 500000           |       0           |
| EPSG:4413  | NAD27 / BLM 13N (ftUS)                                                    | US survey foot            |   0         |   -105       |   0.9996   | 500000           |       0           |
| EPSG:4414  | NAD83(HARN) / Guam Map Grid                                               | metre                     |  13.5       |    144.75    |   1        | 100000           |  200000           |
| EPSG:4418  | NAD27 / BLM 18N (ftUS)                                                    | US survey foot            |   0         |    -75       |   0.9996   | 500000           |       0           |
| EPSG:4419  | NAD27 / BLM 19N (ftUS)                                                    | US survey foot            |   0         |    -69       |   0.9996   | 500000           |       0           |
| EPSG:4420  | NAD83 / BLM 60N (ftUS)                                                    | US survey foot            |   0         |    177       |   0.9996   | 500000           |       0           |
| EPSG:4421  | NAD83 / BLM 1N (ftUS)                                                     | US survey foot            |   0         |   -177       |   0.9996   | 500000           |       0           |
| EPSG:4422  | NAD83 / BLM 2N (ftUS)                                                     | US survey foot            |   0         |   -171       |   0.9996   | 500000           |       0           |
| EPSG:4423  | NAD83 / BLM 3N (ftUS)                                                     | US survey foot            |   0         |   -165       |   0.9996   | 500000           |       0           |
| EPSG:4424  | NAD83 / BLM 4N (ftUS)                                                     | US survey foot            |   0         |   -159       |   0.9996   | 500000           |       0           |
| EPSG:4425  | NAD83 / BLM 5N (ftUS)                                                     | US survey foot            |   0         |   -153       |   0.9996   | 500000           |       0           |
| EPSG:4426  | NAD83 / BLM 6N (ftUS)                                                     | US survey foot            |   0         |   -147       |   0.9996   | 500000           |       0           |
| EPSG:4427  | NAD83 / BLM 7N (ftUS)                                                     | US survey foot            |   0         |   -141       |   0.9996   | 500000           |       0           |
| EPSG:4428  | NAD83 / BLM 8N (ftUS)                                                     | US survey foot            |   0         |   -135       |   0.9996   | 500000           |       0           |
| EPSG:4429  | NAD83 / BLM 9N (ftUS)                                                     | US survey foot            |   0         |   -129       |   0.9996   | 500000           |       0           |
| EPSG:4430  | NAD83 / BLM 10N (ftUS)                                                    | US survey foot            |   0         |   -123       |   0.9996   | 500000           |       0           |
| EPSG:4431  | NAD83 / BLM 11N (ftUS)                                                    | US survey foot            |   0         |   -117       |   0.9996   | 500000           |       0           |
| EPSG:4432  | NAD83 / BLM 12N (ftUS)                                                    | US survey foot            |   0         |   -111       |   0.9996   | 500000           |       0           |
| EPSG:4433  | NAD83 / BLM 13N (ftUS)                                                    | US survey foot            |   0         |   -105       |   0.9996   | 500000           |       0           |
| EPSG:4438  | NAD83 / BLM 18N (ftUS)                                                    | US survey foot            |   0         |    -75       |   0.9996   | 500000           |       0           |
| EPSG:4439  | NAD83 / BLM 19N (ftUS)                                                    | US survey foot            |   0         |    -69       |   0.9996   | 500000           |       0           |
| EPSG:4855  | ETRS89 / NTM zone 5                                                       | metre                     |  58         |      5.5     |   1        | 100000           |       1e+06       |
| EPSG:4856  | ETRS89 / NTM zone 6                                                       | metre                     |  58         |      6.5     |   1        | 100000           |       1e+06       |
| EPSG:4857  | ETRS89 / NTM zone 7                                                       | metre                     |  58         |      7.5     |   1        | 100000           |       1e+06       |
| EPSG:4858  | ETRS89 / NTM zone 8                                                       | metre                     |  58         |      8.5     |   1        | 100000           |       1e+06       |
| EPSG:4859  | ETRS89 / NTM zone 9                                                       | metre                     |  58         |      9.5     |   1        | 100000           |       1e+06       |
| EPSG:4860  | ETRS89 / NTM zone 10                                                      | metre                     |  58         |     10.5     |   1        | 100000           |       1e+06       |
| EPSG:4861  | ETRS89 / NTM zone 11                                                      | metre                     |  58         |     11.5     |   1        | 100000           |       1e+06       |
| EPSG:4862  | ETRS89 / NTM zone 12                                                      | metre                     |  58         |     12.5     |   1        | 100000           |       1e+06       |
| EPSG:4863  | ETRS89 / NTM zone 13                                                      | metre                     |  58         |     13.5     |   1        | 100000           |       1e+06       |
| EPSG:4864  | ETRS89 / NTM zone 14                                                      | metre                     |  58         |     14.5     |   1        | 100000           |       1e+06       |
| EPSG:4865  | ETRS89 / NTM zone 15                                                      | metre                     |  58         |     15.5     |   1        | 100000           |       1e+06       |
| EPSG:4866  | ETRS89 / NTM zone 16                                                      | metre                     |  58         |     16.5     |   1        | 100000           |       1e+06       |
| EPSG:4867  | ETRS89 / NTM zone 17                                                      | metre                     |  58         |     17.5     |   1        | 100000           |       1e+06       |
| EPSG:4868  | ETRS89 / NTM zone 18                                                      | metre                     |  58         |     18.5     |   1        | 100000           |       1e+06       |
| EPSG:4869  | ETRS89 / NTM zone 19                                                      | metre                     |  58         |     19.5     |   1        | 100000           |       1e+06       |
| EPSG:4870  | ETRS89 / NTM zone 20                                                      | metre                     |  58         |     20.5     |   1        | 100000           |       1e+06       |
| EPSG:4871  | ETRS89 / NTM zone 21                                                      | metre                     |  58         |     21.5     |   1        | 100000           |       1e+06       |
| EPSG:4872  | ETRS89 / NTM zone 22                                                      | metre                     |  58         |     22.5     |   1        | 100000           |       1e+06       |
| EPSG:4873  | ETRS89 / NTM zone 23                                                      | metre                     |  58         |     23.5     |   1        | 100000           |       1e+06       |
| EPSG:4874  | ETRS89 / NTM zone 24                                                      | metre                     |  58         |     24.5     |   1        | 100000           |       1e+06       |
| EPSG:4875  | ETRS89 / NTM zone 25                                                      | metre                     |  58         |     25.5     |   1        | 100000           |       1e+06       |
| EPSG:4876  | ETRS89 / NTM zone 26                                                      | metre                     |  58         |     26.5     |   1        | 100000           |       1e+06       |
| EPSG:4877  | ETRS89 / NTM zone 27                                                      | metre                     |  58         |     27.5     |   1        | 100000           |       1e+06       |
| EPSG:4878  | ETRS89 / NTM zone 28                                                      | metre                     |  58         |     28.5     |   1        | 100000           |       1e+06       |
| EPSG:4879  | ETRS89 / NTM zone 29                                                      | metre                     |  58         |     29.5     |   1        | 100000           |       1e+06       |
| EPSG:4880  | ETRS89 / NTM zone 30                                                      | metre                     |  58         |     30.5     |   1        | 100000           |       1e+06       |
| EPSG:5018  | Lisbon / Portuguese Grid New                                              | metre                     |  39.6667    |     -8.13191 |   1        |      0           |       0           |
| EPSG:5048  | ETRS89 / TM35FIN(N,E)                                                     | metre                     |   0         |     27       |   0.9996   | 500000           |       0           |
| EPSG:5105  | ETRS89 / NTM zone 5                                                       | metre                     |  58         |      5.5     |   1        | 100000           |       1e+06       |
| EPSG:5106  | ETRS89 / NTM zone 6                                                       | metre                     |  58         |      6.5     |   1        | 100000           |       1e+06       |
| EPSG:5107  | ETRS89 / NTM zone 7                                                       | metre                     |  58         |      7.5     |   1        | 100000           |       1e+06       |
| EPSG:5108  | ETRS89 / NTM zone 8                                                       | metre                     |  58         |      8.5     |   1        | 100000           |       1e+06       |
| EPSG:5109  | ETRS89 / NTM zone 9                                                       | metre                     |  58         |      9.5     |   1        | 100000           |       1e+06       |
| EPSG:5110  | ETRS89 / NTM zone 10                                                      | metre                     |  58         |     10.5     |   1        | 100000           |       1e+06       |
| EPSG:5111  | ETRS89 / NTM zone 11                                                      | metre                     |  58         |     11.5     |   1        | 100000           |       1e+06       |
| EPSG:5112  | ETRS89 / NTM zone 12                                                      | metre                     |  58         |     12.5     |   1        | 100000           |       1e+06       |
| EPSG:5113  | ETRS89 / NTM zone 13                                                      | metre                     |  58         |     13.5     |   1        | 100000           |       1e+06       |
| EPSG:5114  | ETRS89 / NTM zone 14                                                      | metre                     |  58         |     14.5     |   1        | 100000           |       1e+06       |
| EPSG:5115  | ETRS89 / NTM zone 15                                                      | metre                     |  58         |     15.5     |   1        | 100000           |       1e+06       |
| EPSG:5116  | ETRS89 / NTM zone 16                                                      | metre                     |  58         |     16.5     |   1        | 100000           |       1e+06       |
| EPSG:5117  | ETRS89 / NTM zone 17                                                      | metre                     |  58         |     17.5     |   1        | 100000           |       1e+06       |
| EPSG:5118  | ETRS89 / NTM zone 18                                                      | metre                     |  58         |     18.5     |   1        | 100000           |       1e+06       |
| EPSG:5119  | ETRS89 / NTM zone 19                                                      | metre                     |  58         |     19.5     |   1        | 100000           |       1e+06       |
| EPSG:5120  | ETRS89 / NTM zone 20                                                      | metre                     |  58         |     20.5     |   1        | 100000           |       1e+06       |
| EPSG:5121  | ETRS89 / NTM zone 21                                                      | metre                     |  58         |     21.5     |   1        | 100000           |       1e+06       |
| EPSG:5122  | ETRS89 / NTM zone 22                                                      | metre                     |  58         |     22.5     |   1        | 100000           |       1e+06       |
| EPSG:5123  | ETRS89 / NTM zone 23                                                      | metre                     |  58         |     23.5     |   1        | 100000           |       1e+06       |
| EPSG:5124  | ETRS89 / NTM zone 24                                                      | metre                     |  58         |     24.5     |   1        | 100000           |       1e+06       |
| EPSG:5125  | ETRS89 / NTM zone 25                                                      | metre                     |  58         |     25.5     |   1        | 100000           |       1e+06       |
| EPSG:5126  | ETRS89 / NTM zone 26                                                      | metre                     |  58         |     26.5     |   1        | 100000           |       1e+06       |
| EPSG:5127  | ETRS89 / NTM zone 27                                                      | metre                     |  58         |     27.5     |   1        | 100000           |       1e+06       |
| EPSG:5128  | ETRS89 / NTM zone 28                                                      | metre                     |  58         |     28.5     |   1        | 100000           |       1e+06       |
| EPSG:5129  | ETRS89 / NTM zone 29                                                      | metre                     |  58         |     29.5     |   1        | 100000           |       1e+06       |
| EPSG:5130  | ETRS89 / NTM zone 30                                                      | metre                     |  58         |     30.5     |   1        | 100000           |       1e+06       |
| EPSG:5167  | Korean 1985 / East Sea Belt                                               | metre                     |  38         |    131       |   1        | 200000           |  500000           |
| EPSG:5168  | Korean 1985 / Central Belt Jeju                                           | metre                     |  38         |    127       |   1        | 200000           |  550000           |
| EPSG:5169  | Tokyo 1892 / Korea West Belt                                              | metre                     |  38         |    125       |   1        | 200000           |  500000           |
| EPSG:5170  | Tokyo 1892 / Korea Central Belt                                           | metre                     |  38         |    127       |   1        | 200000           |  500000           |
| EPSG:5171  | Tokyo 1892 / Korea East Belt                                              | metre                     |  38         |    129       |   1        | 200000           |  500000           |
| EPSG:5172  | Tokyo 1892 / Korea East Sea Belt                                          | metre                     |  38         |    131       |   1        | 200000           |  500000           |
| EPSG:5173  | Korean 1985 / Modified West Belt                                          | metre                     |  38         |    125.003   |   1        | 200000           |  500000           |
| EPSG:5174  | Korean 1985 / Modified Central Belt                                       | metre                     |  38         |    127.003   |   1        | 200000           |  500000           |
| EPSG:5175  | Korean 1985 / Modified Central Belt Jeju                                  | metre                     |  38         |    127.003   |   1        | 200000           |  550000           |
| EPSG:5176  | Korean 1985 / Modified East Belt                                          | metre                     |  38         |    129.003   |   1        | 200000           |  500000           |
| EPSG:5177  | Korean 1985 / Modified East Sea Belt                                      | metre                     |  38         |    131.003   |   1        | 200000           |  500000           |
| EPSG:5178  | Korean 1985 / Unified CS                                                  | metre                     |  38         |    127.5     |   0.9996   |      1e+06       |       2e+06       |
| EPSG:5179  | Korea 2000 / Unified CS                                                   | metre                     |  38         |    127.5     |   0.9996   |      1e+06       |       2e+06       |
| EPSG:5180  | Korea 2000 / West Belt                                                    | metre                     |  38         |    125       |   1        | 200000           |  500000           |
| EPSG:5181  | Korea 2000 / Central Belt                                                 | metre                     |  38         |    127       |   1        | 200000           |  500000           |
| EPSG:5182  | Korea 2000 / Central Belt Jeju                                            | metre                     |  38         |    127       |   1        | 200000           |  550000           |
| EPSG:5183  | Korea 2000 / East Belt                                                    | metre                     |  38         |    129       |   1        | 200000           |  500000           |
| EPSG:5184  | Korea 2000 / East Sea Belt                                                | metre                     |  38         |    131       |   1        | 200000           |  500000           |
| EPSG:5185  | Korea 2000 / West Belt 2010                                               | metre                     |  38         |    125       |   1        | 200000           |  600000           |
| EPSG:5186  | Korea 2000 / Central Belt 2010                                            | metre                     |  38         |    127       |   1        | 200000           |  600000           |
| EPSG:5187  | Korea 2000 / East Belt 2010                                               | metre                     |  38         |    129       |   1        | 200000           |  600000           |
| EPSG:5188  | Korea 2000 / East Sea Belt 2010                                           | metre                     |  38         |    131       |   1        | 200000           |  600000           |
| EPSG:5223  | WGS 84 / Gabon TM                                                         | metre                     |   0         |     12       |   0.9996   | 500000           |  500000           |
| EPSG:5234  | Kandawala / Sri Lanka Grid                                                | metre                     |   7.00048   |     80.7717  |   0.999924 | 200000           |  200000           |
| EPSG:5235  | SLD99 / Sri Lanka Grid 1999                                               | metre                     |   7.00047   |     80.7717  |   0.999924 | 500000           |  500000           |
| EPSG:5253  | TUREF / TM27                                                              | metre                     |   0         |     27       |   1        | 500000           |       0           |
| EPSG:5254  | TUREF / TM30                                                              | metre                     |   0         |     30       |   1        | 500000           |       0           |
| EPSG:5255  | TUREF / TM33                                                              | metre                     |   0         |     33       |   1        | 500000           |       0           |
| EPSG:5256  | TUREF / TM36                                                              | metre                     |   0         |     36       |   1        | 500000           |       0           |
| EPSG:5257  | TUREF / TM39                                                              | metre                     |   0         |     39       |   1        | 500000           |       0           |
| EPSG:5258  | TUREF / TM42                                                              | metre                     |   0         |     42       |   1        | 500000           |       0           |
| EPSG:5259  | TUREF / TM45                                                              | metre                     |   0         |     45       |   1        | 500000           |       0           |
| EPSG:5266  | DRUKREF 03 / Bhutan National Grid                                         | metre                     |   0         |     90       |   1        | 250000           |       0           |
| EPSG:5292  | DRUKREF 03 / Bumthang TM                                                  | metre                     |   0         |     90.7333  |   1        | 250000           |      -2.5e+06     |
| EPSG:5293  | DRUKREF 03 / Chhukha TM                                                   | metre                     |   0         |     89.55    |   1        | 250000           |      -2.5e+06     |
| EPSG:5294  | DRUKREF 03 / Dagana TM                                                    | metre                     |   0         |     89.85    |   1        | 250000           |      -2.5e+06     |
| EPSG:5295  | DRUKREF 03 / Gasa TM                                                      | metre                     |   0         |     90.0333  |   1        | 250000           |      -2.5e+06     |
| EPSG:5296  | DRUKREF 03 / Ha TM                                                        | metre                     |   0         |     90.15    |   1        | 250000           |      -2.5e+06     |
| EPSG:5297  | DRUKREF 03 / Lhuentse TM                                                  | metre                     |   0         |     91.1333  |   1        | 250000           |      -2.5e+06     |
| EPSG:5298  | DRUKREF 03 / Mongar TM                                                    | metre                     |   0         |     91.2333  |   1        | 250000           |      -2.5e+06     |
| EPSG:5299  | DRUKREF 03 / Paro TM                                                      | metre                     |   0         |     89.35    |   1        | 250000           |      -2.5e+06     |
| EPSG:5300  | DRUKREF 03 / Pemagatshel TM                                               | metre                     |   0         |     91.35    |   1        | 250000           |      -2.5e+06     |
| EPSG:5301  | DRUKREF 03 / Punakha TM                                                   | metre                     |   0         |     89.85    |   1        | 250000           |      -2.5e+06     |
| EPSG:5302  | DRUKREF 03 / Samdrup Jongkhar TM                                          | metre                     |   0         |     91.5667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5303  | DRUKREF 03 / Samtse TM                                                    | metre                     |   0         |     89.0667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5304  | DRUKREF 03 / Sarpang TM                                                   | metre                     |   0         |     90.2667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5305  | DRUKREF 03 / Thimphu TM                                                   | metre                     |   0         |     89.55    |   1        | 250000           |      -2.5e+06     |
| EPSG:5306  | DRUKREF 03 / Trashigang TM                                                | metre                     |   0         |     91.75    |   1        | 250000           |      -2.5e+06     |
| EPSG:5307  | DRUKREF 03 / Trongsa TM                                                   | metre                     |   0         |     90.5     |   1        | 250000           |      -2.5e+06     |
| EPSG:5308  | DRUKREF 03 / Tsirang TM                                                   | metre                     |   0         |     90.1667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5309  | DRUKREF 03 / Wangdue Phodrang TM                                          | metre                     |   0         |     90.1167  |   1        | 250000           |      -2.5e+06     |
| EPSG:5310  | DRUKREF 03 / Yangtse TM                                                   | metre                     |   0         |     91.5667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5311  | DRUKREF 03 / Zhemgang TM                                                  | metre                     |   0         |     90.8667  |   1        | 250000           |      -2.5e+06     |
| EPSG:5316  | ETRS89 / Faroe TM                                                         | metre                     |   0         |     -7       |   0.999997 | 200000           |      -6e+06       |
| EPSG:5343  | POSGAR 2007 / Argentina 1                                                 | metre                     | -90         |    -72       |   1        |      1.5e+06     |       0           |
| EPSG:5344  | POSGAR 2007 / Argentina 2                                                 | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:5345  | POSGAR 2007 / Argentina 3                                                 | metre                     | -90         |    -66       |   1        |      3.5e+06     |       0           |
| EPSG:5346  | POSGAR 2007 / Argentina 4                                                 | metre                     | -90         |    -63       |   1        |      4.5e+06     |       0           |
| EPSG:5347  | POSGAR 2007 / Argentina 5                                                 | metre                     | -90         |    -60       |   1        |      5.5e+06     |       0           |
| EPSG:5348  | POSGAR 2007 / Argentina 6                                                 | metre                     | -90         |    -57       |   1        |      6.5e+06     |       0           |
| EPSG:5349  | POSGAR 2007 / Argentina 7                                                 | metre                     | -90         |    -54       |   1        |      7.5e+06     |       0           |
| EPSG:5367  | CR05 / CRTM05                                                             | metre                     |   0         |    -84       |   0.9999   | 500000           |       0           |
| EPSG:5466  | Sibun Gorge 1922 / Colony Grid                                            | Clarke's foot             |  17.0612    |    -88.6319  |   1        |  66220           |  135780           |
| EPSG:5518  | CI1971 / Chatham Islands Map Grid                                         | metre                     | -44         |   -176.5     |   1        | 350000           |  650000           |
| EPSG:5519  | CI1979 / Chatham Islands Map Grid                                         | metre                     | -44         |   -176.5     |   1        | 350000           |  650000           |
| EPSG:5523  | WGS 84 / Gabon TM 2011                                                    | metre                     |   0         |     11.5     |   0.9996   |      1.5e+06     |       5.5e+06     |
| EPSG:5550  | PNG94 / PNGMG94 zone 54                                                   | metre                     |   0         |    141       |   0.9996   | 500000           |       1e+07       |
| EPSG:5551  | PNG94 / PNGMG94 zone 55                                                   | metre                     |   0         |    147       |   0.9996   | 500000           |       1e+07       |
| EPSG:5552  | PNG94 / PNGMG94 zone 56                                                   | metre                     |   0         |    153       |   0.9996   | 500000           |       1e+07       |
| EPSG:5570  | UCS-2000 / Ukraine TM zone 7                                              | metre                     |   0         |     21       |   1        | 300000           |       0           |
| EPSG:5571  | UCS-2000 / Ukraine TM zone 8                                              | metre                     |   0         |     24       |   1        | 300000           |       0           |
| EPSG:5572  | UCS-2000 / Ukraine TM zone 9                                              | metre                     |   0         |     27       |   1        | 300000           |       0           |
| EPSG:5573  | UCS-2000 / Ukraine TM zone 10                                             | metre                     |   0         |     30       |   1        | 300000           |       0           |
| EPSG:5574  | UCS-2000 / Ukraine TM zone 11                                             | metre                     |   0         |     33       |   1        | 300000           |       0           |
| EPSG:5575  | UCS-2000 / Ukraine TM zone 12                                             | metre                     |   0         |     36       |   1        | 300000           |       0           |
| EPSG:5576  | UCS-2000 / Ukraine TM zone 13                                             | metre                     |   0         |     39       |   1        | 300000           |       0           |
| EPSG:5577  | UCS-2000 / Ukraine TM zone 7                                              | metre                     |   0         |     21       |   1        | 300000           |       0           |
| EPSG:5578  | UCS-2000 / Ukraine TM zone 8                                              | metre                     |   0         |     24       |   1        | 300000           |       0           |
| EPSG:5579  | UCS-2000 / Ukraine TM zone 9                                              | metre                     |   0         |     27       |   1        | 300000           |       0           |
| EPSG:5580  | UCS-2000 / Ukraine TM zone 10                                             | metre                     |   0         |     30       |   1        | 300000           |       0           |
| EPSG:5581  | UCS-2000 / Ukraine TM zone 11                                             | metre                     |   0         |     33       |   1        | 300000           |       0           |
| EPSG:5582  | UCS-2000 / Ukraine TM zone 12                                             | metre                     |   0         |     36       |   1        | 300000           |       0           |
| EPSG:5583  | UCS-2000 / Ukraine TM zone 13                                             | metre                     |   0         |     39       |   1        | 300000           |       0           |
| EPSG:5589  | Sibun Gorge 1922 / Colony Grid                                            | Clarke's foot             |  17.0612    |    -88.6319  |   1        |  66220           |  135780           |
| EPSG:5596  | FEH2010 / Fehmarnbelt TM                                                  | metre                     |   0         |     11.3333  |   1        |      1e+06       |       0           |
| EPSG:5623  | NAD27 / Michigan East                                                     | US survey foot            |  41.5       |    -83.6667  |   0.999943 | 152400           |       0           |
| EPSG:5624  | NAD27 / Michigan Old Central                                              | US survey foot            |  41.5       |    -85.75    |   0.999909 | 152400           |       0           |
| EPSG:5625  | NAD27 / Michigan West                                                     | US survey foot            |  41.5       |    -88.75    |   0.999909 | 152400           |       0           |
| EPSG:5627  | ED50 / TM 6 NE                                                            | metre                     |   0         |      6       |   0.9996   | 500000           |       0           |
| EPSG:5646  | NAD83 / Vermont (ftUS)                                                    | US survey foot            |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:5654  | NAD83(HARN) / Vermont (ftUS)                                              | US survey foot            |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:5655  | NAD83(NSRS2007) / Vermont (ftUS)                                          | US survey foot            |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:5659  | Monte Mario / TM Emilia-Romagna                                           | metre                     |   0         |      9       |   0.9996   | 500053           |      -3.99982e+06 |
| EPSG:5825  | AGD66 / ACT Standard Grid                                                 | metre                     | -35.3177    |    149.009   |   1.00009  | 200000           |  600000           |
| EPSG:5842  | WGS 84 / TM 12 SE                                                         | metre                     |   0         |     12       |   0.9996   | 500000           |       1e+07       |
| EPSG:5844  | RGRDC 2005 / Congo TM zone 30                                             | metre                     |   0         |     30       |   0.9999   | 500000           |       1e+07       |
| EPSG:5887  | TGD2005 / Tonga Map Grid                                                  | metre                     |   0         |   -177       |   0.9996   |      1.5e+06     |       5e+06       |
| EPSG:6128  | Grand Cayman National Grid 1959                                           | foot                      |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:6129  | Sister Islands National Grid 1961                                         | foot                      |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:6204  | Macedonia State Coordinate System                                         | metre                     |   0         |     21       |   0.9999   | 500000           |       0           |
| EPSG:6312  | CGRS93 / Cyprus Local Transverse Mercator                                 | metre                     |   0         |     33       |   0.99995  | 200000           |      -3.5e+06     |
| EPSG:6316  | MGI 1901 / Balkans zone 7                                                 | metre                     |   0         |     21       |   0.9999   |      7.5e+06     |       0           |
| EPSG:6355  | NAD83(2011) / Alabama East                                                | metre                     |  30.5       |    -85.8333  |   0.99996  | 200000           |       0           |
| EPSG:6356  | NAD83(2011) / Alabama West                                                | metre                     |  30         |    -87.5     |   0.999933 | 600000           |       0           |
| EPSG:6381  | UCS-2000 / Ukraine TM zone 7                                              | metre                     |   0         |     21       |   1        | 300000           |       0           |
| EPSG:6382  | UCS-2000 / Ukraine TM zone 8                                              | metre                     |   0         |     24       |   1        | 300000           |       0           |
| EPSG:6383  | UCS-2000 / Ukraine TM zone 9                                              | metre                     |   0         |     27       |   1        | 300000           |       0           |
| EPSG:6384  | UCS-2000 / Ukraine TM zone 10                                             | metre                     |   0         |     30       |   1        | 300000           |       0           |
| EPSG:6385  | UCS-2000 / Ukraine TM zone 11                                             | metre                     |   0         |     33       |   1        | 300000           |       0           |
| EPSG:6386  | UCS-2000 / Ukraine TM zone 12                                             | metre                     |   0         |     36       |   1        | 300000           |       0           |
| EPSG:6387  | UCS-2000 / Ukraine TM zone 13                                             | metre                     |   0         |     39       |   1        | 300000           |       0           |
| EPSG:6395  | NAD83(2011) / Alaska zone 2                                               | metre                     |  54         |   -142       |   0.9999   | 500000           |       0           |
| EPSG:6396  | NAD83(2011) / Alaska zone 3                                               | metre                     |  54         |   -146       |   0.9999   | 500000           |       0           |
| EPSG:6397  | NAD83(2011) / Alaska zone 4                                               | metre                     |  54         |   -150       |   0.9999   | 500000           |       0           |
| EPSG:6398  | NAD83(2011) / Alaska zone 5                                               | metre                     |  54         |   -154       |   0.9999   | 500000           |       0           |
| EPSG:6399  | NAD83(2011) / Alaska zone 6                                               | metre                     |  54         |   -158       |   0.9999   | 500000           |       0           |
| EPSG:6400  | NAD83(2011) / Alaska zone 7                                               | metre                     |  54         |   -162       |   0.9999   | 500000           |       0           |
| EPSG:6401  | NAD83(2011) / Alaska zone 8                                               | metre                     |  54         |   -166       |   0.9999   | 500000           |       0           |
| EPSG:6402  | NAD83(2011) / Alaska zone 9                                               | metre                     |  54         |   -170       |   0.9999   | 500000           |       0           |
| EPSG:6404  | NAD83(2011) / Arizona Central                                             | metre                     |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:6405  | NAD83(2011) / Arizona Central (ft)                                        | foot                      |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:6406  | NAD83(2011) / Arizona East                                                | metre                     |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:6407  | NAD83(2011) / Arizona East (ft)                                           | foot                      |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:6408  | NAD83(2011) / Arizona West                                                | metre                     |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:6409  | NAD83(2011) / Arizona West (ft)                                           | foot                      |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:6435  | NAD83(2011) / Delaware                                                    | metre                     |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:6436  | NAD83(2011) / Delaware (ftUS)                                             | US survey foot            |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:6437  | NAD83(2011) / Florida East                                                | metre                     |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:6438  | NAD83(2011) / Florida East (ftUS)                                         | US survey foot            |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:6442  | NAD83(2011) / Florida West                                                | metre                     |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:6443  | NAD83(2011) / Florida West (ftUS)                                         | US survey foot            |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:6444  | NAD83(2011) / Georgia East                                                | metre                     |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:6445  | NAD83(2011) / Georgia East (ftUS)                                         | US survey foot            |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:6446  | NAD83(2011) / Georgia West                                                | metre                     |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:6447  | NAD83(2011) / Georgia West (ftUS)                                         | US survey foot            |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:6448  | NAD83(2011) / Idaho Central                                               | metre                     |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:6449  | NAD83(2011) / Idaho Central (ftUS)                                        | US survey foot            |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:6450  | NAD83(2011) / Idaho East                                                  | metre                     |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:6451  | NAD83(2011) / Idaho East (ftUS)                                           | US survey foot            |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:6452  | NAD83(2011) / Idaho West                                                  | metre                     |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:6453  | NAD83(2011) / Idaho West (ftUS)                                           | US survey foot            |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:6454  | NAD83(2011) / Illinois East                                               | metre                     |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:6455  | NAD83(2011) / Illinois East (ftUS)                                        | US survey foot            |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:6456  | NAD83(2011) / Illinois West                                               | metre                     |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:6457  | NAD83(2011) / Illinois West (ftUS)                                        | US survey foot            |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:6458  | NAD83(2011) / Indiana East                                                | metre                     |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:6459  | NAD83(2011) / Indiana East (ftUS)                                         | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:6460  | NAD83(2011) / Indiana West                                                | metre                     |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:6461  | NAD83(2011) / Indiana West (ftUS)                                         | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:6480  | NAD83(2011) / Maine CS2000 Central                                        | metre                     |  43.5       |    -69.125   |   0.99998  | 500000           |       0           |
| EPSG:6481  | NAD83(2011) / Maine CS2000 East                                           | metre                     |  43.8333    |    -67.875   |   0.99998  | 700000           |       0           |
| EPSG:6482  | NAD83(2011) / Maine CS2000 West                                           | metre                     |  42.8333    |    -70.375   |   0.99998  | 300000           |       0           |
| EPSG:6483  | NAD83(2011) / Maine East                                                  | metre                     |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:6484  | NAD83(2011) / Maine East (ftUS)                                           | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:6485  | NAD83(2011) / Maine West                                                  | metre                     |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:6486  | NAD83(2011) / Maine West (ftUS)                                           | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:6506  | NAD83(2011) / Mississippi East                                            | metre                     |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:6507  | NAD83(2011) / Mississippi East (ftUS)                                     | US survey foot            |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:6508  | NAD83(2011) / Mississippi TM                                              | metre                     |  32.5       |    -89.75    |   0.999834 | 500000           |       1.3e+06     |
| EPSG:6509  | NAD83(2011) / Mississippi West                                            | metre                     |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:6510  | NAD83(2011) / Mississippi West (ftUS)                                     | US survey foot            |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:6511  | NAD83(2011) / Missouri Central                                            | metre                     |  35.8333    |    -92.5     |   0.999933 | 500000           |       0           |
| EPSG:6512  | NAD83(2011) / Missouri East                                               | metre                     |  35.8333    |    -90.5     |   0.999933 | 250000           |       0           |
| EPSG:6513  | NAD83(2011) / Missouri West                                               | metre                     |  36.1667    |    -94.5     |   0.999941 | 850000           |       0           |
| EPSG:6518  | NAD83(2011) / Nevada Central                                              | metre                     |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:6519  | NAD83(2011) / Nevada Central (ftUS)                                       | US survey foot            |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:6520  | NAD83(2011) / Nevada East                                                 | metre                     |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:6521  | NAD83(2011) / Nevada East (ftUS)                                          | US survey foot            |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:6522  | NAD83(2011) / Nevada West                                                 | metre                     |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:6523  | NAD83(2011) / Nevada West (ftUS)                                          | US survey foot            |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:6524  | NAD83(2011) / New Hampshire                                               | metre                     |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:6525  | NAD83(2011) / New Hampshire (ftUS)                                        | US survey foot            |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:6526  | NAD83(2011) / New Jersey                                                  | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:6527  | NAD83(2011) / New Jersey (ftUS)                                           | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:6528  | NAD83(2011) / New Mexico Central                                          | metre                     |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:6529  | NAD83(2011) / New Mexico Central (ftUS)                                   | US survey foot            |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:6530  | NAD83(2011) / New Mexico East                                             | metre                     |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:6531  | NAD83(2011) / New Mexico East (ftUS)                                      | US survey foot            |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:6532  | NAD83(2011) / New Mexico West                                             | metre                     |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:6533  | NAD83(2011) / New Mexico West (ftUS)                                      | US survey foot            |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:6534  | NAD83(2011) / New York Central                                            | metre                     |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:6535  | NAD83(2011) / New York Central (ftUS)                                     | US survey foot            |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:6536  | NAD83(2011) / New York East                                               | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:6537  | NAD83(2011) / New York East (ftUS)                                        | US survey foot            |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:6540  | NAD83(2011) / New York West                                               | metre                     |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:6541  | NAD83(2011) / New York West (ftUS)                                        | US survey foot            |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:6567  | NAD83(2011) / Rhode Island                                                | metre                     |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:6568  | NAD83(2011) / Rhode Island (ftUS)                                         | US survey foot            |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:6589  | NAD83(2011) / Vermont                                                     | metre                     |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:6590  | NAD83(2011) / Vermont (ftUS)                                              | US survey foot            |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:6610  | NAD83(2011) / Wisconsin Transverse Mercator                               | metre                     |   0         |    -90       |   0.9996   | 520000           |      -4.48e+06    |
| EPSG:6611  | NAD83(2011) / Wyoming East                                                | metre                     |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:6612  | NAD83(2011) / Wyoming East (ftUS)                                         | US survey foot            |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:6613  | NAD83(2011) / Wyoming East Central                                        | metre                     |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:6614  | NAD83(2011) / Wyoming East Central (ftUS)                                 | US survey foot            |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:6615  | NAD83(2011) / Wyoming West                                                | metre                     |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:6616  | NAD83(2011) / Wyoming West (ftUS)                                         | US survey foot            |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:6617  | NAD83(2011) / Wyoming West Central                                        | metre                     |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:6618  | NAD83(2011) / Wyoming West Central (ftUS)                                 | US survey foot            |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:6628  | NAD83(PA11) / Hawaii zone 1                                               | metre                     |  18.8333    |   -155.5     |   0.999967 | 500000           |       0           |
| EPSG:6629  | NAD83(PA11) / Hawaii zone 2                                               | metre                     |  20.3333    |   -156.667   |   0.999967 | 500000           |       0           |
| EPSG:6630  | NAD83(PA11) / Hawaii zone 3                                               | metre                     |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:6631  | NAD83(PA11) / Hawaii zone 4                                               | metre                     |  21.8333    |   -159.5     |   0.99999  | 500000           |       0           |
| EPSG:6632  | NAD83(PA11) / Hawaii zone 5                                               | metre                     |  21.6667    |   -160.167   |   1        | 500000           |       0           |
| EPSG:6633  | NAD83(PA11) / Hawaii zone 3 (ftUS)                                        | US survey foot            |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:6637  | NAD83(MA11) / Guam Map Grid                                               | metre                     |  13.5       |    144.75    |   1        | 100000           |  200000           |
| EPSG:6646  | Karbala 1979 / Iraq National Grid                                         | metre                     |  29.0263    |     46.5     |   0.9994   | 800000           |       0           |
| EPSG:6669  | JGD2011 / Japan Plane Rectangular CS I                                    | metre                     |  33         |    129.5     |   0.9999   |      0           |       0           |
| EPSG:6670  | JGD2011 / Japan Plane Rectangular CS II                                   | metre                     |  33         |    131       |   0.9999   |      0           |       0           |
| EPSG:6671  | JGD2011 / Japan Plane Rectangular CS III                                  | metre                     |  36         |    132.167   |   0.9999   |      0           |       0           |
| EPSG:6672  | JGD2011 / Japan Plane Rectangular CS IV                                   | metre                     |  33         |    133.5     |   0.9999   |      0           |       0           |
| EPSG:6673  | JGD2011 / Japan Plane Rectangular CS V                                    | metre                     |  36         |    134.333   |   0.9999   |      0           |       0           |
| EPSG:6674  | JGD2011 / Japan Plane Rectangular CS VI                                   | metre                     |  36         |    136       |   0.9999   |      0           |       0           |
| EPSG:6675  | JGD2011 / Japan Plane Rectangular CS VII                                  | metre                     |  36         |    137.167   |   0.9999   |      0           |       0           |
| EPSG:6676  | JGD2011 / Japan Plane Rectangular CS VIII                                 | metre                     |  36         |    138.5     |   0.9999   |      0           |       0           |
| EPSG:6677  | JGD2011 / Japan Plane Rectangular CS IX                                   | metre                     |  36         |    139.833   |   0.9999   |      0           |       0           |
| EPSG:6678  | JGD2011 / Japan Plane Rectangular CS X                                    | metre                     |  40         |    140.833   |   0.9999   |      0           |       0           |
| EPSG:6679  | JGD2011 / Japan Plane Rectangular CS XI                                   | metre                     |  44         |    140.25    |   0.9999   |      0           |       0           |
| EPSG:6680  | JGD2011 / Japan Plane Rectangular CS XII                                  | metre                     |  44         |    142.25    |   0.9999   |      0           |       0           |
| EPSG:6681  | JGD2011 / Japan Plane Rectangular CS XIII                                 | metre                     |  44         |    144.25    |   0.9999   |      0           |       0           |
| EPSG:6682  | JGD2011 / Japan Plane Rectangular CS XIV                                  | metre                     |  26         |    142       |   0.9999   |      0           |       0           |
| EPSG:6683  | JGD2011 / Japan Plane Rectangular CS XV                                   | metre                     |  26         |    127.5     |   0.9999   |      0           |       0           |
| EPSG:6684  | JGD2011 / Japan Plane Rectangular CS XVI                                  | metre                     |  26         |    124       |   0.9999   |      0           |       0           |
| EPSG:6685  | JGD2011 / Japan Plane Rectangular CS XVII                                 | metre                     |  26         |    131       |   0.9999   |      0           |       0           |
| EPSG:6686  | JGD2011 / Japan Plane Rectangular CS XVIII                                | metre                     |  20         |    136       |   0.9999   |      0           |       0           |
| EPSG:6687  | JGD2011 / Japan Plane Rectangular CS XIX                                  | metre                     |  26         |    154       |   0.9999   |      0           |       0           |
| EPSG:6703  | WGS 84 / TM 60 SW                                                         | metre                     |   0         |    -60       |   0.9996   | 500000           |       1e+07       |
| EPSG:6720  | WGS 84 / CIG92                                                            | metre                     |   0         |    105.625   |   1.00002  |  50000           |       1.3e+06     |
| EPSG:6721  | GDA94 / CIG94                                                             | metre                     |   0         |    105.625   |   1.00003  |  50000           |       1.3e+06     |
| EPSG:6722  | WGS 84 / CKIG92                                                           | metre                     |   0         |     96.875   |   1        |  50000           |       1.4e+06     |
| EPSG:6723  | GDA94 / CKIG94                                                            | metre                     |   0         |     96.875   |   0.999994 |  50000           |       1.5e+06     |
| EPSG:6732  | GDA94 / MGA zone 41                                                       | metre                     |   0         |     63       |   0.9996   | 500000           |       1e+07       |
| EPSG:6733  | GDA94 / MGA zone 42                                                       | metre                     |   0         |     69       |   0.9996   | 500000           |       1e+07       |
| EPSG:6734  | GDA94 / MGA zone 43                                                       | metre                     |   0         |     75       |   0.9996   | 500000           |       1e+07       |
| EPSG:6735  | GDA94 / MGA zone 44                                                       | metre                     |   0         |     81       |   0.9996   | 500000           |       1e+07       |
| EPSG:6736  | GDA94 / MGA zone 46                                                       | metre                     |   0         |     93       |   0.9996   | 500000           |       1e+07       |
| EPSG:6737  | GDA94 / MGA zone 47                                                       | metre                     |   0         |     99       |   0.9996   | 500000           |       1e+07       |
| EPSG:6738  | GDA94 / MGA zone 59                                                       | metre                     |   0         |    171       |   0.9996   | 500000           |       1e+07       |
| EPSG:6784  | NAD83(CORS96) / Oregon Baker zone (m)                                     | metre                     |  44.5       |   -117.833   |   1.00016  |  40000           |       0           |
| EPSG:6785  | NAD83(CORS96) / Oregon Baker zone (ft)                                    | foot                      |  44.5       |   -117.833   |   1.00016  |  40000           |       0           |
| EPSG:6786  | NAD83(2011) / Oregon Baker zone (m)                                       | metre                     |  44.5       |   -117.833   |   1.00016  |  40000           |       0           |
| EPSG:6787  | NAD83(2011) / Oregon Baker zone (ft)                                      | foot                      |  44.5       |   -117.833   |   1.00016  |  40000           |       0           |
| EPSG:6788  | NAD83(CORS96) / Oregon Bend-Klamath Falls zone (m)                        | metre                     |  41.75      |   -121.75    |   1.0002   |  80000           |       0           |
| EPSG:6789  | NAD83(CORS96) / Oregon Bend-Klamath Falls zone (ft)                       | foot                      |  41.75      |   -121.75    |   1.0002   |  80000           |       0           |
| EPSG:6790  | NAD83(2011) / Oregon Bend-Klamath Falls zone (m)                          | metre                     |  41.75      |   -121.75    |   1.0002   |  80000           |       0           |
| EPSG:6791  | NAD83(2011) / Oregon Bend-Klamath Falls zone (ft)                         | foot                      |  41.75      |   -121.75    |   1.0002   |  80000           |       0           |
| EPSG:6800  | NAD83(CORS96) / Oregon Canyonville-Grants Pass zone (m)                   | metre                     |  42.5       |   -123.333   |   1.00007  |  40000           |       0           |
| EPSG:6801  | NAD83(CORS96) / Oregon Canyonville-Grants Pass zone (ft)                  | foot                      |  42.5       |   -123.333   |   1.00007  |  40000           |       0           |
| EPSG:6802  | NAD83(2011) / Oregon Canyonville-Grants Pass zone (m)                     | metre                     |  42.5       |   -123.333   |   1.00007  |  40000           |       0           |
| EPSG:6803  | NAD83(2011) / Oregon Canyonville-Grants Pass zone (ft)                    | foot                      |  42.5       |   -123.333   |   1.00007  |  40000           |       0           |
| EPSG:6812  | NAD83(CORS96) / Oregon Cottage Grove-Canyonville zone (m)                 | metre                     |  42.8333    |   -123.333   |   1.00002  |  50000           |       0           |
| EPSG:6813  | NAD83(CORS96) / Oregon Cottage Grove-Canyonville zone (ft)                | foot                      |  42.8333    |   -123.333   |   1.00002  |  50000           |       0           |
| EPSG:6814  | NAD83(2011) / Oregon Cottage Grove-Canyonville zone (m)                   | metre                     |  42.8333    |   -123.333   |   1.00002  |  50000           |       0           |
| EPSG:6815  | NAD83(2011) / Oregon Cottage Grove-Canyonville zone (ft)                  | foot                      |  42.8333    |   -123.333   |   1.00002  |  50000           |       0           |
| EPSG:6816  | NAD83(CORS96) / Oregon Dufur-Madras zone (m)                              | metre                     |  44.5       |   -121       |   1.00011  |  80000           |       0           |
| EPSG:6817  | NAD83(CORS96) / Oregon Dufur-Madras zone (ft)                             | foot                      |  44.5       |   -121       |   1.00011  |  80000           |       0           |
| EPSG:6818  | NAD83(2011) / Oregon Dufur-Madras zone (m)                                | metre                     |  44.5       |   -121       |   1.00011  |  80000           |       0           |
| EPSG:6819  | NAD83(2011) / Oregon Dufur-Madras zone (ft)                               | foot                      |  44.5       |   -121       |   1.00011  |  80000           |       0           |
| EPSG:6820  | NAD83(CORS96) / Oregon Eugene zone (m)                                    | metre                     |  43.75      |   -123.167   |   1.00002  |  50000           |       0           |
| EPSG:6821  | NAD83(CORS96) / Oregon Eugene zone (ft)                                   | foot                      |  43.75      |   -123.167   |   1.00002  |  50000           |       0           |
| EPSG:6822  | NAD83(2011) / Oregon Eugene zone (m)                                      | metre                     |  43.75      |   -123.167   |   1.00002  |  50000           |       0           |
| EPSG:6823  | NAD83(2011) / Oregon Eugene zone (ft)                                     | foot                      |  43.75      |   -123.167   |   1.00002  |  50000           |       0           |
| EPSG:6824  | NAD83(CORS96) / Oregon Grants Pass-Ashland zone (m)                       | metre                     |  41.75      |   -123.333   |   1.00004  |  50000           |       0           |
| EPSG:6825  | NAD83(CORS96) / Oregon Grants Pass-Ashland zone (ft)                      | foot                      |  41.75      |   -123.333   |   1.00004  |  50000           |       0           |
| EPSG:6826  | NAD83(2011) / Oregon Grants Pass-Ashland zone (m)                         | metre                     |  41.75      |   -123.333   |   1.00004  |  50000           |       0           |
| EPSG:6827  | NAD83(2011) / Oregon Grants Pass-Ashland zone (ft)                        | foot                      |  41.75      |   -123.333   |   1.00004  |  50000           |       0           |
| EPSG:6828  | NAD83(CORS96) / Oregon Gresham-Warm Springs zone (m)                      | metre                     |  45         |   -122.333   |   1.00005  |  10000           |       0           |
| EPSG:6829  | NAD83(CORS96) / Oregon Gresham-Warm Springs zone (ft)                     | foot                      |  45         |   -122.333   |   1.00005  |  10000           |       0           |
| EPSG:6830  | NAD83(2011) / Oregon Gresham-Warm Springs zone (m)                        | metre                     |  45         |   -122.333   |   1.00005  |  10000           |       0           |
| EPSG:6831  | NAD83(2011) / Oregon Gresham-Warm Springs zone (ft)                       | foot                      |  45         |   -122.333   |   1.00005  |  10000           |       0           |
| EPSG:6832  | NAD83(CORS96) / Oregon La Grande zone (m)                                 | metre                     |  45         |   -118       |   1.00013  |  40000           |       0           |
| EPSG:6833  | NAD83(CORS96) / Oregon La Grande zone (ft)                                | foot                      |  45         |   -118       |   1.00013  |  40000           |       0           |
| EPSG:6834  | NAD83(2011) / Oregon La Grande zone (m)                                   | metre                     |  45         |   -118       |   1.00013  |  40000           |       0           |
| EPSG:6835  | NAD83(2011) / Oregon La Grande zone (ft)                                  | foot                      |  45         |   -118       |   1.00013  |  40000           |       0           |
| EPSG:6836  | NAD83(CORS96) / Oregon Ontario zone (m)                                   | metre                     |  43.25      |   -117       |   1.0001   |  80000           |       0           |
| EPSG:6837  | NAD83(CORS96) / Oregon Ontario zone (ft)                                  | foot                      |  43.25      |   -117       |   1.0001   |  80000           |       0           |
| EPSG:6838  | NAD83(2011) / Oregon Ontario zone (m)                                     | metre                     |  43.25      |   -117       |   1.0001   |  80000           |       0           |
| EPSG:6839  | NAD83(2011) / Oregon Ontario zone (ft)                                    | foot                      |  43.25      |   -117       |   1.0001   |  80000           |       0           |
| EPSG:6844  | NAD83(CORS96) / Oregon Pendleton zone (m)                                 | metre                     |  45.25      |   -119.167   |   1.00005  |  60000           |       0           |
| EPSG:6845  | NAD83(CORS96) / Oregon Pendleton zone (ft)                                | foot                      |  45.25      |   -119.167   |   1.00005  |  60000           |       0           |
| EPSG:6846  | NAD83(2011) / Oregon Pendleton zone (m)                                   | metre                     |  45.25      |   -119.167   |   1.00005  |  60000           |       0           |
| EPSG:6847  | NAD83(2011) / Oregon Pendleton zone (ft)                                  | foot                      |  45.25      |   -119.167   |   1.00005  |  60000           |       0           |
| EPSG:6848  | NAD83(CORS96) / Oregon Pendleton-La Grande zone (m)                       | metre                     |  45.0833    |   -118.333   |   1.00018  |  30000           |       0           |
| EPSG:6849  | NAD83(CORS96) / Oregon Pendleton-La Grande zone (ft)                      | foot                      |  45.0833    |   -118.333   |   1.00018  |  30000           |       0           |
| EPSG:6850  | NAD83(2011) / Oregon Pendleton-La Grande zone (m)                         | metre                     |  45.0833    |   -118.333   |   1.00018  |  30000           |       0           |
| EPSG:6851  | NAD83(2011) / Oregon Pendleton-La Grande zone (ft)                        | foot                      |  45.0833    |   -118.333   |   1.00018  |  30000           |       0           |
| EPSG:6856  | NAD83(CORS96) / Oregon Salem zone (m)                                     | metre                     |  44.3333    |   -123.083   |   1.00001  |  50000           |       0           |
| EPSG:6857  | NAD83(CORS96) / Oregon Salem zone (ft)                                    | foot                      |  44.3333    |   -123.083   |   1.00001  |  50000           |       0           |
| EPSG:6858  | NAD83(2011) / Oregon Salem zone (m)                                       | metre                     |  44.3333    |   -123.083   |   1.00001  |  50000           |       0           |
| EPSG:6859  | NAD83(2011) / Oregon Salem zone (ft)                                      | foot                      |  44.3333    |   -123.083   |   1.00001  |  50000           |       0           |
| EPSG:6860  | NAD83(CORS96) / Oregon Santiam Pass zone (m)                              | metre                     |  44.0833    |   -122.5     |   1.00015  |      0           |       0           |
| EPSG:6861  | NAD83(CORS96) / Oregon Santiam Pass zone (ft)                             | foot                      |  44.0833    |   -122.5     |   1.00015  |      0           |       0           |
| EPSG:6862  | NAD83(2011) / Oregon Santiam Pass zone (m)                                | metre                     |  44.0833    |   -122.5     |   1.00015  |      0           |       0           |
| EPSG:6863  | NAD83(2011) / Oregon Santiam Pass zone (ft)                               | foot                      |  44.0833    |   -122.5     |   1.00015  |      0           |       0           |
| EPSG:6870  | ETRS89 / Albania TM 2010                                                  | metre                     |   0         |     20       |   1        | 500000           |       0           |
| EPSG:6875  | RDN2008 / Italy zone (N-E)                                                | metre                     |   0         |     12       |   0.9985   |      7e+06       |       0           |
| EPSG:6876  | RDN2008 / Zone 12 (N-E)                                                   | metre                     |   0         |     12       |   1        |      3e+06       |       0           |
| EPSG:6956  | VN-2000 / TM-3 zone 481                                                   | metre                     |   0         |    102       |   0.9999   | 500000           |       0           |
| EPSG:6957  | VN-2000 / TM-3 zone 482                                                   | metre                     |   0         |    105       |   0.9999   | 500000           |       0           |
| EPSG:6958  | VN-2000 / TM-3 zone 491                                                   | metre                     |   0         |    108       |   0.9999   | 500000           |       0           |
| EPSG:6959  | VN-2000 / TM-3 107-45                                                     | metre                     |   0         |    107.75    |   0.9999   | 500000           |       0           |
| EPSG:6984  | Israeli Grid 05                                                           | metre                     |  31.7344    |     35.2045  |   1.00001  | 219530           |  626907           |
| EPSG:6991  | Israeli Grid 05/12                                                        | metre                     |  31.7344    |     35.2045  |   1.00001  | 219530           |  626907           |
| EPSG:6996  | NAD83(2011) / San Francisco CS13                                          | metre                     |  37.75      |   -122.45    |   1.00001  |  48000           |   24000           |
| EPSG:6997  | NAD83(2011) / San Francisco CS13 (ftUS)                                   | US survey foot            |  37.75      |   -122.45    |   1.00001  |  48000           |   24000           |
| EPSG:7059  | NAD83(2011) / IaRCS zone 3                                                | US survey foot            |  40.25      |    -91.2     |   1.00004  |      4.11481e+06 |       2.52985e+06 |
| EPSG:7062  | NAD83(2011) / IaRCS zone 6                                                | US survey foot            |  40.25      |    -95.7333  |   1.00004  |      5.02921e+06 |       2.01168e+06 |
| EPSG:7063  | NAD83(2011) / IaRCS zone 7                                                | US survey foot            |  40.25      |    -94.6333  |   1.00005  |      5.33401e+06 |       2.07264e+06 |
| EPSG:7064  | NAD83(2011) / IaRCS zone 8                                                | US survey foot            |  40.25      |    -93.7167  |   1.00003  |      5.63881e+06 |       2.1336e+06  |
| EPSG:7065  | NAD83(2011) / IaRCS zone 9                                                | US survey foot            |  40.25      |    -92.8167  |   1.00003  |      5.94361e+06 |       2.19456e+06 |
| EPSG:7067  | NAD83(2011) / IaRCS zone 11                                               | US survey foot            |  40.25      |    -90.5333  |   1.00003  |      6.55321e+06 |       2.31648e+06 |
| EPSG:7069  | NAD83(2011) / IaRCS zone 13                                               | US survey foot            |  40.25      |    -91.9167  |   1.00002  |      7.16281e+06 |       1.95072e+06 |
| EPSG:7070  | NAD83(2011) / IaRCS zone 14                                               | US survey foot            |  40.25      |    -91.25    |   1.00002  |      7.46761e+06 |       1.88976e+06 |
| EPSG:7109  | NAD83(2011) / RMTCRS St Mary (m)                                          | metre                     |  48.5       |   -112.5     |   1.00016  | 150000           |       0           |
| EPSG:7110  | NAD83(2011) / RMTCRS Blackfeet (m)                                        | metre                     |  48         |   -112.5     |   1.00019  | 100000           |       0           |
| EPSG:7115  | NAD83(2011) / RMTCRS Crow (m)                                             | metre                     |  44.75      |   -107.75    |   1.00015  | 200000           |       0           |
| EPSG:7118  | NAD83(2011) / RMTCRS Wind River (m)                                       | metre                     |  42.6667    |   -108.333   |   1.00024  | 100000           |       0           |
| EPSG:7119  | NAD83(2011) / RMTCRS St Mary (ft)                                         | foot                      |  48.5       |   -112.5     |   1.00016  | 150000           |       0           |
| EPSG:7120  | NAD83(2011) / RMTCRS Blackfeet (ft)                                       | foot                      |  48         |   -112.5     |   1.00019  | 100000           |       0           |
| EPSG:7125  | NAD83(2011) / RMTCRS Crow (ft)                                            | foot                      |  44.75      |   -107.75    |   1.00015  | 200000           |       0           |
| EPSG:7128  | NAD83(2011) / RMTCRS Wind River (ftUS)                                    | US survey foot            |  42.6667    |   -108.333   |   1.00024  | 100000           |       0           |
| EPSG:7131  | NAD83(2011) / San Francisco CS13                                          | metre                     |  37.75      |   -122.45    |   1.00001  |  48000           |   24000           |
| EPSG:7132  | NAD83(2011) / San Francisco CS13 (ftUS)                                   | US survey foot            |  37.75      |   -122.45    |   1.00001  |  48000           |   24000           |
| EPSG:7142  | Palestine 1923 / Palestine Grid modified                                  | metre                     |  31.7341    |     35.2121  |   1        | 170252           |  126868           |
| EPSG:7257  | NAD83(2011) / InGCS Adams (m)                                             | metre                     |  40.55      |    -84.95    |   1.00003  | 240000           |   36000           |
| EPSG:7258  | NAD83(2011) / InGCS Adams (ftUS)                                          | US survey foot            |  40.55      |    -84.95    |   1.00003  | 240000           |   36000           |
| EPSG:7259  | NAD83(2011) / InGCS Allen (m)                                             | metre                     |  40.9       |    -85.05    |   1.00003  | 240000           |   36000           |
| EPSG:7260  | NAD83(2011) / InGCS Allen (ftUS)                                          | US survey foot            |  40.9       |    -85.05    |   1.00003  | 240000           |   36000           |
| EPSG:7261  | NAD83(2011) / InGCS Bartholomew (m)                                       | metre                     |  39         |    -85.85    |   1.00003  | 240000           |   36000           |
| EPSG:7262  | NAD83(2011) / InGCS Bartholomew (ftUS)                                    | US survey foot            |  39         |    -85.85    |   1.00003  | 240000           |   36000           |
| EPSG:7263  | NAD83(2011) / InGCS Benton (m)                                            | metre                     |  40.45      |    -87.3     |   1.00003  | 240000           |   36000           |
| EPSG:7264  | NAD83(2011) / InGCS Benton (ftUS)                                         | US survey foot            |  40.45      |    -87.3     |   1.00003  | 240000           |   36000           |
| EPSG:7265  | NAD83(2011) / InGCS Blackford-Delaware (m)                                | metre                     |  40.05      |    -85.4     |   1.00004  | 240000           |   36000           |
| EPSG:7266  | NAD83(2011) / InGCS Blackford-Delaware (ftUS)                             | US survey foot            |  40.05      |    -85.4     |   1.00004  | 240000           |   36000           |
| EPSG:7267  | NAD83(2011) / InGCS Boone-Hendricks (m)                                   | metre                     |  39.6       |    -86.5     |   1.00004  | 240000           |   36000           |
| EPSG:7268  | NAD83(2011) / InGCS Boone-Hendricks (ftUS)                                | US survey foot            |  39.6       |    -86.5     |   1.00004  | 240000           |   36000           |
| EPSG:7269  | NAD83(2011) / InGCS Brown (m)                                             | metre                     |  39         |    -86.3     |   1.00003  | 240000           |   36000           |
| EPSG:7270  | NAD83(2011) / InGCS Brown (ftUS)                                          | US survey foot            |  39         |    -86.3     |   1.00003  | 240000           |   36000           |
| EPSG:7271  | NAD83(2011) / InGCS Carroll (m)                                           | metre                     |  40.4       |    -86.65    |   1.00003  | 240000           |   36000           |
| EPSG:7272  | NAD83(2011) / InGCS Carroll (ftUS)                                        | US survey foot            |  40.4       |    -86.65    |   1.00003  | 240000           |   36000           |
| EPSG:7273  | NAD83(2011) / InGCS Cass (m)                                              | metre                     |  40.55      |    -86.4     |   1.00003  | 240000           |   36000           |
| EPSG:7274  | NAD83(2011) / InGCS Cass (ftUS)                                           | US survey foot            |  40.55      |    -86.4     |   1.00003  | 240000           |   36000           |
| EPSG:7275  | NAD83(2011) / InGCS Clark-Floyd-Scott (m)                                 | metre                     |  38.15      |    -85.6     |   1.00002  | 240000           |   36000           |
| EPSG:7276  | NAD83(2011) / InGCS Clark-Floyd-Scott (ftUS)                              | US survey foot            |  38.15      |    -85.6     |   1.00002  | 240000           |   36000           |
| EPSG:7277  | NAD83(2011) / InGCS Clay (m)                                              | metre                     |  39.15      |    -87.15    |   1.00002  | 240000           |   36000           |
| EPSG:7278  | NAD83(2011) / InGCS Clay (ftUS)                                           | US survey foot            |  39.15      |    -87.15    |   1.00002  | 240000           |   36000           |
| EPSG:7279  | NAD83(2011) / InGCS Clinton (m)                                           | metre                     |  40.15      |    -86.6     |   1.00003  | 240000           |   36000           |
| EPSG:7280  | NAD83(2011) / InGCS Clinton (ftUS)                                        | US survey foot            |  40.15      |    -86.6     |   1.00003  | 240000           |   36000           |
| EPSG:7281  | NAD83(2011) / InGCS Crawford-Lawrence-Orange (m)                          | metre                     |  38.1       |    -86.5     |   1.00002  | 240000           |   36000           |
| EPSG:7282  | NAD83(2011) / InGCS Crawford-Lawrence-Orange (ftUS)                       | US survey foot            |  38.1       |    -86.5     |   1.00002  | 240000           |   36000           |
| EPSG:7283  | NAD83(2011) / InGCS Daviess-Greene (m)                                    | metre                     |  38.45      |    -87.1     |   1.00002  | 240000           |   36000           |
| EPSG:7284  | NAD83(2011) / InGCS Daviess-Greene (ftUS)                                 | US survey foot            |  38.45      |    -87.1     |   1.00002  | 240000           |   36000           |
| EPSG:7285  | NAD83(2011) / InGCS Dearborn-Ohio-Switzerland (m)                         | metre                     |  38.65      |    -84.9     |   1.00003  | 240000           |   36000           |
| EPSG:7286  | NAD83(2011) / InGCS Dearborn-Ohio-Switzerland (ftUS)                      | US survey foot            |  38.65      |    -84.9     |   1.00003  | 240000           |   36000           |
| EPSG:7287  | NAD83(2011) / InGCS Decatur-Rush (m)                                      | metre                     |  39.1       |    -85.65    |   1.00004  | 240000           |   36000           |
| EPSG:7288  | NAD83(2011) / InGCS Decatur-Rush (ftUS)                                   | US survey foot            |  39.1       |    -85.65    |   1.00004  | 240000           |   36000           |
| EPSG:7289  | NAD83(2011) / InGCS DeKalb (m)                                            | metre                     |  41.25      |    -84.95    |   1.00004  | 240000           |   36000           |
| EPSG:7290  | NAD83(2011) / InGCS DeKalb (ftUS)                                         | US survey foot            |  41.25      |    -84.95    |   1.00004  | 240000           |   36000           |
| EPSG:7291  | NAD83(2011) / InGCS Dubois-Martin (m)                                     | metre                     |  38.2       |    -86.95    |   1.00002  | 240000           |   36000           |
| EPSG:7292  | NAD83(2011) / InGCS Dubois-Martin (ftUS)                                  | US survey foot            |  38.2       |    -86.95    |   1.00002  | 240000           |   36000           |
| EPSG:7293  | NAD83(2011) / InGCS Elkhart-Kosciusko-Wabash (m)                          | metre                     |  40.65      |    -85.85    |   1.00003  | 240000           |   36000           |
| EPSG:7294  | NAD83(2011) / InGCS Elkhart-Kosciusko-Wabash (ftUS)                       | US survey foot            |  40.65      |    -85.85    |   1.00003  | 240000           |   36000           |
| EPSG:7295  | NAD83(2011) / InGCS Fayette-Franklin-Union (m)                            | metre                     |  39.25      |    -85.05    |   1.00004  | 240000           |   36000           |
| EPSG:7296  | NAD83(2011) / InGCS Fayette-Franklin-Union (ftUS)                         | US survey foot            |  39.25      |    -85.05    |   1.00004  | 240000           |   36000           |
| EPSG:7297  | NAD83(2011) / InGCS Fountain-Warren (m)                                   | metre                     |  39.95      |    -87.3     |   1.00002  | 240000           |   36000           |
| EPSG:7298  | NAD83(2011) / InGCS Fountain-Warren (ftUS)                                | US survey foot            |  39.95      |    -87.3     |   1.00002  | 240000           |   36000           |
| EPSG:7299  | NAD83(2011) / InGCS Fulton-Marshall-St. Joseph (m)                        | metre                     |  40.9       |    -86.3     |   1.00003  | 240000           |   36000           |
| EPSG:7300  | NAD83(2011) / InGCS Fulton-Marshall-St. Joseph (ftUS)                     | US survey foot            |  40.9       |    -86.3     |   1.00003  | 240000           |   36000           |
| EPSG:7301  | NAD83(2011) / InGCS Gibson (m)                                            | metre                     |  38.15      |    -87.65    |   1.00001  | 240000           |   36000           |
| EPSG:7302  | NAD83(2011) / InGCS Gibson (ftUS)                                         | US survey foot            |  38.15      |    -87.65    |   1.00001  | 240000           |   36000           |
| EPSG:7303  | NAD83(2011) / InGCS Grant (m)                                             | metre                     |  40.35      |    -85.7     |   1.00003  | 240000           |   36000           |
| EPSG:7304  | NAD83(2011) / InGCS Grant (ftUS)                                          | US survey foot            |  40.35      |    -85.7     |   1.00003  | 240000           |   36000           |
| EPSG:7305  | NAD83(2011) / InGCS Hamilton-Tipton (m)                                   | metre                     |  39.9       |    -86       |   1.00003  | 240000           |   36000           |
| EPSG:7306  | NAD83(2011) / InGCS Hamilton-Tipton (ftUS)                                | US survey foot            |  39.9       |    -86       |   1.00003  | 240000           |   36000           |
| EPSG:7307  | NAD83(2011) / InGCS Hancock-Madison (m)                                   | metre                     |  39.65      |    -85.8     |   1.00004  | 240000           |   36000           |
| EPSG:7308  | NAD83(2011) / InGCS Hancock-Madison (ftUS)                                | US survey foot            |  39.65      |    -85.8     |   1.00004  | 240000           |   36000           |
| EPSG:7309  | NAD83(2011) / InGCS Harrison-Washington (m)                               | metre                     |  37.95      |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7310  | NAD83(2011) / InGCS Harrison-Washington (ftUS)                            | US survey foot            |  37.95      |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7311  | NAD83(2011) / InGCS Henry (m)                                             | metre                     |  39.75      |    -85.45    |   1.00004  | 240000           |   36000           |
| EPSG:7312  | NAD83(2011) / InGCS Henry (ftUS)                                          | US survey foot            |  39.75      |    -85.45    |   1.00004  | 240000           |   36000           |
| EPSG:7313  | NAD83(2011) / InGCS Howard-Miami (m)                                      | metre                     |  40.35      |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7314  | NAD83(2011) / InGCS Howard-Miami (ftUS)                                   | US survey foot            |  40.35      |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7315  | NAD83(2011) / InGCS Huntington-Whitley (m)                                | metre                     |  40.65      |    -85.5     |   1.00003  | 240000           |   36000           |
| EPSG:7316  | NAD83(2011) / InGCS Huntington-Whitley (ftUS)                             | US survey foot            |  40.65      |    -85.5     |   1.00003  | 240000           |   36000           |
| EPSG:7317  | NAD83(2011) / InGCS Jackson (m)                                           | metre                     |  38.7       |    -85.95    |   1.00002  | 240000           |   36000           |
| EPSG:7318  | NAD83(2011) / InGCS Jackson (ftUS)                                        | US survey foot            |  38.7       |    -85.95    |   1.00002  | 240000           |   36000           |
| EPSG:7319  | NAD83(2011) / InGCS Jasper-Porter (m)                                     | metre                     |  40.7       |    -87.1     |   1.00003  | 240000           |   36000           |
| EPSG:7320  | NAD83(2011) / InGCS Jasper-Porter (ftUS)                                  | US survey foot            |  40.7       |    -87.1     |   1.00003  | 240000           |   36000           |
| EPSG:7321  | NAD83(2011) / InGCS Jay (m)                                               | metre                     |  40.3       |    -85       |   1.00004  | 240000           |   36000           |
| EPSG:7322  | NAD83(2011) / InGCS Jay (ftUS)                                            | US survey foot            |  40.3       |    -85       |   1.00004  | 240000           |   36000           |
| EPSG:7323  | NAD83(2011) / InGCS Jefferson (m)                                         | metre                     |  38.55      |    -85.35    |   1.00003  | 240000           |   36000           |
| EPSG:7324  | NAD83(2011) / InGCS Jefferson (ftUS)                                      | US survey foot            |  38.55      |    -85.35    |   1.00003  | 240000           |   36000           |
| EPSG:7325  | NAD83(2011) / InGCS Jennings (m)                                          | metre                     |  38.8       |    -85.8     |   1.00002  | 240000           |   36000           |
| EPSG:7326  | NAD83(2011) / InGCS Jennings (ftUS)                                       | US survey foot            |  38.8       |    -85.8     |   1.00002  | 240000           |   36000           |
| EPSG:7327  | NAD83(2011) / InGCS Johnson-Marion (m)                                    | metre                     |  39.3       |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7328  | NAD83(2011) / InGCS Johnson-Marion (ftUS)                                 | US survey foot            |  39.3       |    -86.15    |   1.00003  | 240000           |   36000           |
| EPSG:7329  | NAD83(2011) / InGCS Knox (m)                                              | metre                     |  38.4       |    -87.45    |   1.00002  | 240000           |   36000           |
| EPSG:7330  | NAD83(2011) / InGCS Knox (ftUS)                                           | US survey foot            |  38.4       |    -87.45    |   1.00002  | 240000           |   36000           |
| EPSG:7331  | NAD83(2011) / InGCS LaGrange-Noble (m)                                    | metre                     |  41.25      |    -85.45    |   1.00004  | 240000           |   36000           |
| EPSG:7332  | NAD83(2011) / InGCS LaGrange-Noble (ftUS)                                 | US survey foot            |  41.25      |    -85.45    |   1.00004  | 240000           |   36000           |
| EPSG:7333  | NAD83(2011) / InGCS Lake-Newton (m)                                       | metre                     |  40.7       |    -87.4     |   1.00003  | 240000           |   36000           |
| EPSG:7334  | NAD83(2011) / InGCS Lake-Newton (ftUS)                                    | US survey foot            |  40.7       |    -87.4     |   1.00003  | 240000           |   36000           |
| EPSG:7335  | NAD83(2011) / InGCS LaPorte-Pulaski-Starke (m)                            | metre                     |  40.9       |    -86.75    |   1.00003  | 240000           |   36000           |
| EPSG:7336  | NAD83(2011) / InGCS LaPorte-Pulaski-Starke (ftUS)                         | US survey foot            |  40.9       |    -86.75    |   1.00003  | 240000           |   36000           |
| EPSG:7337  | NAD83(2011) / InGCS Monroe-Morgan (m)                                     | metre                     |  38.95      |    -86.5     |   1.00003  | 240000           |   36000           |
| EPSG:7338  | NAD83(2011) / InGCS Monroe-Morgan (ftUS)                                  | US survey foot            |  38.95      |    -86.5     |   1.00003  | 240000           |   36000           |
| EPSG:7339  | NAD83(2011) / InGCS Montgomery-Putnam (m)                                 | metre                     |  39.45      |    -86.95    |   1.00003  | 240000           |   36000           |
| EPSG:7340  | NAD83(2011) / InGCS Montgomery-Putnam (ftUS)                              | US survey foot            |  39.45      |    -86.95    |   1.00003  | 240000           |   36000           |
| EPSG:7341  | NAD83(2011) / InGCS Owen (m)                                              | metre                     |  39.15      |    -86.9     |   1.00003  | 240000           |   36000           |
| EPSG:7342  | NAD83(2011) / InGCS Owen (ftUS)                                           | US survey foot            |  39.15      |    -86.9     |   1.00003  | 240000           |   36000           |
| EPSG:7343  | NAD83(2011) / InGCS Parke-Vermillion (m)                                  | metre                     |  39.6       |    -87.35    |   1.00002  | 240000           |   36000           |
| EPSG:7344  | NAD83(2011) / InGCS Parke-Vermillion (ftUS)                               | US survey foot            |  39.6       |    -87.35    |   1.00002  | 240000           |   36000           |
| EPSG:7345  | NAD83(2011) / InGCS Perry (m)                                             | metre                     |  37.8       |    -86.7     |   1.00002  | 240000           |   36000           |
| EPSG:7346  | NAD83(2011) / InGCS Perry (ftUS)                                          | US survey foot            |  37.8       |    -86.7     |   1.00002  | 240000           |   36000           |
| EPSG:7347  | NAD83(2011) / InGCS Pike-Warrick (m)                                      | metre                     |  37.85      |    -87.3     |   1.00002  | 240000           |   36000           |
| EPSG:7348  | NAD83(2011) / InGCS Pike-Warrick (ftUS)                                   | US survey foot            |  37.85      |    -87.3     |   1.00002  | 240000           |   36000           |
| EPSG:7349  | NAD83(2011) / InGCS Posey (m)                                             | metre                     |  37.75      |    -87.95    |   1.00001  | 240000           |   36000           |
| EPSG:7350  | NAD83(2011) / InGCS Posey (ftUS)                                          | US survey foot            |  37.75      |    -87.95    |   1.00001  | 240000           |   36000           |
| EPSG:7351  | NAD83(2011) / InGCS Randolph-Wayne (m)                                    | metre                     |  39.7       |    -85.05    |   1.00004  | 240000           |   36000           |
| EPSG:7352  | NAD83(2011) / InGCS Randolph-Wayne (ftUS)                                 | US survey foot            |  39.7       |    -85.05    |   1.00004  | 240000           |   36000           |
| EPSG:7353  | NAD83(2011) / InGCS Ripley (m)                                            | metre                     |  38.9       |    -85.3     |   1.00004  | 240000           |   36000           |
| EPSG:7354  | NAD83(2011) / InGCS Ripley (ftUS)                                         | US survey foot            |  38.9       |    -85.3     |   1.00004  | 240000           |   36000           |
| EPSG:7355  | NAD83(2011) / InGCS Shelby (m)                                            | metre                     |  39.3       |    -85.9     |   1.00003  | 240000           |   36000           |
| EPSG:7356  | NAD83(2011) / InGCS Shelby (ftUS)                                         | US survey foot            |  39.3       |    -85.9     |   1.00003  | 240000           |   36000           |
| EPSG:7357  | NAD83(2011) / InGCS Spencer (m)                                           | metre                     |  37.75      |    -87.05    |   1.00001  | 240000           |   36000           |
| EPSG:7358  | NAD83(2011) / InGCS Spencer (ftUS)                                        | US survey foot            |  37.75      |    -87.05    |   1.00001  | 240000           |   36000           |
| EPSG:7359  | NAD83(2011) / InGCS Steuben (m)                                           | metre                     |  41.5       |    -85       |   1.00004  | 240000           |   36000           |
| EPSG:7360  | NAD83(2011) / InGCS Steuben (ftUS)                                        | US survey foot            |  41.5       |    -85       |   1.00004  | 240000           |   36000           |
| EPSG:7361  | NAD83(2011) / InGCS Sullivan (m)                                          | metre                     |  38.9       |    -87.5     |   1.00002  | 240000           |   36000           |
| EPSG:7362  | NAD83(2011) / InGCS Sullivan (ftUS)                                       | US survey foot            |  38.9       |    -87.5     |   1.00002  | 240000           |   36000           |
| EPSG:7363  | NAD83(2011) / InGCS Tippecanoe-White (m)                                  | metre                     |  40.2       |    -86.9     |   1.00003  | 240000           |   36000           |
| EPSG:7364  | NAD83(2011) / InGCS Tippecanoe-White (ftUS)                               | US survey foot            |  40.2       |    -86.9     |   1.00003  | 240000           |   36000           |
| EPSG:7365  | NAD83(2011) / InGCS Vanderburgh (m)                                       | metre                     |  37.8       |    -87.55    |   1.00002  | 240000           |   36000           |
| EPSG:7366  | NAD83(2011) / InGCS Vanderburgh (ftUS)                                    | US survey foot            |  37.8       |    -87.55    |   1.00002  | 240000           |   36000           |
| EPSG:7367  | NAD83(2011) / InGCS Vigo (m)                                              | metre                     |  39.25      |    -87.45    |   1.00002  | 240000           |   36000           |
| EPSG:7368  | NAD83(2011) / InGCS Vigo (ftUS)                                           | US survey foot            |  39.25      |    -87.45    |   1.00002  | 240000           |   36000           |
| EPSG:7369  | NAD83(2011) / InGCS Wells (m)                                             | metre                     |  40.55      |    -85.25    |   1.00003  | 240000           |   36000           |
| EPSG:7370  | NAD83(2011) / InGCS Wells (ftUS)                                          | US survey foot            |  40.55      |    -85.25    |   1.00003  | 240000           |   36000           |
| EPSG:7528  | NAD83(2011) / WISCRS Adams and Juneau (m)                                 | metre                     |  43.3667    |    -90       |   1.00004  | 147219           |       0.0037      |
| EPSG:7529  | NAD83(2011) / WISCRS Ashland (m)                                          | metre                     |  45.7061    |    -90.6222  |   1.00005  | 172822           |       0.0017      |
| EPSG:7530  | NAD83(2011) / WISCRS Barron (m)                                           | metre                     |  45.1333    |    -91.85    |   1.00005  |  93150           |       0.0029      |
| EPSG:7532  | NAD83(2011) / WISCRS Brown (m)                                            | metre                     |  43         |    -88       |   1.00002  |  31600           |    4600           |
| EPSG:7533  | NAD83(2011) / WISCRS Buffalo (m)                                          | metre                     |  43.4814    |    -91.7972  |   1.00004  | 175260           |       0.0048      |
| EPSG:7535  | NAD83(2011) / WISCRS Calumet, Fond du Lac, Outagamie and Winnebago (m)    | metre                     |  42.7194    |    -88.5     |   1.00003  | 244755           |       0.0049      |
| EPSG:7537  | NAD83(2011) / WISCRS Clark (m)                                            | metre                     |  43.6       |    -90.7083  |   1.00005  | 199949           |       0.0086      |
| EPSG:7541  | NAD83(2011) / WISCRS Dodge and Jefferson (m)                              | metre                     |  41.4722    |    -88.775   |   1.00003  | 263348           |       0.0076      |
| EPSG:7542  | NAD83(2011) / WISCRS Door (m)                                             | metre                     |  44.4       |    -87.2722  |   1.00002  | 158801           |       0.0023      |
| EPSG:7543  | NAD83(2011) / WISCRS Douglas (m)                                          | metre                     |  45.8833    |    -91.9167  |   1.00004  |  59131.3         |       0.0041      |
| EPSG:7544  | NAD83(2011) / WISCRS Dunn (m)                                             | metre                     |  44.4083    |    -91.8944  |   1.00004  |  51816.1         |       0.003       |
| EPSG:7546  | NAD83(2011) / WISCRS Florence (m)                                         | metre                     |  45.4389    |    -88.1417  |   1.00006  | 133503           |       0.0063      |
| EPSG:7547  | NAD83(2011) / WISCRS Forest (m)                                           | metre                     |  44.0056    |    -88.6333  |   1.00007  | 275845           |       0.0157      |
| EPSG:7548  | NAD83(2011) / WISCRS Grant (m)                                            | metre                     |  41.4111    |    -90.8     |   1.00003  | 242316           |       0.01        |
| EPSG:7551  | NAD83(2011) / WISCRS Iowa (m)                                             | metre                     |  42.5389    |    -90.1611  |   1.00004  | 113081           |       0.0045      |
| EPSG:7552  | NAD83(2011) / WISCRS Iron (m)                                             | metre                     |  45.4333    |    -90.2556  |   1.00007  | 220980           |       0.0085      |
| EPSG:7553  | NAD83(2011) / WISCRS Jackson (m)                                          | metre                     |  44.2533    |    -90.8443  |   1.00004  |  27000           |   25000           |
| EPSG:7554  | NAD83(2011) / WISCRS Kenosha, Milwaukee, Ozaukee and Racine (m)           | metre                     |  42.2167    |    -87.8944  |   1.00003  | 185928           |       0.0009      |
| EPSG:7555  | NAD83(2011) / WISCRS Kewaunee, Manitowoc and Sheboygan (m)                | metre                     |  43.2667    |    -87.55    |   1.00002  |  79857.8         |       0.0012      |
| EPSG:7556  | NAD83(2011) / WISCRS La Crosse (m)                                        | metre                     |  43.4511    |    -91.3167  |   1.00003  | 130455           |       0.0033      |
| EPSG:7558  | NAD83(2011) / WISCRS Lincoln (m)                                          | metre                     |  44.8444    |    -89.7333  |   1.00006  | 116129           |       0.0058      |
| EPSG:7560  | NAD83(2011) / WISCRS Marinette (m)                                        | metre                     |  44.6917    |    -87.7111  |   1.00002  | 238659           |       0.0032      |
| EPSG:7561  | NAD83(2011) / WISCRS Menominee (m)                                        | metre                     |  44.7167    |    -88.4167  |   1.00004  | 105461           |       0.0029      |
| EPSG:7563  | NAD83(2011) / WISCRS Oconto (m)                                           | metre                     |  44.3972    |    -87.9083  |   1.00002  | 182880           |       0.0033      |
| EPSG:7566  | NAD83(2011) / WISCRS Polk (m)                                             | metre                     |  44.6611    |    -92.6333  |   1.00004  | 141732           |       0.0059      |
| EPSG:7568  | NAD83(2011) / WISCRS Price (m)                                            | metre                     |  44.5556    |    -90.4889  |   1.00006  | 227991           |       0.0109      |
| EPSG:7570  | NAD83(2011) / WISCRS Rock (m)                                             | metre                     |  41.9444    |    -89.0722  |   1.00003  | 146304           |       0.0068      |
| EPSG:7571  | NAD83(2011) / WISCRS Rusk (m)                                             | metre                     |  43.9194    |    -91.0667  |   1.00005  | 250546           |       0.0234      |
| EPSG:7572  | NAD83(2011) / WISCRS Sauk (m)                                             | metre                     |  42.8194    |    -89.9     |   1.00004  | 185624           |       0.0051      |
| EPSG:7574  | NAD83(2011) / WISCRS Shawano (m)                                          | metre                     |  44.0361    |    -88.6056  |   1.00003  | 262433           |       0.0096      |
| EPSG:7575  | NAD83(2011) / WISCRS St. Croix (m)                                        | metre                     |  44.0361    |    -92.6333  |   1.00004  | 165507           |       0.0103      |
| EPSG:7577  | NAD83(2011) / WISCRS Trempealeau (m)                                      | metre                     |  43.1611    |    -91.3667  |   1.00004  | 256947           |       0.0041      |
| EPSG:7582  | NAD83(2011) / WISCRS Washington (m)                                       | metre                     |  42.9181    |    -88.0639  |   1.00004  | 120091           |       0.003       |
| EPSG:7583  | NAD83(2011) / WISCRS Waukesha (m)                                         | metre                     |  42.5694    |    -88.225   |   1.00003  | 208788           |       0.0034      |
| EPSG:7584  | NAD83(2011) / WISCRS Waupaca (m)                                          | metre                     |  43.4203    |    -88.8167  |   1.00003  | 185014           |       0.007       |
| EPSG:7587  | NAD83(2011) / WISCRS Adams and Juneau (ftUS)                              | US survey foot            |  43.3667    |    -90       |   1.00004  | 147219           |       0.00365761  |
| EPSG:7588  | NAD83(2011) / WISCRS Ashland (ftUS)                                       | US survey foot            |  45.7061    |    -90.6222  |   1.00005  | 172822           |       0.0018288   |
| EPSG:7589  | NAD83(2011) / WISCRS Barron (ftUS)                                        | US survey foot            |  45.1333    |    -91.85    |   1.00005  |  93150           |       0.00304801  |
| EPSG:7591  | NAD83(2011) / WISCRS Brown (ftUS)                                         | US survey foot            |  43         |    -88       |   1.00002  |  31600           |    4600           |
| EPSG:7592  | NAD83(2011) / WISCRS Buffalo (ftUS)                                       | US survey foot            |  43.4814    |    -91.7972  |   1.00004  | 175260           |       0.00487681  |
| EPSG:7594  | NAD83(2011) / WISCRS Calumet, Fond du Lac, Outagamie and Winnebago (ftUS) | US survey foot            |  42.7194    |    -88.5     |   1.00003  | 244755           |       0.00487681  |
| EPSG:7596  | NAD83(2011) / WISCRS Clark (ftUS)                                         | US survey foot            |  43.6       |    -90.7083  |   1.00005  | 199949           |       0.00853442  |
| EPSG:7600  | NAD83(2011) / WISCRS Dodge and Jefferson (ftUS)                           | US survey foot            |  41.4722    |    -88.775   |   1.00003  | 263348           |       0.00762002  |
| EPSG:7601  | NAD83(2011) / WISCRS Door (ftUS)                                          | US survey foot            |  44.4       |    -87.2722  |   1.00002  | 158801           |       0.0024384   |
| EPSG:7602  | NAD83(2011) / WISCRS Douglas (ftUS)                                       | US survey foot            |  45.8833    |    -91.9167  |   1.00004  |  59131.3         |       0.00396241  |
| EPSG:7603  | NAD83(2011) / WISCRS Dunn (ftUS)                                          | US survey foot            |  44.4083    |    -91.8944  |   1.00004  |  51816.1         |       0.00304801  |
| EPSG:7605  | NAD83(2011) / WISCRS Florence (ftUS)                                      | US survey foot            |  45.4389    |    -88.1417  |   1.00006  | 133503           |       0.00640081  |
| EPSG:7606  | NAD83(2011) / WISCRS Forest (ftUS)                                        | US survey foot            |  44.0056    |    -88.6333  |   1.00007  | 275845           |       0.0158496   |
| EPSG:7607  | NAD83(2011) / WISCRS Grant (ftUS)                                         | US survey foot            |  41.4111    |    -90.8     |   1.00003  | 242316           |       0.0100584   |
| EPSG:7610  | NAD83(2011) / WISCRS Iowa (ftUS)                                          | US survey foot            |  42.5389    |    -90.1611  |   1.00004  | 113081           |       0.00457201  |
| EPSG:7611  | NAD83(2011) / WISCRS Iron (ftUS)                                          | US survey foot            |  45.4333    |    -90.2556  |   1.00007  | 220980           |       0.00853442  |
| EPSG:7612  | NAD83(2011) / WISCRS Jackson (ftUS)                                       | US survey foot            |  44.2533    |    -90.8443  |   1.00004  |  27000           |   25000           |
| EPSG:7613  | NAD83(2011) / WISCRS Kenosha, Milwaukee, Ozaukee and Racine (ftUS)        | US survey foot            |  42.2167    |    -87.8944  |   1.00003  | 185928           |       0.000914402 |
| EPSG:7614  | NAD83(2011) / WISCRS Kewaunee, Manitowoc and Sheboygan (ftUS)             | US survey foot            |  43.2667    |    -87.55    |   1.00002  |  79857.8         |       0.0012192   |
| EPSG:7615  | NAD83(2011) / WISCRS La Crosse (ftUS)                                     | US survey foot            |  43.4511    |    -91.3167  |   1.00003  | 130455           |       0.00335281  |
| EPSG:7617  | NAD83(2011) / WISCRS Lincoln (ftUS)                                       | US survey foot            |  44.8444    |    -89.7333  |   1.00006  | 116129           |       0.00579121  |
| EPSG:7619  | NAD83(2011) / WISCRS Marinette (ftUS)                                     | US survey foot            |  44.6917    |    -87.7111  |   1.00002  | 238659           |       0.00304801  |
| EPSG:7620  | NAD83(2011) / WISCRS Menominee (ftUS)                                     | US survey foot            |  44.7167    |    -88.4167  |   1.00004  | 105461           |       0.00304801  |
| EPSG:7622  | NAD83(2011) / WISCRS Oconto (ftUS)                                        | US survey foot            |  44.3972    |    -87.9083  |   1.00002  | 182880           |       0.00335281  |
| EPSG:7625  | NAD83(2011) / WISCRS Polk (ftUS)                                          | US survey foot            |  44.6611    |    -92.6333  |   1.00004  | 141732           |       0.00579121  |
| EPSG:7627  | NAD83(2011) / WISCRS Price (ftUS)                                         | US survey foot            |  44.5556    |    -90.4889  |   1.00006  | 227991           |       0.0109728   |
| EPSG:7629  | NAD83(2011) / WISCRS Rock (ftUS)                                          | US survey foot            |  41.9444    |    -89.0722  |   1.00003  | 146304           |       0.00670561  |
| EPSG:7630  | NAD83(2011) / WISCRS Rusk (ftUS)                                          | US survey foot            |  43.9194    |    -91.0667  |   1.00005  | 250546           |       0.0234696   |
| EPSG:7631  | NAD83(2011) / WISCRS Sauk (ftUS)                                          | US survey foot            |  42.8194    |    -89.9     |   1.00004  | 185624           |       0.00518161  |
| EPSG:7633  | NAD83(2011) / WISCRS Shawano (ftUS)                                       | US survey foot            |  44.0361    |    -88.6056  |   1.00003  | 262433           |       0.00944882  |
| EPSG:7634  | NAD83(2011) / WISCRS St. Croix (ftUS)                                     | US survey foot            |  44.0361    |    -92.6333  |   1.00004  | 165507           |       0.0103632   |
| EPSG:7636  | NAD83(2011) / WISCRS Trempealeau (ftUS)                                   | US survey foot            |  43.1611    |    -91.3667  |   1.00004  | 256947           |       0.00396241  |
| EPSG:7641  | NAD83(2011) / WISCRS Washington (ftUS)                                    | US survey foot            |  42.9181    |    -88.0639  |   1.00004  | 120091           |       0.00304801  |
| EPSG:7642  | NAD83(2011) / WISCRS Waukesha (ftUS)                                      | US survey foot            |  42.5694    |    -88.225   |   1.00003  | 208788           |       0.00335281  |
| EPSG:7643  | NAD83(2011) / WISCRS Waupaca (ftUS)                                       | US survey foot            |  43.4203    |    -88.8167  |   1.00003  | 185014           |       0.00701041  |
| EPSG:7692  | Kyrg-06 / zone 1                                                          | metre                     |   0         |     68.5167  |   1        |      1.3e+06     |   14743.5         |
| EPSG:7693  | Kyrg-06 / zone 2                                                          | metre                     |   0         |     71.5167  |   1        |      2.3e+06     |   14743.5         |
| EPSG:7694  | Kyrg-06 / zone 3                                                          | metre                     |   0         |     74.5167  |   1        |      3.3e+06     |   14743.5         |
| EPSG:7695  | Kyrg-06 / zone 4                                                          | metre                     |   0         |     77.5167  |   1        |      4.3e+06     |   14743.5         |
| EPSG:7696  | Kyrg-06 / zone 5                                                          | metre                     |   0         |     80.5167  |   1        |      5.3e+06     |   14743.5         |
| EPSG:7777  | WGS 84 / Andaman and Nicobar                                              | metre                     |  10.25      |     93.25    |   0.999943 |      1e+06       |       1e+06       |
| EPSG:7778  | WGS 84 / Chhattisgarh                                                     | metre                     |  21         |     82.25    |   0.999833 |      1e+06       |       1e+06       |
| EPSG:7779  | WGS 84 / Goa                                                              | metre                     |  15.375     |     74       |   0.999991 |      1e+06       |       1e+06       |
| EPSG:7780  | WGS 84 / Karnataka                                                        | metre                     |  15.125     |     76.375   |   0.999801 |      1e+06       |       1e+06       |
| EPSG:7781  | WGS 84 / Kerala                                                           | metre                     |  10.5       |     76       |   0.999918 |      1e+06       |       1e+06       |
| EPSG:7782  | WGS 84 / Lakshadweep                                                      | metre                     |  10         |     73.125   |   0.999954 |      1e+06       |       1e+06       |
| EPSG:7783  | WGS 84 / Mizoram                                                          | metre                     |  23.125     |     92.75    |   0.999982 |      1e+06       |       1e+06       |
| EPSG:7784  | WGS 84 / Sikkim                                                           | metre                     |  27.625     |     88.5     |   0.999993 |      1e+06       |       1e+06       |
| EPSG:7785  | WGS 84 / Tamil Nadu                                                       | metre                     |  10.875     |     78.375   |   0.999794 |      1e+06       |       1e+06       |
| EPSG:7786  | WGS 84 / Tripura                                                          | metre                     |  23.75      |     91.75    |   0.999982 |      1e+06       |       1e+06       |
| EPSG:7787  | WGS 84 / West Bengal                                                      | metre                     |  24.375     |     87.875   |   0.999858 |      1e+06       |       1e+06       |
| EPSG:7794  | RDN2008 / Italy zone (E-N)                                                | metre                     |   0         |     12       |   0.9985   |      7e+06       |       0           |
| EPSG:7795  | RDN2008 / Zone 12 (E-N)                                                   | metre                     |   0         |     12       |   1        |      3e+06       |       0           |
| EPSG:7825  | Pulkovo 1942 / CS63 zone X1                                               | metre                     |   0.0833333 |     23.5     |   1        |      1.3e+06     |       0           |
| EPSG:7826  | Pulkovo 1942 / CS63 zone X2                                               | metre                     |   0.0833333 |     26.5     |   1        |      2.3e+06     |       0           |
| EPSG:7827  | Pulkovo 1942 / CS63 zone X3                                               | metre                     |   0.0833333 |     29.5     |   1        |      3.3e+06     |       0           |
| EPSG:7828  | Pulkovo 1942 / CS63 zone X4                                               | metre                     |   0.0833333 |     32.5     |   1        |      4.3e+06     |       0           |
| EPSG:7829  | Pulkovo 1942 / CS63 zone X5                                               | metre                     |   0.0833333 |     35.5     |   1        |      5.3e+06     |       0           |
| EPSG:7830  | Pulkovo 1942 / CS63 zone X6                                               | metre                     |   0.0833333 |     38.5     |   1        |      6.3e+06     |       0           |
| EPSG:7831  | Pulkovo 1942 / CS63 zone X7                                               | metre                     |   0.0833333 |     41.5     |   1        |      7.3e+06     |       0           |
| EPSG:7846  | GDA2020 / MGA zone 46                                                     | metre                     |   0         |     93       |   0.9996   | 500000           |       1e+07       |
| EPSG:7847  | GDA2020 / MGA zone 47                                                     | metre                     |   0         |     99       |   0.9996   | 500000           |       1e+07       |
| EPSG:7848  | GDA2020 / MGA zone 48                                                     | metre                     |   0         |    105       |   0.9996   | 500000           |       1e+07       |
| EPSG:7849  | GDA2020 / MGA zone 49                                                     | metre                     |   0         |    111       |   0.9996   | 500000           |       1e+07       |
| EPSG:7850  | GDA2020 / MGA zone 50                                                     | metre                     |   0         |    117       |   0.9996   | 500000           |       1e+07       |
| EPSG:7851  | GDA2020 / MGA zone 51                                                     | metre                     |   0         |    123       |   0.9996   | 500000           |       1e+07       |
| EPSG:7852  | GDA2020 / MGA zone 52                                                     | metre                     |   0         |    129       |   0.9996   | 500000           |       1e+07       |
| EPSG:7853  | GDA2020 / MGA zone 53                                                     | metre                     |   0         |    135       |   0.9996   | 500000           |       1e+07       |
| EPSG:7854  | GDA2020 / MGA zone 54                                                     | metre                     |   0         |    141       |   0.9996   | 500000           |       1e+07       |
| EPSG:7855  | GDA2020 / MGA zone 55                                                     | metre                     |   0         |    147       |   0.9996   | 500000           |       1e+07       |
| EPSG:7856  | GDA2020 / MGA zone 56                                                     | metre                     |   0         |    153       |   0.9996   | 500000           |       1e+07       |
| EPSG:7857  | GDA2020 / MGA zone 57                                                     | metre                     |   0         |    159       |   0.9996   | 500000           |       1e+07       |
| EPSG:7858  | GDA2020 / MGA zone 58                                                     | metre                     |   0         |    165       |   0.9996   | 500000           |       1e+07       |
| EPSG:7859  | GDA2020 / MGA zone 59                                                     | metre                     |   0         |    171       |   0.9996   | 500000           |       1e+07       |
| EPSG:7877  | Astro DOS 71 / SHLG71                                                     | metre                     | -15.9667    |     -5.71667 |   1        | 300000           |       2e+06       |
| EPSG:7882  | St. Helena Tritan / SHLG(Tritan)                                          | metre                     | -15.9667    |     -5.71667 |   1        | 299484           |       2.00053e+06 |
| EPSG:7887  | SHMG2015                                                                  | metre                     |   0         |     -3       |   0.9996   | 500000           |       1e+07       |
| EPSG:20248 | AGD66 / AMG zone 48                                                       | metre                     |   0         |    105       |   0.9996   | 500000           |       1e+07       |
| EPSG:20249 | AGD66 / AMG zone 49                                                       | metre                     |   0         |    111       |   0.9996   | 500000           |       1e+07       |
| EPSG:20250 | AGD66 / AMG zone 50                                                       | metre                     |   0         |    117       |   0.9996   | 500000           |       1e+07       |
| EPSG:20251 | AGD66 / AMG zone 51                                                       | metre                     |   0         |    123       |   0.9996   | 500000           |       1e+07       |
| EPSG:20252 | AGD66 / AMG zone 52                                                       | metre                     |   0         |    129       |   0.9996   | 500000           |       1e+07       |
| EPSG:20253 | AGD66 / AMG zone 53                                                       | metre                     |   0         |    135       |   0.9996   | 500000           |       1e+07       |
| EPSG:20254 | AGD66 / AMG zone 54                                                       | metre                     |   0         |    141       |   0.9996   | 500000           |       1e+07       |
| EPSG:20255 | AGD66 / AMG zone 55                                                       | metre                     |   0         |    147       |   0.9996   | 500000           |       1e+07       |
| EPSG:20256 | AGD66 / AMG zone 56                                                       | metre                     |   0         |    153       |   0.9996   | 500000           |       1e+07       |
| EPSG:20257 | AGD66 / AMG zone 57                                                       | metre                     |   0         |    159       |   0.9996   | 500000           |       1e+07       |
| EPSG:20258 | AGD66 / AMG zone 58                                                       | metre                     |   0         |    165       |   0.9996   | 500000           |       1e+07       |
| EPSG:20348 | AGD84 / AMG zone 48                                                       | metre                     |   0         |    105       |   0.9996   | 500000           |       1e+07       |
| EPSG:20349 | AGD84 / AMG zone 49                                                       | metre                     |   0         |    111       |   0.9996   | 500000           |       1e+07       |
| EPSG:20350 | AGD84 / AMG zone 50                                                       | metre                     |   0         |    117       |   0.9996   | 500000           |       1e+07       |
| EPSG:20351 | AGD84 / AMG zone 51                                                       | metre                     |   0         |    123       |   0.9996   | 500000           |       1e+07       |
| EPSG:20352 | AGD84 / AMG zone 52                                                       | metre                     |   0         |    129       |   0.9996   | 500000           |       1e+07       |
| EPSG:20353 | AGD84 / AMG zone 53                                                       | metre                     |   0         |    135       |   0.9996   | 500000           |       1e+07       |
| EPSG:20354 | AGD84 / AMG zone 54                                                       | metre                     |   0         |    141       |   0.9996   | 500000           |       1e+07       |
| EPSG:20355 | AGD84 / AMG zone 55                                                       | metre                     |   0         |    147       |   0.9996   | 500000           |       1e+07       |
| EPSG:20356 | AGD84 / AMG zone 56                                                       | metre                     |   0         |    153       |   0.9996   | 500000           |       1e+07       |
| EPSG:20357 | AGD84 / AMG zone 57                                                       | metre                     |   0         |    159       |   0.9996   | 500000           |       1e+07       |
| EPSG:20358 | AGD84 / AMG zone 58                                                       | metre                     |   0         |    165       |   0.9996   | 500000           |       1e+07       |
| EPSG:20499 | Ain el Abd / Bahrain Grid                                                 | metre                     |   0         |     51       |   0.9996   | 500000           |       0           |
| EPSG:20790 | Lisbon (Lisbon) / Portuguese National Grid                                | metre                     |  39.6667    |      1       |   1        | 200000           |  300000           |
| EPSG:20791 | Lisbon (Lisbon) / Portuguese Grid                                         | metre                     |  39.6667    |      1       |   1        |      0           |       0           |
| EPSG:21291 | Barbados 1938 / British West Indies Grid                                  | metre                     |   0         |    -62       |   0.9995   | 400000           |       0           |
| EPSG:21292 | Barbados 1938 / Barbados National Grid                                    | metre                     |  13.1764    |    -59.5597  |   0.999999 |  30000           |   75000           |
| EPSG:21891 | Bogota 1975 / Colombia West zone                                          | metre                     |   4.59905   |    -77.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21892 | Bogota 1975 / Colombia Bogota zone                                        | metre                     |   4.59905   |    -74.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21893 | Bogota 1975 / Colombia East Central zone                                  | metre                     |   4.59905   |    -71.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21894 | Bogota 1975 / Colombia East zone                                          | metre                     |   4.59905   |    -68.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21896 | Bogota 1975 / Colombia West zone                                          | metre                     |   4.59905   |    -77.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21897 | Bogota 1975 / Colombia Bogota zone                                        | metre                     |   4.59905   |    -74.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21898 | Bogota 1975 / Colombia East Central zone                                  | metre                     |   4.59905   |    -71.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:21899 | Bogota 1975 / Colombia East zone                                          | metre                     |   4.59905   |    -68.0809  |   1        |      1e+06       |       1e+06       |
| EPSG:22091 | Camacupa 1948 / TM 11.30 SE                                               | metre                     |   0         |     11.5     |   0.9996   | 500000           |       1e+07       |
| EPSG:22092 | Camacupa 1948 / TM 12 SE                                                  | metre                     |   0         |     12       |   0.9996   | 500000           |       1e+07       |
| EPSG:22171 | POSGAR 98 / Argentina 1                                                   | metre                     | -90         |    -72       |   1        |      1.5e+06     |       0           |
| EPSG:22172 | POSGAR 98 / Argentina 2                                                   | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:22173 | POSGAR 98 / Argentina 3                                                   | metre                     | -90         |    -66       |   1        |      3.5e+06     |       0           |
| EPSG:22174 | POSGAR 98 / Argentina 4                                                   | metre                     | -90         |    -63       |   1        |      4.5e+06     |       0           |
| EPSG:22175 | POSGAR 98 / Argentina 5                                                   | metre                     | -90         |    -60       |   1        |      5.5e+06     |       0           |
| EPSG:22176 | POSGAR 98 / Argentina 6                                                   | metre                     | -90         |    -57       |   1        |      6.5e+06     |       0           |
| EPSG:22177 | POSGAR 98 / Argentina 7                                                   | metre                     | -90         |    -54       |   1        |      7.5e+06     |       0           |
| EPSG:22181 | POSGAR 94 / Argentina 1                                                   | metre                     | -90         |    -72       |   1        |      1.5e+06     |       0           |
| EPSG:22182 | POSGAR 94 / Argentina 2                                                   | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:22183 | POSGAR 94 / Argentina 3                                                   | metre                     | -90         |    -66       |   1        |      3.5e+06     |       0           |
| EPSG:22184 | POSGAR 94 / Argentina 4                                                   | metre                     | -90         |    -63       |   1        |      4.5e+06     |       0           |
| EPSG:22185 | POSGAR 94 / Argentina 5                                                   | metre                     | -90         |    -60       |   1        |      5.5e+06     |       0           |
| EPSG:22186 | POSGAR 94 / Argentina 6                                                   | metre                     | -90         |    -57       |   1        |      6.5e+06     |       0           |
| EPSG:22187 | POSGAR 94 / Argentina 7                                                   | metre                     | -90         |    -54       |   1        |      7.5e+06     |       0           |
| EPSG:22191 | Campo Inchauspe / Argentina 1                                             | metre                     | -90         |    -72       |   1        |      1.5e+06     |       0           |
| EPSG:22192 | Campo Inchauspe / Argentina 2                                             | metre                     | -90         |    -69       |   1        |      2.5e+06     |       0           |
| EPSG:22193 | Campo Inchauspe / Argentina 3                                             | metre                     | -90         |    -66       |   1        |      3.5e+06     |       0           |
| EPSG:22194 | Campo Inchauspe / Argentina 4                                             | metre                     | -90         |    -63       |   1        |      4.5e+06     |       0           |
| EPSG:22195 | Campo Inchauspe / Argentina 5                                             | metre                     | -90         |    -60       |   1        |      5.5e+06     |       0           |
| EPSG:22196 | Campo Inchauspe / Argentina 6                                             | metre                     | -90         |    -57       |   1        |      6.5e+06     |       0           |
| EPSG:22197 | Campo Inchauspe / Argentina 7                                             | metre                     | -90         |    -54       |   1        |      7.5e+06     |       0           |
| EPSG:22832 | Douala 1948 / AOF west                                                    | metre                     |   0         |     10.5     |   0.999    |      1e+06       |       1e+06       |
| EPSG:22991 | Egypt 1907 / Blue Belt                                                    | metre                     |  30         |     35       |   1        | 300000           |       1.1e+06     |
| EPSG:22992 | Egypt 1907 / Red Belt                                                     | metre                     |  30         |     31       |   1        | 615000           |  810000           |
| EPSG:22993 | Egypt 1907 / Purple Belt                                                  | metre                     |  30         |     27       |   1        | 700000           |  200000           |
| EPSG:22994 | Egypt 1907 / Extended Purple Belt                                         | metre                     |  30         |     27       |   1        | 700000           |       1.2e+06     |
| EPSG:23090 | ED50 / TM 0 N                                                             | metre                     |   0         |      0       |   0.9996   | 500000           |       0           |
| EPSG:23095 | ED50 / TM 5 NE                                                            | metre                     |   0         |      5       |   0.9996   | 500000           |       0           |
| EPSG:23830 | DGN95 / Indonesia TM-3 zone 46.2                                          | metre                     |   0         |     94.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23831 | DGN95 / Indonesia TM-3 zone 47.1                                          | metre                     |   0         |     97.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23832 | DGN95 / Indonesia TM-3 zone 47.2                                          | metre                     |   0         |    100.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23833 | DGN95 / Indonesia TM-3 zone 48.1                                          | metre                     |   0         |    103.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23834 | DGN95 / Indonesia TM-3 zone 48.2                                          | metre                     |   0         |    106.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23835 | DGN95 / Indonesia TM-3 zone 49.1                                          | metre                     |   0         |    109.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23836 | DGN95 / Indonesia TM-3 zone 49.2                                          | metre                     |   0         |    112.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23837 | DGN95 / Indonesia TM-3 zone 50.1                                          | metre                     |   0         |    115.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23838 | DGN95 / Indonesia TM-3 zone 50.2                                          | metre                     |   0         |    118.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23839 | DGN95 / Indonesia TM-3 zone 51.1                                          | metre                     |   0         |    121.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23840 | DGN95 / Indonesia TM-3 zone 51.2                                          | metre                     |   0         |    124.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23841 | DGN95 / Indonesia TM-3 zone 52.1                                          | metre                     |   0         |    127.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23842 | DGN95 / Indonesia TM-3 zone 52.2                                          | metre                     |   0         |    130.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23843 | DGN95 / Indonesia TM-3 zone 53.1                                          | metre                     |   0         |    133.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23844 | DGN95 / Indonesia TM-3 zone 53.2                                          | metre                     |   0         |    136.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:23845 | DGN95 / Indonesia TM-3 zone 54.1                                          | metre                     |   0         |    139.5     |   0.9999   | 200000           |       1.5e+06     |
| EPSG:24891 | PSAD56 / Peru west zone                                                   | metre                     |  -6         |    -80.5     |   0.99983  | 222000           |       1.42683e+06 |
| EPSG:24892 | PSAD56 / Peru central zone                                                | metre                     |  -9.5       |    -76       |   0.99933  | 720000           |       1.03998e+06 |
| EPSG:24893 | PSAD56 / Peru east zone                                                   | metre                     |  -9.5       |    -70.5     |   0.99953  |      1.324e+06   |       1.04008e+06 |
| EPSG:25000 | Leigon / Ghana Metre Grid                                                 | metre                     |   4.66667   |     -1       |   0.99975  | 274320           |       0           |
| EPSG:25391 | Luzon 1911 / Philippines zone I                                           | metre                     |   0         |    117       |   0.99995  | 500000           |       0           |
| EPSG:25392 | Luzon 1911 / Philippines zone II                                          | metre                     |   0         |    119       |   0.99995  | 500000           |       0           |
| EPSG:25393 | Luzon 1911 / Philippines zone III                                         | metre                     |   0         |    121       |   0.99995  | 500000           |       0           |
| EPSG:25394 | Luzon 1911 / Philippines zone IV                                          | metre                     |   0         |    123       |   0.99995  | 500000           |       0           |
| EPSG:25395 | Luzon 1911 / Philippines zone V                                           | metre                     |   0         |    125       |   0.99995  | 500000           |       0           |
| EPSG:25884 | ETRS89 / TM Baltic93                                                      | metre                     |   0         |     24       |   0.9996   | 500000           |       0           |
| EPSG:26391 | Minna / Nigeria West Belt                                                 | metre                     |   4         |      4.5     |   0.99975  | 230738           |       0           |
| EPSG:26392 | Minna / Nigeria Mid Belt                                                  | metre                     |   4         |      8.5     |   0.99975  | 670554           |       0           |
| EPSG:26393 | Minna / Nigeria East Belt                                                 | metre                     |   4         |     12.5     |   0.99975  |      1.11037e+06 |       0           |
| EPSG:26591 | Monte Mario / Italy zone 1                                                | metre                     |   0         |      9       |   0.9996   |      1.5e+06     |       0           |
| EPSG:26592 | Monte Mario / Italy zone 2                                                | metre                     |   0         |     15       |   0.9996   |      2.52e+06    |       0           |
| EPSG:26729 | NAD27 / Alabama East                                                      | US survey foot            |  30.5       |    -85.8333  |   0.99996  | 152400           |       0           |
| EPSG:26730 | NAD27 / Alabama West                                                      | US survey foot            |  30         |    -87.5     |   0.999933 | 152400           |       0           |
| EPSG:26732 | NAD27 / Alaska zone 2                                                     | US survey foot            |  54         |   -142       |   0.9999   | 152400           |       0           |
| EPSG:26733 | NAD27 / Alaska zone 3                                                     | US survey foot            |  54         |   -146       |   0.9999   | 152400           |       0           |
| EPSG:26734 | NAD27 / Alaska zone 4                                                     | US survey foot            |  54         |   -150       |   0.9999   | 152400           |       0           |
| EPSG:26735 | NAD27 / Alaska zone 5                                                     | US survey foot            |  54         |   -154       |   0.9999   | 152400           |       0           |
| EPSG:26736 | NAD27 / Alaska zone 6                                                     | US survey foot            |  54         |   -158       |   0.9999   | 152400           |       0           |
| EPSG:26737 | NAD27 / Alaska zone 7                                                     | US survey foot            |  54         |   -162       |   0.9999   | 213360           |       0           |
| EPSG:26738 | NAD27 / Alaska zone 8                                                     | US survey foot            |  54         |   -166       |   0.9999   | 152400           |       0           |
| EPSG:26739 | NAD27 / Alaska zone 9                                                     | US survey foot            |  54         |   -170       |   0.9999   | 182880           |       0           |
| EPSG:26748 | NAD27 / Arizona East                                                      | US survey foot            |  31         |   -110.167   |   0.9999   | 152400           |       0           |
| EPSG:26749 | NAD27 / Arizona Central                                                   | US survey foot            |  31         |   -111.917   |   0.9999   | 152400           |       0           |
| EPSG:26750 | NAD27 / Arizona West                                                      | US survey foot            |  31         |   -113.75    |   0.999933 | 152400           |       0           |
| EPSG:26757 | NAD27 / Delaware                                                          | US survey foot            |  38         |    -75.4167  |   0.999995 | 152400           |       0           |
| EPSG:26758 | NAD27 / Florida East                                                      | US survey foot            |  24.3333    |    -81       |   0.999941 | 152400           |       0           |
| EPSG:26759 | NAD27 / Florida West                                                      | US survey foot            |  24.3333    |    -82       |   0.999941 | 152400           |       0           |
| EPSG:26766 | NAD27 / Georgia East                                                      | US survey foot            |  30         |    -82.1667  |   0.9999   | 152400           |       0           |
| EPSG:26767 | NAD27 / Georgia West                                                      | US survey foot            |  30         |    -84.1667  |   0.9999   | 152400           |       0           |
| EPSG:26768 | NAD27 / Idaho East                                                        | US survey foot            |  41.6667    |   -112.167   |   0.999947 | 152400           |       0           |
| EPSG:26769 | NAD27 / Idaho Central                                                     | US survey foot            |  41.6667    |   -114       |   0.999947 | 152400           |       0           |
| EPSG:26770 | NAD27 / Idaho West                                                        | US survey foot            |  41.6667    |   -115.75    |   0.999933 | 152400           |       0           |
| EPSG:26771 | NAD27 / Illinois East                                                     | US survey foot            |  36.6667    |    -88.3333  |   0.999975 | 152400           |       0           |
| EPSG:26772 | NAD27 / Illinois West                                                     | US survey foot            |  36.6667    |    -90.1667  |   0.999941 | 152400           |       0           |
| EPSG:26773 | NAD27 / Indiana East                                                      | US survey foot            |  37.5       |    -85.6667  |   0.999967 | 152400           |       0           |
| EPSG:26774 | NAD27 / Indiana West                                                      | US survey foot            |  37.5       |    -87.0833  |   0.999967 | 152400           |       0           |
| EPSG:26783 | NAD27 / Maine East                                                        | US survey foot            |  43.8333    |    -68.5     |   0.9999   | 152400           |       0           |
| EPSG:26784 | NAD27 / Maine West                                                        | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 152400           |       0           |
| EPSG:26794 | NAD27 / Mississippi East                                                  | US survey foot            |  29.6667    |    -88.8333  |   0.99996  | 152400           |       0           |
| EPSG:26795 | NAD27 / Mississippi West                                                  | US survey foot            |  30.5       |    -90.3333  |   0.999941 | 152400           |       0           |
| EPSG:26796 | NAD27 / Missouri East                                                     | US survey foot            |  35.8333    |    -90.5     |   0.999933 | 152400           |       0           |
| EPSG:26797 | NAD27 / Missouri Central                                                  | US survey foot            |  35.8333    |    -92.5     |   0.999933 | 152400           |       0           |
| EPSG:26798 | NAD27 / Missouri West                                                     | US survey foot            |  36.1667    |    -94.5     |   0.999941 | 152400           |       0           |
| EPSG:26801 | NAD27 / Michigan East                                                     | US survey foot            |  41.5       |    -83.6667  |   0.999943 | 152400           |       0           |
| EPSG:26802 | NAD27 / Michigan Old Central                                              | US survey foot            |  41.5       |    -85.75    |   0.999909 | 152400           |       0           |
| EPSG:26803 | NAD27 / Michigan West                                                     | US survey foot            |  41.5       |    -88.75    |   0.999909 | 152400           |       0           |
| EPSG:26814 | NAD83 / Maine East (ftUS)                                                 | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26815 | NAD83 / Maine West (ftUS)                                                 | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26825 | NAD83(HARN) / Maine East (ftUS)                                           | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26826 | NAD83(HARN) / Maine West (ftUS)                                           | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26836 | NAD83(NSRS2007) / Maine East (ftUS)                                       | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26837 | NAD83(NSRS2007) / Maine West (ftUS)                                       | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26847 | NAD83 / Maine East (ftUS)                                                 | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26848 | NAD83 / Maine West (ftUS)                                                 | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26855 | NAD83(HARN) / Maine East (ftUS)                                           | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26856 | NAD83(HARN) / Maine West (ftUS)                                           | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26863 | NAD83(NSRS2007) / Maine East (ftUS)                                       | US survey foot            |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26864 | NAD83(NSRS2007) / Maine West (ftUS)                                       | US survey foot            |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26891 | NAD83(CSRS) / MTM zone 11                                                 | metre                     |   0         |    -82.5     |   0.9999   | 304800           |       0           |
| EPSG:26892 | NAD83(CSRS) / MTM zone 12                                                 | metre                     |   0         |    -81       |   0.9999   | 304800           |       0           |
| EPSG:26893 | NAD83(CSRS) / MTM zone 13                                                 | metre                     |   0         |    -84       |   0.9999   | 304800           |       0           |
| EPSG:26894 | NAD83(CSRS) / MTM zone 14                                                 | metre                     |   0         |    -87       |   0.9999   | 304800           |       0           |
| EPSG:26895 | NAD83(CSRS) / MTM zone 15                                                 | metre                     |   0         |    -90       |   0.9999   | 304800           |       0           |
| EPSG:26896 | NAD83(CSRS) / MTM zone 16                                                 | metre                     |   0         |    -93       |   0.9999   | 304800           |       0           |
| EPSG:26897 | NAD83(CSRS) / MTM zone 17                                                 | metre                     |   0         |    -96       |   0.9999   | 304800           |       0           |
| EPSG:26898 | NAD83(CSRS) / MTM zone 1                                                  | metre                     |   0         |    -53       |   0.9999   | 304800           |       0           |
| EPSG:26899 | NAD83(CSRS) / MTM zone 2                                                  | metre                     |   0         |    -56       |   0.9999   | 304800           |       0           |
| EPSG:26929 | NAD83 / Alabama East                                                      | metre                     |  30.5       |    -85.8333  |   0.99996  | 200000           |       0           |
| EPSG:26930 | NAD83 / Alabama West                                                      | metre                     |  30         |    -87.5     |   0.999933 | 600000           |       0           |
| EPSG:26932 | NAD83 / Alaska zone 2                                                     | metre                     |  54         |   -142       |   0.9999   | 500000           |       0           |
| EPSG:26933 | NAD83 / Alaska zone 3                                                     | metre                     |  54         |   -146       |   0.9999   | 500000           |       0           |
| EPSG:26934 | NAD83 / Alaska zone 4                                                     | metre                     |  54         |   -150       |   0.9999   | 500000           |       0           |
| EPSG:26935 | NAD83 / Alaska zone 5                                                     | metre                     |  54         |   -154       |   0.9999   | 500000           |       0           |
| EPSG:26936 | NAD83 / Alaska zone 6                                                     | metre                     |  54         |   -158       |   0.9999   | 500000           |       0           |
| EPSG:26937 | NAD83 / Alaska zone 7                                                     | metre                     |  54         |   -162       |   0.9999   | 500000           |       0           |
| EPSG:26938 | NAD83 / Alaska zone 8                                                     | metre                     |  54         |   -166       |   0.9999   | 500000           |       0           |
| EPSG:26939 | NAD83 / Alaska zone 9                                                     | metre                     |  54         |   -170       |   0.9999   | 500000           |       0           |
| EPSG:26948 | NAD83 / Arizona East                                                      | metre                     |  31         |   -110.167   |   0.9999   | 213360           |       0           |
| EPSG:26949 | NAD83 / Arizona Central                                                   | metre                     |  31         |   -111.917   |   0.9999   | 213360           |       0           |
| EPSG:26950 | NAD83 / Arizona West                                                      | metre                     |  31         |   -113.75    |   0.999933 | 213360           |       0           |
| EPSG:26957 | NAD83 / Delaware                                                          | metre                     |  38         |    -75.4167  |   0.999995 | 200000           |       0           |
| EPSG:26958 | NAD83 / Florida East                                                      | metre                     |  24.3333    |    -81       |   0.999941 | 200000           |       0           |
| EPSG:26959 | NAD83 / Florida West                                                      | metre                     |  24.3333    |    -82       |   0.999941 | 200000           |       0           |
| EPSG:26961 | NAD83 / Hawaii zone 1                                                     | metre                     |  18.8333    |   -155.5     |   0.999967 | 500000           |       0           |
| EPSG:26962 | NAD83 / Hawaii zone 2                                                     | metre                     |  20.3333    |   -156.667   |   0.999967 | 500000           |       0           |
| EPSG:26963 | NAD83 / Hawaii zone 3                                                     | metre                     |  21.1667    |   -158       |   0.99999  | 500000           |       0           |
| EPSG:26964 | NAD83 / Hawaii zone 4                                                     | metre                     |  21.8333    |   -159.5     |   0.99999  | 500000           |       0           |
| EPSG:26965 | NAD83 / Hawaii zone 5                                                     | metre                     |  21.6667    |   -160.167   |   1        | 500000           |       0           |
| EPSG:26966 | NAD83 / Georgia East                                                      | metre                     |  30         |    -82.1667  |   0.9999   | 200000           |       0           |
| EPSG:26967 | NAD83 / Georgia West                                                      | metre                     |  30         |    -84.1667  |   0.9999   | 700000           |       0           |
| EPSG:26968 | NAD83 / Idaho East                                                        | metre                     |  41.6667    |   -112.167   |   0.999947 | 200000           |       0           |
| EPSG:26969 | NAD83 / Idaho Central                                                     | metre                     |  41.6667    |   -114       |   0.999947 | 500000           |       0           |
| EPSG:26970 | NAD83 / Idaho West                                                        | metre                     |  41.6667    |   -115.75    |   0.999933 | 800000           |       0           |
| EPSG:26971 | NAD83 / Illinois East                                                     | metre                     |  36.6667    |    -88.3333  |   0.999975 | 300000           |       0           |
| EPSG:26972 | NAD83 / Illinois West                                                     | metre                     |  36.6667    |    -90.1667  |   0.999941 | 700000           |       0           |
| EPSG:26973 | NAD83 / Indiana East                                                      | metre                     |  37.5       |    -85.6667  |   0.999967 | 100000           |  250000           |
| EPSG:26974 | NAD83 / Indiana West                                                      | metre                     |  37.5       |    -87.0833  |   0.999967 | 900000           |  250000           |
| EPSG:26983 | NAD83 / Maine East                                                        | metre                     |  43.6667    |    -68.5     |   0.9999   | 300000           |       0           |
| EPSG:26984 | NAD83 / Maine West                                                        | metre                     |  42.8333    |    -70.1667  |   0.999967 | 900000           |       0           |
| EPSG:26994 | NAD83 / Mississippi East                                                  | metre                     |  29.5       |    -88.8333  |   0.99995  | 300000           |       0           |
| EPSG:26995 | NAD83 / Mississippi West                                                  | metre                     |  29.5       |    -90.3333  |   0.99995  | 700000           |       0           |
| EPSG:26996 | NAD83 / Missouri East                                                     | metre                     |  35.8333    |    -90.5     |   0.999933 | 250000           |       0           |
| EPSG:26997 | NAD83 / Missouri Central                                                  | metre                     |  35.8333    |    -92.5     |   0.999933 | 500000           |       0           |
| EPSG:26998 | NAD83 / Missouri West                                                     | metre                     |  36.1667    |    -94.5     |   0.999941 | 850000           |       0           |
| EPSG:27205 | NZGD49 / Mount Eden Circuit                                               | metre                     | -36.8799    |    174.764   |   0.9999   | 300000           |  700000           |
| EPSG:27206 | NZGD49 / Bay of Plenty Circuit                                            | metre                     | -37.7612    |    176.466   |   1        | 300000           |  700000           |
| EPSG:27207 | NZGD49 / Poverty Bay Circuit                                              | metre                     | -38.6247    |    177.886   |   1        | 300000           |  700000           |
| EPSG:27208 | NZGD49 / Hawkes Bay Circuit                                               | metre                     | -39.6509    |    176.674   |   1        | 300000           |  700000           |
| EPSG:27209 | NZGD49 / Taranaki Circuit                                                 | metre                     | -39.1358    |    174.228   |   1        | 300000           |  700000           |
| EPSG:27210 | NZGD49 / Tuhirangi Circuit                                                | metre                     | -39.5125    |    175.64    |   1        | 300000           |  700000           |
| EPSG:27211 | NZGD49 / Wanganui Circuit                                                 | metre                     | -40.2419    |    175.488   |   1        | 300000           |  700000           |
| EPSG:27212 | NZGD49 / Wairarapa Circuit                                                | metre                     | -40.9255    |    175.647   |   1        | 300000           |  700000           |
| EPSG:27213 | NZGD49 / Wellington Circuit                                               | metre                     | -41.3013    |    174.777   |   1        | 300000           |  700000           |
| EPSG:27214 | NZGD49 / Collingwood Circuit                                              | metre                     | -40.7148    |    172.672   |   1        | 300000           |  700000           |
| EPSG:27215 | NZGD49 / Nelson Circuit                                                   | metre                     | -41.2745    |    173.299   |   1        | 300000           |  700000           |
| EPSG:27216 | NZGD49 / Karamea Circuit                                                  | metre                     | -41.2899    |    172.109   |   1        | 300000           |  700000           |
| EPSG:27217 | NZGD49 / Buller Circuit                                                   | metre                     | -41.8108    |    171.581   |   1        | 300000           |  700000           |
| EPSG:27218 | NZGD49 / Grey Circuit                                                     | metre                     | -42.3337    |    171.55    |   1        | 300000           |  700000           |
| EPSG:27219 | NZGD49 / Amuri Circuit                                                    | metre                     | -42.6891    |    173.01    |   1        | 300000           |  700000           |
| EPSG:27220 | NZGD49 / Marlborough Circuit                                              | metre                     | -41.5445    |    173.802   |   1        | 300000           |  700000           |
| EPSG:27221 | NZGD49 / Hokitika Circuit                                                 | metre                     | -42.8863    |    170.98    |   1        | 300000           |  700000           |
| EPSG:27222 | NZGD49 / Okarito Circuit                                                  | metre                     | -43.1101    |    170.261   |   1        | 300000           |  700000           |
| EPSG:27223 | NZGD49 / Jacksons Bay Circuit                                             | metre                     | -43.9778    |    168.606   |   1        | 300000           |  700000           |
| EPSG:27224 | NZGD49 / Mount Pleasant Circuit                                           | metre                     | -43.5906    |    172.727   |   1        | 300000           |  700000           |
| EPSG:27225 | NZGD49 / Gawler Circuit                                                   | metre                     | -43.7487    |    171.361   |   1        | 300000           |  700000           |
| EPSG:27226 | NZGD49 / Timaru Circuit                                                   | metre                     | -44.4022    |    171.057   |   1        | 300000           |  700000           |
| EPSG:27227 | NZGD49 / Lindis Peak Circuit                                              | metre                     | -44.7353    |    169.468   |   1        | 300000           |  700000           |
| EPSG:27228 | NZGD49 / Mount Nicholas Circuit                                           | metre                     | -45.1329    |    168.399   |   1        | 300000           |  700000           |
| EPSG:27229 | NZGD49 / Mount York Circuit                                               | metre                     | -45.5637    |    167.739   |   1        | 300000           |  700000           |
| EPSG:27230 | NZGD49 / Observation Point Circuit                                        | metre                     | -45.8162    |    170.629   |   1        | 300000           |  700000           |
| EPSG:27231 | NZGD49 / North Taieri Circuit                                             | metre                     | -45.8615    |    170.283   |   0.99996  | 300000           |  700000           |
| EPSG:27232 | NZGD49 / Bluff Circuit                                                    | metre                     | -46.6       |    168.343   |   1        | 300003           |  700000           |
| EPSG:27291 | NZGD49 / North Island Grid                                                | British yard (Sears 1922) | -39         |    175.5     |   1        | 274320           |  365759           |
| EPSG:27292 | NZGD49 / South Island Grid                                                | British yard (Sears 1922) | -44         |    171.5     |   1        | 457199           |  457199           |
| EPSG:27391 | NGO 1948 (Oslo) / NGO zone I                                              | metre                     |  58         |     -4.66667 |   1        |      0           |       0           |
| EPSG:27392 | NGO 1948 (Oslo) / NGO zone II                                             | metre                     |  58         |     -2.33333 |   1        |      0           |       0           |
| EPSG:27393 | NGO 1948 (Oslo) / NGO zone III                                            | metre                     |  58         |      0       |   1        |      0           |       0           |
| EPSG:27394 | NGO 1948 (Oslo) / NGO zone IV                                             | metre                     |  58         |      2.5     |   1        |      0           |       0           |
| EPSG:27395 | NGO 1948 (Oslo) / NGO zone V                                              | metre                     |  58         |      6.16667 |   1        |      0           |       0           |
| EPSG:27396 | NGO 1948 (Oslo) / NGO zone VI                                             | metre                     |  58         |     10.1667  |   1        |      0           |       0           |
| EPSG:27397 | NGO 1948 (Oslo) / NGO zone VII                                            | metre                     |  58         |     14.1667  |   1        |      0           |       0           |
| EPSG:27398 | NGO 1948 (Oslo) / NGO zone VIII                                           | metre                     |  58         |     18.3333  |   1        |      0           |       0           |
| EPSG:27492 | Datum 73 / Modified Portuguese Grid                                       | metre                     |  39.6667    |     -8.13191 |   1        |    180.598       |     -86.99        |
| EPSG:27493 | Datum 73 / Modified Portuguese Grid                                       | metre                     |  39.6667    |     -8.13191 |   1        |    180.598       |     -86.99        |
| EPSG:27700 | OSGB36 / British National Grid                                            | metre                     |  49         |     -2       |   0.999601 | 400000           | -100000           |
| EPSG:28192 | Palestine 1923 / Palestine Belt                                           | metre                     |  31.7341    |     35.2121  |   1        | 170252           |       1.12687e+06 |
| EPSG:28348 | GDA94 / MGA zone 48                                                       | metre                     |   0         |    105       |   0.9996   | 500000           |       1e+07       |
| EPSG:28349 | GDA94 / MGA zone 49                                                       | metre                     |   0         |    111       |   0.9996   | 500000           |       1e+07       |
| EPSG:28350 | GDA94 / MGA zone 50                                                       | metre                     |   0         |    117       |   0.9996   | 500000           |       1e+07       |
| EPSG:28351 | GDA94 / MGA zone 51                                                       | metre                     |   0         |    123       |   0.9996   | 500000           |       1e+07       |
| EPSG:28352 | GDA94 / MGA zone 52                                                       | metre                     |   0         |    129       |   0.9996   | 500000           |       1e+07       |
| EPSG:28353 | GDA94 / MGA zone 53                                                       | metre                     |   0         |    135       |   0.9996   | 500000           |       1e+07       |
| EPSG:28354 | GDA94 / MGA zone 54                                                       | metre                     |   0         |    141       |   0.9996   | 500000           |       1e+07       |
| EPSG:28355 | GDA94 / MGA zone 55                                                       | metre                     |   0         |    147       |   0.9996   | 500000           |       1e+07       |
| EPSG:28356 | GDA94 / MGA zone 56                                                       | metre                     |   0         |    153       |   0.9996   | 500000           |       1e+07       |
| EPSG:28357 | GDA94 / MGA zone 57                                                       | metre                     |   0         |    159       |   0.9996   | 500000           |       1e+07       |
| EPSG:28358 | GDA94 / MGA zone 58                                                       | metre                     |   0         |    165       |   0.9996   | 500000           |       1e+07       |
| EPSG:28600 | Qatar 1974 / Qatar National Grid                                          | metre                     |  24.45      |     51.2167  |   0.99999  | 200000           |  300000           |
| EPSG:29900 | TM65 / Irish Grid                                                         | metre                     |  53.5       |     -8       |   1.00004  | 200000           |  250000           |
| EPSG:29901 | OSNI 1952 / Irish National Grid                                           | metre                     |  53.5       |     -8       |   1        | 200000           |  250000           |
| EPSG:29902 | TM65 / Irish Grid                                                         | metre                     |  53.5       |     -8       |   1.00004  | 200000           |  250000           |
| EPSG:29903 | TM75 / Irish Grid                                                         | metre                     |  53.5       |     -8       |   1.00004  | 200000           |  250000           |
| EPSG:30161 | Tokyo / Japan Plane Rectangular CS I                                      | metre                     |  33         |    129.5     |   0.9999   |      0           |       0           |
| EPSG:30162 | Tokyo / Japan Plane Rectangular CS II                                     | metre                     |  33         |    131       |   0.9999   |      0           |       0           |
| EPSG:30163 | Tokyo / Japan Plane Rectangular CS III                                    | metre                     |  36         |    132.167   |   0.9999   |      0           |       0           |
| EPSG:30164 | Tokyo / Japan Plane Rectangular CS IV                                     | metre                     |  33         |    133.5     |   0.9999   |      0           |       0           |
| EPSG:30165 | Tokyo / Japan Plane Rectangular CS V                                      | metre                     |  36         |    134.333   |   0.9999   |      0           |       0           |
| EPSG:30166 | Tokyo / Japan Plane Rectangular CS VI                                     | metre                     |  36         |    136       |   0.9999   |      0           |       0           |
| EPSG:30167 | Tokyo / Japan Plane Rectangular CS VII                                    | metre                     |  36         |    137.167   |   0.9999   |      0           |       0           |
| EPSG:30168 | Tokyo / Japan Plane Rectangular CS VIII                                   | metre                     |  36         |    138.5     |   0.9999   |      0           |       0           |
| EPSG:30169 | Tokyo / Japan Plane Rectangular CS IX                                     | metre                     |  36         |    139.833   |   0.9999   |      0           |       0           |
| EPSG:30170 | Tokyo / Japan Plane Rectangular CS X                                      | metre                     |  40         |    140.833   |   0.9999   |      0           |       0           |
| EPSG:30171 | Tokyo / Japan Plane Rectangular CS XI                                     | metre                     |  44         |    140.25    |   0.9999   |      0           |       0           |
| EPSG:30172 | Tokyo / Japan Plane Rectangular CS XII                                    | metre                     |  44         |    142.25    |   0.9999   |      0           |       0           |
| EPSG:30173 | Tokyo / Japan Plane Rectangular CS XIII                                   | metre                     |  44         |    144.25    |   0.9999   |      0           |       0           |
| EPSG:30174 | Tokyo / Japan Plane Rectangular CS XIV                                    | metre                     |  26         |    142       |   0.9999   |      0           |       0           |
| EPSG:30175 | Tokyo / Japan Plane Rectangular CS XV                                     | metre                     |  26         |    127.5     |   0.9999   |      0           |       0           |
| EPSG:30176 | Tokyo / Japan Plane Rectangular CS XVI                                    | metre                     |  26         |    124       |   0.9999   |      0           |       0           |
| EPSG:30177 | Tokyo / Japan Plane Rectangular CS XVII                                   | metre                     |  26         |    131       |   0.9999   |      0           |       0           |
| EPSG:30178 | Tokyo / Japan Plane Rectangular CS XVIII                                  | metre                     |  20         |    136       |   0.9999   |      0           |       0           |
| EPSG:30179 | Tokyo / Japan Plane Rectangular CS XIX                                    | metre                     |  26         |    154       |   0.9999   |      0           |       0           |
| EPSG:30800 | RT38 2.5 gon V                                                            | metre                     |   0         |     15.8083  |   1        |      1.5e+06     |       0           |
| EPSG:31154 | Zanderij / TM 54 NW                                                       | metre                     |   0         |    -54       |   0.9996   | 500000           |       0           |
| EPSG:31170 | Zanderij / Suriname Old TM                                                | metre                     |   0         |    -55.6833  |   0.9996   | 500000           |       0           |
| EPSG:31171 | Zanderij / Suriname TM                                                    | metre                     |   0         |    -55.6833  |   0.9999   | 500000           |       0           |
| EPSG:31251 | MGI (Ferro) / Austria GK West Zone                                        | metre                     |   0         |     28       |   1        |      0           |      -5e+06       |
| EPSG:31252 | MGI (Ferro) / Austria GK Central Zone                                     | metre                     |   0         |     31       |   1        |      0           |      -5e+06       |
| EPSG:31253 | MGI (Ferro) / Austria GK East Zone                                        | metre                     |   0         |     34       |   1        |      0           |      -5e+06       |
| EPSG:31254 | MGI / Austria GK West                                                     | metre                     |   0         |     10.3333  |   1        |      0           |      -5e+06       |
| EPSG:31255 | MGI / Austria GK Central                                                  | metre                     |   0         |     13.3333  |   1        |      0           |      -5e+06       |
| EPSG:31256 | MGI / Austria GK East                                                     | metre                     |   0         |     16.3333  |   1        |      0           |      -5e+06       |
| EPSG:31257 | MGI / Austria GK M28                                                      | metre                     |   0         |     10.3333  |   1        | 150000           |      -5e+06       |
| EPSG:31258 | MGI / Austria GK M31                                                      | metre                     |   0         |     13.3333  |   1        | 450000           |      -5e+06       |
| EPSG:31259 | MGI / Austria GK M34                                                      | metre                     |   0         |     16.3333  |   1        | 750000           |      -5e+06       |
| EPSG:31265 | MGI / Balkans zone 5                                                      | metre                     |   0         |     15       |   0.9999   |      5.5e+06     |       0           |
| EPSG:31266 | MGI / Balkans zone 6                                                      | metre                     |   0         |     18       |   0.9999   |      6.5e+06     |       0           |
| EPSG:31267 | MGI / Balkans zone 7                                                      | metre                     |   0         |     21       |   0.9999   |      7.5e+06     |       0           |
| EPSG:31268 | MGI / Balkans zone 8                                                      | metre                     |   0         |     21       |   0.9999   |      7.5e+06     |       0           |
| EPSG:31275 | MGI 1901 / Balkans zone 5                                                 | metre                     |   0         |     15       |   0.9999   |      5.5e+06     |       0           |
| EPSG:31276 | MGI 1901 / Balkans zone 6                                                 | metre                     |   0         |     18       |   0.9999   |      6.5e+06     |       0           |
| EPSG:31277 | MGI 1901 / Balkans zone 7                                                 | metre                     |   0         |     21       |   0.9999   |      7.5e+06     |       0           |
| EPSG:31278 | MGI / Balkans zone 8                                                      | metre                     |   0         |     24       |   0.9999   |      8.5e+06     |       0           |
| EPSG:31279 | MGI 1901 / Balkans zone 8                                                 | metre                     |   0         |     24       |   0.9999   |      8.5e+06     |       0           |
| EPSG:31281 | MGI (Ferro) / Austria West Zone                                           | metre                     |   0         |     28       |   1        |      0           |       0           |
| EPSG:31282 | MGI (Ferro) / Austria Central Zone                                        | metre                     |   0         |     31       |   1        |      0           |       0           |
| EPSG:31283 | MGI (Ferro) / Austria East Zone                                           | metre                     |   0         |     34       |   1        |      0           |       0           |
| EPSG:31284 | MGI / Austria M28                                                         | metre                     |   0         |     10.3333  |   1        | 150000           |       0           |
| EPSG:31285 | MGI / Austria M31                                                         | metre                     |   0         |     13.3333  |   1        | 450000           |       0           |
| EPSG:31286 | MGI / Austria M34                                                         | metre                     |   0         |     16.3333  |   1        | 750000           |       0           |
| EPSG:31288 | MGI (Ferro) / Austria zone M28                                            | metre                     |   0         |     28       |   1        | 150000           |       0           |
| EPSG:31289 | MGI (Ferro) / Austria zone M31                                            | metre                     |   0         |     31       |   1        | 450000           |       0           |
| EPSG:31290 | MGI (Ferro) / Austria zone M34                                            | metre                     |   0         |     34       |   1        | 750000           |       0           |
| EPSG:31291 | MGI (Ferro) / Austria West Zone                                           | metre                     |   0         |     28       |   1        |      0           |       0           |
| EPSG:31292 | MGI (Ferro) / Austria Central Zone                                        | metre                     |   0         |     31       |   1        |      0           |       0           |
| EPSG:31293 | MGI (Ferro) / Austria East Zone                                           | metre                     |   0         |     34       |   1        |      0           |       0           |
| EPSG:31294 | MGI / Austria M28                                                         | metre                     |   0         |     10.3333  |   1        | 150000           |       0           |
| EPSG:31295 | MGI / Austria M31                                                         | metre                     |   0         |     13.3333  |   1        | 450000           |       0           |
| EPSG:31296 | MGI / Austria M34                                                         | metre                     |   0         |     16.3333  |   1        | 750000           |       0           |
| EPSG:31900 | KUDAMS / KTM                                                              | metre                     |   0         |     48       |   1        | 500000           |       0           |
| EPSG:31901 | KUDAMS / KTM                                                              | metre                     |   0         |     48       |   1        | 500000           |       0           |
| EPSG:32007 | NAD27 / Nevada East                                                       | US survey foot            |  34.75      |   -115.583   |   0.9999   | 152400           |       0           |
| EPSG:32008 | NAD27 / Nevada Central                                                    | US survey foot            |  34.75      |   -116.667   |   0.9999   | 152400           |       0           |
| EPSG:32009 | NAD27 / Nevada West                                                       | US survey foot            |  34.75      |   -118.583   |   0.9999   | 152400           |       0           |
| EPSG:32010 | NAD27 / New Hampshire                                                     | US survey foot            |  42.5       |    -71.6667  |   0.999967 | 152400           |       0           |
| EPSG:32011 | NAD27 / New Jersey                                                        | US survey foot            |  38.8333    |    -74.6667  |   0.999975 | 609601           |       0           |
| EPSG:32012 | NAD27 / New Mexico East                                                   | US survey foot            |  31         |   -104.333   |   0.999909 | 152400           |       0           |
| EPSG:32013 | NAD27 / New Mexico Central                                                | US survey foot            |  31         |   -106.25    |   0.9999   | 152400           |       0           |
| EPSG:32014 | NAD27 / New Mexico West                                                   | US survey foot            |  31         |   -107.833   |   0.999917 | 152400           |       0           |
| EPSG:32015 | NAD27 / New York East                                                     | US survey foot            |  40         |    -74.3333  |   0.999967 | 152400           |       0           |
| EPSG:32016 | NAD27 / New York Central                                                  | US survey foot            |  40         |    -76.5833  |   0.999938 | 152400           |       0           |
| EPSG:32017 | NAD27 / New York West                                                     | US survey foot            |  40         |    -78.5833  |   0.999938 | 152400           |       0           |
| EPSG:32030 | NAD27 / Rhode Island                                                      | US survey foot            |  41.0833    |    -71.5     |   0.999994 | 152400           |       0           |
| EPSG:32045 | NAD27 / Vermont                                                           | US survey foot            |  42.5       |    -72.5     |   0.999964 | 152400           |       0           |
| EPSG:32055 | NAD27 / Wyoming East                                                      | US survey foot            |  40.6667    |   -105.167   |   0.999941 | 152400           |       0           |
| EPSG:32056 | NAD27 / Wyoming East Central                                              | US survey foot            |  40.6667    |   -107.333   |   0.999941 | 152400           |       0           |
| EPSG:32057 | NAD27 / Wyoming West Central                                              | US survey foot            |  40.6667    |   -108.75    |   0.999941 | 152400           |       0           |
| EPSG:32058 | NAD27 / Wyoming West                                                      | US survey foot            |  40.6667    |   -110.083   |   0.999941 | 152400           |       0           |
| EPSG:32064 | NAD27 / BLM 14N (ftUS)                                                    | US survey foot            |   0         |    -99       |   0.9996   | 500000           |       0           |
| EPSG:32065 | NAD27 / BLM 15N (ftUS)                                                    | US survey foot            |   0         |    -93       |   0.9996   | 500000           |       0           |
| EPSG:32066 | NAD27 / BLM 16N (ftUS)                                                    | US survey foot            |   0         |    -87       |   0.9996   | 500000           |       0           |
| EPSG:32067 | NAD27 / BLM 17N (ftUS)                                                    | US survey foot            |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:32074 | NAD27 / BLM 14N (ftUS)                                                    | US survey foot            |   0         |    -99       |   0.9996   | 500000           |       0           |
| EPSG:32075 | NAD27 / BLM 15N (ftUS)                                                    | US survey foot            |   0         |    -93       |   0.9996   | 500000           |       0           |
| EPSG:32076 | NAD27 / BLM 16N (ftUS)                                                    | US survey foot            |   0         |    -87       |   0.9996   | 500000           |       0           |
| EPSG:32077 | NAD27 / BLM 17N (ftUS)                                                    | US survey foot            |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:32081 | NAD27 / MTM zone 1                                                        | metre                     |   0         |    -53       |   0.9999   | 304800           |       0           |
| EPSG:32082 | NAD27 / MTM zone 2                                                        | metre                     |   0         |    -56       |   0.9999   | 304800           |       0           |
| EPSG:32083 | NAD27 / MTM zone 3                                                        | metre                     |   0         |    -58.5     |   0.9999   | 304800           |       0           |
| EPSG:32084 | NAD27 / MTM zone 4                                                        | metre                     |   0         |    -61.5     |   0.9999   | 304800           |       0           |
| EPSG:32085 | NAD27 / MTM zone 5                                                        | metre                     |   0         |    -64.5     |   0.9999   | 304800           |       0           |
| EPSG:32086 | NAD27 / MTM zone 6                                                        | metre                     |   0         |    -67.5     |   0.9999   | 304800           |       0           |
| EPSG:32107 | NAD83 / Nevada East                                                       | metre                     |  34.75      |   -115.583   |   0.9999   | 200000           |       8e+06       |
| EPSG:32108 | NAD83 / Nevada Central                                                    | metre                     |  34.75      |   -116.667   |   0.9999   | 500000           |       6e+06       |
| EPSG:32109 | NAD83 / Nevada West                                                       | metre                     |  34.75      |   -118.583   |   0.9999   | 800000           |       4e+06       |
| EPSG:32110 | NAD83 / New Hampshire                                                     | metre                     |  42.5       |    -71.6667  |   0.999967 | 300000           |       0           |
| EPSG:32111 | NAD83 / New Jersey                                                        | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:32112 | NAD83 / New Mexico East                                                   | metre                     |  31         |   -104.333   |   0.999909 | 165000           |       0           |
| EPSG:32113 | NAD83 / New Mexico Central                                                | metre                     |  31         |   -106.25    |   0.9999   | 500000           |       0           |
| EPSG:32114 | NAD83 / New Mexico West                                                   | metre                     |  31         |   -107.833   |   0.999917 | 830000           |       0           |
| EPSG:32115 | NAD83 / New York East                                                     | metre                     |  38.8333    |    -74.5     |   0.9999   | 150000           |       0           |
| EPSG:32116 | NAD83 / New York Central                                                  | metre                     |  40         |    -76.5833  |   0.999938 | 250000           |       0           |
| EPSG:32117 | NAD83 / New York West                                                     | metre                     |  40         |    -78.5833  |   0.999938 | 350000           |       0           |
| EPSG:32130 | NAD83 / Rhode Island                                                      | metre                     |  41.0833    |    -71.5     |   0.999994 | 100000           |       0           |
| EPSG:32145 | NAD83 / Vermont                                                           | metre                     |  42.5       |    -72.5     |   0.999964 | 500000           |       0           |
| EPSG:32155 | NAD83 / Wyoming East                                                      | metre                     |  40.5       |   -105.167   |   0.999938 | 200000           |       0           |
| EPSG:32156 | NAD83 / Wyoming East Central                                              | metre                     |  40.5       |   -107.333   |   0.999938 | 400000           |  100000           |
| EPSG:32157 | NAD83 / Wyoming West Central                                              | metre                     |  40.5       |   -108.75    |   0.999938 | 600000           |       0           |
| EPSG:32158 | NAD83 / Wyoming West                                                      | metre                     |  40.5       |   -110.083   |   0.999938 | 800000           |  100000           |
| EPSG:32164 | NAD83 / BLM 14N (ftUS)                                                    | US survey foot            |   0         |    -99       |   0.9996   | 500000           |       0           |
| EPSG:32165 | NAD83 / BLM 15N (ftUS)                                                    | US survey foot            |   0         |    -93       |   0.9996   | 500000           |       0           |
| EPSG:32166 | NAD83 / BLM 16N (ftUS)                                                    | US survey foot            |   0         |    -87       |   0.9996   | 500000           |       0           |
| EPSG:32167 | NAD83 / BLM 17N (ftUS)                                                    | US survey foot            |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:32180 | NAD83 / SCoPQ zone 2                                                      | metre                     |   0         |    -55.5     |   0.9999   | 304800           |       0           |
| EPSG:32181 | NAD83 / MTM zone 1                                                        | metre                     |   0         |    -53       |   0.9999   | 304800           |       0           |
| EPSG:32182 | NAD83 / MTM zone 2                                                        | metre                     |   0         |    -56       |   0.9999   | 304800           |       0           |
| EPSG:32183 | NAD83 / MTM zone 3                                                        | metre                     |   0         |    -58.5     |   0.9999   | 304800           |       0           |
| EPSG:32184 | NAD83 / MTM zone 4                                                        | metre                     |   0         |    -61.5     |   0.9999   | 304800           |       0           |
| EPSG:32185 | NAD83 / MTM zone 5                                                        | metre                     |   0         |    -64.5     |   0.9999   | 304800           |       0           |
| EPSG:32186 | NAD83 / MTM zone 6                                                        | metre                     |   0         |    -67.5     |   0.9999   | 304800           |       0           |
| EPSG:32187 | NAD83 / MTM zone 7                                                        | metre                     |   0         |    -70.5     |   0.9999   | 304800           |       0           |
| EPSG:32188 | NAD83 / MTM zone 8                                                        | metre                     |   0         |    -73.5     |   0.9999   | 304800           |       0           |
| EPSG:32189 | NAD83 / MTM zone 9                                                        | metre                     |   0         |    -76.5     |   0.9999   | 304800           |       0           |
| EPSG:32190 | NAD83 / MTM zone 10                                                       | metre                     |   0         |    -79.5     |   0.9999   | 304800           |       0           |
| EPSG:32191 | NAD83 / MTM zone 11                                                       | metre                     |   0         |    -82.5     |   0.9999   | 304800           |       0           |
| EPSG:32192 | NAD83 / MTM zone 12                                                       | metre                     |   0         |    -81       |   0.9999   | 304800           |       0           |
| EPSG:32193 | NAD83 / MTM zone 13                                                       | metre                     |   0         |    -84       |   0.9999   | 304800           |       0           |
| EPSG:32194 | NAD83 / MTM zone 14                                                       | metre                     |   0         |    -87       |   0.9999   | 304800           |       0           |
| EPSG:32195 | NAD83 / MTM zone 15                                                       | metre                     |   0         |    -90       |   0.9999   | 304800           |       0           |
| EPSG:32196 | NAD83 / MTM zone 16                                                       | metre                     |   0         |    -93       |   0.9999   | 304800           |       0           |
| EPSG:32197 | NAD83 / MTM zone 17                                                       | metre                     |   0         |    -96       |   0.9999   | 304800           |       0           |
| EPSG:32664 | WGS 84 / BLM 14N (ftUS)                                                   | US survey foot            |   0         |    -99       |   0.9996   | 500000           |       0           |
| EPSG:32665 | WGS 84 / BLM 15N (ftUS)                                                   | US survey foot            |   0         |    -93       |   0.9996   | 500000           |       0           |
| EPSG:32666 | WGS 84 / BLM 16N (ftUS)                                                   | US survey foot            |   0         |    -87       |   0.9996   | 500000           |       0           |
| EPSG:32667 | WGS 84 / BLM 17N (ftUS)                                                   | US survey foot            |   0         |    -81       |   0.9996   | 500000           |       0           |
| EPSG:32766 | WGS 84 / TM 36 SE                                                         | metre                     |   0         |     36       |   0.9996   | 500000           |       1e+07       |


### Oblique Stereographic

| EPSG ID    | CRS name                                               | Unit   |   Latitude of origin（°） |   Central meridian（°） |   Scale factor |   False easting（m） |   False northing（m） |
|:-----------|:---------------------------------------------------------|:-------|:-----------|:-------------|:-----------|:-----------|:-----------|
| EPSG:2036  | NAD83(CSRS) / New Brunswick Stereographic                | metre  |    46.5    |    -66.5     |   0.999912 |    2500000 |    7500000 |
| EPSG:2171  | Pulkovo 1942(58) / Poland zone I                         | metre  |    50.625  |     21.0833  |   0.9998   |    4637000 |    5467000 |
| EPSG:2172  | Pulkovo 1942(58) / Poland zone II                        | metre  |    53.0019 |     21.5028  |   0.9998   |    4603000 |    5806000 |
| EPSG:2173  | Pulkovo 1942(58) / Poland zone III                       | metre  |    53.5833 |     17.0083  |   0.9998   |    3501000 |    5999000 |
| EPSG:2174  | Pulkovo 1942(58) / Poland zone IV                        | metre  |    51.6708 |     16.6722  |   0.9998   |    3703000 |    5627000 |
| EPSG:2200  | ATS77 / New Brunswick Stereographic (ATS77)              | metre  |    46.5    |    -66.5     |   0.999912 |     300000 |     800000 |
| EPSG:2290  | ATS77 / Prince Edward Isl. Stereographic (ATS77)         | metre  |    47.25   |    -63       |   0.999912 |     700000 |     400000 |
| EPSG:2291  | NAD83(CSRS98) / Prince Edward Isl. Stereographic (NAD83) | metre  |    47.25   |    -63       |   0.999912 |     400000 |     800000 |
| EPSG:2292  | NAD83(CSRS) / Prince Edward Isl. Stereographic (NAD83)   | metre  |    47.25   |    -63       |   0.999912 |     400000 |     800000 |
| EPSG:2953  | NAD83(CSRS) / New Brunswick Stereographic                | metre  |    46.5    |    -66.5     |   0.999912 |    2500000 |    7500000 |
| EPSG:2954  | NAD83(CSRS) / Prince Edward Isl. Stereographic (NAD83)   | metre  |    47.25   |    -63       |   0.999912 |     400000 |     800000 |
| EPSG:3120  | Pulkovo 1942(58) / Poland zone I                         | metre  |    50.625  |     21.0833  |   0.9998   |    4637000 |    5467000 |
| EPSG:3328  | Pulkovo 1942(58) / GUGiK-80                              | metre  |    52.1667 |     19.1667  |   0.999714 |     500000 |     500000 |
| EPSG:3844  | Pulkovo 1942(58) / Stereo70                              | metre  |    46      |     25       |   0.99975  |     500000 |     500000 |
| EPSG:5588  | NAD27 / New Brunswick Stereographic (NAD27)              | foot   |    46.5    |    -66.5     |   0.999912 |     304800 |     304800 |
| EPSG:22780 | Deir ez Zor / Levant Stereographic                       | metre  |    34.2    |     39.15    |   0.999534 |          0 |          0 |
| EPSG:28991 | Amersfoort / RD Old                                      | metre  |    52.1562 |      5.38764 |   0.999908 |          0 |          0 |
| EPSG:28992 | Amersfoort / RD New                                      | metre  |    52.1562 |      5.38764 |   0.999908 |     155000 |     463000 |
| EPSG:31600 | Dealul Piscului 1930 / Stereo 33                         | metre  |    45.9    |     25.3925  |   0.999667 |     500000 |     500000 |
| EPSG:31700 | Pulkovo 1942(58) / Stereo70                              | metre  |    46      |     25       |   0.99975  |     500000 |     500000 |

### Transverse Mercator South Orientated

| EPSG ID    | CRS name              | Unit               |   Latitude of origin（°） |   Central meridian（°） |   Scale factor |   False easting（m） |   False northing（m） |
|:-----------|:------------------------|:-------------------|:-----------|:-----------|:-----------|:-----------|:-----------|
| EPSG:2046  | Hartebeesthoek94 / Lo15 | metre              |          0 |           15 |          1 |          0 |          0 |
| EPSG:2047  | Hartebeesthoek94 / Lo17 | metre              |          0 |           17 |          1 |          0 |          0 |
| EPSG:2048  | Hartebeesthoek94 / Lo19 | metre              |          0 |           19 |          1 |          0 |          0 |
| EPSG:2049  | Hartebeesthoek94 / Lo21 | metre              |          0 |           21 |          1 |          0 |          0 |
| EPSG:2050  | Hartebeesthoek94 / Lo23 | metre              |          0 |           23 |          1 |          0 |          0 |
| EPSG:2051  | Hartebeesthoek94 / Lo25 | metre              |          0 |           25 |          1 |          0 |          0 |
| EPSG:2052  | Hartebeesthoek94 / Lo27 | metre              |          0 |           27 |          1 |          0 |          0 |
| EPSG:2053  | Hartebeesthoek94 / Lo29 | metre              |          0 |           29 |          1 |          0 |          0 |
| EPSG:2054  | Hartebeesthoek94 / Lo31 | metre              |          0 |           31 |          1 |          0 |          0 |
| EPSG:2055  | Hartebeesthoek94 / Lo33 | metre              |          0 |           33 |          1 |          0 |          0 |
| EPSG:22275 | Cape / Lo15             | metre              |          0 |           15 |          1 |          0 |          0 |
| EPSG:22277 | Cape / Lo17             | metre              |          0 |           17 |          1 |          0 |          0 |
| EPSG:22279 | Cape / Lo19             | metre              |          0 |           19 |          1 |          0 |          0 |
| EPSG:22281 | Cape / Lo21             | metre              |          0 |           21 |          1 |          0 |          0 |
| EPSG:22283 | Cape / Lo23             | metre              |          0 |           23 |          1 |          0 |          0 |
| EPSG:22285 | Cape / Lo25             | metre              |          0 |           25 |          1 |          0 |          0 |
| EPSG:22287 | Cape / Lo27             | metre              |          0 |           27 |          1 |          0 |          0 |
| EPSG:22289 | Cape / Lo29             | metre              |          0 |           29 |          1 |          0 |          0 |
| EPSG:22291 | Cape / Lo31             | metre              |          0 |           31 |          1 |          0 |          0 |
| EPSG:22293 | Cape / Lo33             | metre              |          0 |           33 |          1 |          0 |          0 |
| EPSG:29371 | Schwarzeck / Lo22/11    | German legal metre |        -22 |           11 |          1 |          0 |          0 |
| EPSG:29373 | Schwarzeck / Lo22/13    | German legal metre |        -22 |           13 |          1 |          0 |          0 |
| EPSG:29375 | Schwarzeck / Lo22/15    | German legal metre |        -22 |           15 |          1 |          0 |          0 |
| EPSG:29377 | Schwarzeck / Lo22/17    | German legal metre |        -22 |           17 |          1 |          0 |          0 |
| EPSG:29379 | Schwarzeck / Lo22/19    | German legal metre |        -22 |           19 |          1 |          0 |          0 |
| EPSG:29381 | Schwarzeck / Lo22/21    | German legal metre |        -22 |           21 |          1 |          0 |          0 |
| EPSG:29383 | Schwarzeck / Lo22/23    | German legal metre |        -22 |           23 |          1 |          0 |          0 |
| EPSG:29385 | Schwarzeck / Lo22/25    | German legal metre |        -22 |           25 |          1 |          0 |          0 |

### Hotine Oblique Mercator Azimuth Center

| EPSG ID    | CRS name                                      | Unit                       |   Scale factor |     False easting（m） |         False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |    Azimuth（°） |   Rectified grid angle（°） |
|:-----------|:------------------------------------------------|:---------------------------|:---------|:-------------|:-----------------|:---------|:---------|:---------|:-------------|
| EPSG:2056  | CH1903+ / LV95                                  | metre                      |   1        |      2.6e+06 |      1.2e+06     |    46.9524 |    7.43958 | 90        |        90        |
| EPSG:2057  | Rassadiran / Nakhl e Taqi                       | metre                      |   0.999896 | 658377       |      3.04497e+06 |    27.5188 |   52.6035  |  0.571661 |         0.571661 |
| EPSG:21780 | Bern 1898 (Bern) / LV03C                        | metre                      |   1        |      0       |      0           |    46.9524 |    0       | 90        |        90        |
| EPSG:21781 | CH1903 / LV03                                   | metre                      |   1        | 600000       | 200000           |    46.9524 |    7.43958 | 90        |        90        |
| EPSG:21782 | CH1903 / LV03C-G                                | metre                      |   1        |      0       |      0           |    46.9524 |    7.43958 | 90        |        90        |
| EPSG:23700 | HD72 / EOV                                      | metre                      |   0.99993  | 650000       | 200000           |    47.1444 |   19.0486  | 90        |        90        |
| EPSG:29700 | Tananarive (Paris) / Laborde Grid               | metre                      |   0.9995   | 400000       | 800000           |   -18.9    |   44.1     | 18.9      |        18.9      |
| EPSG:29702 | Tananarive (Paris) / Laborde Grid approximation | metre                      |   0.9995   | 400000       | 800000           |   -18.9    |   44.1     | 18.9      |        18.9      |
| EPSG:29871 | Timbalai 1948 / RSO Borneo (ch)                 | British chain (Sears 1922) |   0.99984  | 590477       | 442858           |     4      |  115       | 53.3158   |        53.1301   |
| EPSG:29872 | Timbalai 1948 / RSO Borneo (ftSe)               | British foot (Sears 1922)  |   0.99984  | 590477       | 442858           |     4      |  115       | 53.3158   |        53.1301   |
| EPSG:29873 | Timbalai 1948 / RSO Borneo (m)                  | metre                      |   0.99984  | 590477       | 442858           |     4      |  115       | 53.3158   |        53.1301   |

### Lambert Conformal Conic 1SP

| EPSG ID    | CRS name                                               | Unit           |   Latitude of origin（°） |   Central meridian（°） |   Scale factor |         False easting（m） |         False northing（m） |
|:-----------|:---------------------------------------------------------|:---------------|:-----------|:-------------|:-----------|:--------------|:-----------------|
| EPSG:2062  | Madrid 1870 (Madrid) / Spain LCC                         | metre          |   40       |       0      |   0.998809 | 600000           | 600000           |
| EPSG:2101  | Lake / Maracaibo Grid M1                                 | metre          |   10.1667  |     -71.6056 |   1        |      0           | -52685           |
| EPSG:2102  | Lake / Maracaibo Grid                                    | metre          |   10.1667  |     -71.6056 |   1        | 200000           | 147315           |
| EPSG:2103  | Lake / Maracaibo Grid M3                                 | metre          |   10.1667  |     -71.6056 |   1        | 500000           | 447315           |
| EPSG:2104  | Lake / Maracaibo La Rosa Grid                            | metre          |   10.1667  |     -71.6056 |   1        | -17044           | -23140           |
| EPSG:2155  | American Samoa 1962 / American Samoa Lambert             | US survey foot |  -14.2667  |    -170      |   1        | 152400           |      0           |
| EPSG:2194  | American Samoa 1962 / American Samoa Lambert             | US survey foot |  -14.2667  |    -170      |   1        | 152400           |  95169.3         |
| EPSG:3102  | American Samoa 1962 / American Samoa Lambert             | US survey foot |  -14.2667  |    -170      |   1        | 152400           |  95169.3         |
| EPSG:3200  | FD58 / Iraq zone                                         | metre          |   32.5     |      45      |   0.998786 |      1.5e+06     |      1.1662e+06  |
| EPSG:3337  | Le Pouce 1934 / Mauritius Grid                           | metre          |  -20.1951  |      57.5218 |   1        |      1e+06       |      1e+06       |
| EPSG:3394  | Nahrwan 1934 / Iraq zone                                 | metre          |   32.5     |      45      |   0.998786 |      1.5e+06     |      1.1662e+06  |
| EPSG:3448  | JAD2001 / Jamaica Metric Grid                            | metre          |   18       |     -77      |   1        | 750000           | 650000           |
| EPSG:5456  | Ocotepeque 1935 / Costa Rica Norte                       | metre          |   10.4667  |     -84.3333 |   0.999957 | 500000           | 271821           |
| EPSG:5457  | Ocotepeque 1935 / Costa Rica Sur                         | metre          |    9       |     -83.6667 |   0.999957 | 500000           | 327987           |
| EPSG:5458  | Ocotepeque 1935 / Guatemala Norte                        | metre          |   16.8167  |     -90.3333 |   0.999922 | 500000           | 292210           |
| EPSG:5459  | Ocotepeque 1935 / Guatemala Sur                          | metre          |   14.9     |     -90.3333 |   0.999899 | 500000           | 325993           |
| EPSG:5460  | Ocotepeque 1935 / El Salvador Lambert                    | metre          |   13.7833  |     -89      |   0.999967 | 500000           | 295809           |
| EPSG:5461  | Ocotepeque 1935 / Nicaragua Norte                        | metre          |   13.8667  |     -85.5    |   0.999903 | 500000           | 359892           |
| EPSG:5462  | Ocotepeque 1935 / Nicaragua Sur                          | metre          |   11.7333  |     -85.5    |   0.999922 | 500000           | 288876           |
| EPSG:5469  | Panama-Colon 1911 / Panama Lambert                       | metre          |    8.41667 |     -80      |   0.999899 | 500000           | 294865           |
| EPSG:5559  | Ocotepeque 1935 / Guatemala Norte                        | metre          |   16.8167  |     -90.3333 |   0.999922 | 500000           | 292210           |
| EPSG:6792  | NAD83(CORS96) / Oregon Bend-Redmond-Prineville zone (m)  | metre          |   44.6667  |    -121.25   |   1.00012  |  80000           | 130000           |
| EPSG:6793  | NAD83(CORS96) / Oregon Bend-Redmond-Prineville zone (ft) | foot           |   44.6667  |    -121.25   |   1.00012  |  80000           | 130000           |
| EPSG:6794  | NAD83(2011) / Oregon Bend-Redmond-Prineville zone (m)    | metre          |   44.6667  |    -121.25   |   1.00012  |  80000           | 130000           |
| EPSG:6795  | NAD83(2011) / Oregon Bend-Redmond-Prineville zone (ft)   | foot           |   44.6667  |    -121.25   |   1.00012  |  80000           | 130000           |
| EPSG:6796  | NAD83(CORS96) / Oregon Bend-Burns zone (m)               | metre          |   43.6667  |    -119.75   |   1.0002   | 120000           |  60000           |
| EPSG:6797  | NAD83(CORS96) / Oregon Bend-Burns zone (ft)              | foot           |   43.6667  |    -119.75   |   1.0002   | 120000           |  60000           |
| EPSG:6798  | NAD83(2011) / Oregon Bend-Burns zone (m)                 | metre          |   43.6667  |    -119.75   |   1.0002   | 120000           |  60000           |
| EPSG:6799  | NAD83(2011) / Oregon Bend-Burns zone (ft)                | foot           |   43.6667  |    -119.75   |   1.0002   | 120000           |  60000           |
| EPSG:6804  | NAD83(CORS96) / Oregon Columbia River East zone (m)      | metre          |   45.6667  |    -120.5    |   1.00001  | 150000           |  30000           |
| EPSG:6805  | NAD83(CORS96) / Oregon Columbia River East zone (ft)     | foot           |   45.6667  |    -120.5    |   1.00001  | 150000           |  30000           |
| EPSG:6806  | NAD83(2011) / Oregon Columbia River East zone (m)        | metre          |   45.6667  |    -120.5    |   1.00001  | 150000           |  30000           |
| EPSG:6807  | NAD83(2011) / Oregon Columbia River East zone (ft)       | foot           |   45.6667  |    -120.5    |   1.00001  | 150000           |  30000           |
| EPSG:6852  | NAD83(CORS96) / Oregon Portland zone (m)                 | metre          |   45.5     |    -122.75   |   1        | 100000           |  50000           |
| EPSG:6853  | NAD83(CORS96) / Oregon Portland zone (ft)                | foot           |   45.5     |    -122.75   |   1        | 100000           |  50000           |
| EPSG:6854  | NAD83(2011) / Oregon Portland zone (m)                   | metre          |   45.5     |    -122.75   |   1        | 100000           |  50000           |
| EPSG:6855  | NAD83(2011) / Oregon Portland zone (ft)                  | foot           |   45.5     |    -122.75   |   1        | 100000           |  50000           |
| EPSG:7057  | NAD83(2011) / IaRCS zone 1                               | US survey foot |   43.2     |     -95.25   |   1.00005  |      3.50521e+06 |      2.92609e+06 |
| EPSG:7058  | NAD83(2011) / IaRCS zone 2                               | US survey foot |   43.1667  |     -92.75   |   1.00004  |      3.81001e+06 |      2.98705e+06 |
| EPSG:7060  | NAD83(2011) / IaRCS zone 4                               | US survey foot |   42.5333  |     -94.8333 |   1.00005  |      4.41961e+06 |      2.62129e+06 |
| EPSG:7061  | NAD83(2011) / IaRCS zone 5                               | US survey foot |   42.65    |     -92.25   |   1.00003  |      4.72441e+06 |      2.71273e+06 |
| EPSG:7066  | NAD83(2011) / IaRCS zone 10                              | US survey foot |   41.8333  |     -91.6667 |   1.00002  |      6.24841e+06 |      2.4384e+06  |
| EPSG:7068  | NAD83(2011) / IaRCS zone 12                              | US survey foot |   40.9167  |     -93.75   |   1.00004  |      6.85801e+06 |      1.88976e+06 |
| EPSG:7111  | NAD83(2011) / RMTCRS Milk River (m)                      | metre          |   48.5     |    -111      |   1.00015  | 150000           | 200000           |
| EPSG:7112  | NAD83(2011) / RMTCRS Fort Belknap (m)                    | metre          |   48.5     |    -108.5    |   1.00012  | 200000           | 150000           |
| EPSG:7113  | NAD83(2011) / RMTCRS Fort Peck Assiniboine (m)           | metre          |   48.3333  |    -105.5    |   1.00012  | 200000           | 100000           |
| EPSG:7114  | NAD83(2011) / RMTCRS Fort Peck Sioux (m)                 | metre          |   48.3333  |    -105.5    |   1.00009  | 100000           |  50000           |
| EPSG:7116  | NAD83(2011) / RMTCRS Bobcat (m)                          | metre          |   46.25    |    -111.25   |   1.00019  | 100000           | 100000           |
| EPSG:7117  | NAD83(2011) / RMTCRS Billings (m)                        | metre          |   45.7833  |    -108.417  |   1.00015  | 200000           |  50000           |
| EPSG:7121  | NAD83(2011) / RMTCRS Milk River (ft)                     | foot           |   48.5     |    -111      |   1.00015  | 150000           | 200000           |
| EPSG:7122  | NAD83(2011) / RMTCRS Fort Belknap (ft)                   | foot           |   48.5     |    -108.5    |   1.00012  | 200000           | 150000           |
| EPSG:7123  | NAD83(2011) / RMTCRS Fort Peck Assiniboine (ft)          | foot           |   48.3333  |    -105.5    |   1.00012  | 200000           | 100000           |
| EPSG:7124  | NAD83(2011) / RMTCRS Fort Peck Sioux (ft)                | foot           |   48.3333  |    -105.5    |   1.00009  | 100000           |  50000           |
| EPSG:7126  | NAD83(2011) / RMTCRS Bobcat (ft)                         | foot           |   46.25    |    -111.25   |   1.00019  | 100000           | 100000           |
| EPSG:7127  | NAD83(2011) / RMTCRS Billings (ft)                       | foot           |   45.7833  |    -108.417  |   1.00015  | 200000           |  50000           |
| EPSG:7531  | NAD83(2011) / WISCRS Bayfield (m)                        | metre          |   46.6696  |     -91.1528 |   1.00003  | 228600           | 148551           |
| EPSG:7534  | NAD83(2011) / WISCRS Burnett (m)                         | metre          |   45.8987  |     -92.4578 |   1.00004  |  64008.1         |  59445.9         |
| EPSG:7536  | NAD83(2011) / WISCRS Chippewa (m)                        | metre          |   44.9779  |     -91.2944 |   1.00004  |  60045.7         |  44091.4         |
| EPSG:7538  | NAD83(2011) / WISCRS Columbia (m)                        | metre          |   43.4625  |     -89.3944 |   1.00003  | 169164           | 111570           |
| EPSG:7539  | NAD83(2011) / WISCRS Crawford (m)                        | metre          |   43.2001  |     -90.9389 |   1.00003  | 113691           |  53703.1         |
| EPSG:7540  | NAD83(2011) / WISCRS Dane (m)                            | metre          |   43.0695  |     -89.4222 |   1.00004  | 247193           | 146592           |
| EPSG:7545  | NAD83(2011) / WISCRS Eau Claire (m)                      | metre          |   44.8723  |     -91.2889 |   1.00004  | 120091           |  91687.9         |
| EPSG:7549  | NAD83(2011) / WISCRS Green and Lafayette (m)             | metre          |   42.6376  |     -89.8389 |   1.00004  | 170079           |  45830.3         |
| EPSG:7550  | NAD83(2011) / WISCRS Green Lake and Marquette (m)        | metre          |   43.807   |     -89.2417 |   1.00003  | 150876           |  79170.8         |
| EPSG:7557  | NAD83(2011) / WISCRS Langlade (m)                        | metre          |   45.1542  |     -89.0333 |   1.00006  | 198425           | 105280           |
| EPSG:7559  | NAD83(2011) / WISCRS Marathon (m)                        | metre          |   44.9009  |     -89.77   |   1.00005  |  74676.1         |  55049.3         |
| EPSG:7562  | NAD83(2011) / WISCRS Monroe (m)                          | metre          |   44.0001  |     -90.6417 |   1.00004  | 204521           | 121924           |
| EPSG:7564  | NAD83(2011) / WISCRS Oneida (m)                          | metre          |   45.7042  |     -89.5444 |   1.00007  |  70104.1         |  57588           |
| EPSG:7565  | NAD83(2011) / WISCRS Pepin and Pierce (m)                | metre          |   44.6361  |     -92.2278 |   1.00004  | 167640           |  86033.1         |
| EPSG:7567  | NAD83(2011) / WISCRS Portage (m)                         | metre          |   44.4168  |     -89.5    |   1.00004  |  56388.1         |  50022.2         |
| EPSG:7569  | NAD83(2011) / WISCRS Richland (m)                        | metre          |   43.3223  |     -90.4306 |   1.00004  | 202388           | 134255           |
| EPSG:7573  | NAD83(2011) / WISCRS Sawyer (m)                          | metre          |   45.9001  |     -91.1167 |   1.00006  | 216713           | 120734           |
| EPSG:7576  | NAD83(2011) / WISCRS Taylor (m)                          | metre          |   45.1778  |     -90.4833 |   1.00006  | 187148           | 107747           |
| EPSG:7578  | NAD83(2011) / WISCRS Vernon (m)                          | metre          |   43.575   |     -90.7833 |   1.00004  | 222504           |  47532.1         |
| EPSG:7579  | NAD83(2011) / WISCRS Vilas (m)                           | metre          |   46.0778  |     -89.4889 |   1.00007  | 134417           |  50337.1         |
| EPSG:7580  | NAD83(2011) / WISCRS Walworth (m)                        | metre          |   42.6695  |     -88.5417 |   1.00004  | 232563           | 111088           |
| EPSG:7581  | NAD83(2011) / WISCRS Washburn (m)                        | metre          |   45.9612  |     -91.7833 |   1.00005  | 234087           | 188359           |
| EPSG:7585  | NAD83(2011) / WISCRS Waushara (m)                        | metre          |   44.1139  |     -89.2417 |   1.00004  | 120091           |  45069.8         |
| EPSG:7586  | NAD83(2011) / WISCRS Wood (m)                            | metre          |   44.3626  |     -90      |   1.00004  | 208484           | 134590           |
| EPSG:7590  | NAD83(2011) / WISCRS Bayfield (ftUS)                     | US survey foot |   46.6696  |     -91.1528 |   1.00003  | 228600           | 148551           |
| EPSG:7593  | NAD83(2011) / WISCRS Burnett (ftUS)                      | US survey foot |   45.8987  |     -92.4578 |   1.00004  |  64008.1         |  59445.9         |
| EPSG:7595  | NAD83(2011) / WISCRS Chippewa (ftUS)                     | US survey foot |   44.9779  |     -91.2944 |   1.00004  |  60045.7         |  44091.4         |
| EPSG:7597  | NAD83(2011) / WISCRS Columbia (ftUS)                     | US survey foot |   43.4625  |     -89.3944 |   1.00003  | 169164           | 111570           |
| EPSG:7598  | NAD83(2011) / WISCRS Crawford (ftUS)                     | US survey foot |   43.2001  |     -90.9389 |   1.00003  | 113691           |  53703.1         |
| EPSG:7599  | NAD83(2011) / WISCRS Dane (ftUS)                         | US survey foot |   43.0695  |     -89.4222 |   1.00004  | 247193           | 146592           |
| EPSG:7604  | NAD83(2011) / WISCRS Eau Claire (ftUS)                   | US survey foot |   44.8723  |     -91.2889 |   1.00004  | 120091           |  91687.9         |
| EPSG:7608  | NAD83(2011) / WISCRS Green and Lafayette (ftUS)          | US survey foot |   42.6376  |     -89.8389 |   1.00004  | 170079           |  45830.3         |
| EPSG:7609  | NAD83(2011) / WISCRS Green Lake and Marquette (ftUS)     | US survey foot |   43.807   |     -89.2417 |   1.00003  | 150876           |  79170.8         |
| EPSG:7616  | NAD83(2011) / WISCRS Langlade (ftUS)                     | US survey foot |   45.1542  |     -89.0333 |   1.00006  | 198425           | 105280           |
| EPSG:7618  | NAD83(2011) / WISCRS Marathon (ftUS)                     | US survey foot |   44.9009  |     -89.77   |   1.00005  |  74676.1         |  55049.3         |
| EPSG:7621  | NAD83(2011) / WISCRS Monroe (ftUS)                       | US survey foot |   44.0001  |     -90.6417 |   1.00004  | 204521           | 121924           |
| EPSG:7623  | NAD83(2011) / WISCRS Oneida (ftUS)                       | US survey foot |   45.7042  |     -89.5444 |   1.00007  |  70104.1         |  57588           |
| EPSG:7624  | NAD83(2011) / WISCRS Pepin and Pierce (ftUS)             | US survey foot |   44.6361  |     -92.2278 |   1.00004  | 167640           |  86033.1         |
| EPSG:7626  | NAD83(2011) / WISCRS Portage (ftUS)                      | US survey foot |   44.4168  |     -89.5    |   1.00004  |  56388.1         |  50022.2         |
| EPSG:7628  | NAD83(2011) / WISCRS Richland (ftUS)                     | US survey foot |   43.3223  |     -90.4306 |   1.00004  | 202388           | 134255           |
| EPSG:7632  | NAD83(2011) / WISCRS Sawyer (ftUS)                       | US survey foot |   45.9001  |     -91.1167 |   1.00006  | 216713           | 120734           |
| EPSG:7635  | NAD83(2011) / WISCRS Taylor (ftUS)                       | US survey foot |   45.1778  |     -90.4833 |   1.00006  | 187148           | 107747           |
| EPSG:7637  | NAD83(2011) / WISCRS Vernon (ftUS)                       | US survey foot |   43.575   |     -90.7833 |   1.00004  | 222504           |  47532.1         |
| EPSG:7638  | NAD83(2011) / WISCRS Vilas (ftUS)                        | US survey foot |   46.0778  |     -89.4889 |   1.00007  | 134417           |  50337.1         |
| EPSG:7639  | NAD83(2011) / WISCRS Walworth (ftUS)                     | US survey foot |   42.6695  |     -88.5417 |   1.00004  | 232563           | 111088           |
| EPSG:7640  | NAD83(2011) / WISCRS Washburn (ftUS)                     | US survey foot |   45.9612  |     -91.7833 |   1.00005  | 234087           | 188359           |
| EPSG:7644  | NAD83(2011) / WISCRS Waushara (ftUS)                     | US survey foot |   44.1139  |     -89.2417 |   1.00004  | 120091           |  45069.8         |
| EPSG:7645  | NAD83(2011) / WISCRS Wood (ftUS)                         | US survey foot |   44.3626  |     -90      |   1.00004  | 208484           | 134590           |
| EPSG:22391 | Carthage / Nord Tunisie                                  | metre          |   36       |       9.9    |   0.999626 | 500000           | 300000           |
| EPSG:22392 | Carthage / Sud Tunisie                                   | metre          |   33.3     |       9.9    |   0.999626 | 500000           | 300000           |
| EPSG:22770 | Deir ez Zor / Syria Lambert                              | metre          |   34.65    |      37.35   |   0.999626 | 300000           | 300000           |
| EPSG:24100 | Jamaica 1875 / Jamaica (Old Grid)                        | Clarke's foot  |   18       |     -77      |   1        | 167638           | 121919           |
| EPSG:24200 | JAD69 / Jamaica National Grid                            | metre          |   18       |     -77      |   1        | 250000           | 150000           |
| EPSG:24370 | Kalianpur 1880 / India zone 0                            | Indian yard    |   39.5     |      68      |   0.998462 |      2.15387e+06 |      2.36829e+06 |
| EPSG:24371 | Kalianpur 1880 / India zone I                            | Indian yard    |   32.5     |      68      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24372 | Kalianpur 1880 / India zone IIa                          | Indian yard    |   26       |      74      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24373 | Kalianpur 1880 / India zone IIIa                         | Indian yard    |   19       |      80      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24374 | Kalianpur 1880 / India zone IVa                          | Indian yard    |   12       |      80      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24375 | Kalianpur 1937 / India zone IIb                          | metre          |   26       |      90      |   0.998786 |      2.74319e+06 | 914395           |
| EPSG:24376 | Kalianpur 1962 / India zone I                            | metre          |   32.5     |      68      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24377 | Kalianpur 1962 / India zone IIa                          | metre          |   26       |      74      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24378 | Kalianpur 1975 / India zone I                            | metre          |   32.5     |      68      |   0.998786 |      2.7432e+06  | 914398           |
| EPSG:24379 | Kalianpur 1975 / India zone IIa                          | metre          |   26       |      74      |   0.998786 |      2.7432e+06  | 914398           |
| EPSG:24380 | Kalianpur 1975 / India zone IIb                          | metre          |   26       |      90      |   0.998786 |      2.7432e+06  | 914398           |
| EPSG:24381 | Kalianpur 1975 / India zone IIIa                         | metre          |   19       |      80      |   0.998786 |      2.7432e+06  | 914398           |
| EPSG:24382 | Kalianpur 1880 / India zone IIb                          | Indian yard    |   26       |      90      |   0.998786 |      2.7432e+06  | 914399           |
| EPSG:24383 | Kalianpur 1975 / India zone IVa                          | metre          |   12       |      80      |   0.998786 |      2.7432e+06  | 914398           |
| EPSG:24600 | KOC Lambert                                              | metre          |   32.5     |      45      |   0.998786 |      1.5e+06     |      1.1662e+06  |
| EPSG:26191 | Merchich / Nord Maroc                                    | metre          |   33.3     |      -5.4    |   0.999626 | 500000           | 300000           |
| EPSG:26192 | Merchich / Sud Maroc                                     | metre          |   29.7     |      -5.4    |   0.999616 | 500000           | 300000           |
| EPSG:26193 | Merchich / Sahara Nord                                   | metre          |   26.1     |      -5.4    |   0.999616 |      1.2e+06     | 400000           |
| EPSG:26194 | Merchich / Sahara Nord                                   | metre          |   26.1     |      -5.4    |   0.999616 |      1.2e+06     | 400000           |
| EPSG:26195 | Merchich / Sahara Sud                                    | metre          |   22.5     |      -5.4    |   0.999616 |      1.5e+06     | 400000           |
| EPSG:27500 | ATF (Paris) / Nord de Guerre                             | metre          |   49.5     |       5.4    |   0.999509 | 500000           | 300000           |
| EPSG:27561 | NTF (Paris) / Lambert Nord France                        | metre          |   49.5     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27562 | NTF (Paris) / Lambert Centre France                      | metre          |   46.8     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27563 | NTF (Paris) / Lambert Sud France                         | metre          |   44.1     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27564 | NTF (Paris) / Lambert Corse                              | metre          |   42.165   |       0      |   0.999945 |    234.358       | 185861           |
| EPSG:27571 | NTF (Paris) / Lambert zone I                             | metre          |   49.5     |       0      |   0.999877 | 600000           |      1.2e+06     |
| EPSG:27572 | NTF (Paris) / Lambert zone II                            | metre          |   46.8     |       0      |   0.999877 | 600000           |      2.2e+06     |
| EPSG:27573 | NTF (Paris) / Lambert zone III                           | metre          |   44.1     |       0      |   0.999877 | 600000           |      3.2e+06     |
| EPSG:27574 | NTF (Paris) / Lambert zone IV                            | metre          |   42.165   |       0      |   0.999945 |    234.358       |      4.18586e+06 |
| EPSG:27581 | NTF (Paris) / Lambert zone I                             | metre          |   49.5     |       0      |   0.999877 | 600000           |      1.2e+06     |
| EPSG:27582 | NTF (Paris) / Lambert zone II                            | metre          |   46.8     |       0      |   0.999877 | 600000           |      2.2e+06     |
| EPSG:27583 | NTF (Paris) / Lambert zone III                           | metre          |   44.1     |       0      |   0.999877 | 600000           |      3.2e+06     |
| EPSG:27584 | NTF (Paris) / Lambert zone IV                            | metre          |   42.165   |       0      |   0.999945 |    234.358       |      4.18586e+06 |
| EPSG:27591 | NTF (Paris) / Lambert Nord France                        | metre          |   49.5     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27592 | NTF (Paris) / Lambert Centre France                      | metre          |   46.8     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27593 | NTF (Paris) / Lambert Sud France                         | metre          |   44.1     |       0      |   0.999877 | 600000           | 200000           |
| EPSG:27594 | NTF (Paris) / Lambert Corse                              | metre          |   42.165   |       0      |   0.999945 |    234.358       | 185861           |
| EPSG:30491 | Voirol 1875 / Nord Algerie (ancienne)                    | metre          |   36       |       2.7    |   0.999626 | 500000           | 300000           |
| EPSG:30492 | Voirol 1875 / Sud Algerie (ancienne)                     | metre          |   33.3     |       2.7    |   0.999626 | 500000           | 300000           |
| EPSG:30493 | Voirol 1879 / Nord Algerie (ancienne)                    | metre          |   36       |       2.7    |   0.999626 | 500000           | 300000           |
| EPSG:30494 | Voirol 1879 / Sud Algerie (ancienne)                     | metre          |   33.3     |       2.7    |   0.999626 | 500000           | 300000           |
| EPSG:30791 | Nord Sahara 1959 / Nord Algerie                          | metre          |   36       |       2.7    |   0.999626 | 500135           | 300090           |
| EPSG:30792 | Nord Sahara 1959 / Sud Algerie                           | metre          |   33.3     |       2.7    |   0.999626 | 500135           | 300090           |
| EPSG:32061 | Ocotepeque 1935 / Guatemala Norte                        | metre          |   16.8167  |     -90.3333 |   0.999922 | 500000           | 292210           |
| EPSG:32062 | Ocotepeque 1935 / Guatemala Sur                          | metre          |   14.9     |     -90.3333 |   0.999899 | 500000           | 325993           |

### Krovak

| EPSG ID   | CRS name                         | Unit   |   Scale factor |   False easting（m） |   False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |   Azimuth（°） |   Pseudo 1st standard parallel（°） |
|:----------|:-----------------------------------|:-------|:-----------|-----------|:-----------|:-----------|:-----------|:---------|:-----------------|
| EPSG:2065 | S-JTSK (Ferro) / Krovak            | metre  |     0.9999 |          0 |          0 |       49.5 |    42.5    |  30.2881 |             78.5 |
| EPSG:5221 | S-JTSK (Ferro) / Krovak East North | metre  |     0.9999 |          0 |          0 |       49.5 |    42.5    |  30.2881 |             78.5 |
| EPSG:5513 | S-JTSK / Krovak                    | metre  |     0.9999 |          0 |          0 |       49.5 |    24.8333 |  30.2881 |             78.5 |
| EPSG:5514 | S-JTSK / Krovak East North         | metre  |     0.9999 |          0 |          0 |       49.5 |    24.8333 |  30.2881 |             78.5 |

### Cassini Soldner

| EPSG ID    | CRS name                             | Unit          |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |         False northing（m） |
|:-----------|:---------------------------------------|:--------------|:-----------|:-------------|:-----------|:-----------------|
| EPSG:2066  | Mount Dillon / Tobago Grid             | Clarke's link |   11.2522  |     -60.686  |  37718.7   |  36209.9         |
| EPSG:2099  | Qatar 1948 / Qatar Grid                | metre         |   25.3824  |      50.7614 | 100000     | 100000           |
| EPSG:2314  | Trinidad 1903 / Trinidad Grid (ftCla)  | Clarke's foot |   10.4417  |     -61.3333 |  86501.5   |  65379           |
| EPSG:3068  | DHDN / Soldner Berlin                  | metre         |   52.4186  |      13.6272 |  40000     |  10000           |
| EPSG:3140  | Viti Levu 1912 / Viti Levu Grid        | link          |  -18       |     178      | 109435     | 141622           |
| EPSG:3366  | Hong Kong 1963 Grid System             | Clarke's foot |   22.3121  |     114.179  |  40243.6   |  19069.9         |
| EPSG:3377  | GDM2000 / Johor Grid                   | metre         |    2.12168 |     103.428  | -14810.6   |   8758.32        |
| EPSG:3378  | GDM2000 / Sembilan and Melaka Grid     | metre         |    2.68235 |     101.975  |   3673.78  |  -4240.57        |
| EPSG:3379  | GDM2000 / Pahang Grid                  | metre         |    3.76939 |     102.368  |  -7368.23  |   6485.86        |
| EPSG:3380  | GDM2000 / Selangor Grid                | metre         |    3.68465 |     101.389  | -34836.2   |  56464           |
| EPSG:3381  | GDM2000 / Terengganu Grid              | metre         |    4.97629 |     103.07   |  19594.2   |   3371.89        |
| EPSG:3382  | GDM2000 / Pinang Grid                  | metre         |    5.42152 |     100.344  |    -23.414 |     62.283       |
| EPSG:3383  | GDM2000 / Kedah and Perlis Grid        | metre         |    5.96467 |     100.636  |      0     |      0           |
| EPSG:3384  | GDM2000 / Perak Grid                   | metre         |    4.85906 |     100.815  |     -1.769 | 133455           |
| EPSG:3385  | GDM2000 / Kelantan Grid                | metre         |    5.97254 |     102.295  |  13227.9   |   8739.89        |
| EPSG:3407  | Hong Kong 1963 Grid System             | Clarke's foot |   22.3121  |     114.179  |  40243.6   |  19069.9         |
| EPSG:4390  | Kertau 1968 / Johor Grid               | metre         |    2.04258 |     103.563  |      0     |      0           |
| EPSG:4391  | Kertau 1968 / Sembilan and Melaka Grid | metre         |    2.71228 |     101.941  |   -242.005 |   -948.547       |
| EPSG:4392  | Kertau 1968 / Pahang Grid              | metre         |    3.71097 |     102.436  |      0     |      0           |
| EPSG:4393  | Kertau 1968 / Selangor Grid            | metre         |    3.68034 |     101.508  | -21759.4   |  55960.9         |
| EPSG:4394  | Kertau 1968 / Terengganu Grid          | metre         |    4.94614 |     102.895  |      0     |      0           |
| EPSG:4395  | Kertau 1968 / Pinang Grid              | metre         |    5.42133 |     100.346  |      0     |      0           |
| EPSG:4396  | Kertau 1968 / Kedah and Perlis Grid    | metre         |    5.96515 |     100.638  |      0     |      0           |
| EPSG:4397  | Kertau 1968 / Perak Revised Grid       | metre         |    4.85938 |     100.817  |      0     | 133454           |
| EPSG:4398  | Kertau 1968 / Kelantan Grid            | metre         |    5.89392 |     102.177  |      0     |      0           |
| EPSG:24500 | Kertau 1968 / Singapore Grid           | metre         |    1.28765 |     103.853  |  30000     |  30000           |
| EPSG:28191 | Palestine 1923 / Palestine Grid        | metre         |   31.7341  |      35.2121 | 170252     | 126868           |
| EPSG:28193 | Palestine 1923 / Israeli CS Grid       | metre         |   31.7341  |      35.2121 | 170252     |      1.12687e+06 |
| EPSG:30200 | Trinidad 1903 / Trinidad Grid          | Clarke's link |   10.4417  |     -61.3333 |  86501.5   |  65379           |

### Lambert Azimuthal Equal Area

| EPSG ID   | CRS name                           | Unit   |   False easting（m） |   False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |
|:----------|:-------------------------------------|:-------|-----------|:-----------|:-----------|:-----------|
| EPSG:2163 | NAD27 / US National Atlas Equal Area | metre  |          0 |          0 |         45 |       -100 |
| EPSG:3035 | ETRS89-extended / LAEA Europe        | metre  |    4321000 |    3210000 |         52 |         10 |
| EPSG:3408 | WGS 84 / NSIDC EASE-Grid 2.0 North   | metre  |          0 |          0 |         90 |          0 |
| EPSG:3409 | WGS 84 / NSIDC EASE-Grid 2.0 South   | metre  |          0 |          0 |        -90 |          0 |
| EPSG:3571 | WGS 84 / North Pole LAEA Bering Sea  | metre  |          0 |          0 |         90 |        180 |
| EPSG:3572 | WGS 84 / North Pole LAEA Alaska      | metre  |          0 |          0 |         90 |       -150 |
| EPSG:3573 | WGS 84 / North Pole LAEA Canada      | metre  |          0 |          0 |         90 |       -100 |
| EPSG:3574 | WGS 84 / North Pole LAEA Atlantic    | metre  |          0 |          0 |         90 |        -40 |
| EPSG:3575 | WGS 84 / North Pole LAEA Europe      | metre  |          0 |          0 |         90 |         10 |
| EPSG:3576 | WGS 84 / North Pole LAEA Russia      | metre  |          0 |          0 |         90 |         90 |
| EPSG:3973 | WGS 84 / NSIDC EASE-Grid 2.0 North   | metre  |          0 |          0 |         90 |          0 |
| EPSG:3974 | WGS 84 / NSIDC EASE-Grid 2.0 South   | metre  |          0 |          0 |        -90 |          0 |
| EPSG:5633 | PTRA08 / LAEA Europe                 | metre  |    4321000 |    3210000 |         52 |         10 |
| EPSG:5635 | REGCAN95 / LAEA Europe               | metre  |    4321000 |    3210000 |         52 |         10 |
| EPSG:5636 | TUREF / LAEA Europe                  | metre  |    4321000 |    3210000 |         52 |         10 |
| EPSG:5638 | ISN2004 / LAEA Europe                | metre  |    4321000 |    3210000 |         52 |         10 |
| EPSG:6931 | WGS 84 / NSIDC EASE-Grid 2.0 North   | metre  |          0 |          0 |         90 |          0 |
| EPSG:6932 | WGS 84 / NSIDC EASE-Grid 2.0 South   | metre  |          0 |          0 |        -90 |          0 |

### Lambert Conic Conformal (West Orientated)

| EPSG ID   | CRS name                                | Unit   |   False easting（m） |   False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |   Scale factor at natural origin |
|:----------|:------------------------------------------|:-------|:-----------|:-----------|:---------------|:---------------|:---------------------|
| EPSG:2218 | Scoresbysund 1952 / Greenland zone 5 east | metre  |          0 |          0 |           70.5 |       -24      |                    1 |
| EPSG:2221 | Scoresbysund 1952 / Greenland zone 6 east | metre  |          0 |          0 |           67.5 |       -32      |                    1 |
| EPSG:2296 | Ammassalik 1958 / Greenland zone 7 east   | metre  |          0 |          0 |           64.5 |       -40      |                    1 |
| EPSG:2297 | Qornoq 1927 / Greenland zone 1 east       | metre  |          0 |          0 |           82.5 |       -40      |                    1 |
| EPSG:2298 | Qornoq 1927 / Greenland zone 2 east       | metre  |          0 |          0 |           79.5 |       -24      |                    1 |
| EPSG:2299 | Qornoq 1927 / Greenland zone 2 west       | metre  |          0 |          0 |           79.5 |       -64      |                    1 |
| EPSG:2300 | Qornoq 1927 / Greenland zone 3 east       | metre  |          0 |          0 |           76.5 |       -20      |                    1 |
| EPSG:2301 | Qornoq 1927 / Greenland zone 3 west       | metre  |          0 |          0 |           76.5 |       -64      |                    1 |
| EPSG:2302 | Qornoq 1927 / Greenland zone 4 east       | metre  |          0 |          0 |           73.5 |       -24      |                    1 |
| EPSG:2303 | Qornoq 1927 / Greenland zone 4 west       | metre  |          0 |          0 |           73.5 |       -52      |                    1 |
| EPSG:2304 | Qornoq 1927 / Greenland zone 5 west       | metre  |          0 |          0 |           70.5 |       -52      |                    1 |
| EPSG:2305 | Qornoq 1927 / Greenland zone 6 west       | metre  |          0 |          0 |           67.5 |       -52      |                    1 |
| EPSG:2306 | Qornoq 1927 / Greenland zone 7 west       | metre  |          0 |          0 |           64.5 |       -52      |                    1 |
| EPSG:2307 | Qornoq 1927 / Greenland zone 8 east       | metre  |          0 |          0 |           61.5 |       -48      |                    1 |
| EPSG:3052 | Reykjavik 1900 / Lambert 1900             | metre  |          0 |          0 |           65   |       -19.0221 |                    1 |
| EPSG:3053 | Hjorsey 1955 / Lambert 1955               | metre  |     500000 |     500000 |           65   |       -18      |                    1 |
| EPSG:3144 | FD54 / Faroe Lambert                      | metre  |     500000 |     500000 |           62   |        -9      |                    1 |
| EPSG:3145 | ETRS89 / Faroe Lambert                    | metre  |     500000 |     500000 |           62   |        -9      |                    1 |
| EPSG:3173 | fk89 / Faroe Lambert FK89                 | metre  |     700000 |     700000 |           62   |        -9      |                    1 |

### Mercator 1SP

| EPSG ID    | CRS name                 | Unit   |   Central meridian（°） |   Scale factor |   False easting（m） |   False northing（m） |
|:-----------|:---------------------------|:-------|:-------------|:-----------|:-----------|:-----------|
| EPSG:2934  | Segara / NEIEZ             | metre  |    110       |      0.997 |    3900000 |     900000 |
| EPSG:3000  | Segara / NEIEZ             | metre  |    110       |      0.997 |    3900000 |     900000 |
| EPSG:3001  | Batavia / NEIEZ            | metre  |    110       |      0.997 |    3900000 |     900000 |
| EPSG:3002  | Makassar / NEIEZ           | metre  |    110       |      0.997 |    3900000 |     900000 |
| EPSG:3349  | WGS 84 / PDC Mercator      | metre  |    150       |      1     |          0 |          0 |
| EPSG:3395  | WGS 84 / World Mercator    | metre  |      0       |      1     |          0 |          0 |
| EPSG:3785  | WGS 84 / Pseudo-Mercator   | metre  |      0       |      1     |          0 |          0 |
| EPSG:3832  | WGS 84 / PDC Mercator      | metre  |    150       |      1     |          0 |          0 |
| EPSG:3857  | WGS 84 / Pseudo-Mercator   | metre  |      0       |      1     |          0 |          0 |
| EPSG:5329  | Segara (Jakarta) / NEIEZ   | metre  |      3.19228 |      0.997 |    3900000 |     900000 |
| EPSG:5330  | Batavia (Jakarta) / NEIEZ  | metre  |      3.19228 |      0.997 |    3900000 |     900000 |
| EPSG:5331  | Makassar (Jakarta) / NEIEZ | metre  |      3.19228 |      0.997 |    3900000 |     900000 |
| EPSG:21100 | Batavia / NEIEZ            | metre  |    110       |      0.997 |    3900000 |     900000 |
| EPSG:25700 | Makassar / NEIEZ           | metre  |    110       |      0.997 |    3900000 |     900000 |

### Bonne (South Orientated)

| EPSG ID   | CRS name                            | Unit   |   False easting（m） |   False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |
|:----------|:--------------------------------------|:-------|:-----------|:-----------|:---------------|:---------------|
| EPSG:2963 | Lisbon 1890 (Lisbon) / Portugal Bonne | metre  |          0 |          0 |        39.6667 |        1       |
| EPSG:5017 | Lisbon 1890 / Portugal Bonne New      | metre  |          0 |          0 |        39.6667 |       -8.13191 |

### Albers Conic Equal Area

| EPSG ID   | CRS name                                        | Unit           |   False easting（m） |   False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |   1st standard parallel（°） |   2nd standard parallel（°） |
|:----------|:--------------------------------------------------|:---------------|:-----------|:-----------|:-----------|:-----------|:---------------|:-------------------|
| EPSG:2964 | NAD27 / Alaska Albers                             | US survey foot |          0 |          0 |     50     |  -154      |        55      |            65      |
| EPSG:3005 | NAD83 / BC Albers                                 | metre          |    1000000 |          0 |     45     |  -126      |        50      |            58.5    |
| EPSG:3083 | NAD83 / Texas Centric Albers Equal Area           | metre          |    1500000 |    6000000 |     18     |  -100      |        27.5    |            35      |
| EPSG:3085 | NAD83(HARN) / Texas Centric Albers Equal Area     | metre          |    1500000 |    6000000 |     18     |  -100      |        27.5    |            35      |
| EPSG:3086 | NAD83 / Florida GDL Albers                        | metre          |     400000 |          0 |     24     |   -84      |        24      |            31.5    |
| EPSG:3087 | NAD83(HARN) / Florida GDL Albers                  | metre          |     400000 |          0 |     24     |   -84      |        24      |            31.5    |
| EPSG:3153 | NAD83(CSRS) / BC Albers                           | metre          |    1000000 |          0 |     45     |  -126      |        50      |            58.5    |
| EPSG:3174 | NAD83 / Great Lakes Albers                        | metre          |    1000000 |    1000000 |     45.569 |   -84.456  |        42.1228 |            49.0152 |
| EPSG:3175 | NAD83 / Great Lakes and St Lawrence Albers        | metre          |    1000000 |    1000000 |     45.569 |   -83.2486 |        42.1228 |            49.0152 |
| EPSG:3309 | NAD27 / California Albers                         | metre          |          0 |   -4000000 |      0     |  -120      |        34      |            40.5    |
| EPSG:3310 | NAD83 / California Albers                         | metre          |          0 |   -4000000 |      0     |  -120      |        34      |            40.5    |
| EPSG:3311 | NAD83(HARN) / California Albers                   | metre          |          0 |   -4000000 |      0     |  -120      |        34      |            40.5    |
| EPSG:3338 | NAD83 / Alaska Albers                             | metre          |          0 |          0 |     50     |  -154      |        55      |            65      |
| EPSG:3467 | NAD83(NSRS2007) / Alaska Albers                   | metre          |          0 |          0 |     50     |  -154      |        55      |            65      |
| EPSG:3488 | NAD83(NSRS2007) / California Albers               | metre          |          0 |   -4000000 |      0     |  -120      |        34      |            40.5    |
| EPSG:3513 | NAD83(NSRS2007) / Florida GDL Albers              | metre          |     400000 |          0 |     24     |   -84      |        24      |            31.5    |
| EPSG:3577 | GDA94 / Australian Albers                         | metre          |          0 |          0 |      0     |   132      |       -18      |           -36      |
| EPSG:3578 | NAD83 / Yukon Albers                              | metre          |     500000 |     500000 |     59     |  -132.5    |        61.6667 |            68      |
| EPSG:3579 | NAD83(CSRS) / Yukon Albers                        | metre          |     500000 |     500000 |     59     |  -132.5    |        61.6667 |            68      |
| EPSG:3665 | NAD83(NSRS2007) / Texas Centric Albers Equal Area | metre          |    1500000 |    6000000 |     18     |  -100      |        27.5    |            35      |
| EPSG:5069 | NAD27 / Conus Albers                              | metre          |          0 |          0 |     23     |   -96      |        29.5    |            45.5    |
| EPSG:5070 | NAD83 / Conus Albers                              | metre          |          0 |          0 |     23     |   -96      |        29.5    |            45.5    |
| EPSG:5071 | NAD83(HARN) / Conus Albers                        | metre          |          0 |          0 |     23     |   -96      |        29.5    |            45.5    |
| EPSG:5072 | NAD83(NSRS2007) / Conus Albers                    | metre          |          0 |          0 |     23     |   -96      |        29.5    |            45.5    |
| EPSG:6350 | NAD83(2011) / Conus Albers                        | metre          |          0 |          0 |     23     |   -96      |        29.5    |            45.5    |
| EPSG:6393 | NAD83(2011) / Alaska Albers                       | metre          |          0 |          0 |     50     |  -154      |        55      |            65      |
| EPSG:6414 | NAD83(2011) / California Albers                   | metre          |          0 |   -4000000 |      0     |  -120      |        34      |            40.5    |
| EPSG:6439 | NAD83(2011) / Florida GDL Albers                  | metre          |     400000 |          0 |     24     |   -84      |        24      |            31.5    |
| EPSG:6579 | NAD83(2011) / Texas Centric Albers Equal Area     | metre          |    1500000 |    6000000 |     18     |  -100      |        27.5    |            35      |
| EPSG:6623 | NAD83 / Quebec Albers                             | metre          |          0 |          0 |     44     |   -68.5    |        60      |            46      |
| EPSG:6624 | NAD83(CSRS) / Quebec Albers                       | metre          |          0 |          0 |     44     |   -68.5    |        60      |            46      |

### Polar Stereographic (variant C)

| EPSG ID   | CRS name                                      | Unit   |   Latitude of standard parallel（°） |   Longitude of origin（°） |   False easting at false origin（m） |   False northing at false origin（m） |
|:----------|:------------------------------------------------|:-------|-----------------|:-----------|:---------------|:---------------|
| EPSG:2985 | Petrels 1972 / Terre Adelie Polar Stereographic | metre  |              -67 |        140 |         300000 |         200000 |
| EPSG:2986 | Perroud 1950 / Terre Adelie Polar Stereographic | metre  |              -67 |        140 |         300000 |         200000 |
| EPSG:7082 | RGTAAF07 / Terre Adelie Polar Stereographic     | metre  |              -67 |        140 |         300000 |         200000 |

### Polar Stereographic

| EPSG ID    | CRS name                                        | Unit   |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |   False northing（m） |
|:-----------|:--------------------------------------------------|:-------|:-----------|:-------------|:-----------|:-----------|
| EPSG:3031  | WGS 84 / Antarctic Polar Stereographic            | metre  |   -71      |            0 |          0 |          0 |
| EPSG:3032  | WGS 84 / Australian Antarctic Polar Stereographic | metre  |   -71      |           70 |    6000000 |    6000000 |
| EPSG:3275  | WGS 84 / SCAR IMW SU01-05                         | metre  |   -80.2386 |         -165 |          0 |          0 |
| EPSG:3276  | WGS 84 / SCAR IMW SU06-10                         | metre  |   -80.2386 |         -135 |          0 |          0 |
| EPSG:3277  | WGS 84 / SCAR IMW SU11-15                         | metre  |   -80.2386 |         -105 |          0 |          0 |
| EPSG:3278  | WGS 84 / SCAR IMW SU16-20                         | metre  |   -80.2386 |          -75 |          0 |          0 |
| EPSG:3279  | WGS 84 / SCAR IMW SU21-25                         | metre  |   -80.2386 |          -45 |          0 |          0 |
| EPSG:3280  | WGS 84 / SCAR IMW SU26-30                         | metre  |   -80.2386 |          -15 |          0 |          0 |
| EPSG:3281  | WGS 84 / SCAR IMW SU31-35                         | metre  |   -80.2386 |           15 |          0 |          0 |
| EPSG:3282  | WGS 84 / SCAR IMW SU36-40                         | metre  |   -80.2386 |           45 |          0 |          0 |
| EPSG:3283  | WGS 84 / SCAR IMW SU41-45                         | metre  |   -80.2386 |           75 |          0 |          0 |
| EPSG:3284  | WGS 84 / SCAR IMW SU46-50                         | metre  |   -80.2386 |          105 |          0 |          0 |
| EPSG:3285  | WGS 84 / SCAR IMW SU51-55                         | metre  |   -80.2386 |          135 |          0 |          0 |
| EPSG:3286  | WGS 84 / SCAR IMW SU56-60                         | metre  |   -80.2386 |          165 |          0 |          0 |
| EPSG:3287  | WGS 84 / SCAR IMW SV01-10                         | metre  |   -80.2386 |         -150 |          0 |          0 |
| EPSG:3288  | WGS 84 / SCAR IMW SV11-20                         | metre  |   -80.2386 |          -90 |          0 |          0 |
| EPSG:3289  | WGS 84 / SCAR IMW SV21-30                         | metre  |   -80.2386 |          -30 |          0 |          0 |
| EPSG:3290  | WGS 84 / SCAR IMW SV31-40                         | metre  |   -80.2386 |           30 |          0 |          0 |
| EPSG:3291  | WGS 84 / SCAR IMW SV41-50                         | metre  |   -80.2386 |           90 |          0 |          0 |
| EPSG:3292  | WGS 84 / SCAR IMW SV51-60                         | metre  |   -80.2386 |          150 |          0 |          0 |
| EPSG:3293  | WGS 84 / SCAR IMW SW01-60                         | metre  |   -80.2386 |            0 |          0 |          0 |
| EPSG:3411  | WGS 84 / NSIDC Sea Ice Polar Stereographic North  | metre  |    70      |          -45 |          0 |          0 |
| EPSG:3412  | WGS 84 / NSIDC Sea Ice Polar Stereographic South  | metre  |   -70      |            0 |          0 |          0 |
| EPSG:3413  | WGS 84 / NSIDC Sea Ice Polar Stereographic North  | metre  |    70      |          -45 |          0 |          0 |
| EPSG:3976  | WGS 84 / NSIDC Sea Ice Polar Stereographic South  | metre  |   -70      |            0 |          0 |          0 |
| EPSG:3995  | WGS 84 / Arctic Polar Stereographic               | metre  |    71      |            0 |          0 |          0 |
| EPSG:3996  | WGS 84 / IBCAO Polar Stereographic                | metre  |    75      |            0 |          0 |          0 |
| EPSG:5041  | WGS 84 / UPS North (E,N)                          | metre  |    90      |            0 |    2000000 |    2000000 |
| EPSG:5042  | WGS 84 / UPS South (E,N)                          | metre  |   -90      |            0 |    2000000 |    2000000 |
| EPSG:5482  | RSRGD2000 / RSPS2000                              | metre  |   -90      |          180 |    5000000 |    1000000 |
| EPSG:5890  | JAXA Snow Depth Polar Stereographic North         | metre  |    70      |           90 |          0 |          0 |
| EPSG:5936  | WGS 84 / EPSG Alaska Polar Stereographic          | metre  |    90      |         -150 |    2000000 |    2000000 |
| EPSG:5937  | WGS 84 / EPSG Canada Polar Stereographic          | metre  |    90      |         -100 |    2000000 |    2000000 |
| EPSG:5938  | WGS 84 / EPSG Greenland Polar Stereographic       | metre  |    90      |          -33 |    2000000 |    2000000 |
| EPSG:5939  | WGS 84 / EPSG Norway Polar Stereographic          | metre  |    90      |           18 |    2000000 |    2000000 |
| EPSG:5940  | WGS 84 / EPSG Russia Polar Stereographic          | metre  |    90      |          105 |    2000000 |    2000000 |
| EPSG:32661 | WGS 84 / UPS North (N,E)                          | metre  |    90      |            0 |    2000000 |    2000000 |
| EPSG:32761 | WGS 84 / UPS South (N,E)                          | metre  |   -90      |            0 |    2000000 |    2000000 |

### Hotine Oblique Mercator

| EPSG ID    | CRS name                                           | Unit                                 |   Scale factor |          False easting（m） |     False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |   Azimuth（°） |   Rectified grid angle（°） |
|:-----------|:-----------------------------------------------------|:-------------------------------------|:-----------|:------------------|:-------------|:-----------|:-----------|:---------|:-----------------|
| EPSG:3078  | NAD83 / Michigan Oblique Mercator                    | metre                                |    0.9996  |       2.54673e+06 | -4.35401e+06 |    45.3092 |    -86     | 337.256  |         337.256  |
| EPSG:3079  | NAD83(HARN) / Michigan Oblique Mercator              | metre                                |    0.9996  |       2.54673e+06 | -4.35401e+06 |    45.3092 |    -86     | 337.256  |         337.256  |
| EPSG:3167  | Kertau (RSO) / RSO Malaya (ch)                       | British chain (Sears 1922 truncated) |    0.99984 |  804670           |  0           |     4      |    102.25  | 323.026  |         323.13   |
| EPSG:3168  | Kertau (RSO) / RSO Malaya (m)                        | metre                                |    0.99984 |  804670           |  0           |     4      |    102.25  | 323.026  |         323.13   |
| EPSG:3375  | GDM2000 / Peninsula RSO                              | metre                                |    0.99984 |  804671           |  0           |     4      |    102.25  | 323.026  |         323.13   |
| EPSG:3376  | GDM2000 / East Malaysia BRSO                         | metre                                |    0.99984 |       0           |  0           |     4      |    115     |  53.3158 |          53.1301 |
| EPSG:3468  | NAD83(NSRS2007) / Alaska zone 1                      | metre                                |    0.9999  |       5e+06       | -5e+06       |    57      |   -133.667 | 323.13   |         323.13   |
| EPSG:3591  | NAD83(NSRS2007) / Michigan Oblique Mercator          | metre                                |    0.9996  |       2.54673e+06 | -4.35401e+06 |    45.3092 |    -86     | 337.256  |         337.256  |
| EPSG:5247  | GDBD2009 / Brunei BRSO                               | metre                                |    0.99984 |       0           |  0           |     4      |    115     |  53.3158 |          53.1301 |
| EPSG:6394  | NAD83(2011) / Alaska zone 1                          | metre                                |    0.9999  |       5e+06       | -5e+06       |    57      |   -133.667 | 323.13   |         323.13   |
| EPSG:6497  | NAD83(2011) / Michigan Oblique Mercator              | metre                                |    0.9996  |       2.54673e+06 | -4.35401e+06 |    45.3092 |    -86     | 337.256  |         337.256  |
| EPSG:6808  | NAD83(CORS96) / Oregon Columbia River West zone (m)  | metre                                |    1       |       7e+06       | -3e+06       |    45.9167 |   -123     | 295      |         295      |
| EPSG:6809  | NAD83(CORS96) / Oregon Columbia River West zone (ft) | foot                                 |    1       |       7e+06       | -3e+06       |    45.9167 |   -123     | 295      |         295      |
| EPSG:6810  | NAD83(2011) / Oregon Columbia River West zone (m)    | metre                                |    1       |       7e+06       | -3e+06       |    45.9167 |   -123     | 295      |         295      |
| EPSG:6811  | NAD83(2011) / Oregon Columbia River West zone (ft)   | foot                                 |    1       |       7e+06       | -3e+06       |    45.9167 |   -123     | 295      |         295      |
| EPSG:6840  | NAD83(CORS96) / Oregon Coast zone (m)                | metre                                |    1       | -300000           | -4.6e+06     |    44.75   |   -124.05  |   5      |           5      |
| EPSG:6841  | NAD83(CORS96) / Oregon Coast zone (ft)               | foot                                 |    1       | -300000           | -4.6e+06     |    44.75   |   -124.05  |   5      |           5      |
| EPSG:6842  | NAD83(2011) / Oregon Coast zone (m)                  | metre                                |    1       | -300000           | -4.6e+06     |    44.75   |   -124.05  |   5      |           5      |
| EPSG:6843  | NAD83(2011) / Oregon Coast zone (ft)                 | foot                                 |    1       | -300000           | -4.6e+06     |    44.75   |   -124.05  |   5      |           5      |
| EPSG:24571 | Kertau / R.S.O. Malaya (ch)                          | British chain (Benoit 1895 B)        |    0.99984 |  804671           |  0           |     4      |    102.25  | 323.026  |         323.13   |
| EPSG:26731 | NAD27 / Alaska zone 1                                | US survey foot                       |    0.9999  |       5e+06       | -5e+06       |    57      |   -133.667 | 323.13   |         323.13   |
| EPSG:26931 | NAD83 / Alaska zone 1                                | metre                                |    0.9999  |       5e+06       | -5e+06       |    57      |   -133.667 | 323.13   |         323.13   |

### Hyperbolic Cassini-Soldner

| EPSG ID   | CRS name                        |    False easting（m） |    False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |
|:----------|:----------------------------------|:------------|:------------|:---------------|:---------------|
| EPSG:3139 | Vanua Levu 1915 / Vanua Levu Grid | 1.25133e+06 | 1.66289e+06 |         -16.25 |        179.333 |

### Azimuthal Equidistant

| EPSG ID   | CRS name              | Unit   |   False easting（m） |   False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |
|:----------|:------------------------|:-------|:-----------|:-----------|:-----------|:-----------|
| EPSG:3295 | Guam 1963 / Yap Islands | metre  |      40000 |      60000 |    9.54671 |    138.169 |

### Mercator 2SP

| EPSG ID   | CRS name                          | Unit   |   Central meridian（°） |   False easting（m） |   False northing（m） |   1st standard parallel（°） |
|:----------|:------------------------------------|:-------|:-------------|:-----------|:-----------|:---------------|
| EPSG:3388 | Pulkovo 1942 / Caspian Sea Mercator | metre  |           51 |          0 |          0 |             42 |
| EPSG:3752 | WGS 84 / Mercator 41                | metre  |          100 |          0 |          0 |            -41 |
| EPSG:3994 | WGS 84 / Mercator 41                | metre  |          100 |          0 |          0 |            -41 |
| EPSG:5641 | SIRGAS 2000 / Brazil Mercator       | metre  |          -43 |    5000000 |   10000000 |             -2 |

### Cylindrical Equal Area

| EPSG ID   | CRS name                          | Unit   |   Central meridian（°） |   False easting（m） |   False northing（m） |   1st standard parallel（°） |
|:----------|:------------------------------------|:-------|:-------------|:-----------|:-----------|:---------------|
| EPSG:3410 | WGS 84 / NSIDC EASE-Grid 2.0 Global | metre  |            0 |          0 |          0 |             30 |
| EPSG:3975 | WGS 84 / NSIDC EASE-Grid 2.0 Global | metre  |            0 |          0 |          0 |             30 |
| EPSG:6933 | WGS 84 / NSIDC EASE-Grid 2.0 Global | metre  |            0 |          0 |          0 |             30 |

### Equirectangular

| EPSG ID    | CRS name                             | Unit   |   Central meridian（°） |   False easting（m） |   False northing（m） |
|:-----------|:---------------------------------------|:-------|:-------------|:-----------|:-----------|
| EPSG:3786  | World Equidistant Cylindrical (Sphere) | metre  |            0 |          0 |          0 |
| EPSG:4087  | WGS 84 / World Equidistant Cylindrical | metre  |            0 |          0 |          0 |
| EPSG:4088  | WGS 84 / World Equidistant Cylindrical | metre  |            0 |          0 |          0 |
| EPSG:32662 | WGS 84 / Plate Carree                  | metre  |            0 |          0 |          0 |
| EPSG:32663 | WGS 84 / World Equidistant Cylindrical | metre  |            0 |          0 |          0 |

### Guam Projection

| EPSG ID   | CRS name            |   False easting（m） |   False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |
|:----------|:----------------------|:-----------|:-----------|:---------------|:---------------|
| EPSG:3993 | Guam 1963 / Guam SPCS |      50000 |      50000 |        13.4725 |        144.749 |

### Krovak Modified

| EPSG ID   | CRS name                          | Unit   |   False easting（m） |   False northing（m） |   Longitude of origin（°） |   Latitude of projection centre（°） |   Co-latitude of cone axis（°） |   Latitude of pseudo standard parallel（°） |   Scale factor on standard parallel |
|:----------|:------------------------------------|:-------|:-----------|:-----------|:-----------|:---------------|:-------------|:-------------------|:---------------------------|
| EPSG:5224 | S-JTSK/05 (Ferro) / Modified Krovak | metre  |    5000000 |    5000000 |    42.5    |           49.5 |      30.2881 |               78.5 |                     0.9999 |
| EPSG:5515 | S-JTSK/05 / Modified Krovak         | metre  |    5000000 |    5000000 |    24.8333 |           49.5 |      30.2881 |               78.5 |                     0.9999 |

### Krovak Modified (North Orientated)

| EPSG ID   | CRS name                                     | Unit   |   False easting（m） |   False northing（m） |   Longitude of origin（°） |   Latitude of projection centre（°） |   Co-latitude of cone axis（°） |   Latitude of pseudo standard parallel（°） |   Scale factor on standard parallel |
|:----------|:-----------------------------------------------|:-------|:-----------|:-----------|:-----------|:---------------|:-------------|:-------------------|:---------------------------|
| EPSG:5225 | S-JTSK/05 (Ferro) / Modified Krovak East North | metre  |    5000000 |    5000000 |    42.5    |           49.5 |      30.2881 |               78.5 |                     0.9999 |
| EPSG:5516 | S-JTSK/05 / Modified Krovak East North         | metre  |    5000000 |    5000000 |    24.8333 |           49.5 |      30.2881 |               78.5 |                     0.9999 |

### Polyconic

| EPSG ID    | CRS name                           | Unit          |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |   False northing（m） |
|:-----------|:-------------------------------------|:--------------|:-----------|:-------------|:-----------|:-----------|
| EPSG:5472  | Panama-Colon 1911 / Panama Polyconic | Clarke's yard |       8.25 |          -81 | 914392     | 999405     |
| EPSG:5530  | SAD69(96) / Brazil Polyconic         | metre         |       0    |          -54 |      5e+06 |      1e+07 |
| EPSG:5880  | SIRGAS 2000 / Brazil Polyconic       | metre         |       0    |          -54 |      5e+06 |      1e+07 |
| EPSG:29100 | SAD69 / Brazil Polyconic             | metre         |       0    |          -54 |      5e+06 |      1e+07 |
| EPSG:29101 | SAD69 / Brazil Polyconic             | metre         |       0    |          -54 |      5e+06 |      1e+07 |

### Lambert Conic Conformal (2SP Michigan)

| EPSG ID    | CRS name               |   False easting at false origin（m） |   False northing at false origin（m） |   Latitude of false origin（°） |   Longitude of false origin（°） |   Latitude of 1st standard parallel（°） |   Latitude of 2nd standard parallel （°）|   Ellipsoid scale factor |
|:-----------|:-------------------------|:---------------|:---------------|:-------------|:-------------|:---------------------|:---------------------|:-----------------|
| EPSG:6200  | NAD27 / Michigan North   |        2000000 |              0 |      44.7833 |     -87      |              45.4833 |              47.0833 |          1.00004 |
| EPSG:6201  | NAD27 / Michigan Central |        2000000 |              0 |      43.3167 |     -84.3333 |              44.1833 |              45.7    |          1.00004 |
| EPSG:6202  | NAD27 / Michigan South   |        2000000 |              0 |      41.5    |     -84.3333 |              42.1    |              43.6667 |          1.00004 |
| EPSG:6966  | NAD27 / Michigan North   |        2000000 |              0 |      44.7833 |     -87      |              45.4833 |              47.0833 |          1.00004 |
| EPSG:26811 | NAD27 / Michigan North   |        2000000 |              0 |      45.45   |     -87      |              45.4833 |              47.0833 |          1.00004 |
| EPSG:26812 | NAD27 / Michigan Central |        2000000 |              0 |      43.3167 |     -84.3333 |              44.1833 |              45.7    |          1.00004 |
| EPSG:26813 | NAD27 / Michigan South   |        2000000 |              0 |      41.5    |     -84.3333 |              42.1    |              43.6667 |          1.00004 |

### Colombia Urban

| EPSG ID   | CRS name                                      |         False easting（m） |         False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |   Projection plane origin height（m） |
|:----------|:------------------------------------------------|:-----------------|:-----------------|:---------------|:---------------|:-------------------|
| EPSG:6244 | MAGNA-SIRGAS / Arauca urban grid                |      1.03526e+06 |      1.27553e+06 |        7.08761 |       -70.7583 |             100    |
| EPSG:6245 | MAGNA-SIRGAS / Armenia urban grid               |      1.15582e+06 | 993087           |        4.53233 |       -75.6735 |            1470    |
| EPSG:6246 | MAGNA-SIRGAS / Barranquilla urban grid          | 917264           |      1.69984e+06 |       10.9232  |       -74.8343 |             100    |
| EPSG:6247 | MAGNA-SIRGAS / Bogota urban grid                |  92334.9         | 109321           |        4.68049 |       -74.1466 |            2550    |
| EPSG:6248 | MAGNA-SIRGAS / Bucaramanga urban grid           |      1.09724e+06 |      1.27464e+06 |        7.07889 |       -73.1973 |             931    |
| EPSG:6249 | MAGNA-SIRGAS / Cali urban grid                  |      1.0619e+06  | 872365           |        3.44188 |       -76.5206 |            1000    |
| EPSG:6250 | MAGNA-SIRGAS / Cartagena urban grid             | 842981           |      1.64189e+06 |       10.397   |       -75.5112 |               0    |
| EPSG:6251 | MAGNA-SIRGAS / Cucuta urban grid                | 842805           |      1.3644e+06  |        7.88894 |       -72.5029 |             308    |
| EPSG:6252 | MAGNA-SIRGAS / Florencia urban grid             |      1.1623e+06  | 671069           |        1.62101 |       -75.6191 |             300    |
| EPSG:6253 | MAGNA-SIRGAS / Ibague urban grid                | 877634           | 980541           |        4.41941 |       -75.1799 |            1100    |
| EPSG:6254 | MAGNA-SIRGAS / Inirida urban grid               |      1.01918e+06 | 491791           |        3.84544 |       -67.9052 |              96    |
| EPSG:6255 | MAGNA-SIRGAS / Leticia urban grid               |  25978.2         |  27501.4         |       -4.19768 |       -69.9428 |              89.7  |
| EPSG:6256 | MAGNA-SIRGAS / Manizales urban grid             |      1.17373e+06 |      1.05239e+06 |        5.06815 |       -75.5111 |            2100    |
| EPSG:6257 | MAGNA-SIRGAS / Medellin urban grid              | 835379           |      1.18082e+06 |        6.22921 |       -75.5649 |            1510    |
| EPSG:6258 | MAGNA-SIRGAS / Mitu urban grid                  |      1.09372e+06 | 629997           |        1.24997 |       -70.2355 |             170    |
| EPSG:6259 | MAGNA-SIRGAS / Mocoa urban grid                 |      1.04747e+06 | 617828           |        1.14002 |       -76.651  |             655.2  |
| EPSG:6260 | MAGNA-SIRGAS / Monteria urban grid              |      1.13181e+06 |      1.46213e+06 |        8.77309 |       -75.8796 |              15    |
| EPSG:6261 | MAGNA-SIRGAS / Neiva urban grid                 | 864477           | 817200           |        2.94242 |       -75.2964 |             430    |
| EPSG:6262 | MAGNA-SIRGAS / Pasto urban grid                 | 980470           | 624555           |        1.20099 |       -77.2531 |            2530    |
| EPSG:6263 | MAGNA-SIRGAS / Pereira urban grid               |      1.15349e+06 |      1.0242e+06  |        4.81359 |       -75.694  |            1500    |
| EPSG:6264 | MAGNA-SIRGAS / Popayan urban grid               |      1.05243e+06 | 763367           |        2.45616 |       -76.6061 |            1740    |
| EPSG:6265 | MAGNA-SIRGAS / Puerto Carreno urban grid        |      1.06383e+06 |      1.17526e+06 |        6.18072 |       -67.5008 |              51.58 |
| EPSG:6266 | MAGNA-SIRGAS / Quibdo urban grid                |      1.04727e+06 |      1.12144e+06 |        5.69425 |       -76.6508 |              44    |
| EPSG:6267 | MAGNA-SIRGAS / Riohacha urban grid              |      1.12815e+06 |      1.76789e+06 |       11.5369  |       -72.9028 |               6    |
| EPSG:6268 | MAGNA-SIRGAS / San Andres urban grid            | 820439           |      1.87736e+06 |       12.5238  |       -81.7294 |               6    |
| EPSG:6269 | MAGNA-SIRGAS / San Jose del Guaviare urban grid |      1.15988e+06 | 775380           |        2.56408 |       -72.64   |             185    |
| EPSG:6270 | MAGNA-SIRGAS / Santa Marta urban grid           | 983892           |      1.73253e+06 |       11.2196  |       -74.225  |              29    |
| EPSG:6271 | MAGNA-SIRGAS / Sucre urban grid                 | 929044           |      1.46613e+06 |        8.81055 |       -74.7225 |              20    |
| EPSG:6272 | MAGNA-SIRGAS / Tunja urban grid                 |      1.08051e+06 |      1.10377e+06 |        5.53419 |       -73.3519 |            2800    |
| EPSG:6273 | MAGNA-SIRGAS / Valledupar urban grid            |      1.09098e+06 |      1.64721e+06 |       10.4473  |       -73.2466 |             200    |
| EPSG:6274 | MAGNA-SIRGAS / Villavicencio urban grid         |      1.05068e+06 | 950952           |        4.15538 |       -73.6245 |             427.19 |
| EPSG:6275 | MAGNA-SIRGAS / Yopal urban grid                 | 851184           |      1.08395e+06 |        5.35393 |       -72.42   |             300    |

### Tunisia Mapping Grid

| EPSG ID    | CRS name                             | Unit      |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |   False northing（m） |
|:-----------|:---------------------------------------|:----------|:-----------|:-------------|:-----------|:-----------|
| EPSG:22300 | Carthage (Paris) / Tunisia Mining Grid | kilometre |    32.9368 |        7.051 |     270000 |     360000 |

### Lambert Conic Near-Conformal

| EPSG ID    | CRS name                | Unit   |   False easting（m） |   False northing（m） |   Latitude of natural origin（°） |   Longitude of natural origin（°） |   Scale factor at natural origin |
|:-----------|:--------------------------|:-------|:-----------|:-----------|:---------------|:---------------|:---------------------|
| EPSG:22700 | Deir ez Zor / Levant Zone | metre  |     300000 |     300000 |          34.65 |          37.35 |             0.999626 |

### New Zealand Map Grid

| EPSG ID    | CRS name                    | Unit   |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |   False northing（m） |
|:-----------|:------------------------------|:-------|:-----------|:-------------|:-----------|:-----------|
| EPSG:27200 | NZGD49 / New Zealand Map Grid | metre  |        -41 |          173 |    2510000 |    6023150 |

### Laborde Oblique Mercator

| EPSG ID    | CRS name                        | Unit   |   Scale factor |   False easting（m） |   False northing（m） |    Longitude of centre（°） |   Latitude of centre（°） |   Azimuth（°） |
|:-----------|:----------------------------------|:-------|:-----------|:-----------|:-----------|:-----------|:-----------|:---------|
| EPSG:29701 | Tananarive (Paris) / Laborde Grid | metre  |     0.9995 |     400000 |     800000 |      -18.9 |       44.1 |     18.9 |

### Lambert Conformal Conic 2SP Belgium

| EPSG ID    | CRS name              | Unit   |   Latitude of origin（°） |   Central meridian（°） |   False easting（m） |    False northing（m） |   1st standard parallel（°） |   2nd standard parallel（°） |
|:-----------|:------------------------|:-------|:-----------|:-------------|:-----------|:------------|:---------------|:-------------------|
| EPSG:31300 | BD72 / Belge Lambert 72 | metre  |         90 |      4.35694 |     150000 | 5.40009e+06 |        49.8333 |            51.1667 |

### Transverse Mercator Zoned Grid System

| EPSG ID    | CRS name                                     | Unit   |   False easting（m） |   False northing（m） |   Latitude of natural origin（°） |   Scale factor at natural origin |   Initial longitude（°） |   Zone width（°） |
|:-----------|:-----------------------------------------------|:-------|:-----------|:-----------|:---------------|:---------------------|:-----------|:-----------|
| EPSG:32600 | WGS 84 / UTM grid system (northern hemisphere) | metre  |     500000 |          0 |              0 |               0.9996 |       -180 |          6 |
| EPSG:32700 | WGS 84 / UTM grid system (southern hemisphere) | metre  |     500000 |   10000000 |              0 |               0.9996 |       -180 |          6 |

## Related datasets

- [Geographic Coordinate Systems (GEOGCS)](/en/pages/827557/)
- [Other Projected Coordinate Systems (PROJCRS)](/en/pages/aab2dd/)
- [Compound Coordinate Systems (COMPD_CS)](/en/pages/4016ec/)
- [Geocentric Coordinate Systems (GEOCCS)](/en/pages/f8b804/)

## Author
​![](http://pics.landcover100.com/pics//image/202111151837694.png)

Luo, a graduate of the Chinese Academy of Agricultural Sciences, is a little-known algorithm engineer from Luoyang, Henan, now working in Beijing. He is building a Chinese open-source suite of remote-sensing, meteorology and related algorithms — in short, wrapping widely used Python libraries so that common workflows become simpler.

He looks forward to learning together with fellow students, colleagues and friends. For requests or questions, contact him on WeChat: Luo_Suppe.
