---
uid: ExcelFile.SetCellFormat
description: ExcelFile.SetCellFormat
---

# ExcelFile\.SetCellFormat Method

## Overloads

* [ExcelFile\.SetCellFormat\(Int32, Int32, Int32\)](#excelfilesetcellformatint32-int32-int32)
* [ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, Int32\)](#excelfilesetcellformatint32-int32-int32-int32-int32)
* [ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat\)](#excelfilesetcellformatint32-int32-int32-int32-tflxformat-tflxapplyformat)
* [ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](#excelfilesetcellformatint32-int32-int32-int32-tflxformat-tflxapplyformat-boolean)

# ExcelFile\.SetCellFormat\(Int32, Int32, Int32\)
Sets the Cell format \(XF\) on a given cell\.
You can create new formats using the  [AddFormat](AddFormat.md) function\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellFormat(Int32 row, Int32 col, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index of the cell \(1 based\)|
||**col**|Int32|Column index of the cell \(1 based\)|
||**XF**|Int32|XF Format index\. See ['Cell formats' in the Api Developer Guide](xref:ApiDeveloperGuide#cell-formats)\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [AddFormat](AddFormat.md)

# ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, Int32\)
Sets the Cell format \(XF\) on a range of cells\.
You can create new formats using the  [AddFormat](AddFormat.md) function\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellFormat(Int32 row1, Int32 col1, Int32 row2, Int32 col2, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**XF**|Int32|XF Format index\. See ['Cell formats' in the Api Developer Guide](xref:ApiDeveloperGuide#cell-formats)\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [AddFormat](AddFormat.md)

# ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat\)
Changes part of the Cell format on a range of cells\. WARNING\! This method is slower than the other SetCellFormat versions, use it only if you do not care about maximum performance or if you just can't use the other SetCellFormat versions\.
This particular version of SetCellFormat has to read the format on each cell, modify it and write it back\.
While still very fast, it is not as fast as just setting the format on a cell\.


## Remarks

You can use this method for example to add a border on the top of a row of cells, keeping the existing font and pattern styles on the range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFormat(Int32 row1, Int32 col1, Int32 row2, Int32 col2, <a href="../TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**newFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format to apply to the cells\.|
||**applyNewFormat**|[TFlxApplyFormat](../TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat, Boolean\)
Changes part of the Cell format on a range of cells\. WARNING\! This method is slower than the other SetCellFormat versions, use it only if you do not care about maximum performance or if you just can't use the other SetCellFormat versions\.
This particular version of SetCellFormat has to read the format on each cell, modify it and write it back\.
While still very fast, it is not as fast as just setting the format on a cell\.


## Remarks

You can use this method for example to add a border on the top of a row of cells, keeping the existing font and pattern styles on the range\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellFormat(Int32 row1, Int32 col1, Int32 row2, Int32 col2, <a href="../TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat, Boolean exteriorBorders)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**newFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format to apply to the cells\.|
||**applyNewFormat**|[TFlxApplyFormat](../TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|
||**exteriorBorders**|Boolean|When true, the format for the border will be applied only to the outer cells in the range\. This can be useful for example to draw a box around a range of cells, but not drawing borders inside the range\.<br />Other parameters, like the cell background, will still be applied to the full range\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

