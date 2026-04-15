---
uid: SVGExportParameters.TotalPagesInSheet
description: SVGExportParameters.TotalPagesInSheet
---

# SVGExportParameters\.TotalPagesInSheet Property

Number of pages in the sheet we are exporting\. Different from [TotalPages](TotalPages.md), this value is local to the current sheet, and it is reset every time we export a different sheet\. If you are exporting a single sheet \(FlexCelSVGExport\.AllVisibleSheets is false\), then this variable will have the same value as [TotalPages](TotalPages.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Int32 TotalPagesInSheet { get; }</code></pre>

## See also

* [SVGExportParameters](../SVGExportParameters/index.md)

