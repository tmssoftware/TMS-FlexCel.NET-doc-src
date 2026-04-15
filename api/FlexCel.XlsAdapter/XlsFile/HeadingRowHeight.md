---
uid: XlsFile.HeadingRowHeight
description: XlsFile.HeadingRowHeight
---

# XlsFile\.HeadingRowHeight Property

Height that will be used by the added row with column headers when [ExcelFile.PrintHeadings](../../FlexCel.Core/ExcelFile/PrintHeadings.md) is true\.
The default value \(0\) means to use an automatic value which is fine with normal fonts\.
A positive value will make the column wider or narrower\.**A negative value will auto\-calculate the height** depending in the  normal font of the spreadsheet\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Double HeadingRowHeight { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

