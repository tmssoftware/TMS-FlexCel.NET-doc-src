---
uid: ExcelFile.Replace
description: ExcelFile.Replace
---

# ExcelFile\.Replace Method

## Overloads

* [ExcelFile\.Replace\(Object, Object, TXlsCellRange, Boolean, Boolean, Boolean\)](#excelfilereplaceobject-object-txlscellrange-boolean-boolean-boolean)
* [ExcelFile\.Replace\(Object, Object, TXlsCellRange, Boolean, Boolean, Boolean, Action\<TReplaceAction>\)](#excelfilereplaceobject-object-txlscellrange-boolean-boolean-boolean-actiontreplaceaction)

# ExcelFile\.Replace\(Object, Object, TXlsCellRange, Boolean, Boolean, Boolean\)
Replaces the instances of oldValue by newValue in the active sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 Replace(Object oldValue, Object newValue, <a href="../TXlsCellRange/index.md">TXlsCellRange</a> Range, Boolean CaseInsensitive, Boolean SearchInFormulas, Boolean WholeCellContents)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**oldValue**|Object|Value we want to replace\.|
||**newValue**|Object|Value we want to use to replace oldValue\.|
||**Range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range to Search\. Null means the whole worksheet\.|
||**CaseInsensitive**|Boolean|If true, string searches will not be case sensitive, "a" = "A"|
||**SearchInFormulas**|Boolean|If true, the search will cover formulas too\.|
||**WholeCellContents**|Boolean|If true, only whole cells will be replaced\.|


## Returns

The number of replacements done\.

## Examples

To replace all cells on a sheet that contain "hello" with "hi":

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Replace</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"hello"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#A31515;--shiki-dark:#CE9178">"hi"</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">false</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Replace\(Object, Object, TXlsCellRange, Boolean, Boolean, Boolean, Action\<TReplaceAction>\)
Replaces the instances of oldValue by newValue in the active sheet, and allows to specify the cell format and value for every replaced cell\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 Replace(Object oldValue, Object newValue, <a href="../TXlsCellRange/index.md">TXlsCellRange</a> Range, Boolean CaseInsensitive, Boolean SearchInFormulas, Boolean WholeCellContents, Action&lt;<a href="../TReplaceAction/index.md">TReplaceAction</a>&gt; ReplaceAction)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**oldValue**|Object|Value we want to replace\.|
||**newValue**|Object|Value we want to use to replace oldValue\.|
||**Range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range to Search\. Null means the whole worksheet\.|
||**CaseInsensitive**|Boolean|If true, string searches will not be case sensitive, "a" = "A"|
||**SearchInFormulas**|Boolean|If true, the search will cover formulas too\.|
||**WholeCellContents**|Boolean|If true, only whole cells will be replaced\.|
||**ReplaceAction**|Action\<[TReplaceAction](../TReplaceAction/index.md)>|Action to be performed in every replacement\.|


## Returns

The number of replacements done\.

## Examples

To replace all cells on a sheet that contain 1999\-01\-01 with 2003\-01\-01, formatting the cells in column 3 as blue:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Replace</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> DateTime</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1999</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">01</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">01</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> DateTime</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2003</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">01</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">01</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#0000FF;--shiki-dark:#569CD6">null</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">true</span><span style="color:#000000;--shiki-dark:#D4D4D4">,</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                (</span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">) =></span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                  {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">                      if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span><span style="color:#000000;--shiki-dark:#D4D4D4">)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                      {</span></span>
<span class="line"><span style="color:#267F99;--shiki-dark:#4EC9B0">                          TFlxFormat</span><span style="color:#001080;--shiki-dark:#9CDCFE"> fm</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                          fm</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FgColor</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Colors</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Red</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                          fm</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">FillPattern</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Pattern</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">TFlxPatternStyle</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Solid</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">                          x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">x</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Workbook</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">AddFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">fm</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                      }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">                  }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    );</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

