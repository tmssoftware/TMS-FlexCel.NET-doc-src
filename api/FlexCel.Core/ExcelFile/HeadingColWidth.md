---
uid: ExcelFile.HeadingColWidth
description: ExcelFile.HeadingColWidth
---

# ExcelFile\.HeadingColWidth Property

Width that will be used by the added column with row numbers when [PrintHeadings](PrintHeadings.md) is true\.
The default value \(0\) means to use an automatic value which is fine if you don't have too many rows to print\.
A positive value will make the column wider or narrower\. **A negative value will auto\-calculate the width** depending in the  number of rows and normal font of the spreadsheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Double HeadingColWidth { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

