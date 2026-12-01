---
title: "Making a 2020 Annual 1 km Precipitation Map of the United States"
date: 2021-12-18 22:42:08
---

# Making a 2020 Annual 1 km Precipitation Map of the United States

## What this software is

This page is a map-making tutorial that documents the complete process of making a 2020 annual precipitation map of the United States, using Global Mapper, ArcMap and QGIS. The data used are a global 30-arc-second 2020 accumulated precipitation raster dataset and the 2016 US administrative boundary vector dataset.

The workflow covers: clipping the raster and exporting GeoTIFF in Global Mapper; defining a projection separately for each of the three regions — the contiguous United States, Alaska and the Hawaiian Islands; laying out and exporting the small maps in ArcMap; building a stretched 3D view in QGIS; and finally laying out the map in ArcMap again, adding a north arrow, legend, scale bar and map frame, and exporting it as tif.

## Coverage and time range

- Coverage: the whole United States, processed separately as three regions — the contiguous US (excluding Alaska and the Hawaiian Islands), Alaska, and the Hawaiian Islands
- Time: annual accumulated precipitation for 2020; the vector data are the 2016 US administrative boundaries

## What you can use it for

- Clipping a global raster dataset by region and exporting GeoTIFF
- Defining a suitable projection for each region
- Producing a thematic map with a stretched 3D effect and laying it out for output

## 1. **Data acquisition**

### 1.1 Raster data

Global 30-arc-second resolution 2020 accumulated precipitation raster dataset

![](http://pics.landcover100.com/pics//image/20211218223524.png)

### 1.2 Vector data

2016 US administrative division vector dataset

![](http://pics.landcover100.com/pics//image/20211218223537.png)

## 2. **Data processing**

### 2.1 Clipping the raster (Global Mapper)

• Open the software, and load the clipping polygon + the raster data

![](http://pics.landcover100.com/pics//image/20211218223550.png)

• Set the elevation legend: Configuration -> Shader Options -> HSV Shader Settings -> OK.

![](http://pics.landcover100.com/pics//image/20211218223603.png)

• Click the Select button -> box-select the clipping polygon -> right-click the raster data -> Options (double-click) -> Clip -> Clip to the currently selected polygon -> OK.

![](http://pics.landcover100.com/pics//image/20211218223619.png)

• Hide the clipping polygon layer -> Export Raster + Elevation (DEM) -> select GeoTIFF

![](http://pics.landcover100.com/pics//image/20211218223630.png)

• GeoTIFF export options -> 24-bit RGB + make background (blank) pixels transparent + use interpolation to fill small gaps in the data -> OK.

![](http://pics.landcover100.com/pics//image/20211218223639.png)

• Export the clipped raster (WGS_1984)

• **United States (excluding Alaska and the Hawaiian Islands)**

![](http://pics.landcover100.com/pics//image/20211218223653.png)

• **United States (Alaska)**

![](http://pics.landcover100.com/pics//image/20211218223700.png)

• **United States (Hawaiian Islands)**

![](http://pics.landcover100.com/pics//image/20211218223709.png)

### 2.2 Defining the projection

**① United States (excluding Alaska and the Hawaiian Islands)**

• USA_Contiguous_Lambert_Conformal_Conic

WKID: 102004 Authority: Esri

Projection: Lambert_Conformal_Conic

False_Easting: 0.0

False_Northing: 0.0

Central_Meridian: -96.0

Standard_Parallel_1: 33.0

Standard_Parallel_2: 45.0

Latitude_Of_Origin: 39.0

Linear Unit: Meter (1.0)

Geographic Coordinate System: GCS_North_American_1983

Angular Unit: Degree (0.0174532925199433)

Prime Meridian: Greenwich (0.0)

Datum: D_North_American_1983

Spheroid: GRS_1980

Semimajor Axis: 6378137.0

Semiminor Axis: 6356752.314140356

Inverse Flattening: 298.257222101

**② United States (Alaska)**

• USA_Contiguous_Lambert_Conformal_Conic

Authority: Custom

Projection: Lambert_Conformal_Conic

False_Easting: 0.0

False_Northing: 0.0

Central_Meridian: -160.0

Standard_Parallel_1: 50.0

Standard_Parallel_2: 70.0

Latitude_Of_Origin: 39.0

Linear Unit: Meter (1.0)

Geographic Coordinate System: GCS_North_American_1983

Angular Unit: Degree (0.0174532925199433)

Prime Meridian: Greenwich (0.0)

Datum: D_North_American_1983

Spheroid: GRS_1980

Semimajor Axis: 6378137.0

Semiminor Axis: 6356752.314140356

Inverse Flattening: 298.257222101

**③ United States (Hawaiian Islands)**

• USA_Contiguous_Lambert_Conformal_Conic

Authority: Custom

Projection: Lambert_Conformal_Conic

False_Easting: 0.0

False_Northing: 0.0

Central_Meridian: -165.0

Standard_Parallel_1: 20.0

Standard_Parallel_2: 30.0

Latitude_Of_Origin: 39.0

Linear Unit: Meter (1.0)

Geographic Coordinate System: GCS_North_American_1983

Angular Unit: Degree (0.0174532925199433)

Prime Meridian: Greenwich (0.0)

Datum: D_North_American_1983

Spheroid: GRS_1980

Semimajor Axis: 6378137.0

Semiminor Axis: 6356752.314140356

Inverse Flattening: 298.257222101II. Map making

### **2.3 Orthorectification (ArcMap)**

##### 2.3.1 Adding data

• Administrative division data

• Raster data

#### 2.3.2 Exporting the small maps

• United States (Alaska)

![](http://pics.landcover100.com/pics//image/20211218223738.png)

• United States (Hawaiian Islands)

![](http://pics.landcover100.com/pics//image/20211218223751.png)

• United States (excluding Alaska and the Hawaiian Islands)

![](http://pics.landcover100.com/pics//image/20211218223801.png)

#### 2.3.1 ArcMap layout

#### 2.3.2 Exporting as tif

![](http://pics.landcover100.com/pics//image/20211218223812.png)

### **2.3 Stretching (QGIS + ArcMap)**

#### 2.3.1 QGIS (loading and outputting a 3D view)

-   Load the data (raster data, vector data)

    Create a new 3D view

    • Layer -> New 3D View

![](http://pics.landcover100.com/pics//image/20211218223823.png)

-   View settings

    • 3D view settings.

![](http://pics.landcover100.com/pics//image/20211218223831.png)

• Project -> New Print Layout -> Add Item -> Add 3D Map -> Item Properties -> Copy settings from the 3D view.

![](http://pics.landcover100.com/pics//image/20211218223842.png)

-   Export the view

    • Layout -> Export as Image.

#### 2.3.2 ArcMap (layout output)

-   Load the exported 3D view into ArcMap, reasonably adjust the sizes and positions of the maps of the three US regions, and add a north arrow, legend, scale bar, map frame, etc.

-   Export as tif

![](http://pics.landcover100.com/pics//image/20211218223854.png)

![](http://pics.landcover100.com/pics//image/20211218223902.png)

## Related software

- [Standard Map Sheet Subdivision and Numbering for Basic-Scale Topographic Maps](/en/pages/5c8cdd/)
- [Downloading a National Precipitation Map in GEE (GPM Data)](/en/pages/a89aac/)
- [SAS Planet: Browsing and Downloading Online Maps](/en/pages/64ac44/)
- [Zoom Earth: Real-Time Weather Satellite Imagery](/en/pages/80340e/)
