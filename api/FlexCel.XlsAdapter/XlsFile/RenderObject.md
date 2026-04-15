---
uid: XlsFile.RenderObject
description: XlsFile.RenderObject
---

# XlsFile\.RenderObject Method

This method renders any object \(chart, image, autoshape, etc\) into an image, and returns it\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TUIImage/index.md">TUIImage</a> RenderObject(Int32 objectIndex, Double dpi, <a href="../../FlexCel.Core/TShapeProperties/index.md">TShapeProperties</a> shapeProperties, <a href="../../FlexCel.Core/TUISmoothingMode/index.md">TUISmoothingMode</a> aSmoothingMode, <a href="../../FlexCel.Core/TUIInterpolationMode/index.md">TUIInterpolationMode</a> aInterpolationMode, Boolean antiAliased, Boolean returnImage, <a href="../../FlexCel.Core/TUIColor/index.md">TUIColor</a> BackgroundColor, Double aPrintScale, out <a href="../../FlexCel.Core/TPointF/index.md">TPointF</a> origin, out <a href="../../FlexCel.Core/TUIRectangle/index.md">TUIRectangle</a> imageDimensions, out <a href="../../FlexCel.Core/TUISize/index.md">TUISize</a> imageSizePixels)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**objectIndex**|Int32|Index of the object \(1 based\)\.<br /><br />**Note:** This object index is not used to get the object to render, which is given by the shapeProperties parameter\. The object index is only used to determine the z\-order of the object\. If shapeProperties refers to a grouped object, pass the object index of the main group here\.|
||**dpi**|Double|Resolution of the image to create in dots per inch\. If creating the image for the screen, use 96 dpi\.|
||**shapeProperties**|[TShapeProperties](../../FlexCel.Core/TShapeProperties/index.md)|Properties of the shape you are about to render\. You can get them by calling [ExcelFile.GetObjectProperties\(Int32, Boolean\)](../../FlexCel.Core/ExcelFile/GetObjectProperties.md#excelfilegetobjectpropertiesint32-boolean)\.|
||**aSmoothingMode**|[TUISmoothingMode](../../FlexCel.Core/TUISmoothingMode/index.md)|Smoothing mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.SmoothingMode"|
||**aInterpolationMode**|[TUIInterpolationMode](../../FlexCel.Core/TUIInterpolationMode/index.md)|Interpolation mode used to render the object\. For more information, see "System\.Drawing\.Drawing2D\.InterpolationMode"|
||**antiAliased**|Boolean|If true text will be antialiased when rendering for example a chart\.|
||**returnImage**|Boolean|If false, this method will return null\. Use it if you need to know the image dimensions, but do not care about the real image since it is faster and uses less resources\.|
||**BackgroundColor**|[TUIColor](../../FlexCel.Core/TUIColor/index.md)|Color for the background of the image\. For a transparent background, use TUIColor\.Empty\.|
||**aPrintScale**|Double||
|out|**origin**|[TPointF](../../FlexCel.Core/TPointF/index.md)|Top\-left coordinates of the image in points\. While this is normally the same as the image coordinates you get in the properties,  if there is a shadow to the right or to the top it might change\. Use it to properly position the image where you want it\.|
|out|**imageDimensions**|[TUIRectangle](../../FlexCel.Core/TUIRectangle/index.md)|Returns the image dimension of the rendered object in points\. Note that this can be different from the image size reported by  [ExcelFile.GetImageProperties\(Int32\)](../../FlexCel.Core/ExcelFile/GetImageProperties.md#excelfilegetimagepropertiesint32) because shadows or rotation of the image\. You can get the image size in pixels just by looking at the image returned\.|
|out|**imageSizePixels**|[TUISize](../../FlexCel.Core/TUISize/index.md)|Size of the returned image in pixels\. You only need to use this if returnImage is false, since the returned bitmap will be null\. Otherwise, you can just read the bitmap size\.|


## Returns

Might return null if the image is not visible\.

## See also

* [XlsFile](../XlsFile/index.md)

