---
uid: TShapeOptionList.AsImageAlternate
description: TShapeOptionList.AsImageAlternate
---

# TShapeOptionList\.AsImageAlternate Method

Returns a byte array with the image if it exists, otherwise null\.
Note that for SVG images, xlsx files store both a PNG and SVG image\. In those cases, this method will return the SVG image\. To get the PNG, call [AsImage](AsImage.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Byte[] AsImageAlternate(<a href="../ExcelFile/index.md">ExcelFile</a> xls, String objectPath, <a href="../TShapeOption.md">TShapeOption</a> key)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|File with the images\.|
||**objectPath**|String|Object path to the image\.|
||**key**|[TShapeOption](../TShapeOption.md)|Property Name\.|


## See also

* [TShapeOptionList](../TShapeOptionList/index.md)

