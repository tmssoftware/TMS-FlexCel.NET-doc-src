---
uid: XlsBaseChart
description: XlsBaseChart
---

# XlsBaseChart Class

Implements common functionality in an ExcelChart interface for xls or xlsx charts\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public abstract class XlsBaseChart: <a href="../../FlexCel.Core/ExcelChart/index.md">ExcelChart</a></code></pre>

## Fields

|Name|Description|
|---|---|
|[CurrentSheet](CurrentSheet.md)|Identifier of the current sheet\.<br />|
|[FDefaultAxisFont](FDefaultAxisFont.md)|Default font for Axis\.<br />|
|[FDefaultAxis&#8203;Title&#8203;Font](FDefaultAxisTitleFont.md)|Default font for the chart axis title\.<br />|
|[FDefaultFont](FDefaultFont.md)|Default font\.<br />|
|[FDefaultLabelFont](FDefaultLabelFont.md)|Default font for labels\.<br />|
|[FDefaultTitleFont](FDefaultTitleFont.md)|Default font for the chart title\.<br />|
|[FHorizontalFont&#8203;Scaling](FHorizontalFontScaling.md)|Horizontal font scaling\.<br />|
|[FVerticalFontScaling](FVerticalFontScaling.md)|Vertical font scaling\.<br />|
|[Workbook](Workbook.md)|Workbook holding the chart\.<br />|


## Methods

|Name|Description|
|---|---|
|[AddAutoShape](AddAutoShape.md)|Adds an autoshape to an existing embedded chart\. Note that the coordinates for the shape are in chart coords, meaning that only row1, row2, col1 and col2 are used, and they represent the percentage in 1/4000 of the coordinate\.<br />So 0 means the top and left of the parent chart, and 4000 means the bottom and right of the parent chart\.<br />|
|[AddImage](AddImage.md)|Adds an image to the active sheet\.<br />Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [ExcelChart.&#8203;Add&#8203;Image&#8203;Alternate](../../FlexCel.Core/ExcelChart/AddImageAlternate.md)|
|[AddImageAlternate](AddImageAlternate.md)|Adds an image to the active sheet\.<br />Currently this method is only needed for SVG images, since SVG images are stored as both PNG and SVG inside the xlsx file\. This method allows you to supply both images\.<br />|
|[CheckConnected](CheckConnected.md)|Checks if the chart is already loaded\.<br />|
|[CheckRange](CheckRange.md)|Checks if a parameter is in the range\.<br />|
|[CheckRangeObjPath](CheckRangeObjPath.md)|Checks if an ObjPath is in the range\.<br />|
|[CheckRangeObj&#8203;Path&#8203;OrImage&#8203;Index](CheckRangeObjPathOrImageIndex.md)|Checks that a range or path are between bounds\. Internal use\.<br />|
|[ClearImage](ClearImage.md)|Clears the image at position imageIndex, leaving an empty white box\.<br />|
|[DeleteImage](DeleteImage.md)|Deletes the image at position imageIndex\. Note that if the image is grouped, this will remove the full group\.<br />To remove a particular image inside a group, use [ExcelChart.&#8203;Delete&#8203;Object\(&#8203;&#8203;Int32, String\)](../../FlexCel.Core/ExcelChart/DeleteObject.md#excelchartdeleteobjectint32-string)\.<br />|
|[DoAfterConstruction](DoAfterConstruction.md)|This method will be called after the chart has been created\.<br />|
|[GetImageProperties](GetImageProperties.md)|Returns image position and size\.<br />|
|[GetShapeLinkedCell](GetShapeLinkedCell.md)|Returns the cell that is linked to the shape or image\. If the object isn't linked, this method will return null\.<br />Note that when you change the value in the cell linked to this object,  the value of the object will change\.<br />Also note that this method applies to shapes like a rectangle or circle, or an image\. Objects like a combobox  won't be reported by this method\.<br />|
|[HasImageAlternate](HasImageAlternate.md)|Returns true if the image has an alternate representation\. This currently happens only with SVG images, which have a PNG base and an SVG alternate\. If the image has an alternate, you can get the data with [ExcelChart.&#8203;Get&#8203;Image&#8203;Alternate](../../FlexCel.Core/ExcelChart/GetImageAlternate.md)|
|[ImageIndexTo&#8203;Object&#8203;Path](ImageIndexToObjectPath.md)|Returns the absolute object path for an image, given an image index\. Note that this method can be slow if there are many objects in the file\.<br />Whenever possible, prefer the methods that take directly an imageIndex instead of converting the imageIndex to an objectPath\.<br />|
|[SetShapeLinkedCell](SetShapeLinkedCell.md)|Links the shape or image to a cell, if the shape can be linked\. To unlink the cell, make linkedCell null\.<br />Note that this method applies to shapes like a rectangle or a circle, or an image, not to the link of a forms object like a combobox or a radiobutton\.<br />|


## Properties

|Name|Description|
|---|---|
|[DefaultAxisFont](DefaultAxisFont.md)|Returns the default font for the Axis in the chart that do not have a font defined\.<br />|
|[DefaultAxisTitleFont](DefaultAxisTitleFont.md)|Returns the default font for the Axis title in the chart that do not have a font defined\.<br />|
|[DefaultFont](DefaultFont.md)|Returns the default font for all text in the chart that does not have a font defined\.<br />|
|[DefaultLabelFont](DefaultLabelFont.md)|Returns the default font for all labels in the chart that do not have a font defined\.<br />|
|[DefaultTitleFont](DefaultTitleFont.md)|Returns the default font for the Title in the chart that do not have a font defined\.<br />|
|[ImageCount](ImageCount.md)|The number of images in the chart\.<br />|


