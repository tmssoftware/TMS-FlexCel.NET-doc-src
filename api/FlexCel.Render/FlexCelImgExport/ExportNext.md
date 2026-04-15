---
uid: FlexCelImgExport.ExportNext
description: FlexCelImgExport.ExportNext
---

# FlexCelImgExport\.ExportNext Method

## Overloads

* [FlexCelImgExport\.ExportNext\(TUIGraphics, TImgExportInfo\)](#flexcelimgexportexportnexttuigraphics-timgexportinfo)
* [FlexCelImgExport\.ExportNext\(Stream, ImageColorDepth, TXlsImgType, TImgExportInfo\)](#flexcelimgexportexportnextstream-imagecolordepth-txlsimgtype-timgexportinfo)
* [FlexCelImgExport\.ExportNext\(String, ImageColorDepth, TXlsImgType, TImgExportInfo\)](#flexcelimgexportexportnextstring-imagecolordepth-txlsimgtype-timgexportinfo)
* [FlexCelImgExport\.ExportNext\(Stream, PixelFormat, ImageFormat, TImgExportInfo\)](#flexcelimgexportexportnextstream-pixelformat-imageformat-timgexportinfo)
* [FlexCelImgExport\.ExportNext\(String, PixelFormat, ImageFormat, TImgExportInfo\)](#flexcelimgexportexportnextstring-pixelformat-imageformat-timgexportinfo)

# FlexCelImgExport\.ExportNext\(TUIGraphics, TImgExportInfo\)
Exports the associated xls workbook to a graphics stream\. You need to provide a  Graphics object with the correct dimensions\. \(To get the needed dimensions, use [GetRealPageSize](GetRealPageSize.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ExportNext(<a href="../../FlexCel.Core/TUIGraphics/index.md">TUIGraphics</a> imgData, ref <a href="../TImgExportInfo/index.md">TImgExportInfo</a> exportInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imgData**|[TUIGraphics](../../FlexCel.Core/TUIGraphics/index.md)|Graphics where the image will be stored\. Set it to null to skip the page\.|
|ref|**exportInfo**|[TImgExportInfo](../TImgExportInfo/index.md)|Information needed to export, cached for speed\. The first time you call this method \(or when you change xls\.ActiveSheet\), make exportInfo=null|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

# FlexCelImgExport\.ExportNext\(Stream, ImageColorDepth, TXlsImgType, TImgExportInfo\)
Exports the associated xls workbook to a stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ExportNext(Stream imgStream, <a href="../../FlexCel.Core/ImageColorDepth.md">ImageColorDepth</a> colorDepth, <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imgFormat, ref <a href="../TImgExportInfo/index.md">TImgExportInfo</a> exportInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imgStream**|Stream|Stream where the image will be exported\.|
||**colorDepth**|[ImageColorDepth](../../FlexCel.Core/ImageColorDepth.md)|Number of colors for the image\.|
||**imgFormat**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|Format for the saved image|
|ref|**exportInfo**|[TImgExportInfo](../TImgExportInfo/index.md)|Information needed to export, cached for speed\. The first time you call this method \(or when you change xls\.ActiveSheet\), make exportInfo=null|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

# FlexCelImgExport\.ExportNext\(String, ImageColorDepth, TXlsImgType, TImgExportInfo\)
Exports the associated xls workbook to a file\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ExportNext(String fileName, <a href="../../FlexCel.Core/ImageColorDepth.md">ImageColorDepth</a> colorDepth, <a href="../../FlexCel.Core/TXlsImgType.md">TXlsImgType</a> imgFormat, ref <a href="../TImgExportInfo/index.md">TImgExportInfo</a> exportInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to export\.|
||**colorDepth**|[ImageColorDepth](../../FlexCel.Core/ImageColorDepth.md)|Number of colors for the image\.|
||**imgFormat**|[TXlsImgType](../../FlexCel.Core/TXlsImgType.md)|Format for the saved image|
|ref|**exportInfo**|[TImgExportInfo](../TImgExportInfo/index.md)|Information needed to export, cached for speed\. The first time you call this method \(or when you change xls\.ActiveSheet\), make exportInfo=null|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

# FlexCelImgExport\.ExportNext\(Stream, PixelFormat, ImageFormat, TImgExportInfo\)
Exports the associated xls workbook to a stream\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ExportNext(Stream imgStream, PixelFormat format, ImageFormat imgFormat, ref <a href="../TImgExportInfo/index.md">TImgExportInfo</a> exportInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**imgStream**|Stream|Stream where the image will be exported\.|
||**format**|PixelFormat|Pixel depth for the created image\.|
||**imgFormat**|ImageFormat|Format for the saved image|
|ref|**exportInfo**|[TImgExportInfo](../TImgExportInfo/index.md)|Information needed to export, cached for speed\. The first time you call this method \(or when you change xls\.ActiveSheet\), make exportInfo=null|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

# FlexCelImgExport\.ExportNext\(String, PixelFormat, ImageFormat, TImgExportInfo\)
Exports the associated xls workbook to a file\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean ExportNext(String fileName, PixelFormat format, ImageFormat imgFormat, ref <a href="../TImgExportInfo/index.md">TImgExportInfo</a> exportInfo)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to export\.|
||**format**|PixelFormat|Pixel depth for the created image\.|
||**imgFormat**|ImageFormat|Format for the saved image|
|ref|**exportInfo**|[TImgExportInfo](../TImgExportInfo/index.md)|Information needed to export, cached for speed\. The first time you call this method \(or when you change xls\.ActiveSheet\), make exportInfo=null|


## See also

* [FlexCelImgExport](../FlexCelImgExport/index.md)

