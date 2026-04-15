---
uid: ExcelFile.GetCellFormat
description: ExcelFile.GetCellFormat
---

# ExcelFile\.GetCellFormat Method

## Overloads

* [ExcelFile\.GetCellFormat\(Int32, Int32\)](#excelfilegetcellformatint32-int32)
* [ExcelFile\.GetCellFormat\(Int32, Int32, Int32\)](#excelfilegetcellformatint32-int32-int32)

# ExcelFile\.GetCellFormat\(Int32, Int32\)
Cell Format for a given cell This method gets the Format number \(XF\) of a cell\.
You can create new formats using the  [AddFormat](AddFormat.md) function\.


## Remarks

This method DOES NOT return the format for an empty cell, even if it has a column or a row format\. For the visible format of the cell, see [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetCellFormat(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

XF for the cell\.

## Examples

To copy the format on cell A1 to B2 you should write:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

# ExcelFile\.GetCellFormat\(Int32, Int32, Int32\)
Cell Format for a given cell This method gets the Format number \(XF\) of a cell\.
You can create new formats using the  [AddFormat](AddFormat.md) function\.


## Remarks

This method DOES NOT return the format for an empty cell, even if it has a column or a row format\. For the visible format of the cell, see [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetCellFormat(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)\.|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

XF for the cell\.

## Examples

To copy the format on cell A1 to B2 you should write:

<pre class="shiki shiki-themes light-plus dark-plus" style="background-color:#FFFFFF;--shiki-dark-bg:#1E1E1E;color:#000000;--shiki-dark:#D4D4D4" tabindex="0"><code><span class="line"><span style="color:#001080;--shiki-dark:#9CDCFE">    xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">SetCellFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">2</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#001080;--shiki-dark:#9CDCFE">xls</span><span style="color:#000000;--shiki-dark:#D4D4D4">.</span><span style="color:#795E26;--shiki-dark:#DCDCAA">GetCellFormat</span><span style="color:#000000;--shiki-dark:#D4D4D4">(</span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">, </span><span style="color:#098658;--shiki-dark:#B5CEA8">1</span><span style="color:#000000;--shiki-dark:#D4D4D4">));</span></span>
<span class="line"></span></code></pre>



## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

