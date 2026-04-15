---
uid: ExcelFile.Recalc
description: ExcelFile.Recalc
---

# ExcelFile\.Recalc Method

## Overloads

* [ExcelFile\.Recalc](#excelfilerecalc)
* [ExcelFile\.Recalc\(Boolean\)](#excelfilerecalcboolean)

# ExcelFile\.Recalc
When [RecalcMode](RecalcMode.md) is manual, use this method to force a recalculation of the spreadsheet\.
This specific version of the method will always perform a recalc, even if it is not needed\.
You can use [Recalc\(Boolean\)](Recalc.md#excelfilerecalcboolean) to recalc only when is needed\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Recalc()</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Recalc\(Boolean\)
When [RecalcMode](RecalcMode.md) is manual, use this method to force a recalculation of the spreadsheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void Recalc(Boolean forced)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**forced**|Boolean|When true this method will always perform a recalc\. When false, only if there has been a change on the spreadsheet\.<br />While for performance reasons you will normally want to keep this false, you might need to set it to true if the formulas refer to functions like "=NOW\(\)" or "=RANDOM\(\)" that change every time you recalculate\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

