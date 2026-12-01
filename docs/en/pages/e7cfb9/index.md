---
title: "3DEP LiDAR COPC"
date: 2022-05-13 12:00:22
---

# 3DEP LiDAR COPC

## What this dataset is

This page introduces the COPC version, hosted on Microsoft Planetary Computer, of the lidar point-cloud data of the USGS 3DEP program. A point cloud is a large set of three-dimensional points measured by laser scanning — every point carries a position and an elevation — and can be used to build detailed terrain models and to measure the heights of vegetation and buildings. COPC (Cloud-Optimized Point Cloud) organizes LAZ 1.4 point clouds in a clustered octree, so data can be read incrementally by extent and resolution without downloading whole files. The data here are a one-to-one mapping of the original 3DEP LAZ tiles, reprojected to the appropriate UTM zone and standardized, without adjusting the vertical datum.

## Coverage and time range

- Coverage: United States (the original page gives no specific description of the spatial extent)
- Time range: 2012-01-01 – 2022-01-01 (as stated on the original page)

## Resolution and specifications

- Ground sample distance (GSD): 2 m (as stated on the original page)
- Assets are COPC point clouds and PNG thumbnails (see the asset table below); the platform also provides cloud-optimized GeoTIFF collections derived from the point clouds — intensity, height above ground, DSM, DTM and more

## What you can use it for

- Build digital terrain models (DTM) and digital surface models (DSM)
- Compute height above ground and extract landscape features such as vegetation and buildings
- Point-cloud visualization and relative-intensity imaging

## How to get it

The data are available free through the Planetary Computer STAC API; see the USGS license link in the original page below. The tutorial has two parts: first it searches the STAC API for derived raster products near Washington, D.C. and plots each of them, then it uses PDAL to read COPC point clouds near Chicago directly and generate a relative-intensity image and a height-above-ground surface.

