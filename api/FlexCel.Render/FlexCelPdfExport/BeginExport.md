---
uid: FlexCelPdfExport.BeginExport
description: FlexCelPdfExport.BeginExport
---

# FlexCelPdfExport\.BeginExport Method

Initializes the PDF exporting to a new file\. After calling this method you can call [ExportSheet](ExportSheet.md) to export different xls files to the same pdf, or [ExportAllVisibleSheets\(Boolean, String\)](ExportAllVisibleSheets.md#flexcelpdfexportexportallvisiblesheetsboolean-string)\.
You should always end the document with a call to [EndExport](EndExport.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void BeginExport(Stream pdfStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**pdfStream**|Stream|Stream that will contain the new pdf file\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

