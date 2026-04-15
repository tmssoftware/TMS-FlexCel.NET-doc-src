---
uid: XlsFile.ColFromIndex
description: XlsFile.ColFromIndex
---

# XlsFile\.ColFromIndex Method

## Overloads

* [XlsFile\.ColFromIndex\(Int32, Int32\)](#xlsfilecolfromindexint32-int32)
* [XlsFile\.ColFromIndex\(Int32, Int32, Int32\)](#xlsfilecolfromindexint32-int32-int32)

# XlsFile\.ColFromIndex\(Int32, Int32\)
This is the column \(1 based\) for a given ColIndex\.
You can use this together with [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32) and [ExcelFile.ColToIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColToIndex.md#excelfilecoltoindexint32-int32) to iterate faster on a block\.
Or you can call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) for a method that does the looping for you using those methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 ColFromIndex(Int32 row, Int32 colIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row \(1 based\)|
||**colIndex**|Int32|The index on the column list for the row\. \(1 based\)|


## Returns

The column \(1 based\) corresponding to the index when the index is inside the bounds\. If the index is \<= 0 or the index is > [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32), it will return 0\.


## Examples

Instead of writing:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">++) </span><span style="color:#008000;--shiki-dark:#6A9955">//It would be faster to use ColCountInRow. See https://doc.tmssoftware.com/flexcel/net/guides/performance-guide.html#avoid-calling-colcount</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

You can use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



To loop on all the existing cells on a range you can use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // Loop at most until the last used row in the sheet.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // If LastRow is for example 1.000.000, but there are only</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // 3 used rows, it makes no sense to loop over all the empty rows after row 3.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Math</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Min</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> > </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">// LastColumn does not exist.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">--;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">continue</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">// This row is empty. Move to the next row.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValueIndexed</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

Note that this example is the implementation of [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md), so you might want to directly call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) instead of pasting this example in your code\.


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32)
* [ExcelFile.ColToIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColToIndex.md#excelfilecoltoindexint32-int32)
* [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md)

# XlsFile\.ColFromIndex\(Int32, Int32, Int32\)
This is the column \(1 based\) for a given ColIndex and sheet\.
You can use this together with [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32) and [ExcelFile.ColToIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColToIndex.md#excelfilecoltoindexint32-int32) to iterate faster on a block\.
Or you can call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) for a method that does the looping for you using those methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 ColFromIndex(Int32 sheet, Int32 row, Int32 colIndex)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where we are working\. It might be different from ActiveSheet\.|
||**row**|Int32|Row \(1 based\)|
||**colIndex**|Int32|The index on the column list for the row\. \(1 based\)|


## Returns

The column \(1 based\) corresponding to the index when the index is inside the bounds\. If the index is \<= 0 or the index is > [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32), it will return 0\.


## Examples

Instead of writing:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">++) </span><span style="color:#008000;--shiki-dark:#6A9955">//It would be faster to use ColCountInRow. See https://doc.tmssoftware.com/flexcel/net/guides/performance-guide.html#avoid-calling-colcount</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">col</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

You can use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">ColCountInRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">colIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>



To loop on all the existing cells on a range you can use:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // Loop at most until the last used row in the sheet.</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // If LastRow is for example 1.000.000, but there are only</span></span>
<span class="line"><span style="color:#008000;--shiki-dark:#6A9955">    // 3 used rows, it makes no sense to loop over all the empty rows after row 3.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">    int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">Math</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Min</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">RowCount</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">    for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastUsedRow</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    {</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">);</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> > </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4"> || </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#008000;--shiki-dark:#6A9955">// LastColumn does not exist.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">            LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">--;</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        if</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> == </span><span style="color:#098658;--shiki-dark:#B5CEA8">0</span><span style="color:#000000;--shiki-dark:#D4D4D4">) </span><span style="color:#AF00DB;--shiki-dark:#C586C0">continue</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#008000;--shiki-dark:#6A9955">// This row is empty. Move to the next row.</span></span>
<span class="line"></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = -</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">;</span></span>
<span class="line"><span style="color:#AF00DB;--shiki-dark:#C586C0">        for</span><span style="color:#000000;--shiki-dark:#D4D4D4"> (</span><span style="color:#0000FF;--shiki-dark:#569CD6">int</span><span style="color:#001080;--shiki-dark:#9CDCFE"> cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> = </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColToIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">FirstColumn</span><span style="color:#000000;--shiki-dark:#D4D4D4">); </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4"> &#x3C;= </span><span style="color:#001080;--shiki-dark:#9CDCFE">LastCIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">; </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">++)</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        {</span></span>
<span class="line"><span style="color:#795E26;--shiki-dark:#DCDCAA">            DoSomething</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">ColFromIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellValueIndexed</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#001080;--shiki-dark:#9CDCFE">row</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">cIndex</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#0000FF;--shiki-dark:#569CD6">ref</span><span style="color:#001080;--shiki-dark:#9CDCFE"> XF</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        }</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">    }</span></span>
<span class="line"></span></code></pre>

Note that this example is the implementation of [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md), so you might want to directly call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) instead of pasting this example in your code\.


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32)
* [ExcelFile.ColToIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColToIndex.md#excelfilecoltoindexint32-int32)
* [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md)

