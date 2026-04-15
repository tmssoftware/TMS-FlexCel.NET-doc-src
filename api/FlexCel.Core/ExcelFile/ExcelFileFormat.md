---
uid: ExcelFile.ExcelFileFormat
description: ExcelFile.ExcelFileFormat
---

# ExcelFile\.ExcelFileFormat Property

Empty files created by different versions of Excel can have different characteristics\. For example, the default font in an Excel 2003  file is Arial, while the default in 2007 is Calibri, and in 2023 it is Aptos\. This property returns the version of file that is loaded into FlexCel\.
When calling [NewFile\(Int32, TExcelFileFormat\)](NewFile.md#excelfilenewfileint32-texcelfileformat) or when opening a new file, FlexCel will update the value of this property\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TExcelFileFormat.md">TExcelFileFormat</a> ExcelFileFormat { get; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

