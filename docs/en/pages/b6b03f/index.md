---
title: "Sentinel-5P and TROPOMI Data"
date: 2022-01-28 18:21:08
---

# Sentinel-5P and TROPOMI Data

## What this dataset is

This page covers ESA's **Sentinel-5P** satellite and its TROPOMI instrument (Tropospheric Monitoring Instrument). Launched on 13 October 2017, Sentinel-5P is a global air-pollution monitoring satellite that observes trace gases in the atmosphere worldwide, including NO2, O3, SO2, HCHO, CH4 and CO. The page has three parts: an introduction to the TROPOMI L1B and L2 products (with product tables), how to download the data from the ESA website with the guest account, and how to view the data in NASA Panoply and convert the NC files to TIFF with the R package S5Processor.

## Resolution and specifications

- Imaging swath: 2600 km, covering the whole globe every day
- Imaging resolution: 7 km × 3.5 km
- L2 data comes in three streams: near-real-time (NRTI), offline (OFFL) and reprocessing (RPRO)

## What you can use it for

- Air pollution monitoring: column distributions of trace gases such as NO2, SO2 and CO
- Total and tropospheric ozone, methane and formaldehyde monitoring
- Cloud fraction, cloud top pressure and aerosol index products

Sentinel-5P is a global air-pollution monitoring satellite launched by ESA on 13 October 2017. The satellite carries the Tropospheric Monitoring Instrument (TROPOMI), which can effectively observe the trace gas components in the atmosphere around the world, including important indicators closely related to human activities such as NO2, O3, SO2, HCHO, CH4 and CO, and strengthens the observation of aerosols and clouds.

This article consists of three main parts:

- Introduction to TROPOMI data

- Data download

- Data processing and visualisation

- - Panoply visualisation
  - The S5Processor package converts NC to TIFF

## 1 Introduction to TROPOMI data

TROPOMI is currently the most technologically advanced atmospheric monitoring spectrometer with the highest spatial resolution in the world. **Its imaging swath reaches 2600 km**, it covers the whole world **daily**, and its **imaging resolution reaches 7 km × 3.5 km**. ESA provides two levels of data for download, L1B and L2. The L1B data is introduced in Table 1, and L2 in Table 2.

### 1.1 Introduction to L1B products

Table 1. Introduction to the L1B data products and the corresponding user documents

| **File type** | **Spectrometer**            | **Spectral range [nm]** | **Comment**                    | **User Documentation** |
| ------------- | --------------------------- | ----------------------- | ------------------------------ | ---------------------- |
| L1B_RA_BD1    | UV                          | 270 - 300               | Radiance product band 1        |                        |
| L1B_RA_BD2    | 300 - 320                   | Radiance product band 2 |                                |                        |
| L1B_RA_BD3    | UVIS (UV–visible transition region) | 320 - 405               | Radiance product band 3        | ATBD                   |
| L1B_RA_BD4    | 405 - 500                   | Radiance product band 4 |                                |                        |
| L1B_RA_BD5    | NIR                         | 675 - 725               | Radiance product band 5        |                        |
| L1B_RA_BD6    | 725 - 775                   | Radiance product band 6 | PRF                            |                        |
| L1B_RA_BD7    | SWIR                        | 2305-2345               | Radiance product band 7        |                        |
| L1B_RA_BD8    | 2345-2385                   | Radiance product band 8 |                                |                        |
| IR_UVN        | UVN                         | 270-775                 | Irradiance product UVN module  | Other                  |
| IR_SIR        | SWIR                        | 2305-2385               | Irradiance product SWIR module | documents              |

- **IODS (Input Output Data Specification)**: description of the products that are the result from the Level 0 to Level 1b processing — introduces the processing from L0 to L1B data;
- **ATBD (Algorithm Theoretical Basis Document)**: high level description of the algorithms used in the Level-0 to 1b data processing — introduces the algorithm principles of the L0 to L1B data processing
- **PRF (Product Readme File)**: description of changes between different product versions and overall quality information (available a few months after launch) — introduces the differences between different versions of the data and the overall quality information.

### 1.2 Introduction to L2 products

Table 2. Introduction to the L2 data products and data documents

