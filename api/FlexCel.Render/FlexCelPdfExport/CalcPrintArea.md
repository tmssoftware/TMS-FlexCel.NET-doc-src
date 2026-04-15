---
uid: FlexCelPdfExport.CalcPrintArea
description: FlexCelPdfExport.CalcPrintArea
---

# FlexCelPdfExport\.CalcPrintArea Method

Calculates the actual spreadsheet range that will be printed\. This is given by: 1\)If you specified non zero values on PrintRange, this will be used\.
2\)If any value in PrintRange is zero and there is a Print Area defined on the spreadsheet, the Print Area will be used\.
3\)If there is no PrintRange and no Print Area defined, the visible cells on the sheet will be printed\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> CalcPrintArea()</code></pre>

## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

