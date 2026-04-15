---
uid: XlsFile.SetCellFormat
description: XlsFile.SetCellFormat
---

# XlsFile\.SetCellFormat Method

## Overloads

* [XlsFile\.SetCellFormat\(Int32, Int32, Int32\)](#xlsfilesetcellformatint32-int32-int32)
* [XlsFile\.SetCellFormat\(Int32, Int32, Int32, Int32, Int32\)](#xlsfilesetcellformatint32-int32-int32-int32-int32)
* [XlsFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat, Boolean\)](#xlsfilesetcellformatint32-int32-int32-int32-tflxformat-tflxapplyformat-boolean)

# XlsFile\.SetCellFormat\(Int32, Int32, Int32\)
Sets the Cell format \(XF\) on a given cell\.
You can create new formats using the  [ExcelFile.AddFormat](../../FlexCel.Core/ExcelFile/AddFormat.md) function\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCellFormat(Int32 row, Int32 col, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row index of the cell \(1 based\)|
||**col**|Int32|Column index of the cell \(1 based\)|
||**XF**|Int32|XF Format index\. See ['Cell formats' in the Api Developer Guide](xref:ApiDeveloperGuide#cell-formats)\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.GetCellFormat\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetCellFormat.md#excelfilegetcellformatint32-int32)
* [ExcelFile.AddFormat](../../FlexCel.Core/ExcelFile/AddFormat.md)

# XlsFile\.SetCellFormat\(Int32, Int32, Int32, Int32, Int32\)
Sets the Cell format \(XF\) on a range of cells\.
You can create new formats using the  [ExcelFile.AddFormat](../../FlexCel.Core/ExcelFile/AddFormat.md) function\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCellFormat(Int32 row1, Int32 col1, Int32 row2, Int32 col2, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**XF**|Int32|XF Format index\. See ['Cell formats' in the Api Developer Guide](xref:ApiDeveloperGuide#cell-formats)\.|


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.GetCellFormat\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetCellFormat.md#excelfilegetcellformatint32-int32)
* [ExcelFile.AddFormat](../../FlexCel.Core/ExcelFile/AddFormat.md)

# XlsFile\.SetCellFormat\(Int32, Int32, Int32, Int32, TFlxFormat, TFlxApplyFormat, Boolean\)
Changes part of the Cell format on a range of cells\. WARNING\! This method is slower than the other SetCellFormat versions, use it only if you do not care about maximum performance or if you just can't use the other SetCellFormat versions\.
This particular version of SetCellFormat has to read the format on each cell, modify it and write it back\.
While still very fast, it is not as fast as just setting the format on a cell\.


## Remarks

You can use this method for example to add a border on the top of a row of cells, keeping the existing font and pattern styles on the range\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override void SetCellFormat(Int32 row1, Int32 col1, Int32 row2, Int32 col2, <a href="../../FlexCel.Core/TFlxFormat/index.md">TFlxFormat</a> newFormat, <a href="../../FlexCel.Core/TFlxApplyFormat/index.md">TFlxApplyFormat</a> applyNewFormat, Boolean exteriorBorders)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row1**|Int32|Row index of the top cell on the range \(1 based\)|
||**col1**|Int32|Column index of the left cell on the range \(1 based\)|
||**row2**|Int32|Row index of the bottom cell on the range \(1 based\)|
||**col2**|Int32|Column index of the right cell on the range \(1 based\)|
||**newFormat**|[TFlxFormat](../../FlexCel.Core/TFlxFormat/index.md)|Format to apply to the cells\.|
||**applyNewFormat**|[TFlxApplyFormat](../../FlexCel.Core/TFlxApplyFormat/index.md)|Indicates which properties of newFormat will be applied to the cells\.|
||**exteriorBorders**|Boolean|When true, the format for the border will be applied only to the outer cells in the range\. This can be useful for example to draw a box around a range of cells, but not drawing borders inside the range\.<br />Other parameters, like the cell background, will still be applied to the full range\.|


## See also

* [XlsFile](../XlsFile/index.md)

