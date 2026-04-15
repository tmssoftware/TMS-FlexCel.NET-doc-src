---
uid: XlsFile.SubtotalDefaultEnglishString
description: XlsFile.SubtotalDefaultEnglishString
---

# XlsFile\.SubtotalDefaultEnglishString Method

Returns the english string that Excel uses to refer to Sums, averages, et\. when you use the Subtotal command\. You can use the result of this method together with [ExcelFile.Subtotal](../../FlexCel.Core/ExcelFile/Subtotal.md) to specify the text for totals\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override String SubtotalDefaultEnglishString(Int32 aggFunction)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aggFunction**|Int32|Number of function used for aggregating\. If the number is unknown then this function will return "Total"\.<br />For known numbers this function will return what Excel writes on the cells for that function\.|


## See also

* [XlsFile](../XlsFile/index.md)

