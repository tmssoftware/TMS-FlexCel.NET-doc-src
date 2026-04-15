---
uid: XlsFile.SetColOptions
description: XlsFile.SetColOptions
---

# XlsFile\.SetColOptions Method

Sets all Column options at once \(if the column is hidden, etc\)\.


## Remarks

To set individual values, use the corresponding methods \(i\.e\. [ExcelFile.SetColHidden\(Int32, Int32, Boolean\)](../../FlexCel.Core/ExcelFile/SetColHidden.md#excelfilesetcolhiddenint32-int32-boolean)\) Use this method only to copy the options from one column to another\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColOptions(Int32 col, Int32 options)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column Index \(1 based\)|
||**options**|Int32|A flag with all column options\.|


## Examples

To copy all the column options from column 1 to 2, use

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetColOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetColOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span></code></pre>

This is faster and simpler than assigning each option alone\.


## See also

* [XlsFile](../XlsFile/index.md)

