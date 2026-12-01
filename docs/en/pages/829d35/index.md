---
title: "ArcGIS Engine: Loading Elements, Drawing Thematic Maps and Printing"
date: 2021-12-18 22:13:13
---

# ArcGIS Engine: Loading Elements, Drawing Thematic Maps and Printing

## What this software is

This page is a development tutorial for ArcGIS Engine, the component library for building applications on top of ArcGIS. It shows how to use its class-library interfaces to do three things: load point and polygon elements in the data view, load frame elements such as a legend and a scale bar in the layout view, and print the page layout.

The text first explains, one by one, the interfaces IElement, ISimpleMarkerSymbol, IEnvelope, IPrinter, IPageLayout, IActiveView, IGraphicsContainer and ILegend, then gives the operating steps (design the interface, work out the logic), and finally provides the complete C# code.

## What you can use it for

- Switch the display between the data view and the layout view
- Click to load point elements and polygon elements in the data view
- Load a legend and a scale bar in the layout view
- Print the page layout through the default printer

## I. Description of the class library interfaces

1. The IElement interface: allows developers to access the geometric properties of an object, and to use methods for querying and drawing objects. IMarkerElement is the interface for point elements.

2. The ISimpleMarkerSymbol interface: a simple point symbol.

3. The IEnvelope interface: the bounding rectangle of a feature, used to indicate the general position and shape of the feature graphic.

4. The IPrinter interface: used to manage print paper settings.

5. The IPageLayout interface: defines the methods and properties used to modify the page layout.

6. The IActiveView interface: defines the data display functions of the Map object. Through this interface you can draw graphics on the Map, change the extent of the view, obtain a pointer to the ScreenDisplay object, and refresh the view.

7. The IGraphicsContainer interface: manages the elements stored on Map and PageLayout objects. Using the IGraphicsContainer interface you can add, delete and update the elements located on a Map or PageLayout.

8. ILegend: the legend interface.

## II. Operating steps

1. Design the interface

2. Work out the logic and design the functions

