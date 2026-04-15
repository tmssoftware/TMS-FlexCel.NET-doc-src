---
uid: FlxConsts.Max_Rows
description: FlxConsts.Max_Rows
---

# FlxConsts\.Max\_Rows Property

Maximum row in the spreadsheet\. \(0 based\)\.
Note that this number is 1 less than the maximum row count, because this value is 0\-based\. You can use [MaxRowCount](MaxRowCount.md) to get the number of columns instead\.

This number might be 65535 if [ExcelFile.ExcelVersion](../ExcelFile/ExcelVersion.md) is TExcelVersion\.v97\_2003 or 1048575 otherwise\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Int32 Max_Rows { get; }</code></pre>

## See also

* [FlxConsts](../FlxConsts/index.md)

