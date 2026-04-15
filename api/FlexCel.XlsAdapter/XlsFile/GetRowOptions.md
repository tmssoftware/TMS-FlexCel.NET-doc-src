---
uid: XlsFile.GetRowOptions
description: XlsFile.GetRowOptions
---

# XlsFile\.GetRowOptions Method

Returns all Row options at once \(if the row is autosize, if it is hidden, etc\)\.


## Remarks

To get individual values, use the corresponding methods \(i\.e\. [ExcelFile.GetAutoRowHeight](../../FlexCel.Core/ExcelFile/GetAutoRowHeight.md)\) Use this method only to copy the options from one row to another\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 GetRowOptions(Int32 row)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|


## Returns

Row options

## Examples

To copy all the row options from row 1 to 2, use

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetRowOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetRowOptions</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span></code></pre>

This is faster and simpler than assigning each option alone\.


## See also

* [XlsFile](../XlsFile/index.md)

