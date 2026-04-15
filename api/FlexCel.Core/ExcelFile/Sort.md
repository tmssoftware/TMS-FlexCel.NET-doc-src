---
uid: ExcelFile.Sort
description: ExcelFile.Sort
---

# ExcelFile\.Sort Method

## Overloads

* [ExcelFile\.Sort\(TXlsCellRange, Boolean, Int32\[\], TSortOrder\[\], IComparer\)](#excelfilesorttxlscellrange-boolean-int32-tsortorder-icomparer)
* [ExcelFile\.Sort\(TXlsCellRange, Boolean, Int32\[\], TSortOrder\[\], IComparer, TSortFormulaMode\)](#excelfilesorttxlscellrange-boolean-int32-tsortorder-icomparer-tsortformulamode)

# ExcelFile\.Sort\(TXlsCellRange, Boolean, Int32\[\], TSortOrder\[\], IComparer\)
Sorts a range on the current sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void Sort(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> Range, Boolean ByRows, Int32[] Keys, <a href="../TSortOrder.md">TSortOrder</a>[] SortOrder, IComparer Comparer)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range to sort\. It must not include headers\.|
||**ByRows**|Boolean|If true, rows will be sorted\. If false, columns will\.|
||**Keys**|Int32\[\]|An array of integers indicating the columns or rows you want to use for sorting\. Note that this number is absolute, for example column 1 always means column "A" no matter if the range we are sorting begins at column "B"\.<br />A null array means sort by the first column or row, then by the second, etc\. up to 8 entries\.|
||**SortOrder**|[TSortOrder](../TSortOrder.md)\[\]|An array of flags indicating whether to sort ascending or descending for each Key\. If null, all sorts will be ascending\. If not null and the array size is less than the size of the "Keys" parameter, all missing entries are assumed to be Ascending\.|
||**Comparer**|IComparer|Comparer to create a custom way to compare the different items\. Set it to null to use default ordering\.|


## Examples

To sort the range of cells from B7 to D100, on columns B Ascending and C Descending:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Sort</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TXlsCellRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"B7:D100"</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#008000;--shiki-dark:#6A9955">//To sort the full sheet, you can pass null here.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#008000;--shiki-dark:#6A9955">//Normally we want to sort the rows in the range. But we might want to sort columns and we can do it by setting this to false.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        new</span><span style="color:#0000FF;--shiki-dark:#569CD6"> int</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] { </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span><span style="color:#008000;--shiki-dark:#6A9955">// Sort by columns B and C (2 and 3)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] { </span><span style="color:#001080;--shiki-dark:#9CDCFE">TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Ascending</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Descending</span><span style="color:#000000;--shiki-dark:#D4D4D4"> }, </span><span style="color:#008000;--shiki-dark:#6A9955">//Sort column B ascending, column C descending. If you want to sort everything in ascending order, just set this to null.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        null</span><span style="color:#008000;--shiki-dark:#6A9955"> // Use the standard comparer.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        );</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.Sort\(TXlsCellRange, Boolean, Int32\[\], TSortOrder\[\], IComparer, TSortFormulaMode\)
Sorts a range on the current sheet\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void Sort(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> Range, Boolean ByRows, Int32[] Keys, <a href="../TSortOrder.md">TSortOrder</a>[] SortOrder, IComparer Comparer, <a href="../TSortFormulaMode.md">TSortFormulaMode</a> SortFormulaMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**Range**|[TXlsCellRange](../TXlsCellRange/index.md)|Range to sort\. It must not include headers\.|
||**ByRows**|Boolean|If true, rows will be sorted\. If false, columns will\.|
||**Keys**|Int32\[\]|An array of integers indicating the columns or rows you want to use for sorting\. Note that this number is absolute, for example column 1 always means column "A" no matter if the range we are sorting begins at column "B"\.<br />A null array means sort by the first column or row, then by the second, etc\. up to 8 entries\.|
||**SortOrder**|[TSortOrder](../TSortOrder.md)\[\]|An array of flags indicating whether to sort ascending or descending for each Key\. If null, all sorts will be ascending\. If not null and the array size is less than the size of the "Keys" parameter, all missing entries are assumed to be Ascending\.|
||**Comparer**|IComparer|Comparer to create a custom way to compare the different items\. Set it to null to use default ordering\.|
||**SortFormulaMode**|[TSortFormulaMode](../TSortFormulaMode.md)|Defines how formulas in the file will be changed when sorting\.|


## Examples

To sort the range of cells from B7 to D100, on columns B Ascending and C Descending using [TSortFormulaMode.ExcelLike](../TSortFormulaMode.md):

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">Sort</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#0000FF;--shiki-dark:#569CD6">new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TXlsCellRange</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#A31515;--shiki-dark:#CE9178">"B7:D100"</span><span style="color:#000000;--shiki-dark:#D4D4D4">), </span><span style="color:#008000;--shiki-dark:#6A9955">//To sort the full sheet, you can pass null here.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        true</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#008000;--shiki-dark:#6A9955">//Normally we want to sort the rows in the range. But we might want to sort columns and we can do it by setting this to false.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        new</span><span style="color:#0000FF;--shiki-dark:#569CD6"> int</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] { </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">3</span><span style="color:#000000;--shiki-dark:#D4D4D4"> },</span><span style="color:#008000;--shiki-dark:#6A9955">// Sort by columns B and C (2 and 3)</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        new</span><span style="color:#267F99;--shiki-dark:#4EC9B0"> TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">[] { </span><span style="color:#001080;--shiki-dark:#9CDCFE">TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Ascending</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">TSortOrder</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">Descending</span><span style="color:#000000;--shiki-dark:#D4D4D4"> }, </span><span style="color:#008000;--shiki-dark:#6A9955">//Sort column B ascending, column C descending. If you want to sort everything in ascending order, just set this to null.</span></span>
<span class="line"><span style="color:#0000FF;--shiki-dark:#569CD6">        null</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#008000;--shiki-dark:#6A9955">// Use the standard comparer.</span></span>
<span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">        TSortFormulaMode</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#001080;--shiki-dark:#9CDCFE">ExcelLike</span><span style="color:#008000;--shiki-dark:#6A9955"> //Excel-like is faster, but won't change formulas outside the range being sorted.</span></span>
<span class="line"><span style="color:#000000;--shiki-dark:#D4D4D4">        );</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)

