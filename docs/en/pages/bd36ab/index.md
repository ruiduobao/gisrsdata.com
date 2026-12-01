---
title: "Installing and Configuring GDAL in a Cloud (Linux) Environment"
date: 2021-11-21 17:34:58
---

# Installing and Configuring GDAL in a Cloud (Linux) Environment

## What this software is

This page is a tutorial on configuring and installing the GDAL library. GDAL is one of the most widely used and most fundamental open-source libraries in the remote sensing and GIS industry: it reads, writes, converts and processes raster data (such as tif and img) and vector data (such as shapefile and geojson), and many programs such as QGIS and GeoServer are built on top of it.

The page is written for developers doing remote sensing and GIS work in companies, and focuses on building GDAL from source, together with its dependencies Proj, GEOS, HDF5, NetCDF and OpenJPEG, on the Linux systems commonly used in cloud environments (RedHat, CentOS, Arm64, etc.). It also briefly covers installation on Windows (three methods: Anaconda, the installer package, and pip) and on Mac. The second half collects eight kinds of installation errors the author actually ran into, with their solutions, and demonstrates basic commands such as gdalinfo for querying the version and image information, and gdalwarp for reprojection and clipping.

## What you can use it for

- Build and install GDAL and all its dependencies from source in a Linux cloud environment
- Install GDAL quickly on Windows or Mac using ready-made methods
- Troubleshoot common errors when compiling, linking and importing GDAL
- Query images, reproject and clip with gdalinfo and gdalwarp

## Writing notes

​		As the most commonly used and most basic open-source library in the remote sensing and GIS industry, the powerful functions of the GDAL library naturally need no further emphasis. At present, many open-source programs or third-party open-source libraries on the market are associated with the GDAL library at their bottom layer, such as GeoServer and QGIS, and this library is also an indispensable and important piece of software in our daily work. Making reasonable use of the GDAL library can not only accelerate our various daily data processing speeds and optimise our work efficiency, but also deepen our full understanding of the principles of various operations in the GIS industry.

​		This article is mainly aimed at developers engaged in the remote sensing and GIS industry in companies. The main reason is that at present most companies adopt cloud environments for development, and most of the work content needs to be completed in the cloud, so we need to configure the GDAL environment in the cloud. At the same time, at present most cloud operating systems are Linux environments such as RedHat, CentOS or Arm64 systems, so independently mastering the configuration of GDAL in a Linux environment is an essential skill.

## 1. Introduction to the GDAL library