![3dep-lidar-copc-hero.png](http://pics.landcover100.com/pics/20222212/627cc980c346f.png)

## Overview

This collection contains source data from the [USGS 3DEP program](https://www.usgs.gov/3d-elevation-program), reformatted into [COPC](https://copc.io/) format. A COPC file is a LAZ 1.4 file for storing point data organized in a clustered octree. It contains a VLR describing the octree organization of the data stored in the LAZ 1.4 chunks. The end product is a one-to-one mapping of LAZ tiles to UTM-reprojected COPC files.

LAZ data are geospatial [lidar point cloud](https://en.wikipedia.org/wiki/Point_cloud) (LPC) content stored in the compressed [LASzip](https://laszip.org/?) format. The data are reorganized and stored in a LAZ-compatible [COPC](https://copc.io/) organization to support incremental spatial access and cloud streaming for the Planetary Computer.

LPCs can be summarized to build digital terrain models (DTMs), filtered to extract features such as vegetation and buildings, and visualized to provide point-cloud maps of the physical space the laser scanner interacted with. LPC content from 3DEP is used to compute and extract a variety of landscape feature products, some of which are provided by the Planetary Computer, including surface heights, relative intensity images, and DTMs and digital surface models.

The [LAZ tiles represent a one-to-one mapping](https://www.usgs.gov/3d-elevation-program) of the original tile content provided by the USGS 3DEP program, except that the data are reprojected and standardized to the UTM zone appropriate for their location, without adjusting the vertical datum. In some cases the vertical datum description may not match the actual data values, especially for USGS 3DEP point-cloud data from before 2010.

In addition to these COPC files, various higher-level derived products are provided as cloud-optimized GeoTIFFs in [other collections](https://planetarycomputer.microsoft.com/dataset/group/3dep-lidar).

### STAC collection

https://planetarycomputer-staging.microsoft.com/api/stac/v1/collections/3dep-lidar-copc

### Provider

Landrush(processor, producer)[USGS ](https://www.usgs.gov/core-science-systems/ngp/3dep/)(processor, producer, licensor)[Microsoft ](https://planetarycomputer.microsoft.com/)(host, processor)

### License

[USGS (United States Geological Survey) License](https://www.usgs.gov/core-science-systems/hdds/data-policy)

### Spatial extent

### Time range

01/01/2012 – 01/01/2022

### GSD

2 m

### Item-level assets

Dataset items contain the following assets.

| Title           | STAC Key  | Roles     | Type                        | Type  | Format                      |
| --------------- | --------- | --------- | --------------------------- | ----- | --------------------------- |
| COPC data       | data      | Data      | Application/vnd.laszip+copc | lidar | application/vnd.laszip+copc |
| 3DEP Lidar COPC | thumbnail | Thumbnail | PNG image                   | –     | –                           |

## Accessing 3DEP lidar COG data with the Planetary Computer STAC API

The Planetary Computer includes a set of datasets derived from the USGS 3DEP lidar program. The raw data are available as a collection of COPC assets. In addition, various derived products are provided, such as [ Intensity ](https://planetarycomputer-staging.microsoft.com/dataset/3dep-lidar-intensity) and [Height Above Ground](https://planetarycomputer-staging.microsoft.com/dataset/3dep-lidar-hag) .

This notebook demonstrates how to use the derived COG products. For more information on using COPC data, see [its example notebook](https://planetarycomputer-staging.microsoft.com/dataset/3dep-lidar-copc#Example-Notebook).

### Environment setup

This notebook can be used with or without an API key, but you will get more access to the data if you use a key.
 The [Planetary Computer Hub](https://planetarycomputer.microsoft.com/compute)  is preconfigured to use your API key.


```python
import pystac_client
import planetary_computer
import rasterio
import numpy as np
import matplotlib
import matplotlib.pyplot as plt


# Set the environment variable PC_SDK_SUBSCRIPTION_KEY, or set it here.
# The Hub sets PC_SDK_SUBSCRIPTION_KEY automatically.
# pc.settings.set_subscription_key(<YOUR API Key>)

client = pystac_client.Client.open(
    "https://planetarycomputer-staging.microsoft.com/api/stac/v1/"
)
```

We will use the STAC API to search these different collections from Washington, D.C.


```python
collections = [
    "3dep-lidar-hag",
    "3dep-lidar-dsm",
    "3dep-lidar-pointsourceid",
    "3dep-lidar-intensity",
    "3dep-lidar-dtm",
    "3dep-lidar-dtm-native",
    "3dep-lidar-returns",
    "3dep-lidar-classification",
]

search = client.search(
    collections=collections,
    intersects={
        "type": "Point",
        "coordinates": [-77.10058811018344, 38.838335717896314],
    },
    datetime="2018",
)
items = planetary_computer.sign(search.get_all_items())
items = {x.collection_id: x for x in items}

items
```

Output:


    {'3dep-lidar-returns': <Item id=USGS_LPC_VA_Fairfax_County_2018-returns-5m-2-1>,
     '3dep-lidar-pointsourceid': <Item id=USGS_LPC_VA_Fairfax_County_2018-pointsourceid-5m-2-1>,
     '3dep-lidar-intensity': <Item id=USGS_LPC_VA_Fairfax_County_2018-intensity-2m-5-3>,
     '3dep-lidar-hag': <Item id=USGS_LPC_VA_Fairfax_County_2018-hag-2m-5-3>,
     '3dep-lidar-dtm-native': <Item id=USGS_LPC_VA_Fairfax_County_2018-dtm_native-2m-5-3>,
     '3dep-lidar-dtm': <Item id=USGS_LPC_VA_Fairfax_County_2018-dtm-2m-5-3>,
     '3dep-lidar-dsm': <Item id=USGS_LPC_VA_Fairfax_County_2018-dsm-2m-5-3>,
     '3dep-lidar-classification': <Item id=USGS_LPC_VA_Fairfax_County_2018-classification-5m-2-1>}

### Height above ground

This COG type is generated using the Z dimension of the [COPC](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) data, and uses [`pdal.filters.smrf`](https://pdal.io/stages/filters.smrf.html#filters-smrf) together with [pdal.filters.hag_nn](https://pdal.io/stages/filters.hag_nn.html#filters-hag-nn) to remove noise and water.


```python
ds = rasterio.open(items["3dep-lidar-hag"].assets["data"].href).read().squeeze()
```

This COG has a special colormap, which we can use to visualize its values correctly.


```python
pairs = [
    ((-900, 1), (0, 0, 0, 0)),
    ((1, 2), (205, 224, 241, 255)),
    ((2, 3), (175, 209, 231, 255)),
    ((3, 4), (137, 190, 220, 255)),
    ((4, 5), (96, 166, 210, 255)),
    ((5, 6), (34, 114, 181, 255)),
    ((6, 7), (10, 84, 158, 255)),
    ((7, 100), (8, 48, 107, 255)),
]


intervals, colors = zip(*pairs)
nodes = np.array([x[1] for x in intervals]).astype(float)
nodes -= np.abs(nodes.min())
nodes /= nodes.max()


colors = [np.asarray(c) / 255 for c in colors]

cmap = matplotlib.colors.LinearSegmentedColormap.from_list(
    "hag", list(zip(nodes, colors))
)
```


```python
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(cmap(ds), cmap=cmap)
ax.set_axis_off()
```

![](http://pics.landcover100.com/pics/20222213/627ddbdf1a30c.png)


### Intensity

This collection is derived from the USGS 3DEP COPC collection. It is a collection of cloud-optimized GeoTIFFs representing the amplitude of the pulse returns.


```python
ds = rasterio.open(items["3dep-lidar-intensity"].assets["data"].href).read().squeeze()

fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="gray")
ax.set_axis_off()
```


![](http://pics.landcover100.com/pics/20222213/627ddbc3012fe.png)


### Returns

This collection is derived from the [USGS 3DEP COPC collection](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) collection. It is a collection of cloud-optimized GeoTIFFs representing the number of returns for a given pulse.


```python
ds = rasterio.open(items["3dep-lidar-returns"].assets["data"].href).read().squeeze()
np.putmask(ds, ds < 1, 0)
np.putmask(ds, ds >= 7, 7)

fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds)
ax.set_axis_off()
```


![](http://pics.landcover100.com/pics/20222213/627ddbfc7f66f.png)


### Classification

This collection is derived from the [USGS 3DEP COPC collection](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) collection. It uses the [ASPRS](https://www.asprs.org/) (American Society for Photogrammetry and Remote Sensing) [lidar point classification](https://desktop.arcgis.com/en/arcmap/latest/manage-data/las-dataset/lidar-point-classification.htm). For more information, see the [LAS](https://www.ogc.org/standards/LAS) specification.


```python
ds = (
    rasterio.open(items["3dep-lidar-classification"].assets["data"].href)
    .read()
    .squeeze()
)
ds = np.where(ds > 0, ds, np.nan)
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="tab20")
ax.set_axis_off()
```

![](http://pics.landcover100.com/pics/20222213/627ddc11d51dd.png)


### DSM

This collection is derived from the [USGS 3DEP COPC collection](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) collection. It uses [`pdal.filters.range`](https://pdal.io/stages/filters.range.html#filters-range) to create a digital surface model (DSM) as a collection of cloud-optimized GeoTIFFs, removing all points classified as noise.


```python
ds = rasterio.open(items["3dep-lidar-dsm"].assets["data"].href).read().squeeze()
ds = np.where(ds > 0, ds, np.nan)
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="gray")
ax.set_axis_off()
```

<img src="https://ai4edatasetspublicassets.blob.core.windows.net/assets/notebook-output/datasets-3dep-lidar-3dep-lidar-cog-example.ipynb/9.png"/>


### DTM

This collection is derived from the [USGS 3DEP COPC collection](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) collection. It uses [`pdal.filters.smrf`](https://pdal.io/stages/filters.smrf.html#filters-smrf)  to create a digital terrain model (DTM) as a collection of cloud-optimized GeoTIFFs.


```python
ds = rasterio.open(items["3dep-lidar-dtm"].assets["data"].href).read().squeeze()
ds = np.where(ds > 0, ds, np.nan)
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="gray")
ax.set_axis_off()
```


<img src="https://ai4edatasetspublicassets.blob.core.windows.net/assets/notebook-output/datasets-3dep-lidar-3dep-lidar-cog-example.ipynb/10.png"/>


### DTM Native

This collection is derived from the [USGS 3DEP COPC collection](https://planetarycomputer.microsoft.com/dataset/3dep-lidar-copc) collection. It uses the vendor-provided (native) ground classification and  [`pdal.filters.range`](https://pdal.io/stages/filters.range.html#filters-range) to create a digital terrain model (DTM) as a collection of cloud-optimized GeoTIFFs, removing all points classified as noise.


```python
ds = rasterio.open(items["3dep-lidar-dtm-native"].assets["data"].href).read().squeeze()
ds = np.where(ds > 0, ds, np.nan)
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="gray")
ax.set_axis_off()
```

<img src="https://ai4edatasetspublicassets.blob.core.windows.net/assets/notebook-output/datasets-3dep-lidar-3dep-lidar-cog-example.ipynb/11.png"/>


### Point source ID

This collection is derived from the USGS 3DEP COPC collection. It is a collection of cloud-optimized GeoTIFFs representing the file source ID that the point originated from. Zero means the point originated in the current file.


```python
ds = (
    rasterio.open(items["3dep-lidar-pointsourceid"].assets["data"].href)
    .read()
    .squeeze()
)
ds = np.where(ds > 0, ds, np.nan)
fig, ax = plt.subplots(figsize=(8, 8))

ax.imshow(ds, cmap="tab20")
ax.set_axis_off()
```

<img src="https://ai4edatasetspublicassets.blob.core.windows.net/assets/notebook-output/datasets-3dep-lidar-3dep-lidar-cog-example.ipynb/12.png"/>

## Processing COPC data with PDAL, STAC and the Planetary Computer

This workflow demonstrates how to use the PDAL Python bindings to generate some simple raster products from COPC files.

### COPC

COPC is the cloud-optimized point cloud. A COPC file is LASzip LAZ 1.4 data stored in the form of a clustered octree. COPC files allow applications to select data by window or resolution, and allow them to limit the amount of data that must be fetched, decompressed and processed. You can read more about COPC at https://lidarmag.com/2021/12/27/cloud-native-geospatial-lidar-with-the-cloud-optimized-point-cloud/

### PDAL

PDAL supports reading and writing COPC through reader.copc and writers.copc.

### PDAL-Python

The PDAL Python bindings allow PDAL pipelines to be composed programmatically.

### What are we doing?

* Use the Planetary Computer STAC API to select some data from Chicago
* Write a relative intensity image (RII)
* Extract a HeightAboveGround surface and estimate the highest ground point in the scene

### Setup

We first define some imports and helper code.

Imports


```python
import pdal
import pystac_client
import planetary_computer
import PIL
import pyproj
```

**Useful code for estimating the UTM zone of a point**

Using [PyPROJ's method](https://gis.stackexchange.com/a/423614) to estimate the UTM zone of a point


```python
# Estimate our UTM zone
from pyproj import CRS
from pyproj.aoi import AreaOfInterest
from pyproj.database import query_utm_crs_info


def get_utm(point):
    longitude, latitude = point.x, point.y
    buffer = 0.001
    utm_crs_list = query_utm_crs_info(
        datum_name="WGS 84",
        area_of_interest=AreaOfInterest(
            west_lon_degree=longitude - buffer,
            south_lat_degree=latitude - buffer,
            east_lon_degree=longitude + buffer,
            north_lat_degree=latitude + buffer,
        ),
    )
    utm_crs = CRS.from_epsg(utm_crs_list[0].code)
    return utm_crs
```

### Find where to query

* Define a GeoJSON point geometry for [the Bean](https://en.wikipedia.org/wiki/Cloud_Gate)
* Buffer it by 400 m in UTM
* Reproject it back to EPSG:4326 so we can use it to query the STAC API
* Plot it so it looks nice

```python
# The Bean
bean = {"type": "Point", "coordinates": [-87.623358, 41.8826812]}

from shapely.geometry import shape
from shapely.ops import transform

geom = shape(bean)

utm = get_utm(geom)

wgs84 = pyproj.CRS("EPSG:4326")

project_dd_to_utm = pyproj.Transformer.from_crs(wgs84, utm, always_xy=True).transform
project_utm_to_dd = pyproj.Transformer.from_crs(utm, wgs84, always_xy=True).transform

utm_point = transform(project_dd_to_utm, geom)
window = utm_point.buffer(400)

window_dd = transform(project_utm_to_dd, window)

import geopandas

df = geopandas.GeoDataFrame(geometry=[window_dd], crs="EPSG:4326")

df.explore()
```



### Query the Planetary Computer STAC API

* Query the STAC API for the 3dep-lidar-copc collection intersecting our buffered polygon centered on the Bean in Millennium Park

- Filter the response to ensure the IDs contain "Cook", the ID used for Cook County, Illinois
- Sign the response with the Planetary Computer token


```python
catalog = pystac_client.Client.open(
    "https://planetarycomputer-staging.microsoft.com/api/stac/v1"
)

search = catalog.search(collections=["3dep-lidar-copc"], intersects=window_dd)
ic = search.get_all_items()
```


```python
signed = planetary_computer.sign(ic)
```

**Define some variables we will use for the query**


```python
OUTPUT_RESOLUTION = 2.0
READ_RESOLUTION = 2.0
polygon = window.wkt + f" / EPSG:{utm.to_epsg()}"
```

### Define a PDAL reader for each tile using reader.copc

* `url` is a signed, HTTP-capable URL we can read from
* `requests` is the number of threads to use. We need a much smaller number than the default of 15 
* `resolution` is the lower-bound resolution of the data. Resolution is not exact; it depends on the octree structure and breakpoints used when the COPC file was built. Setting it to a value means the returned points are at least at that resolution 
* `polygon` is a WKT or GeoJSON geometry that can both pre-filter the data selected from the COPC file and clip the data as it is read.


```python
readers = []
for tile in signed:
    url = tile.assets["data"].href
    reader = pdal.Reader.copc(
        url, requests=3, resolution=READ_RESOLUTION, polygon=polygon
    )
    readers.append(reader)
```

### Apply scaling to intensity

The LAS specification requires intensity and RGB values to be in the 16-bit range, but we will make some 8-bit PNGs. When we read data from PDAL, we want to divide these values by 256 to bring them into the 8-bit range. PDAL's filters.assign filter can be used to operate on point values using expressions.


```python
assign = pdal.Filter.assign(value=["Intensity = Intensity / 256"])
```

### Define the writer

[writers.gdal](https://https://pdal.io/stages/writers.gdal.html) is the workhorse writer for rasterizing point-cloud data; in this case we will use it to write some TIFs.

* `resolution` defines the resolution of the raster. This is unrelated to what we use to read the COPC file, but you usually want content equal to the read resolution so you don't introduce artifacts in the output
* `dimension` tells the writer which point-cloud dimension to read. The dimensions available to the writer depend on what the reader provides
* `output_type` tells the writer which band to write in the data. See the writers.gdal documentation for more on this
* `nodata` sets the value representing nodata in the raster


```python
writer = pdal.Writer.gdal(
    "intensity.tif",
    resolution=OUTPUT_RESOLUTION,
    dimension="Intensity",
    data_type="uint8",
    output_type="mean",
)
```

### Build the pipeline

A pipeline is the PDAL entity that processes data. Although they are usually defined by `JSON` (try printing `pipeline.pipeline`) and processed through the `pdal` pipeline command, they can also be built or composed programmatically through the PDAL Python bindings.


```python
pipeline = None

# Gather up all of our readers and concatenate them together
for reader in readers:
    if not pipeline:
        pipeline = reader
    else:
        pipeline = pipeline | reader

pipeline = pipeline | assign | writer
```

### Execute the pipeline

Execute the pipeline so we can do something with the results. In our scenario, the results will be TIF files written by writers.gdal. They could also be Numpy arrays whose point values or filters we can inspect, or anything else.


```python
%%time

# Use streaming mode at 1e6 points at a time. This
# helps us conserve memory for pipelines that are streamable
# check that with the pipeline.streamable property
results = pipeline.execute_streaming(chunk_size=1000000)
print(pipeline.log)

# the last stage of our pipeline is the writer, and the 'dimension'
# option on the writer is what we want to print
dimension = pipeline.stages[-1].options["dimension"]
print(f"Number of points returned for dimension {dimension}: {results}")
```


    Number of points returned for dimension Intensity: 1047992
    CPU times: user 21.7 s, sys: 576 ms, total: 22.3 s
    Wall time: 21.6 s


### Display the relative intensity image


```python
PIL.Image.open("intensity.tif")
```


![output_23_0.png](http://pics.landcover100.com/pics/20222212/627cc98142824.png)
    



### Compute a surface height model and determine the highest point


```python
# Gather up all of our readers and concatenate them together
pipeline = None

# Gather up all of our readers and concatenate them together
for reader in readers:
    if not pipeline:
        pipeline = reader
    else:
        pipeline = pipeline | reader

merge = pdal.Filter.merge()
hag = pdal.Filter.hag_nn()
writer = pdal.Writer.gdal(
    "hag.tif",
    resolution=OUTPUT_RESOLUTION,
    dimension="HeightAboveGround",
    data_type="float32",
    output_type="mean",
)


pipeline = pipeline | merge | hag | writer

p = pipeline.execute()
```

### Color-ramp PNG


```python
colorramp = """-10.18599987030029297,247,251,255,255,-10.1860
-0.00115290172120908,228,239,249,255,-0.0012
0.17222511302108146,209,226,243,255,0.1722
0.6745767967615599,186,214,235,255,0.6746
1.70373090991130027,154,200,224,255,1.7037
3.80649503742675499,115,178,216,255,3.8065
6.60277122391136828,82,157,204,255,6.6028
13.59346169012289351,53,133,191,255,13.5935
35.1501281897475053,29,108,177,255,35.1501
68.49649969184777376,8,81,156,255,68.4965
347.23944590611102967,8,48,107,255,347.2394"""
with open("hag-colors.txt", "w") as f:
    f.write(colorramp)
```


```bash
%%bash
gdaldem color-relief hag.tif hag-colors.txt hag.tif
```

    0...10...20...30...40...50...60...70...80...90...100 - done.


### Display the HAG


```python
PIL.Image.open("hag.tif")
```


![output_30_0.png](http://pics.landcover100.com/pics/20222212/627cc98211f74.png)
    

### Display statistics about the HAG points


```python
import numpy

arr = pipeline.arrays[0]

print(arr)

# Note height is in meters
numpy.max(arr["HeightAboveGround"])
```

Output:

    [(448433.62609864, 4637255.31905983, 372.27723393, 3390, 1, 1, 0, 0, 1, 15., 0, 0, 1.76456784e+08, 0, 0, 178.86)
     (448433.69609864, 4637255.22905983, 441.16723393,  491, 1, 1, 0, 0, 1, 15., 0, 0, 1.76456784e+08, 0, 0, 247.75)
     (448424.57609864, 4637255.18905983, 479.61723393,  673, 1, 1, 0, 0, 1, 15., 0, 0, 1.76456784e+08, 0, 0, 286.13)
     ...
     (448464.02609864, 4637236.15905983, 330.05723393,  283, 1, 1, 0, 0, 1, 15., 0, 0, 1.76456784e+08, 0, 0, 136.63)
     (448459.07609864, 4637253.67905983, 221.65723393, 1618, 1, 1, 0, 0, 1, 15., 0, 0, 1.76456784e+08, 0, 0,  28.23)
     (448464.63609864, 4637227.87905983, 197.45723393, 2836, 1, 1, 0, 0, 4, 15., 0, 0, 1.76456784e+08, 0, 0,   4.04)]
    
    359.84000000000003
![](https://cdn.jsdelivr.net/gh/yunxingluoyun/blog-img/QQ%E6%88%AA%E5%9B%BE20211120002727.png)

## Related datasets

- [USGS 3DEP Seamless DEMs](/en/pages/84faad/)
- [How to Download the ASTER Global DEM](/en/pages/7306f8/)
- [Copernicus DEM GLO-30 (2024_1)](/en/pages/3bdccac6/)
- [SRTM Digital Elevation Data Version 4](/en/pages/81d193ff/)
