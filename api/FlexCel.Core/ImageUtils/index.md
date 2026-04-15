---
uid: ImageUtils
description: ImageUtils
---

# ImageUtils Class

Utilities for manipulating images\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static class ImageUtils</code></pre>

## Methods

|Name|Description|
|---|---|
|[GetImageType](GetImageType.md)|**Overloaded<br />**  [GetImageType\(Byte\[\]\)](GetImageType.md#imageutilsgetimagetypebyte)<br />  [GetImageType\(Stream\)](GetImageType.md#imageutilsgetimagetypestream)<br />  [GetImageType\(Byte\[\], Int32\)](GetImageType.md#imageutilsgetimagetypebyte-int32)<br />|
|[GetJPEGOrientation](GetJPEGOrientation.md)|This function returns the orientation specific to a JPEG file\. FlexCel will automatically rotate the images you add with AddImage \(same as Excel does\), but it will not rotate the images you enter in the headers/footers or if you replace an existing image\. In those cases, you can use this method to know if the image needs to be rotated before entering it\.<br />|
|[StripOLEHeader](StripOLEHeader.md)|Access stores images encapsulated on an OLE container\. This function will load an OLE image and try to return the raw image data\.<br />|


