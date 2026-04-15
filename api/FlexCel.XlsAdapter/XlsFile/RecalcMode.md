---
uid: XlsFile.RecalcMode
description: XlsFile.RecalcMode
---

# XlsFile\.RecalcMode Property

Set this property to change how the file will be recalculated\. Note that this affects only how FlexCel recalculates the file, but not how Excel will recalculate it\. It doesn't change anything in  the generated file\. To change the options for the file, use [ExcelFile.OptionsRecalcMode](../../FlexCel.Core/ExcelFile/OptionsRecalcMode.md) instead\.


## Remarks

Setting RecalcMode = Manual might be a little faster for big spreadsheets with \*lots\* of formulas, but they won't preview ok on Excel viewers as FlexCelPrintDocument\. See also [ExcelFile.RecalcVersion](../../FlexCel.Core/ExcelFile/RecalcVersion.md) When Manual, you can still call [ExcelFile.Recalc\(Boolean\)](../../FlexCel.Core/ExcelFile/Recalc.md#excelfilerecalcboolean) with "forced" = true to recalculate the sheet\.


Not all functions are supported, those that are not will return a \#NAME? error on a viewer, and will be recalculated by Excel when you open the file\. See [Supported Excel Functions](xref:SupportedExcelFunctions) for a list of supported functions\.




## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TRecalcMode.md">TRecalcMode</a> RecalcMode { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

