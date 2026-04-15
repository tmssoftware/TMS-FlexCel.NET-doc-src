---
uid: XlsFile.CellMergedBounds
description: XlsFile.CellMergedBounds
---

# XlsFile\.CellMergedBounds Method

Merged Range where the cell is\.


## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override <a href="../../FlexCel.Core/TXlsCellRange/index.md">TXlsCellRange</a> CellMergedBounds(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row Index \(1 based\)|
||**col**|Int32|Column Index \(1 based\)|


## Returns

The range where the cell is

## Examples

If you have a merged cell in range A1: B2, calling CellMergedBounds on any of the cells: A1, B1, A2, B2 will return A1:B2\.


## See also

* [XlsFile](../XlsFile/index.md)
* [ExcelFile.MergeCells](../../FlexCel.Core/ExcelFile/MergeCells.md)
* [ExcelFile.UnMergeCells](../../FlexCel.Core/ExcelFile/UnMergeCells.md)
* [ExcelFile.CellMergedListCount](../../FlexCel.Core/ExcelFile/CellMergedListCount.md)
* [ExcelFile.CellMergedList](../../FlexCel.Core/ExcelFile/CellMergedList.md)

