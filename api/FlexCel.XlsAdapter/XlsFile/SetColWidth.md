---
uid: XlsFile.SetColWidth
description: XlsFile.SetColWidth
---

# XlsFile\.SetColWidth Method

## Overloads

* [XlsFile\.SetColWidth\(Int32, Int32\)](#xlsfilesetcolwidthint32-int32)
* [XlsFile\.SetColWidth\(Int32, Int32, Int32\)](#xlsfilesetcolwidthint32-int32-int32)

# XlsFile\.SetColWidth\(Int32, Int32\)
Sets the current Column width, in Excel internal units\. \(Character width of font 0 / 256\) Note: if possible, set many column widths at once by calling [ExcelFile.SetColWidth\(Int32, Int32, Int32\)](../../FlexCel.Core/ExcelFile/SetColWidth.md#excelfilesetcolwidthint32-int32-int32)\. It is faster\.
See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Remarks

Use [ExcelMetrics.ColMult](../../FlexCel.Core/ExcelMetrics/ColMult.md) to convert the internal units to pixels\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColWidth(Int32 col, Int32 width)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col**|Int32|Column index \(1 based\)|
||**width**|Int32|Column width, in Excel internal units\. \(Character width of font 0 / 256\)\. See [ExcelMetrics.ColMult](../../FlexCel.Core/ExcelMetrics/ColMult.md)|


## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColWidthInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetColWidth</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">ExcelMetrics</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

# XlsFile\.SetColWidth\(Int32, Int32, Int32\)
Sets the width of a range of columns, in Excel internal units\. \(Character width of font 0 / 256\) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Remarks

Use [ExcelMetrics.ColMult](../../FlexCel.Core/ExcelMetrics/ColMult.md) to convert the internal units to pixels\.

## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetColWidth(Int32 col1, Int32 col2, Int32 width)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**col1**|Int32|Column index of the first column in the range\. \(1 based\)|
||**col2**|Int32|Column index of the last column in the range\. \(1 based\)|
||**width**|Int32|Column width, in Excel internal units\. \(Character width of font 0 / 256\)\. See [ExcelMetrics.ColMult](../../FlexCel.Core/ExcelMetrics/ColMult.md)|


## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColWidthInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetColWidth</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">ExcelMetrics</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

