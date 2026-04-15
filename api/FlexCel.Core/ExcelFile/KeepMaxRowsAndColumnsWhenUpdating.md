---
uid: ExcelFile.KeepMaxRowsAndColumnsWhenUpdating
description: ExcelFile.KeepMaxRowsAndColumnsWhenUpdating
---

# ExcelFile\.KeepMaxRowsAndColumnsWhenUpdating Property

Defines what FlexCel will do when it finds a reference to the last row or column in an Excel 97\-2003 spreadsheet, and it is upgrading to Excel 2007\.
If false \(the default\) row 65536 will be updated to row 1048576, and column 256 to column 16384\.
If true, references will stay the same\. **Note:** This is a static global property, so it affects all threads running\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Boolean KeepMaxRowsAndColumnsWhenUpdating { get; set; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

