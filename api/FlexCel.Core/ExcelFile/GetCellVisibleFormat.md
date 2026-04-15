---
uid: ExcelFile.GetCellVisibleFormat
description: ExcelFile.GetCellVisibleFormat
---

# ExcelFile\.GetCellVisibleFormat Method

## Overloads

* [ExcelFile\.GetCellVisibleFormat\(Int32, Int32\)](#excelfilegetcellvisibleformatint32-int32)
* [ExcelFile\.GetCellVisibleFormat\(Int32, Int32, Int32\)](#excelfilegetcellvisibleformatint32-int32-int32)

# ExcelFile\.GetCellVisibleFormat\(Int32, Int32\)
Cell Format for a given cell, including the format of the row and the column\.


## Remarks

This might return format even if the cell is empty, if the column or the row have format\.
For the real format of the cell, see [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 GetCellVisibleFormat(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

XF for the cell

## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [GetCellVisibleFormatDef\(Int32, Int32\)](GetCellVisibleFormatDef.md#excelfilegetcellvisibleformatdefint32-int32)

# ExcelFile\.GetCellVisibleFormat\(Int32, Int32, Int32\)
Cell Format for a given cell, including the format of the row and the column\.


## Remarks

This might return format even if the cell is empty, if the column or the row have format\.
For the real format of the cell, see [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 GetCellVisibleFormat(Int32 sheet, Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet index \(1 based\)|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

XF for the cell

## See also

* [ExcelFile](../ExcelFile/index.md)
* [AddFormat](AddFormat.md)
* [SetCellFormat\(Int32, Int32, Int32\)](SetCellFormat.md#excelfilesetcellformatint32-int32-int32)
* [GetFormat](GetFormat.md)
* [GetCellFormat\(Int32, Int32\)](GetCellFormat.md#excelfilegetcellformatint32-int32)
* [GetCellVisibleFormatDef\(Int32, Int32\)](GetCellVisibleFormatDef.md#excelfilegetcellvisibleformatdefint32-int32)

