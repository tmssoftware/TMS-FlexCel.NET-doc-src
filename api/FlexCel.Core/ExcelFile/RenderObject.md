---
uid: ExcelFile.RenderObject
description: ExcelFile.RenderObject
---

# ExcelFile\.RenderObject Method

## Overloads

* [ExcelFile\.RenderObject\(Int32\)](#excelfilerenderobjectint32)
* [ExcelFile\.RenderObject\(Int32, String\)](#excelfilerenderobjectint32-string)
* [ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TPointF, TUIRectangle, TUISize\)](#excelfilerenderobjectint32-double-tshapeproperties-tuismoothingmode-tuiinterpolationmode-boolean-boolean-tpointf-tuirectangle-tuisize)
* [ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TUIColor, TPointF, TUIRectangle, TUISize\)](#excelfilerenderobjectint32-double-tshapeproperties-tuismoothingmode-tuiinterpolationmode-boolean-boolean-tuicolor-tpointf-tuirectangle-tuisize)
* [ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TUIColor, Double, TPointF, TUIRectangle, TUISize\)](#excelfilerenderobjectint32-double-tshapeproperties-tuismoothingmode-tuiinterpolationmode-boolean-boolean-tuicolor-double-tpointf-tuirectangle-tuisize)

# ExcelFile\.RenderObject\(Int32\)
This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.

Background of the image will be transparent\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObject\(Int32, String\)
This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.

Background of the image will be transparent\.


## Remarks

This method uses [DpiForImages](DpiForImages.md) to determine the dpi of the returned image, and sets all  other values in other overload of RenderObject to their defaults\. If you need more control over the parameters passed to RenderObject, you can use any overload which takes a [TShapeProperties](../TShapeProperties/index.md) parameter, and pass a shapeProperties from the object you want to render\. While those overloads take an objectIndex and no objectPath, what is used for rendering is the shapeProperties\. The objectIndex is only used to determine the position of the object in the z axis\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.|
||**objectPath**|String|Path to the object to render\. Look at [GetObjectProperties\(Int32, String, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-string-boolean)  for a description of the possible values\.|


## Returns

Might return null if the image is not visible\.

## Examples

To save the image of a chart named "my\_pie\_chart" to disk as a png image, you can use the code:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    using</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#267F99;--shiki-dark:#4EC9B0">TUIImage</span><span style="color:#001080;--shiki-dark:#9CDCFE"> img</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">RenderObject</span><span style="color:#000000;--shiki-dark:#D4D4D4">(-</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"@my_pie_chart"</span><span style="color:#000000;--shiki-dark:#D4D4D4">))</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        img</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Save</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"myfilename.png"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TXlsImgType</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Png</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TPointF, TUIRectangle, TUISize\)
This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex, Double dpi, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUISmoothingMode/index.md">TUISmoothingMode</a> aSmoothingMode, <a href="../TUIInterpolationMode/index.md">TUIInterpolationMode</a> aInterpolationMode, Boolean antiAliased, Boolean returnImage, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions, out <a href="../TUISize/index.md">TUISize</a> imageSizePixels)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**dpi**|Double|Resolution of the image to create in dots per inch\. If creating the image for a low\-resolution screen, use 96 dpi\.|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**aSmoothingMode**|[TUISmoothingMode](../TUISmoothingMode/index.md)|Smoothing mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.SmoothingMode"|
||**aInterpolationMode**|[TUIInterpolationMode](../TUIInterpolationMode/index.md)|Interpolation mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.InterpolationMode"|
||**antiAliased**|Boolean|If true text will be antialiased when rendering for example a chart\.|
||**returnImage**|Boolean|If false, this method will return null\. Use it if you need to know the image dimensions, but do not care about the real image since it is faster and uses less resources\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\. You can get the image size in pixels just by looking at the image returned\.|
|out|**imageSizePixels**|[TUISize](../TUISize/index.md)|Size of the returned image in pixels\. You only need to use this if returnImage is false, since the returned bitmap will be null\. Otherwise, you can just read the bitmap size\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TUIColor, TPointF, TUIRectangle, TUISize\)
This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex, Double dpi, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUISmoothingMode/index.md">TUISmoothingMode</a> aSmoothingMode, <a href="../TUIInterpolationMode/index.md">TUIInterpolationMode</a> aInterpolationMode, Boolean antiAliased, Boolean returnImage, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions, out <a href="../TUISize/index.md">TUISize</a> imageSizePixels)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**dpi**|Double|Resolution of the image to create in dots per inch\. If creating the image for the screen, use 96 dpi\.|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**aSmoothingMode**|[TUISmoothingMode](../TUISmoothingMode/index.md)|Smoothing mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.SmoothingMode"|
||**aInterpolationMode**|[TUIInterpolationMode](../TUIInterpolationMode/index.md)|Interpolation mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.InterpolationMode"|
||**antiAliased**|Boolean|If true text will be antialiased when rendering for example a chart\.|
||**returnImage**|Boolean|If false, this method will return null\. Use it if you need to know the image dimensions, but do not care about the real image since it is faster and uses less resources\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\. You can get the image size in pixels just by looking at the image returned\.|
|out|**imageSizePixels**|[TUISize](../TUISize/index.md)|Size of the returned image in pixels\. You only need to use this if returnImage is false, since the returned bitmap will be null\. Otherwise, you can just read the bitmap size\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.RenderObject\(Int32, Double, TShapeProperties, TUISmoothingMode, TUIInterpolationMode, Boolean, Boolean, TUIColor, Double, TPointF, TUIRectangle, TUISize\)
This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex, Double dpi, <a href="../TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../TUISmoothingMode/index.md">TUISmoothingMode</a> aSmoothingMode, <a href="../TUIInterpolationMode/index.md">TUIInterpolationMode</a> aInterpolationMode, Boolean antiAliased, Boolean returnImage, <a href="../TUIColor/index.md">TUIColor</a> BackgroundColor, Double aPageScale, out <a href="../TPointF/index.md">TPointF</a> origin, out <a href="../TUIRectangle/index.md">TUIRectangle</a> imageDimensions, out <a href="../TUISize/index.md">TUISize</a> imageSizePixels)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**dpi**|Double|Resolution of the image to create in dots per inch\. If creating the image for the screen, use 96 dpi\.|
||**shapeProperties**|[TShapeProperties](../TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [GetObjectProperties\(Int32, Boolean\)](GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**aSmoothingMode**|[TUISmoothingMode](../TUISmoothingMode/index.md)|Smoothing mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.SmoothingMode"|
||**aInterpolationMode**|[TUIInterpolationMode](../TUIInterpolationMode/index.md)|Interpolation mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.InterpolationMode"|
||**antiAliased**|Boolean|If true text will be antialiased when rendering for example a chart\.|
||**returnImage**|Boolean|If false, this method will return null\. Use it if you need to know the image dimensions, but do not care about the real image since it is faster and uses less resources\.|
||**BackgroundColor**|[TUIColor](../TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**aPageScale**|Double|Page scale\. Use 1 for 100%|
|out|**origin**|[TPointF](../TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [GetImageProperties\(Int32\)](GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\. You can get the image size in pixels just by looking at the image returned\.|
|out|**imageSizePixels**|[TUISize](../TUISize/index.md)|Size of the returned image in pixels\. You only need to use this if returnImage is false, since the returned bitmap will be null\. Otherwise, you can just read the bitmap size\.|


## Returns

Might return null if the image is not visible\.

## See also

* [ExcelFile](../ExcelFile/index.md)

