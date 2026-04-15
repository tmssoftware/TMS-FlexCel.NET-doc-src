---
uid: SVGExportParameters.SheetPageNumber
description: SVGExportParameters.SheetPageNumber
---

# SVGExportParameters\.SheetPageNumber Property

Page number in the sheet we are exporting\. Different from [PageNumber](PageNumber.md), this value is local to the current sheet, and it is reset every time we export a different sheet\. If you are exporting a single sheet \(FlexCelSVGExport\.AllVisibleSheets is false\), then this variable will have the same value as [PageNumber](PageNumber.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Int32 SheetPageNumber { get; }</code></pre>

## See also

* [SVGExportParameters](../SVGExportParameters/index.md)

