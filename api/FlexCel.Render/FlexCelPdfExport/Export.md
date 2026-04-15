---
uid: FlexCelPdfExport.Export
description: FlexCelPdfExport.Export
---

# FlexCelPdfExport\.Export Method

## Overloads

* [FlexCelPdfExport\.Export\(Stream\)](#flexcelpdfexportexportstream)
* [FlexCelPdfExport\.Export\(String\)](#flexcelpdfexportexportstring)

# FlexCelPdfExport\.Export\(Stream\)
Exports the active sheet of the associated xls workbook to a stream\.


## Remarks

This method is a shortcut for calling [BeginExport](BeginExport.md)/ [ExportSheet](ExportSheet.md)/[EndExport](EndExport.md)\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void Export(Stream pdfStream)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**pdfStream**|Stream|Stream where the result will be written\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

# FlexCelPdfExport\.Export\(String\)
Exports the active sheet of the associated xls workbook to a file\.


## Remarks

This method is a shortcut for calling [BeginExport](BeginExport.md)/ [ExportSheet](ExportSheet.md)/[EndExport](EndExport.md)\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public void Export(String fileName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**fileName**|String|File to export\.|


## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

