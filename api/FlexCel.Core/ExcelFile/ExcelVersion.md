---
uid: ExcelFile.ExcelVersion
description: ExcelFile.ExcelVersion
---

# ExcelFile\.ExcelVersion Property

Defines the Excel mode used in this thread\.
Note that while on v2007 \(the default\) you still can make xls 97 spreadsheets, so the only reason to change this setting is if you have any compatibility issues \(for example your formulas depend on a sheet having 65536 rows\)\.
**IMPORTANT: Do NOT change this value after reading a workbook**\. Also, remember that the value is changed for all the reports in all threads\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TExcelVersion.md">TExcelVersion</a> ExcelVersion { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

