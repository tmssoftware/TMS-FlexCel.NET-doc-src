---
uid: XlsFile.OptionsR1C1
description: XlsFile.OptionsR1C1
---

# XlsFile\.OptionsR1C1 Property

Use this property to change the reference system used in the file\. Note that this option **only changes how Excel and FlexCel will display the file\.** Internally, the formulas will always be stored in A1 format, and converted by Excel to and from R1C1 if this property is true\. FlexCel will also use this property to render the file when it is set to print formulas\.


Also, this property doesn't change how FlexCel will parse or return the formula text in the cells or names\.
By default, even if this property is true, you will need to enter the formulas in FlexCel in A1 mode\. To change the entry mode in FlexCel, please use [ExcelFile.FormulaReferenceStyle](../../FlexCel.Core/ExcelFile/FormulaReferenceStyle.md)

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Boolean OptionsR1C1 { get; set; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

