---
uid: XlsxChart.GetImage
description: XlsxChart.GetImage
---

# XlsxChart\.GetImage Method

Returns an image and its type\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. In those cases, for backward compatibility reasons, this method will return the PNG image\. To get the SVG, call [ExcelChart.GetImageAlternate](../../FlexCel.Core/ExcelChart/GetImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void GetImage(Int32 imageIndex, String objectPath, ref <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imageType, Stream outStream, Boolean usesObjectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image\. \(1 based\)|
||**objectPath**|String|Object path to the image when it is a grouped image\. For toplevel images, you can use String\.Empty\. In other case, you need to use the value returned by [ExcelChart.GetObjectProperties](../../FlexCel.Core/ExcelChart/GetObjectProperties.md)<br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|
|ref|**imageType**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|**Returns** the image type for the data returned\. \(If it is a bmp, jpg or other\)|
||**outStream**|Stream|Stream where the image data will be copied\.|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling ObjectIndexToImageIndex which is a slow method, by setting this parameter to true\.|


## See also

* [XlsxChart](../XlsxChart/index.md)

