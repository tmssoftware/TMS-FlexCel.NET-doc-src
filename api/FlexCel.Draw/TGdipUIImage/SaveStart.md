---
uid: TGdipUIImage.SaveStart
description: TGdipUIImage.SaveStart
---

# TGdipUIImage\.SaveStart Method

Starts saving a multi page image\.


## Syntax

**Namespace:** [FlexCel.Draw](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TUIMultiPageSaver/index.md">TUIMultiPageSaver</a> SaveStart(Stream outStream, <a href="../../FlexCel.Core/ImageExportType.md">ImageExportType</a> ExportType, Int32 totalPages)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**outStream**|Stream|Stream where the image will be saved\.|
||**ExportType**|[ImageExportType](../../FlexCel.Core/ImageExportType.md)|Format for the exported images\.|
||**totalPages**|Int32|Number of pages to export\.|


## Returns

Image state that will be used when saving the other pages\.

## See also

* [TGdipUIImage](../TGdipUIImage/index.md)

