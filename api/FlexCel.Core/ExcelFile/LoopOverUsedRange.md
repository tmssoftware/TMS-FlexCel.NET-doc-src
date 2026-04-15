---
uid: ExcelFile.LoopOverUsedRange
description: ExcelFile.LoopOverUsedRange
---

# ExcelFile\.LoopOverUsedRange Method

This method loops over a range of cells, and calls an action for every cell that has data\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void LoopOverUsedRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> aRange, Action&lt;<a href="../TLoopOverUsedRangeParameters/index.md">TLoopOverUsedRangeParameters</a>&gt; reader)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aRange**|[TXlsCellRange](../TXlsCellRange/index.md)|Range where we want to extract the cell values\.|
||**reader**|Action\<[TLoopOverUsed&#8203;Range&#8203;Parameters](../TLoopOverUsedRangeParameters/index.md)>|Anonymous method that will be called once for each cell with a value inside the range\.|


## Examples

To fill an array with all the cells in a range, you could use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    object</span><span style="color:#000000;--shiki-dark:#D4D4D4">[,] </span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetRangeAsArray</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#267F99;--shiki-dark:#4EC9B0">ExcelFile</span><span style="color:#001080;--shiki-dark:#9CDCFE"> xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#267F99;--shiki-dark:#4EC9B0">TXlsCellRange</span><span style="color:#001080;--shiki-dark:#9CDCFE"> range</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        object</span><span style="color:#000000;--shiki-dark:#D4D4D4">[,] </span><span style="color:#001080;--shiki-dark:#9CDCFE">Result</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#0000FF;--shiki-dark:#569CD6"> object</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">];</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">LoopOverUsedRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">, (</span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">) =></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            Result</span><span style="color:#000000;--shiki-dark:#D4D4D4">[</span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> - </span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Top</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> - </span><span style="color:#001080;--shiki-dark:#9CDCFE">range</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Left</span><span style="color:#000000;--shiki-dark:#D4D4D4">] = </span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Value</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        });</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        return</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Result</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)
* [ColCountInRow\(Int32\)](ColCountInRow.md#excelfilecolcountinrowint32)
* [ColFromIndex\(Int32, Int32\)](ColFromIndex.md#excelfilecolfromindexint32-int32)
* [ColToIndex\(Int32, Int32\)](ColToIndex.md#excelfilecoltoindexint32-int32)

