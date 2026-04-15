---
uid: XlsBaseChart.AddImage
description: XlsBaseChart.AddImage
---

# XlsBaseChart\.AddImage Method

Adds an image to the active sheet\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. To enter an SVG image, use [ExcelChart.AddImageAlternate](../../FlexCel.Core/ExcelChart/AddImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void AddImage(Byte[] data, <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imageType, <a href="../../FlexCel.Core/TImageProperties/index.md">TImageProperties</a> imageProperties)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**data**|Byte\[\]|byte array with the image data\.|
||**imageType**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|Type of image you are inserting \(bmp, jpg, etc\)\.|
||**imageProperties**|[TImageProperties](../../FlexCel.Core/TImageProperties/index.md)|Placement and other properties of the image\.|


## See also

* [XlsBaseChart](../XlsBaseChart/index.md)

