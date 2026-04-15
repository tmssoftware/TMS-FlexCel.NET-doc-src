---
uid: ExcelFile.UnMergeCells
description: ExcelFile.UnMergeCells
---

# ExcelFile\.UnMergeCells Method

Unmerges the range of cells\. The coordinates have to be exact, if there is no merged cell with the exact coordinates, nothing will be done\. If you want to unmerge all cells inside a range, use [UnMergeAllCellsInRange](UnMergeAllCellsInRange.md) instead\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void UnMergeCells(Int32 firstRow, Int32 firstCol, Int32 lastRow, Int32 lastCol)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**firstRow**|Int32|First row of the merged cell\.|
||**firstCol**|Int32|First column of the merged cell\.|
||**lastRow**|Int32|Last row of the merged cell\.|
||**lastCol**|Int32|Last column of the merged cell\.|


## See also

* [ExcelFile](../ExcelFile/index.md)
* [CellMergedBounds](CellMergedBounds.md)
* [MergeCells](MergeCells.md)
* [CellMergedListCount](CellMergedListCount.md)
* [CellMergedList](CellMergedList.md)

