---
uid: XlsFile.RenderObjectAsSVG
description: XlsFile.RenderObjectAsSVG
---

# XlsFile\.RenderObjectAsSVG Method

## Overloads

* [XlsFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)](#xlsfilerenderobjectassvgint32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-boolean-tpointf-tuirectangle)
* [XlsFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)](#xlsfilerenderobjectassvgstream-int32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-boolean-tpointf-tuirectangle)

# XlsFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String RenderObjectAsSVG(Int32 objectIndex, Double aPageScale, <a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../../FlexCel.Core/TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../../FlexCel.Core/TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, Boolean rasterizeSVGImages, out <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> origin, out <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../../FlexCel.Core/TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../../FlexCel.Core/TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../../FlexCel.Core/TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if exportType is All\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the exportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|
||**rasterizeSVGImages**|Boolean|If true, FlexCel will rasterize all SVG images in the Excel file to png before exporting them\.<br />See [S V G Files Inside Xlsx Files](xref:SVGFilesInsideXlsxFiles) for more information\.|
|out|**origin**|[TPointF](../../FlexCel.Core/TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [ExcelFile.GetImageProperties\(Int32\)](../../FlexCel.Core/ExcelFile/GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## Returns

Might return null if the image is not visible\.

## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, Double aPageScale, <a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../../FlexCel.Core/TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../../FlexCel.Core/TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, Boolean rasterizeSVGImages, out <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> origin, out <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the data will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../../FlexCel.Core/TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../../FlexCel.Core/TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../../FlexCel.Core/TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|
||**rasterizeSVGImages**|Boolean|If true, FlexCel will rasterize all SVG images in the Excel file to png before exporting them\.<br />See [S V G Files Inside Xlsx Files](xref:SVGFilesInsideXlsxFiles) for more information\.|
|out|**origin**|[TPointF](../../FlexCel.Core/TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [ExcelFile.GetImageProperties\(Int32\)](../../FlexCel.Core/ExcelFile/GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## See also

* [XlsFile](../XlsFile/index.md)

