---
uid: XlsFile.SheetOptions
description: XlsFile.SheetOptions
---

# XlsFile\.SheetOptions Property

This property groups a lot of properties of the sheet, like for example if it is showing formula texts or the results\.
Most of this properties can be changed directly from XlsFile, but this method allows you to change them all together, or to easily copy the options from one file to another\.  Look also at [ExcelFile.SheetWindowOptions](../../FlexCel.Core/ExcelFile/SheetWindowOptions.md) for options that affect all sheets\.
This property can work in different windows depending on the value of [ExcelFile.ActiveWindow](../../FlexCel.Core/ExcelFile/ActiveWindow.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TSheetOptions.md">TSheetOptions</a> SheetOptions { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

