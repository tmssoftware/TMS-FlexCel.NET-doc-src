---
uid: FlxConsts.Max_Columns
description: FlxConsts.Max_Columns
---

# FlxConsts\.Max\_Columns Property

Maximum column in the spreadsheet\. \(0 based\)\.
Note that this number is 1 less than the maximum column count, because this value is 0\-based\. You can use [MaxColCount](MaxColCount.md) to get the number of columns instead\.

This number might be 255 if [ExcelFile.ExcelVersion](../ExcelFile/ExcelVersion.md) is TExcelVersion\.v97\_2003 or 16383 otherwise\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Int32 Max_Columns { get; }</code></pre>

## See also

* [FlxConsts](../FlxConsts/index.md)

