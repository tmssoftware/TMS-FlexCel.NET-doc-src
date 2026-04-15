---
uid: FlexCelImgExport.SaveAsImage
description: FlexCelImgExport.SaveAsImage
---

# FlexCelImgExport\.SaveAsImage Method

## Overloads

* [FlexCelImgExport\.SaveAsImage\(String, ImageExportType, ImageColorDepth\)](#flexcelimgexportsaveasimagestring-imageexporttype-imagecolordepth)
* [FlexCelImgExport\.SaveAsImage\(Stream, ImageExportType, ImageColorDepth\)](#flexcelimgexportsaveasimagestream-imageexporttype-imagecolordepth)

# FlexCelImgExport\.SaveAsImage\(String, ImageExportType, ImageColorDepth\)
Saves the current Excel file as an image file\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveAsImage(String fileName, <a href="../../FlexCel.Core/ImageExportType.md">ImageExportType</a> exportFormat, <a href="../../FlexCel.Core/ImageColorDepth.md">ImageColorDepth</a> ColorDepth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File where the image will be saved\.|
||**exportFormat**|[ImageExportType](../../FlexCel.Core/ImageExportType.md)|Image format\.|
||**ColorDepth**|[ImageColorDepth](../../FlexCel.Core/ImageColorDepth.md)|Color depth for the image, if applicable\. Some formats \(like fax, that is monochrome\) do not allow different color depths\.|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

# FlexCelImgExport\.SaveAsImage\(Stream, ImageExportType, ImageColorDepth\)
Saves the current Excel file on an image stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void SaveAsImage(Stream fileStream, <a href="../../FlexCel.Core/ImageExportType.md">ImageExportType</a> exportFormat, <a href="../../FlexCel.Core/ImageColorDepth.md">ImageColorDepth</a> ColorDepth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileStream**|Stream|Stream where the image will be saved\.|
||**exportFormat**|[ImageExportType](../../FlexCel.Core/ImageExportType.md)|Image format\.|
||**ColorDepth**|[ImageColorDepth](../../FlexCel.Core/ImageColorDepth.md)|Color depth for the image, if applicable\. Some formats \(like fax, that is monochrome\) do not allow different color depots\.|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