| **Product type**        | **Parameter**                                                | **User Documents**                                   |
| ----------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| L2__O3____              | Ozone (O3) total column                              | PRF-O3-NRTI, PRF-03-OFFL, PUM-O3, ATBD-O3, IODD-UPAS |
| L2__O3_TCL              | Ozone (O3) tropospheric column                  | PRF-03-T, PUM-O3_T, ATBD-O3_T, IODD-UPAS             |
| L2__O3__PR              | Ozone (O3) profile                                 | PUM-PR , ATBD-O3_PR , IODD-NL                        |
| L2__O3_TPR              | Ozone (O3) tropospheric profile               | PUM-PR , ATBD-O3_PR , IODD-NL                        |
| L2__NO2___              | Nitrogen Dioxide (NO2), total and tropospheric columns | PRF-NO2, PUM-NO2, ATBD-NO2, IODD-NL                  |
| L2__SO2___              | Sulfur Dioxide (SO2) total column                   | PRF-SO2, PUM-SO2, ATBD-SO2, IODD-UPAS                |
| L2__CO____              | Carbon Monoxide (CO) total column                    | PRF-CO, PUM-CO, ATBD-CO, IODD-NL                     |
| L2__CH4___              | Methane (CH4) total column                           | PRF-CH4, PUM-CH4, ATBD-CH4, IODD-NL                  |
| L2__HCHO__              | Formaldehyde (HCHO) total column                     | PRF-HCHO, PUM-HCHO , ATBD-HCHO , IODD-UPAS           |
| L2__CLOUD_              | Cloud fraction, albedo, top pressure | PRF-CL, PUM-CL, ATBD-CL, IODD-UPAS                   |
| L2__AER_AI              | UV Aerosol Index                           | PRF-AI, PUM-AI, ATBD-AI, IODD-NL                     |
| L2__AER_LH              | Aerosol Layer Height (mid-level pressure) | PRF-LH, PUM-LH , ATBD-LH , IODD-NL                   |
| UV product1             | Surface Irradiance/erythemal dose                            | -                                                    |
| L2__NP_BDx, x=3, 6, 7 2 | Suomi-NPP VIIRS Clouds auxiliary data                         | PRF-NPP, PUM-NPP, ATBD-NPP                           |

- PUM (Product User Information): information on the technical characteristics of the S5P/TROPOMI Level 2 products — introduces the technical characteristics of the L2 data products
- ATBD (Algorithm Theoretical Basis Document): detailed information on the retrieval algorithms — the theoretical algorithm documentation
- IODD (Input Output Data definition): description of the input and output data of the S5P/TROPOMI Level 2 processing — introduces the input and output data of the L2 data products and the processing
- PRF (Product Readme File): description of changes between different product versions and overall quality information (available a few months after launch) — introduces the differences between different versions of the data and the overall quality information.

### 1.3 The three data streams of L2 data

The L2 data products are further divided into three data streams:

1. Near-real-time stream (near-real-time, NRTI): available 3 hours after satellite imaging; the data may be incomplete or have quality defects;
2. Offline stream (Offline, OFFL): generally available a few days after imaging;
3. Reprocessing stream (Reprocessing, RPRO): some data may have been processed multiple times, giving the latest version with the best quality.

In general, long-term time-series change studies must not mix data streams of different levels; using the latest RPRO data is recommended to guarantee data quality.

## 2 Data download

Sentinel-5P data is publicly downloadable: search for and download the imagery directly from the following website, with no need to register or to circumvent any firewall — just use the guest account provided by ESA. log in with the guest account provided by ESA (the credentials themselves are no longer reproduced here)

Data download website: https://s5phub.copernicus.eu/dhus/#/home

Open the S5P download address and log in with the guest account, operating as shown in the figure below:

1. Switch to the rectangle selection tool to locate
2. Draw the extent of the study area to determine the image download location
3. Select the search method — here it is Sensing Date, i.e. the imaging date, used to filter imagery by imaging date
4. Start time: imagery from this time point on will be added to the selection
5. End time: select imagery before this time point
6. Select the image product type; for a specific explanation of the image product types, see Table 1 and Table 2 above
7. Processing level, optional; specifying 6 and 7 also determines this
8. Data stream: for real-time dynamic monitoring, select the NRTI real-time dynamic data stream; for general research select OFFL; RPRO imagery is processed and reliable in quality but small in quantity
9. Start the query and search for imagery

