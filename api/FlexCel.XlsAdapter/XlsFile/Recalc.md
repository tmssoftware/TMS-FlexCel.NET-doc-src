---
uid: XlsFile.Recalc
description: XlsFile.Recalc
---

# XlsFile\.Recalc Method

When [ExcelFile.RecalcMode](../../FlexCel.Core/ExcelFile/RecalcMode.md) is manual, use this method to force a recalculation of the spreadsheet\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void Recalc(Boolean forced)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**forced**|Boolean|When true this method will always perform a recalc\. When false, only if there has been a change on the spreadsheet\.<br />While for performance reasons you will normally want to keep this false, you might need to set it to true if the formulas refer to functions like "=NOW\(\)" or "=RANDOM\(\)" that change every time you recalculate\.|


## See also

* [XlsFile](../XlsFile/index.md)