(1) Switch between the "data view" and the "layout view" through "map display"
![切换](https://img-blog.csdnimg.cn/20190827110715469.png)
(2) Load point and polygon elements in the data view

(On the main interface, click the "load point elements" button and click on the map to add points; when you click "load point elements" again, drawing stops. Loading polygon elements works the same way.)
![在这里插入图片描述](https://img-blog.csdnimg.cn/20190827110746115.png)
(3) Load frame elements and the print function in the layout view

3. Code implementation

4. Testing

## III. Related code

### (I) The click event of "Show Map"

**1. Function: show the data view, and switch with the layout view (the click event of "Show Page Layout" is similar)**

**2. Code**

```
      private void miMap_Click(object sender, EventArgs e)
        {
            if (miMap.Checked == false)
            {
                axTOCControl1.SetBuddyControl(axMapControl1.Object);
                axTOCControl1.SetBuddyControl(axMapControl1.Object);
                axMapControl1.Show();
                axPageLayoutControl1.Hide();
                miMap.Checked = true;
                miPageLayout.Checked = false;
                miPrint.Enabled = false;
                AddFrameElement.Enabled = false;
                miAddMarker.Enabled = true;
                miAddFill.Enabled = true;
            }
            else
            {
                axTOCControl1.SetBuddyControl(axPageLayoutControl1.Object);
                axTOCControl1.SetBuddyControl(axPageLayoutControl1.Object);
                axMapControl1.Hide();
                axPageLayoutControl1.Show();
                miMap.Checked = false;
                miPageLayout.Checked = true;
                miPrint.Enabled = true;
                AddFrameElement.Enabled = true;
                miAddMarker.Enabled = false;
                miAddFill.Enabled = false;
            }
        }
```

### (II) Creating a point element

**1. Function: load point elements in the data view**

**2. The code is as follows:**
```
public void AddMarkerElement(double x, double y)
        {
            IMarkerElement pMarkerElement = (IMarkerElement)new MarkerElement();//创建一个新的元素

            ISimpleMarkerSymbol pMarkerSym = new SimpleMarkerSymbol(); //创建新符号
            pMarkerSym.Style = esriSimpleMarkerStyle.esriSMSCircle;//指定符号的样式（风格)
            pMarkerSym.Color = getRGB(255, 0, 0); //用函数设置符号的颜色为红色
            //并把颜色赋给符号
            pMarkerElement.Symbol = pMarkerSym;
            IElement pElement;
            pElement = pMarkerElement as IElement;
            IPoint pPoint;
            pPoint = new Point();
            pPoint.PutCoords(x, y);
            //Ipoint的PutCoords方法：指定坐标点建立Point
            pElement.Geometry = pPoint;
            IMap pMap = axMapControl1.Map;
            IActiveView pActiveView = pMap as IActiveView;
            IGraphicsContainer pGraphicsContainer = pMap as IGraphicsContainer;
            pGraphicsContainer.AddElement(pElement, 0);
            pActiveView.Refresh();
            return;
        }
```
### (III) Creating a polygon element

**1. Function: load polygon elements in the data view**

**2. The code is as follows:**
```
public void AddFillElement()
        {
            ISimpleLineSymbol pSimpleLineSymbol = new SimpleLineSymbol();
            pSimpleLineSymbol.Color = getRGB(255, 0, 0);
            pSimpleLineSymbol.Width = 2;
            //设置填充符号属性
            ISimpleFillSymbol pSimpleFillSymbol = new SimpleFillSymbol();
            pSimpleFillSymbol.Color = getRGB(255, 100, 80);
            pSimpleFillSymbol.Outline = pSimpleLineSymbol;
            pSimpleFillSymbol.Style = esriSimpleFillStyle.esriSFSSolid;
            //设置填充元素符号属性
            IFillShapeElement pFillShapeElement = (IFillShapeElement)new PolygonElement();
            pFillShapeElement = new PolygonElementClass();
            pFillShapeElement.Symbol = pSimpleFillSymbol;
            IElement pElement;
            pElement = pFillShapeElement as IElement;
            IPolygon pPolygon;
            pPolygon = axMapControl1.TrackPolygon() as IPolygon;
            // Object.TrackPolygon( ) 在某个对象上画个多边形；
            // Object.TrackRectangle ( ) 在某个对象上画个矩形；
            pElement.Geometry = pPolygon;
            IMap pMap = axMapControl1.Map;
            IActiveView pActiveView = pMap as IActiveView;
            IGraphicsContainer pGraphicsContainer = pMap as IGraphicsContainer;
            pGraphicsContainer.AddElement(pElement, 0);
            pActiveView.PartialRefresh(esriViewDrawPhase.esriViewGraphics, null, null);
        }
```
### (IV) Loading a legend

**1. Function: load a legend in the layout view**

**2. The code is as follows:**
```
//获取axPageLayoutControl1的图形容器
            IGraphicsContainer graphicsContainer =axPageLayoutControl1.GraphicsContainer;
            //获取axPageLayoutControl1空间里面显示的地图图层
            IMapFrame mapFrame =(IMapFrame)graphicsContainer.FindFrame(axPageLayoutControl1.ActiveView.FocusMap);
            if (mapFrame == null) return;//创建图例
            UID uID = new UID();
uID.Value = "esriCarto.Legend";
            
            IMapSurroundFrame mapSurroundFrame = mapFrame.CreateSurroundFrame(uID, null);
            if (mapSurroundFrame == null) return;
            if (mapSurroundFrame.MapSurround == null) return;
            mapSurroundFrame.MapSurround.Name = "图例";
            IEnvelope envelope = new EnvelopeClass();
            envelope.PutCoords(17, 2, 19, 7); 
            IElement element = (IElement)mapSurroundFrame;
            element.Geometry = envelope;
            //将图例转化为几何要素添加到axPageLayoutControl1,并刷新页面显示
            axPageLayoutControl1.AddElement(element, Type.Missing, Type.Missing,"Legend", 0);
            axPageLayoutControl1.ActiveView.PartialRefresh(esriViewDrawPhase.esriViewGraphics, null,null);

```

### (V) Loading a scale bar

**1. Function: load a scale bar in the layout view**

**2. The code is as follows:**
```
private void btnScalebar_Click(object sender, EventArgs e)
        {
             IActiveView pActiveView = axPageLayoutControl1.PageLayout as IActiveView;
            IMap pMap = pActiveView.FocusMap as IMap;
            IGraphicsContainer pGraphicsContainer = pActiveView as IGraphicsContainer;
            IMapFrame pMapFrame = pGraphicsContainer.FindFrame(pMap) as IMapFrame;
            pActiveView = axPageLayoutControl1.PageLayout as IActiveView;
            pMap = pActiveView.FocusMap as IMap;
            pGraphicsContainer = pActiveView as IGraphicsContainer;
            pMapFrame = pGraphicsContainer.FindFrame(pMap) as IMapFrame;//设置比例尺样式
            IMapSurround pMapSurround;
            IScaleBar pScaleBar;
            pScaleBar = new ScaleLineClass();
            pScaleBar.Units = pMap.MapUnits;
            pScaleBar.Divisions = 2;
            pScaleBar.Subdivisions = 4;
            pScaleBar.DivisionsBeforeZero = 0;
            pScaleBar.LabelPosition = esriVertPosEnum.esriBelow;
            pScaleBar.LabelGap = 3.6;
            pScaleBar.LabelFrequency = esriScaleBarFrequency.esriScaleBarDivisionsAndFirstMidpoint;

            pMapSurround = pScaleBar;
            pMapSurround.Name = "ScaleBar";
            //定义UID
            UID uid = new UID();
            uid.Value = "esriCarto.ScaleLine";
            //定义MapSurroundFrame对象      
            IMapSurroundFrame pMapSurroundFrame = pMapFrame.CreateSurroundFrame(uid, null);
            pMapSurroundFrame.MapSurround = pMapSurround;
            //定义Envelope设置Element摆放的位置
            IEnvelope pEnvelope = new EnvelopeClass();
            pEnvelope.PutCoords(2, 1.5, 10, 2.5);
            IElement pElement = pMapSurroundFrame as IElement;
            pElement.Geometry = pEnvelope;
            pGraphicsContainer.AddElement(pElement, 0);

        }

```

### (VI) Printing

**1. Function: the click event of "Print"**

**2. The code is as follows:**
```
private void miPrint_Click(object sender, EventArgs e)
        {
            IPrinter printer = axPageLayoutControl1.Printer;   
            if (printer == null)
            {
                MessageBox.Show("获取默认打印机失败！");
               
            }
            String sMsg = "是否使用默认打印机:" + printer.Name + "?";
            if (MessageBox.Show(sMsg, "", MessageBoxButtons.OKCancel) == DialogResult.Cancel)
            {
                return;
            }
            IPaper paper = printer.Paper;
            paper.Orientation = 1;

            IPage page = axPageLayoutControl1.Page;
            page.PageToPrinterMapping = esriPageToPrinterMapping.esriPageMappingScale;
            axPageLayoutControl1.PrintPageLayout(1,1,0);
        }

```

![在这里插入图片描述](https://img-blog.csdnimg.cn/69dc516b067446d390da9f259264c6e2.png?x-oss-process=image/watermark,type_d3F5LXplbmhlaQ,shadow_50,text_Q1NETiBA5LqR5rKr5p2J,size_20,color_FFFFFF,t_70,g_se,x_16#pic_center)

## Related software

- [Installing and Configuring GDAL in a Cloud (Linux) Environment](/en/pages/bd36ab/)
- [gma: A Python Package for Geographic and Meteorological Data Analysis](/en/pages/dd2095/)
- [Standard Map Sheet Subdivision and Numbering for Basic-Scale Topographic Maps](/en/pages/5c8cdd/)
- [Making a 2020 Annual 1 km Precipitation Map of the United States](/en/pages/71520b/)