![](http://pics.landcover100.com/pics//image/202201281823411.png)

Next you can view the search results, as shown in the figure below:

1. Data download link — you can copy the link directly and download in IDM (using the IDM downloader is recommended for Sentinel data downloads)
2. View the detailed information of the imagery — here you can view the specific coverage, imaging time and other details of the imagery
3. Image download button — click it to download directly

![](http://pics.landcover100.com/pics//image/202201281824335.png)

![](http://pics.landcover100.com/pics//image/202201281824803.png) The detailed information after clicking button 2 in the figure above

## 3 Data processing and visualisation

Two methods for processing and visualising S5P data are provided here: NASA's Panoply software package and the R language package S5Processor.

### 3.1 NASA Panoply

Panoply is a JAVA-based netCDF/HDF/GRIB data viewer developed by NASA. Download address: https://www.giss.nasa.gov/tools/panoply/

![](http://pics.landcover100.com/pics//image/202201281825019.png) It needs a JAVA environment to run; after installing the JAVA environment, extract the program package and double-click Panoply.exe to run it

After loading the imagery, select the data product in it to visualise:

![](http://pics.landcover100.com/pics//image/202201281825637.png)

![](http://pics.landcover100.com/pics//image/202201281825912.png) Visualising qa_value

Panoply is very convenient for viewing S5P data, but it cannot be used to convert formats and cannot output S5P data into GIS software.

### 3.2 S5PROCESSOR

To convert S5P NC data into TIFF data, I tried many methods and finally found an R package on GITHUB: S5Processor

R package address: https://github.com/MBalthasar/S5Processor

#### 3.2.1 Installing S5PROCESSOR

Many students have reported that they do not know how to install the S5Processor package.

First, this package needs Rtools; download an Rtools, choose a suitable version according to your running environment, and install it.

https://cran.r-project.org/bin/windows/Rtools/

![](http://pics.landcover100.com/pics//image/202201281826409.png) It says there is no devtools — no problem, just install this package directly

![](http://pics.landcover100.com/pics//image/202201281826168.png) Installing devtools

![](http://pics.landcover100.com/pics//image/202201281827868.png) Update the R packages? You can update them, or skip

![](http://pics.landcover100.com/pics//image/202201281827917.png) Installation complete

#### 3.2.2 S5PROCESSOR data conversion

I mainly want to convert the format of S5P data; after conversion to TIFF format it is convenient to analyse in GIS. A code example is as follows:

```
devtools::install_github("MBalthasar/S5Processor")
library(S5Processor)
library(ncdf4)
library(ggplot2)
library(dismo)
library(maptools)
library(raster)
library(geosphere)
library(rgdal)
library(rgeos)
library(sp)
BeijingNO2 <- S5P_process(input = "S5P_OFFL_L2__NO2____20200118T035729_20200118T053859_11730_01_010302_20200121T230957.nc",
                          product = 39)
writeRaster(BeijingNO2, "BeijingNO2", format = 'GTiff', overwrite = TRUE)
```

For an introduction to the NO2 data product and its units, see the product documentation (reference 7)

![](http://pics.landcover100.com/pics//image/202201281828705.png)

The converted data can then be opened in ArcGIS; the coordinate system is recognised correctly, and the unit of the NO2 vertical column density is:

## 4 References

1. http://www.tropomi.eu/data-products/nitrogen-dioxide
2. https://sentinel.esa.int/web/sentinel/technical-guides/sentinel-5p/products-algorithms
3. https://github.com/MBalthasar/S5Processor
4. Li Xuwen, Zhang Yue, Jiang Sheng, Wang Tiantian, Ji Xuanyu, Mao Jingjing, Ding Ming. "Preliminary application of the 'Sentinel-5P' satellite TROPOMI sensor in air pollution monitoring in Jiangsu Province" [J]. Environmental Monitoring and Forewarning, 2019, 11(02): 10-16.
5. https://s5phub.copernicus.eu/dhus/#/home
6. https://www.giss.nasa.gov/tools/panoply/
7. https://sentinel.esa.int/documents/247904/2474726/Sentinel-5P-Level-2-Product-User-Manual-Nitrogen-Dioxide

## Author

![](http://pics.landcover100.com/pics//image/202201281759734.png)

## Related datasets

- [Sentinel Satellite Series](/en/pages/235345/)
- [Carbon Satellites at a Glance](/en/pages/a1d7d2/)
- [The MODIS Sensor](/en/pages/fac59b/)
- [The AVHRR Sensor (NOAA)](/en/pages/a672ed/)
