---
uid: ExcelFile.DefaultFileFormat
description: ExcelFile.DefaultFileFormat
---

# ExcelFile\.DefaultFileFormat Property

Determines the default file format used by Excel when saving a file without specifying one, and when the file format can't be  determined from the extension of the file\. If set to Automatic \(The default\) the file will be saved in the same format it was opened\.
That is, if you opened an xlsx file it will be saved as xlsx\. If you opened an xls file \(or created it with XlsFile\.NewFile\(\)\) it will be saved as xls\.
When this property is automatic, text files will be saved as xls\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TFileFormats.md">TFileFormats</a> DefaultFileFormat { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

