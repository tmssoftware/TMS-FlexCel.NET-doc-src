---
uid: ExcelFile.DeleteRange
description: ExcelFile.DeleteRange
---

# ExcelFile\.DeleteRange Method

## Overloads

* [ExcelFile\.DeleteRange\(TXlsCellRange, TFlxInsertMode\)](#excelfiledeleterangetxlscellrange-tflxinsertmode)
* [ExcelFile\.DeleteRange\(Int32, Int32, TXlsCellRange, TFlxInsertMode\)](#excelfiledeleterangeint32-int32-txlscellrange-tflxinsertmode)
* [ExcelFile\.DeleteRange\(Int32, Int32, TXlsCellRange, TFlxInsertMode, Boolean\)](#excelfiledeleterangeint32-int32-txlscellrange-tflxinsertmode-boolean)

# ExcelFile\.DeleteRange\(TXlsCellRange, TFlxInsertMode\)
Deletes a range of cells, and moves all cells below up or all cells to the right left, depending on the insert mode\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> cellRange, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cellRange**|[TXlsCellRange](../TXlsCellRange/index.md)|Range of cells to delete\.|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|Mode of deletion\. Note that Row and Col are equivalent to ShiftRight and ShiftDown with a  cell range of full rows or cols respectively\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.DeleteRange\(Int32, Int32, TXlsCellRange, TFlxInsertMode\)
Deletes a range of cells, and moves all cells below up or all cells to the right left, depending on the insert mode\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void DeleteRange(Int32 sheet1, Int32 sheet2, <a href="../TXlsCellRange/index.md">TXlsCellRange</a> cellRange, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet1**|Int32|First sheet where to delete cells\.|
||**sheet2**|Int32|Last sheet where to delete cells\.|
||**cellRange**|[TXlsCellRange](../TXlsCellRange/index.md)|Range of cells to delete\.|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|Mode of deletion\. Note that Row and Col are equivalent to ShiftRight and ShiftDown with a  cell range of full rows or cols respectively\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.DeleteRange\(Int32, Int32, TXlsCellRange, TFlxInsertMode, Boolean\)
Deletes a range of cells, and moves all cells below up or all cells to the right left, depending on the insert mode\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void DeleteRange(Int32 sheet1, Int32 sheet2, <a href="../TXlsCellRange/index.md">TXlsCellRange</a> cellRange, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, Boolean removeFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet1**|Int32|First sheet where to delete cells\.|
||**sheet2**|Int32|Last sheet where to delete cells\.|
||**cellRange**|[TXlsCellRange](../TXlsCellRange/index.md)|Range of cells to delete\.|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|Mode of deletion\. Note that Row and Col are equivalent to ShiftRight and ShiftDown with a  cell range of full rows or cols respectively\.|
||**removeFormats**|Boolean|If true, both formatting and data will be removed from the range, when clearing a range\.<br />This parameter has no effect if insertmode isn't one of the "none" options, because if it isn't the full range will move up or left\.<br />|


## See also

* [ExcelFile](../ExcelFile/index.md)

