---
uid: XlsFile.ExcelFileFormat
description: XlsFile.ExcelFileFormat
---

# XlsFile\.ExcelFileFormat Property

Empty files created by different versions of Excel can have different characteristics\. For example, the default font in an Excel 2003  file is Arial, while the default in 2007 is Calibri, and in 2023 it is Aptos\. This property returns the version of file that is loaded into FlexCel\.
When calling [ExcelFile.NewFile\(Int32, TExcelFileFormat\)](../../FlexCel.Core/ExcelFile/NewFile.md#excelfilenewfileint32-texcelfileformat) or when opening a new file, FlexCel will update the value of this property\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TExcelFileFormat.md">TExcelFileFormat</a> ExcelFileFormat { get; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

