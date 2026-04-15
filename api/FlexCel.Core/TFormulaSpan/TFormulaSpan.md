---
uid: TFormulaSpan.TFormulaSpan
description: TFormulaSpan.TFormulaSpan
---

# TFormulaSpan\.TFormulaSpan Constructor

Creates a new TFormulaSpan and sets its values\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public TFormulaSpan(Int32 aRowSpan, Int32 aColSpan, Boolean aIsTopLeft)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aRowSpan**|Int32|How many rows the formula will use\.|
||**aColSpan**|Int32|How many columns the formula will use\.|
||**aIsTopLeft**|Boolean|Indicates if this is the first formula of the array\. Only the formula that is at the top left cell of the group will be used when setting a formula\. Other formulas will be ignored, so you can copy  formulas in a loop from one place to the other without worring if the cell is at the top left or not\.|


## See also

* [TFormulaSpan](../TFormulaSpan/index.md)

