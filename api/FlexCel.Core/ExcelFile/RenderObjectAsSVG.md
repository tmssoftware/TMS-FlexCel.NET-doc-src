---
uid: ExcelFile.RenderObjectAsSVG
description: ExcelFile.RenderObjectAsSVG
---

# ExcelFile\.RenderObjectAsSVG Method

## Overloads

* [ExcelFile\.RenderObjectAsSVG\(Int32, String, String, Encoding\)](#excelfilerenderobjectassvgint32-string-string-encoding)
* [ExcelFile\.RenderObjectAsSVG\(Stream, Int32, String, String, Encoding\)](#excelfilerenderobjectassvgstream-int32-string-string-encoding)
* [ExcelFile\.RenderObjectAsSVG\(Int32, String, String, String, Encoding\)](#excelfilerenderobjectassvgint32-string-string-string-encoding)
* [ExcelFile\.RenderObjectAsSVG\(Stream, Int32, String, String, String, Encoding\)](#excelfilerenderobjectassvgstream-int32-string-string-string-encoding)
* [ExcelFile\.RenderObjectAsSVG\(Int32, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgint32-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-tpointf-tuirectangle)
* [ExcelFile\.RenderObjectAsSVG\(Stream, Int32, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgstream-int32-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-tpointf-tuirectangle)
* [ExcelFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgint32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-tpointf-tuirectangle)
* [ExcelFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgstream-int32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-tpointf-tuirectangle)
* [ExcelFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgint32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-boolean-tpointf-tuirectangle)
* [ExcelFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)](#excelfilerenderobjectassvgstream-int32-double-tshapeproperties-tuicolor-tsvgexporttype-string-string-string-ienumerabletsvgattribute-encoding-boolean-tpointf-tuirectangle)

# ExcelFile\.RenderObjectAsSVG\(Int32, String, String, Encoding\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String RenderObjectAsSVG(Int32 objectIndex, String title, String description, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if ExportType is all\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the ExportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Stream, Int32, String, String, Encoding\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, String title, String description, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the file will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Int32, String, String, String, Encoding\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Remarks

This method sets some values in other overloads of RenderObjectasSVG to their defaults\. If you need more control over the parameters passed to RenderObjectAsSVG, you can use any overload which takes a [TShapeProperties](../TShapeProperties/index.md) parameter, and pass a shapeProperties from the object you want to render\. While those overloads take an objectIndex and no objectPath, what is used for rendering is the shapeProperties\. The objectIndex is only used to determine the position of the object in the z axis\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String RenderObjectAsSVG(Int32 objectIndex, String objectPath, String title, String description, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**objectPath**|String|Path to the object ot render\. Look at [GetObjectProperties\(Int32, String, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-string-boolean)  for a description of the possible values\.|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if ExportType is all\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the ExportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|


## Returns

Might return null if the image is not visible\.

## Examples

To save the image of a chart named "my\_pie\_chart" to disk as an SVG image, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    var</span><span style="color:#001080;--shiki-dark:#9CDCFE"> svg</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">RenderObjectAsSVG</span><span style="color:#000000;--shiki-dark:#D4D4D4">(-</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"@my_pie_chart"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"This is a chart"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"This chart was rendered with RenderObjectAsSVG"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Encoding</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UTF8</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        File</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">WriteAllText</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"myfilename.svg"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">svg</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Stream, Int32, String, String, String, Encoding\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Remarks

This method sets some values in other overloads of RenderObjectasSVG to their defaults\. If you need more control over the parameters passed to RenderObjectAsSVG, you can use any overload which takes a [TShapeProperties](../TShapeProperties/index.md) parameter, and pass a shapeProperties from the object you want to render\. While those overloads take an objectIndex and no objectPath, what is used for rendering is the shapeProperties\. The objectIndex is only used to determine the position of the object in the z axis\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, String objectPath, String title, String description, Encoding encoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the file will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**objectPath**|String|Path to the object to render\. Look at [GetObjectProperties\(Int32, String, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-string-boolean)  for a description of the possible values\.|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|


## Examples

To save the image of a chart named "my\_pie\_chart" to disk as an SVG image, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">FileStream</span><span style="color:#001080;--shiki-dark:#9CDCFE"> SvgStream</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> FileStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"myfilename.svg"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">FileMode</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Create</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">RenderObjectAsSVG</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">SvgStream</span><span style="color:#000000;--shiki-dark:#D4D4D4">, -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"@my_pie_chart"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"This is a chart"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"This chart was rendered with RenderObjectAsSVG"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Encoding</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">UTF8</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Int32, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String RenderObjectAsSVG(Int32 objectIndex, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if exportType is All\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the exportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Stream, Int32, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the data will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String RenderObjectAsSVG(Int32 objectIndex, Double aPageScale, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if exportType is All\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the exportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, TPointF, TUIRectangle\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, Double aPageScale, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the data will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)
This method renders any object \(chart, image, autoshape, etc\) into an SVG image, and returns the XML for the image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String RenderObjectAsSVG(Int32 objectIndex, Double aPageScale, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, Boolean rasterizeSVGImages, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be declared for the xml file if exportType is All\.<br />Note that the result string will always be UTF16 encoded, but if you want to save it to an UTF8 file, you will have to set encoding = utf8\. Also note that this parameter is only used if the exportType parameter is All\.<br />It only affects the xml declaration\.<br />If null, utf\-8 will be used\.|
||**rasterizeSVGImages**|Boolean|If true, FlexCel will rasterize all SVG images in the Excel file to png before exporting them\.<br />See [S V G Files Inside Xlsx Files](xref:SVGFilesInsideXlsxFiles) for more information\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObjectAsSVG\(Stream, Int32, Double, TShapeProperties, TUIColor, TSVGExportType, String, String, String, IEnumerable\<TSVGAttribute>, Encoding, Boolean, TPointF, TUIRectangle\)
This method saves any object \(chart, image, autoshape, etc\) into an SVG image inside a stream\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void RenderObjectAsSVG(Stream resultStream, Int32 objectIndex, Double aPageScale, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, <a href="../TSVGExportType.md">TSVGExportType</a> exportType, String idPrefix, String title, String description, IEnumerable&lt;<a href="../TSVGAttribute/index.md">TSVGAttribute</a>&gt; extraSVGAttributes, Encoding encoding, Boolean rasterizeSVGImages, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**resultStream**|Stream|Stream where the data will be saved\.|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**exportType**|[TSVGExportType](../TSVGExportType.md)|How much of the SVG will be exported\.|
||**idPrefix**|String|Prefix to be used in all definitions inside the svg file\. For normal SVG files you can leave this null, but if you are embedding the files inside an html file, you need to ensure every image has unique identifiers\.<br />All SVG identifiers from different images inside an html file must be unique\.<br />|
||**title**|String|Title for the image\. It will be saved inside the SVG file\.|
||**description**|String|Description for the image\. It will be saved inside the SVG file\.|
||**extraSVGAttributes**|IEnumerable\<[TSVGAttribute](../TSVGAttribute/index.md)>|Extra attributes to be added to the svg tag\.|
||**encoding**|Encoding|Encoding that will be used for the xml\.<br />If null, utf\-8 will be used\.|
||**rasterizeSVGImages**|Boolean|If true, FlexCel will rasterize all SVG images in the Excel file to png before exporting them\.<br />See [S V G Files Inside Xlsx Files](xref:SVGFilesInsideXlsxFiles) for more information\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

