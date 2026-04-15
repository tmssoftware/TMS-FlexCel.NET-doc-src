---
uid: TUIImage.SaveStart
description: TUIImage.SaveStart
---

# TUIImage\.SaveStart Method

Starts saving a multi page image\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TUIMultiPageSaver/index.md">TUIMultiPageSaver</a> SaveStart(Stream outStream, <a href="../ImageExportType.md">ImageExportType</a> ExportType, Int32 totalPages)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**outStream**|Stream|Stream where the image will be saved\.|
||**ExportType**|[ImageExportType](../ImageExportType.md)|Format for the exported images\.|
||**totalPages**|Int32|Number of pages to export\.|


## Returns

Image state that will be used when saving the other pages\.

## See also

* [TUIImage](../TUIImage/index.md)

