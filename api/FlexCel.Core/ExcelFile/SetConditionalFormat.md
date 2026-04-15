---
uid: ExcelFile.SetConditionalFormat
description: ExcelFile.SetConditionalFormat
---

# ExcelFile\.SetConditionalFormat Method

Modifies one of the conditional format rules in the sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetConditionalFormat(Int32 index, <a href="../TConditionalFormat/index.md">TConditionalFormat</a> formatCondition)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the conditional format to modify\. 1\-based\.|
||**formatCondition**|[TConditionalFormat](../TConditionalFormat/index.md)|The conditional format rules to apply to a set of ranges in the active sheet\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

