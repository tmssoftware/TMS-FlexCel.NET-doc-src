---
uid: XlsFile.Find
description: XlsFile.Find
---

# XlsFile\.Find Method

Finds a value inside a cell and returns the position for the cell, or null if nothing was found\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> Find(Object value, <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> Range, <a href="../../FlexCel.Core/TCellAddress/index.md">TCellAddress</a> Start, Boolean ByRows, Boolean CaseInsensitive, Boolean SearchInFormulas, Boolean WholeCellContents)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|Object|Value we are searching\.|
||**Range**|[TXlsCellRange](../../FlexCel.Core/TXlsCellRange/index.md)|Range to Search\. Null means the whole worksheet\.|
||**Start**|[TCellAddress](../../FlexCel.Core/TCellAddress/index.md)|Cell where to start searching\. For the first time, use null\. After this, you can use the result of this method to get the next cell\.|
||**ByRows**|Boolean|If true, the value will be searched down then left\. If false, the search will go left then down\. SEARCH IS FASTER WHEN BYROWS = FALSE|
||**CaseInsensitive**|Boolean|If true, string searches will not be case sensitive, "a" = "A"|
||**SearchInFormulas**|Boolean|If true, the search will cover formulas too\.|
||**WholeCellContents**|Boolean|If true, the string must match the whole cell, not a part of it\.|


## Returns

Cell where the string is found, or null if it is not found\.

## Examples

To find all cells on a sheet that contain the string "bolts":

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">    TCellAddress</span><span style="color:#001080;--shiki-dark:#9CDCFE"> Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">//initialize the value to null to start searching.</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    do</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Find</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"bolts"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//find the next value.</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#795E26;--shiki-dark:#DCDCAA">LogMessage</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">CellRef</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    while</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">Cell</span><span style="color:#000000;--shiki-dark:#D4D4D4"> != </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#008000;--shiki-dark:#6A9955">//until it doesn't find any more matches.</span></span>
<span class="line"></span></code></pre>



## See also

* [XlsFile](../XlsFile/index.md)

