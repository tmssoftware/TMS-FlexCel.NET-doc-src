---
uid: XlsFile.SetImage
description: XlsFile.SetImage
---

# XlsFile\.SetImage Method

Sets the image data and / or image properties of an existing image\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [ExcelFile.SetImageAlternate](../../FlexCel.Core/ExcelFile/SetImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetImage(Int32 imageIndex, Byte[] data, <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imageType, Boolean usesObjectIndex, String objectPath)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image on the sheet array \(1\-based\)|
||**data**|Byte\[\]|Image data\.|
||**imageType**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|Image type of the new data\.|
||**usesObjectIndex**|Boolean|If false \(the default\) then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\. When you have the object id, you can avoid calling [ExcelFile.ObjectIndexToImageIndex](../../FlexCel.Core/ExcelFile/ObjectIndexToImageIndex.md) which is a slow method, by setting this parameter to true\.|
||**objectPath**|String|Path to the object, when the object is grouped with others\. This parameter only has meaning if usesObjectIndex is true\.<br /><br />If it is "absolute"\(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"|


## See also

* [XlsFile](../XlsFile/index.md)

