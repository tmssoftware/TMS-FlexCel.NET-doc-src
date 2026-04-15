---
uid: XlsFile.ColToIndex
description: XlsFile.ColToIndex
---

# XlsFile\.ColToIndex Method

## Overloads

* [XlsFile\.ColToIndex\(Int32, Int32\)](#xlsfilecoltoindexint32-int32)
* [XlsFile\.ColToIndex\(Int32, Int32, Int32\)](#xlsfilecoltoindexint32-int32-int32)

# XlsFile\.ColToIndex\(Int32, Int32\)
This is the inverse of [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32)\. It will return the index on the  internal column array from the row for an existing column\. If the column doesn't exist, it will return the  index of the "LAST existing column less than col", plus 1\.
You can use this together with [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32) and [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32) to iterate faster on a block\.
Or you can call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) for a method that does the looping for you using those methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 ColToIndex(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row \(1 based\)|
||**col**|Int32|Column \(1 based\)|


## Returns

The index on the column list for the row\. \(1 based\)

## Examples

To loop on all the existing cells range you can use:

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
* [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32)
* [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md)

# XlsFile\.ColToIndex\(Int32, Int32, Int32\)
This is the inverse of [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32)\. It will return the index on the  internal column array from the row for an existing column\. If the column doesn't exist, it will return the  index of the "LAST existing column less than col", plus 1\.
You can use this together with [ExcelFile.ColCountInRow\(Int32\)](../../FlexCel.Core/ExcelFile/ColCountInRow.md#excelfilecolcountinrowint32) and [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32) to iterate faster on a block\.
Or you can call [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md) for a method that does the looping for you using those methods\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 ColToIndex(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where we are working\. It might be different from ActiveSheet\.|
||**row**|Int32|Row \(1 based\)|
||**col**|Int32|Column \(1 based\)|


## Returns

The index on the column list for the row\. \(1 based\)

## Examples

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
* [ExcelFile.ColFromIndex\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/ColFromIndex.md#excelfilecolfromindexint32-int32)
* [ExcelFile.LoopOverUsedRange](../../FlexCel.Core/ExcelFile/LoopOverUsedRange.md)

