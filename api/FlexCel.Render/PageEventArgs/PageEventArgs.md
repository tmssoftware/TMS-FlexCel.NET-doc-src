---
uid: PageEventArgs.PageEventArgs
description: PageEventArgs.PageEventArgs
---

# PageEventArgs\.PageEventArgs Constructor

Creates a new Argument\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public PageEventArgs(<a href="../FlexCelPdfExport/index.md">FlexCelPdfExport</a> aPdfExport, <a href="../../FlexCel.Core/ExcelFile/index.md">ExcelFile</a> aWorkbook, Int32 aCurrentSheet, <a href="../../FlexCel.Pdf/PdfWriter/index.md">PdfWriter</a> aPdfWriter, Int32 aCurrentPage, Int32 aCurrentPageInSheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aPdfExport**|[FlexCelPdfExport](../FlexCelPdfExport/index.md)|The PdfExport component which is doing the export\.|
||**aWorkbook**|[ExcelFile](../../FlexCel.Core/ExcelFile/index.md)|Excel file that is being exported\.|
||**aCurrentSheet**|Int32|Sheet that we are currently exporting\.|
||**aPdfWriter**|[PdfWriter](../../FlexCel.Pdf/PdfWriter/index.md)|The file we are processing\.|
||**aCurrentPage**|Int32|The page that is being generated\.|
||**aCurrentPageInSheet**|Int32|The page in the current sheet that is being generated\.|


## See also

* [PageEventArgs](../PageEventArgs/index.md)