![](http://pics.landcover100.com/pics///62640df223122.png)

The official introduction address of the GDAL library: https://gdal.org/index.html

Quoting a paragraph of the official description

> GDAL is a translator library for raster and vector geospatial data formats that is released under an X/MIT style Open Source [License](https://gdal.org/license.html#license) by the [Open Source Geospatial Foundation](http://www.osgeo.org/). As a library, it presents a single raster abstract data model and single vector abstract data model to the calling application for all supported formats. It also comes with a variety of useful command line utilities for data translation and processing. The [NEWS](https://github.com/OSGeo/gdal/blob/v3.4.0/gdal/NEWS.md) page describes the November 2021 GDAL/OGR 3.4.0 release.

What needs to be understood is that GDAL is an open-source library used for geographic information data processing. It can process raster image data (such as tif, img, etc.), and can also process spatial vector data (such as shapefile, geojson, etc.). Combined with other software libraries, it can achieve the processing of data in almost all formats in the remote sensing and GIS industry at present.

Raster data formats supported by GDAL: https://gdal.org/drivers/raster/index.html#raster-drivers

![](http://pics.landcover100.com/pics///62640e03ac633.png)

Supported vector data formats: https://gdal.org/drivers/vector/index.html#vector-drivers

![](http://pics.landcover100.com/pics///62640e169b9f6.png)

## 2. Installing the GDAL library

### Windows version

The Windows version of GDAL is still relatively easy to install, mainly in several ways

#### The first method: install using Anaconda

The officially recommended way is to use conda to install the GDAL environment; it will help you find all the dependencies completely. The related commands are as shown in the figure:

![](http://pics.landcover100.com/pics///62640e2c9b98b.png)

As a developer, to be honest, I personally don't like an environment like Anaconda; I still prefer to configure the related content independently according to my own wishes. The two methods introduced later are the configuration methods of a pure technical developer

#### The second method: download the installation package directly

From the website (https://download.gisinternals.com/release.php) you can download the GDAL core package and the Python bindings, and install them manually yourself.

![](http://pics.landcover100.com/pics///62640e40cda13.png)

![](http://pics.landcover100.com/pics///62640e5251a0f.png)



#### The third method: install using pip

From this website (https://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal) directly download the corresponding whl package, and then install it using pip.

![](http://pics.landcover100.com/pics///62640e625948f.png)

After downloading the specified wheel file, run

```shell
pip3 install GDAL-xxxx.whl
```

If it prompts that other packages are missing, just install the corresponding content directly.

### Mac version

Installing GDAL on a Mac system is still relatively easy. Foreign developers have already packaged it, and it can be downloaded from this website (https://www.kyngchaos.com/software/frameworks/). On this website you can not only download the GDAL installation package, but also download related plug-ins and the Mac version of QGIS. Because this is a foreign website, sometimes you need to bypass the firewall to access it.

![](http://pics.landcover100.com/pics///62640e8a6b655.png)

### Linux version

Configuring the Linux environment is the focus of this explanation.

The first step is to configure an overall environment

```shell
vim ~/.bashrc

录⼊：
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib 
export PATH=$PATH:/usr/local/bin 
export CPATH=:$CPATH:/usr/local/include
```

The second step is to install the related dependencies

```shell
sudo yum install -y gcc make gcc-c++ sqlite-devel libxml2-devel python3-devel numpy swig expat-devel libcurl-devel postgresql postgresql-devel bzip2 autoconf automake libtool zlib-devel libjpeg-devel bison flex
```

#### Installing Proj6

(1) Download and extract

```shell
wget -c http://download.osgeo.org/proj/proj-6.2.0.tar.gz
tar xvf proj-6.2.0.tar.gz
```

(2) Generate the configuration

```shell
cd proj-6.2.0
./configure --prefix=/usr/local
```

(3) Compile

```shell
make
```

(4) Install

```shell
sudo make install
```

#### Installing geos

(1) Download and extract

```shell
wget -c http://download.osgeo.org/geos/geos-3.6.2.tar.bz2
tar xvf geos-3.6.2.tar.bz2
```

(2) Generate the configuration

```shell
cd geos-3.6.2/ 

./configure --prefix=/usr/local --enable-python
```

(3) Compile

```shell
make
```

(4) Install

```shell
sudo make install
```

#### Installing HDF5

(1) Download and extract

```shell
wget -c https://support.hdfgroup.org/ftp/HDF5/current18/src/hdf5-1.8.21.tar
tar xvf hdf5-1.8.21.tar
```

(2) Generate the configuration

```shell
cd hdf5-1.8.21/

./configure \
  --prefix=/usr/local \
  --enable-shared \
  --enable-build-all \
  --with-zlib \
  --with-pthread \
  --enable-cxx
```

(3) Compile

```shell
make
```

(4) Install

```shell
sudo make install
```

#### Installing NetCDF4

Download address: https://www.unidata.ucar.edu/downloads/netcdf/

Because this library is updated very quickly, this related library may not necessarily be available; you can decide according to your own actual situation.

(1) Download and extract

```shell
wget -c https://downloads.unidata.ucar.edu/netcdf-c/4.8.1/src/netcdf-c-4.8.1.tar.gz
tar xvf netcdf-c-4.8.1.tar.gz
```

(2) Generate the configuration

```shell
cd netcdf-c-4.8.1/

./configure --prefix=/usr/local
```

(3) Compile

```shell
make
```

(4) Install

```shell
sudo make install
```

#### Installing openjpeg

(1) Download and extract

```shell
wget -c https://github.com/uclouvain/openjpeg/archive/v2.3.1/openjpeg-2.3.1.tar.gz
tar xvf openjpeg-2.3.1.tar.gz
```

(2) Configure and compile

```shell
mkdir -v build && cd build &&
cmake -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=/usr/local \
-DBUILD_STATIC_LIBS=OFF .. && make
```

(3) Install

```shell
sudo make install
```

#### Installing GDAL

Source code download address: http://trac.osgeo.org/gdal/wiki/DownloadSource

(1) Download and extract

```shell
wget -c http://download.osgeo.org/gdal/3.0.1/gdal-3.0.1.tar.gz
tar xvf gdal-3.0.1.tar.gz
```

(2) Generate the configuration

```shell
cd gdal-3.0.1

./configure \
--prefix=/usr/local \
--with-libtiff=internal \
--with-geotiff=internal \
--with-jpeg=internal \
--with-jpeg12 \
--without-libtool \
--without-python \
--with-libkml \
--with-static-proj4 \
--with-geos \
--without-hdf4 \
--with-hdf5 \
--with-netcdf \
--with-openjpeg
```

(3) Update GDALmake.opt

```shell
LIBS    =      $(SDE_LIB) -L/usr/local/lib -lgeos_c -lgeos  -lsqlite3 -lexpat -L/usr/local/lib -lnetcdf -lhdf5 -lproj -lopenjp2 -lz -lpthread -lm -lrt -ldl  $(KAK_LIBS) $(DWG_LIBS) $(CURL_LIB) \
                $(MRSID_LIBS) $(MRSID_LIDAR_LIBS) $(ECW_LIBS) $(INGRES_LIB) \
                $(PCIDSK_LIB) $(RASDAMAN_LIB) $(SOSI_LIB) \
                $(OPENCL_LIB) $(JVM_LIB) $(LIBICONV) $(FGDB_LIB) $(LIBXML2_LIB) $(MONGODB_LIB) \
                $(MONGOCXXV3_LIBS) $(JNI_LIB) $(HDFS_LIB)
```

(4) Compile

```shell
make
```

(5) Install

```shell
sudo make install
```

#### Compiling the Python version

(1) Use the source code to compile and install

```shell
cd /gdal-3.0.1/swig/python/ 
python3 setup.py build 
sudo python3 setup.py install
```

(2) Modify the configuration

```shell
export PYTHONPATH=$PYTHONPATH:/修改为安装完成后提示的路径/site-packages/GDAL-3.0.1-py3.7-linux-aarch64.egg/osgeo
```

## 3. Solving GDAL installation exceptions

These exceptions are the various problems I encountered in actual installation, and are very valuable experience.

**(1) Solving configure: error: xxx A compiler with support for c++11 language features is required**.

Solution:

```shell
yum install -y gcc gcc-c++
```

**(2) Solving the problem configure: error: no acceptable C compiler found in $PATH**

Solution:

```shell
yum install -y gcc
```

**(3) openjpeg.h: No such file or directory**

Solution:

Reinstall `openjpeg`, specify its installation logic as `/usr/local`, modify `~/.bashrc`, and add

```shell
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib 
export PATH=$PATH:/usr/local/bin 
export CPATH=:$CPATH:/usr/local/include:/usr/local/include/openjpeg-2.3
```

**(4) command 'gcc' failed with exit status 1**

Solution: install `python3-devel`

```shell
sudo yum install python3-devel
```

**(5) Configuring the Tsinghua source**

```shell
pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

**(6) error while loading shared libraries: libXXX.so.X: cannot open shared object file: No such file**

Solution:

```json
1.将⽤户⽤到的库统⼀放到⼀个⽬录，如 /usr/loca/lib 
cp libXXX.so.X /usr/loca/lib/ 
由于我们设置都在 /usr/local 所以这⼀步可以省略

2.向库配置⽂件中，写⼊库⽂件所在⽬录 
#打开文件
sudo vim /etc/ld.so.conf.d/usr-libs.conf
#写入下面内容
/usr/local/lib
#退出保存

3.更新 /etc/ld.so.cache ⽂件 
sudo ldconfig
```

**(7) ImportError: No module named '_gdal_array'**

Solution:

This is usually because the installation order of numpy and gdal is reversed; you should install numpy etc. first, and then install gdal.

**(8) sudo sh: xx: command not found**

Solution:

```shell
# 切换到root用户
sudo su -

# 修改这个文件的权限，非常重要
chmod 777 /etc/sudoers                             

# 编辑这个文件
vim /etc/sudoers    

# 增加指定路径
Defaults  secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin

# 退出保存
                             
# 修改这个文件的权限，非常重要
chmod 440 /etc/sudoers
```

## 4. Basic use of GDAL commands

#### Querying GDAL version information

```shell
gdalinfo --version
```

Query result:

![](http://pics.landcover100.com/pics///62640ea3b68dc.png)

#### Querying basic image information

```shell
gdalinfo 原始影像
```

Example

```shell
gdalinfo /Users/lsw/Downloads/Data/wc2.1_10m_elev.tif
```

Query result:

![](http://pics.landcover100.com/pics///62640eb38f93f.png)

#### Image reprojection

```shell
gdalwarp 参数列表 -t_srs 投影信息 原始影像 结果影像
```

Example:

```shell
gdalwarp -co COMPRESS=LZW -t_srs EPSG:3857 /Users/lsw/Downloads/Data/wc2.1_10m_elev.tif /Users/lsw/Downloads/3857_dem.tif
```

![](http://pics.landcover100.com/pics///62640ec20eede.png)

#### Image clipping

```shell
gdalwarp 参数列表 原始影像 结果影像 -cutline 矢量文件 -crop_to_cutline
```

Example:

```shell
gdalwarp -co COMPRESS=LZW /Users/lsw/Downloads/Data/wc2.1_10m_elev.tif /Users/lsw/Downloads/bj_dem.tif -cutline /Users/lsw/Desktop/DLG/2004/china_shp_split/11/110000.shp -crop_to_cutline
```

Result:

![](http://pics.landcover100.com/pics///62640ed0f348a.png)

## Afterword on the writing

​		My positioning of this article is to teach everyone how to install, configure and use GDAL in a cloud environment, because at present it is a future development trend for companies to do native cloud development, and configuring cloud-native environments is an ability that every one of our developers must have. As the saying goes: "an engineer who doesn't understand how to configure a Linux environment is not a good developer". Through these simple and trivial configurations, we can also increase our deeper understanding of the installation and configuration of various libraries in the Linux environment, learn how to operate the Linux environment, and lay a solid foundation for future promotion and salary increases.

​		As for the various uses of the GDAL library, such as how to read raster data, how to read vector data, how to do various statistical analyses and data processing, whether I will write more example tutorials later to teach everyone how to carry out the related operations depends on the situation.

## About the author

![](http://pics.landcover100.com/pics///62640d12127fb.png)

Wuxingde Feng (Invisible Wind): he majored in mathematics at university, but after graduation he entered the software R&D industry instead, and later moved into agricultural remote sensing and GIS. He has been engaged in software design and development for many years, from KJava to Java development, from Flash AS3 to JavaScript development, from C++ to Objective-C development, from Shell to Python development, suffering the "beatings" of various language programs as the industry changed and developed. At present he focuses on the R&D of the domestic PIE software, GEE development and teaching, and the study and development of Python machine learning.

<!-- Original-page link strings (on the Chinese page these URLs run directly into the following text, with no space): https://download.gisinternals.com/release.php）可以下载GDAL核心包以及python绑定，自己手动安装。 https://www.lfd.uci.edu/~gohlke/pythonlibs/#gdal）直接下载对应的whl包，然后使用 https://www.kyngchaos.com/software/frameworks/），这个网站中不仅仅可以下载GDAL安装包，还可以下载相关的插件以及Mac版本的QGIS。由于这个是国外的网站，所以有时候需要科学上网。 -->

## Related software

- [gma: A Python Package for Geographic and Meteorological Data Analysis](/en/pages/dd2095/)
- [ArcGIS Engine: Loading Elements, Drawing Thematic Maps and Printing](/en/pages/829d35/)
- [Microsoft Planetary Computer](/en/pages/8e8533/)
- [easygeodata: Free Land Cover and DEM Downloads for China](/en/pages/a9a9dc/)
