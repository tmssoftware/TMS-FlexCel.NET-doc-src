---
uid: ExcelFile.SubtotalDefaultEnglishString
description: ExcelFile.SubtotalDefaultEnglishString
---

# ExcelFile\.SubtotalDefaultEnglishString Method

Returns the english string that Excel uses to refer to Sums, averages, et\. when you use the Subtotal command\. You can use the result of this method together with [Subtotal](Subtotal.md) to specify the text for totals\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract String SubtotalDefaultEnglishString(Int32 aggFunction)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aggFunction**|Int32|Number of function used for aggregating\. If the number is unknown then this function will return "Total"\.<br />For known numbers this function will return what Excel writes on the cells for that function\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

