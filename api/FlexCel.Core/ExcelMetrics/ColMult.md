---
uid: ExcelMetrics.ColMult
description: ExcelMetrics.ColMult
---

# ExcelMetrics\.ColMult Method

Multiply by this number to convert the width of a column from resolution\-independent\-pixels \(1/96 of an inch\) to excel internal units\.
Note that the default column width is different, you need to multiply by [DefColWidthAdapt](DefColWidthAdapt.md) See [Excel Internal Units](xref:ExcelInternalUnits) for more information in Excel internal units\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static Double ColMult(<a href="../IRowColSize/index.md">IRowColSize</a> Workbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Workbook**|[IRowColSize](../IRowColSize/index.md)||


## Examples



<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    double</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColWidthInPixels</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetColWidth</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4">) / </span><span style="color:#001080;--shiki-dark:#9CDCFE">ExcelMetrics</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColMult</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelMetrics](../ExcelMetrics/index.md)

