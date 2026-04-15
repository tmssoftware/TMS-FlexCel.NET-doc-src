---
uid: ExcelFile.GetCellVisibleFormatDef
description: ExcelFile.GetCellVisibleFormatDef
---

# ExcelFile\.GetCellVisibleFormatDef Method

## Overloads

* [ExcelFile\.GetCellVisibleFormatDef\(Int32, Int32\)](#excelfilegetcellvisibleformatdefint32-int32)
* [ExcelFile\.GetCellVisibleFormatDef\(Int32, Int32, Int32\)](#excelfilegetcellvisibleformatdefint32-int32-int32)

# ExcelFile\.GetCellVisibleFormatDef\(Int32, Int32\)
Cell Format for a given cell, including the format of the row and the column\.


## Remarks

This might return format even if the cell is empty, if the column or the row have format\.
For the real format of the cell, see [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32) This is a shortcut for GetCellVisibleFormat, returning the final Format struct\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TFlxFormat/index.md">TFlxFormat</a> GetCellVisibleFormatDef(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

Format for the cell

## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

# ExcelFile\.GetCellVisibleFormatDef\(Int32, Int32, Int32\)
Cell Format for a given cell, including the format of the row and the column\.


## Remarks

This might return format even if the cell is empty, if the column or the row have format\.
For the real format of the cell, see [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32) This is a shortcut for GetCellVisibleFormat, returning the final Format struct\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TFlxFormat/index.md">TFlxFormat</a> GetCellVisibleFormatDef(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index\. \(1 based\)|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

Format for the cell

## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [GetCellVisibleFormat\(Int32, Int32\)](GetCellVisibleFormat.md#excelfilegetcellvisibleformatint32-int32)

