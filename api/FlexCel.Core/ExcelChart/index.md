---
uid: ExcelChart
description: ExcelChart
---

# ExcelChart Class

Information for a chart inside a sheet or an object\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract class ExcelChart: <a href="../IEmbeddedObjects/index.md">IEmbeddedObjects</a></code></pre>

## Methods

|Name|Description|
|---|---|
|[AddAutoShape](AddAutoShape.md)|Adds an autoshape to an existing embedded chart\. Note that the coordinates for the shape are in chart coords, meaning that only row1, row2, col1 and col2 are used, and they represent the percentage in 1/4000 of the coordinate\.<br />So 0 means the top and left of the parent chart, and 4000 means the bottom and right of the parent chart\.<br />|
|[AddImage](AddImage.md)|**Overloaded<br />**  [AddImage\(TUIImage, TImageProperties\)](AddImage.md#excelchartaddimagetuiimage-timageproperties)<br />  [AddImage\(Byte\[\], TImageProperties\)](AddImage.md#excelchartaddimagebyte-timageproperties)<br />  [AddImage\(Stream, TImageProperties\)](AddImage.md#excelchartaddimagestream-timageproperties)<br />  [AddImage\(String, TImageProperties\)](AddImage.md#excelchartaddimagestring-timageproperties)<br />  [AddImage\(Byte\[\], TXlsImgType, TImageProperties\)](AddImage.md#excelchartaddimagebyte-txlsimgtype-timageproperties)<br />  [AddImage\(Stream, TXlsImgType, TImageProperties\)](AddImage.md#excelchartaddimagestream-txlsimgtype-timageproperties)<br />|
|[AddImageAlternate](AddImageAlternate.md)|Adds an image to the active sheet\.<br />Currently this method is only needed for SVG images, since SVG images are stored as both PNG and SVG inside the xlsx file\. This method allows you to supply both images\.<br />|
|[AddSeries](AddSeries.md)|Adds a series to the chart\.<br />|
|[AddSubchart](AddSubchart.md)|Adds a new subchart to the existing chart\. Note that if the current active subchart is empty, this method will not add a new subchart, but replace the empty one\. In that case, [SubchartCount](SubchartCount.md) won't change\.<br /><br />This method only works in xlsx files, not xls\.<br />|
|[ClearImage](ClearImage.md)|**Overloaded<br />**  [ClearImage\(Int32\)](ClearImage.md#excelchartclearimageint32)<br />  [ClearImage\(Int32, Boolean, String\)](ClearImage.md#excelchartclearimageint32-boolean-string)<br />|
|[DeleteImage](DeleteImage.md)|**Overloaded<br />**  [DeleteImage\(Int32\)](DeleteImage.md#excelchartdeleteimageint32)<br />  [DeleteImage\(Int32, Boolean, String\)](DeleteImage.md#excelchartdeleteimageint32-boolean-string)<br />|
|[DeleteObject](DeleteObject.md)|**Overloaded<br />**  [DeleteObject\(Int32\)](DeleteObject.md#excelchartdeleteobjectint32)<br />  [DeleteObject\(Int32, String\)](DeleteObject.md#excelchartdeleteobjectint32-string)<br />|
|[DeleteSeries](DeleteSeries.md)|Deletes the series at position index\.<br />|
|[GetBubbleSeries](GetBubbleSeries.md)|Returns the bubble definition for a series when in a bubble chart\.<br /><br />|
|[GetChartAxis](GetChartAxis.md)|Returns the axis information for this chart\. Note that this might be more than one, if the chart has a secondary axis\.<br />|
|[GetChartLegend](GetChartLegend.md)|Information about the Legend of the chart\.<br />|
|[GetDataLabels](GetDataLabels.md)|Returns all the labels for the chart\. Note that Axis have their labels defined inside their own definition\.<br />|
|[GetDataLabelsRange](GetDataLabelsRange.md)|Returns the range of cells for a "Label Contains: " "Value from Cells" option in the labels\.<br />Note that for this to work, you also need to use the string \[CELLRANGE\] in the label definition\.<br />|
|[GetImage](GetImage.md)|Returns an image and its type\.<br />Note that for SVG images, xlsx files store both a PNG and SVG image\. In those cases, for backward compatibility reasons, this method will return the PNG image\. To get the SVG, call [GetImageAlternate](GetImageAlternate.md)|
|[GetImageAlternate](GetImageAlternate.md)|Returns an image and its type\. Currently this method is the same as [GetImage](GetImage.md) for all images except SVG\.<br />For SVG images, xlsx files store both a PNG and SVG image\. In those cases, this method will return the SVG image\. To get the PNG, call [GetImage](GetImage.md)|
|[GetImageProperties](GetImageProperties.md)|**Overloaded<br />**  [GetImageProperties\(Int32\)](GetImageProperties.md#excelchartgetimagepropertiesint32)<br />  [GetImageProperties\(Int32, Boolean, String\)](GetImageProperties.md#excelchartgetimagepropertiesint32-boolean-string)<br />|
|[GetObjectProperties](GetObjectProperties.md)|An object embedded inside a chart\.<br />|
|[GetSeries](GetSeries.md)|Returns a series definition\.<br />|
|[GetSeriesInSubchart](GetSeriesInSubchart.md)|Returns a series definition for a given subchart\. Note: This method only works in xlsx files\.<br />|
|[GetShapeLinkedCell](GetShapeLinkedCell.md)|Returns the cell that is linked to the shape or image\. If the object isn't linked, this method will return null\.<br />Note that when you change the value in the cell linked to this object,  the value of the object will change\.<br />Also note that this method applies to shapes like a rectangle or circle, or an image\. Objects like a combobox  won't be reported by this method\.<br />|
|[GetTitle](GetTitle.md)|Returns the title of the chart\.<br />|
|[GetTrendline](GetTrendline.md)|Gets a trendline for a chart\. This method is only implemented for xlsx charts\.<br />|
|[HasImageAlternate](HasImageAlternate.md)|Returns true if the image has an alternate representation\. This currently happens only with SVG images, which have a PNG base and an SVG alternate\. If the image has an alternate, you can get the data with [GetImageAlternate](GetImageAlternate.md)|
|[ImageIndexTo&#8203;Object&#8203;Path](ImageIndexToObjectPath.md)|Returns the absolute object path for an image, given an image index\. Note that this method can be slow if there are many objects in the file\.<br />Whenever possible, prefer the methods that take directly an imageIndex instead of converting the imageIndex to an objectPath\.<br />|
|[RemoveChartLegend](RemoveChartLegend.md)|Removes the Legend from the chart\.<br />|
|[SeriesInSubchart](SeriesInSubchart.md)|Returns the number of series on each subchart\. Note that this property only works in xlsx files: In xls files it will always return 0\.<br />|
|[SetBubbleSeries](SetBubbleSeries.md)|Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.<br />|
|[SetChartAxis](SetChartAxis.md)|Sets the options for either the primary or secondary pair of axis\.<br />|
|[SetChartLegend](SetChartLegend.md)|Sets the legend properties\.<br />|
|[SetChartOptions](SetChartOptions.md)|Sets the chart options of a specific subchart inside the chart\. Note that while a chart can have multiple subcharts inside \(for example one pie subchart and one line subchart\), normally there is only one subchart and so the SubchartPos parameter is normally 1\.<br />|
|[SetDataLabels](SetDataLabels.md)|Changes the labels for the chart\. You should always get the values with [GetDataLabels](GetDataLabels.md), modify them, and change them back with this method\.<br />|
|[SetDataLabelsRange](SetDataLabelsRange.md)|Sets the range of cells for a "Label Contains: " "Value from Cells" option in the labels\.<br />Note that for this to work, you also need to use the string \[CELLRANGE\] in the label definition\.<br />|
|[SetObjectText](SetObjectText.md)|**Overloaded<br />**  [SetObjectText\(Int32, String, String\)](SetObjectText.md#excelchartsetobjecttextint32-string-string)<br />  [SetObjectText\(Int32, String, TRichString\)](SetObjectText.md#excelchartsetobjecttextint32-string-trichstring)<br />  [SetObjectText\(Int32, String, TDrawingRichString\)](SetObjectText.md#excelchartsetobjecttextint32-string-tdrawingrichstring)<br />|
|[SetSeries](SetSeries.md)|Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.<br />|
|[SetSeriesInSubchart](SetSeriesInSubchart.md)|Sets a Series value\. Note that for xlsx charts, this will change the \*\*data range\*\* and the \*\*options\*\* of the series\. If you only want to change the data range, pass null options to the method\.<br />|
|[SetShapeLinkedCell](SetShapeLinkedCell.md)|Links the shape or image to a cell, if the shape can be linked\. To unlink the cell, make linkedCell null\.<br />Note that this method applies to shapes like a rectangle or a circle, or an image, not to the link of a forms object like a combobox or a radiobutton\.<br />|
|[SetTitle](SetTitle.md)|Sets the title of the chart\. This method is only implemented for xlsx charts\.<br />|
|[SetTrendline](SetTrendline.md)|Gets a trendline for a chart\. This method is only implemented for xlsx charts\.<br />|


## Properties

|Name|Description|
|---|---|
|[Background](Background.md)|Returns the chart background if there is one defined, or null if there is none\.<br />|
|[BackWall](BackWall.md)|The wall at the back of a 3D\-chart|
|[Chart3DOptions](Chart3DOptions.md)|Returns the 3D options for the chart, or null if the chart isn't 3D\.<br />|
|[ChartOptions](ChartOptions.md)|Returns the type of chart and the options specific for that kind of chart\.<br />There might be more than one ChartOptions returned, since you can mix more than one type of  chart on a simple chart\. \(One for each series\)\. You need to look at the series ChartOptionsIndex to  know to which one it refers\.<br />|
|[DefaultAxisFont](DefaultAxisFont.md)|Returns the default font for Axis in the chart that do not have a font defined\.<br />|
|[DefaultAxisTitleFont](DefaultAxisTitleFont.md)|Returns the default font for Axis title in the chart that do not have a font defined\.<br />|
|[DefaultFont](DefaultFont.md)|Returns the default font for all text in the chart that do not have a font defined\.<br />|
|[DefaultLabelFont](DefaultLabelFont.md)|Returns the default font for all labels in the chart that do not have a font defined\.<br />|
|[DefaultTitleFont](DefaultTitleFont.md)|Returns the default font for Title in the chart that do not have a font defined\.<br />|
|[Floor](Floor.md)|The floor in a 3D\-chart\.<br />|
|[ImageCount](ImageCount.md)|The number of images in the chart\.<br />|
|[IsXlsxChart](IsXlsxChart.md)|Returns true if the chart is defined inside an xlsx file instead of xls\. While both charts in xls and xlsx files are mostly compatible, some behaviors can change depending on what type of chart this is\. For example, if the first series in an xls chart is pie, it won't draw gridlines even if the second isn't\. In xlsx charts, if another series is not pie, Excel will draw the gridlines\.<br />|
|[ObjectCount](ObjectCount.md)|The number of objects that are embedded inside this chart\.<br />|
|[PlotArea](PlotArea.md)|Returns or sets the plot area definition for the chart\. Note: Setting the plot area only works in xlsx files\.<br />|
|[PlotEmptyCells](PlotEmptyCells.md)|Defines how null cells will be plotted on the chart\.<br />|
|[SeriesCount](SeriesCount.md)|Returns the count of series on this chart\.<br />|
|[ShowDataInHidden&#8203;Rows&#8203;AndCols](ShowDataInHiddenRowsAndCols.md)|Defines if hidden rows and columns will be used when plotting values\.<br />|
|[SideWall](SideWall.md)|The wall next to the y\-axis in a 3D\-chart\.<br />|
|[Style](Style.md)|This is a number between 1 and 48 which defines many standard properties for the chart, like the default line width for the series or the legend\.<br />The default style is 2\.<br />|
|[SubchartCount](SubchartCount.md)|A chart can have multiple subcharts inside: For example one bar chart and one pie chart\.<br />This method returns how many subcharts you have inside the main chart\. Note that this property only works in xlsx files: In xls files it will always return 1\.<br />|


