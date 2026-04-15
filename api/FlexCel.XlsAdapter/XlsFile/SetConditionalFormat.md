---
uid: XlsFile.SetConditionalFormat
description: XlsFile.SetConditionalFormat
---

# XlsFile\.SetConditionalFormat Method

Modifies one of the conditional format rules in the sheet\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetConditionalFormat(Int32 index, <a href="../../FlexCel.Core/TConditionalFormat/index.md">TConditionalFormat</a> formatCondition)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Index of the conditional format to modify\. 1\-based\.|
||**formatCondition**|[TConditionalFormat](../../FlexCel.Core/TConditionalFormat/index.md)|The conditional format rules to apply to a set of ranges in the active sheet\.|


## See also

* [XlsFile](../XlsFile/index.md)

