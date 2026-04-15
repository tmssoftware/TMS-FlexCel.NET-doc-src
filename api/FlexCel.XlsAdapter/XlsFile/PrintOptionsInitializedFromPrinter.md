---
uid: XlsFile.PrintOptionsInitializedFromPrinter
description: XlsFile.PrintOptionsInitializedFromPrinter
---

# XlsFile\.PrintOptionsInitializedFromPrinter Property

If this property is false, then Excel has not read the printer options from the printer, and [ExcelFile.PrintLandscape](../../FlexCel.Core/ExcelFile/PrintLandscape.md), [ExcelFile.PrintPaperSize](../../FlexCel.Core/ExcelFile/PrintPaperSize.md), [ExcelFile.PrintScale](../../FlexCel.Core/ExcelFile/PrintScale.md), [ExcelFile.PrintXResolution](../../FlexCel.Core/ExcelFile/PrintXResolution.md), [ExcelFile.PrintYResolution](../../FlexCel.Core/ExcelFile/PrintYResolution.md) and [ExcelFile.PrintCopies](../../FlexCel.Core/ExcelFile/PrintCopies.md) will be ignored\. This property will change automatically to true if you manually change any of the above properties\.


## Remarks

You shouldn't have to set this property, as it is set automatically to true when you set the others like [ExcelFile.PrintLandscape](../../FlexCel.Core/ExcelFile/PrintLandscape.md)\. But if you set it to true, it will not only set the print options to initialized, but also initialize all uninitialized properties like [ExcelFile.PrintLandscape](../../FlexCel.Core/ExcelFile/PrintLandscape.md) to default values\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean PrintOptionsInitializedFromPrinter { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

