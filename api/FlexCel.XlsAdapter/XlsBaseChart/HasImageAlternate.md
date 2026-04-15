---
uid: XlsBaseChart.HasImageAlternate
description: XlsBaseChart.HasImageAlternate
---

# XlsBaseChart\.HasImageAlternate Method

Returns true if the image has an alternate representation\. This currently happens only with SVG images, which have a PNG base and an SVG alternate\. If the image has an alternate, you can get the data with [ExcelChart.GetImageAlternate](../../FlexCel.Core/ExcelChart/GetImageAlternate.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean HasImageAlternate(Int32 imageIndex, String objectPath, Boolean usesObjectIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imageIndex**|Int32|Index of the image\. \(1 based\)|
||**objectPath**|String|Object path to the image when it is a grouped image\. For toplevel images, you can use String\.Empty\.<br />In other cases, you need to use the value returned by [ExcelChart.GetObjectProperties](../../FlexCel.Core/ExcelChart/GetObjectProperties.md)<br />**Important:** ObjectPath is ignored if **usesObjectIndex** is false\.<br /><br /><br />If it is "absolute" \(it starts with "\\"\), then the path includes the objectIndex, and the objectIndex is not used\. An object path of "\\1\\2\\3" is exactly the same as using objectIndex = 1 and objectPath = "2\\3"<br />You might also use the name of the image as object path, like in xls\.GetImage\(\-1, "@myimage", ref imageType, ImageStream, true\)|
||**usesObjectIndex**|Boolean|If false then imageIndex is an index to the list of images\.<br />When true imageIndex is an index to the list of all objects in the sheet\.|


## See also

* [XlsBaseChart](../XlsBaseChart/index.md)

