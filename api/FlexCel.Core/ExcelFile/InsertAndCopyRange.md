---
uid: ExcelFile.InsertAndCopyRange
description: ExcelFile.InsertAndCopyRange
---

# ExcelFile\.InsertAndCopyRange Method

## Overloads

* [ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode\)](#excelfileinsertandcopyrangetxlscellrange-int32-int32-int32-tflxinsertmode)
* [ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode\)](#excelfileinsertandcopyrangetxlscellrange-int32-int32-int32-tflxinsertmode-trangecopymode)
* [ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode, ExcelFile, Int32\)](#excelfileinsertandcopyrangetxlscellrange-int32-int32-int32-tflxinsertmode-trangecopymode-excelfile-int32)
* [ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode, ExcelFile, Int32, TExcelObjectList\)](#excelfileinsertandcopyrangetxlscellrange-int32-int32-int32-tflxinsertmode-trangecopymode-excelfile-int32-texcelobjectlist)

# ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode\)
Inserts and/or copies a range of cells from one place to another\.

This method is one of the most important on FlexCel API, and it allows you to copy ranges of cells from one place to another, adapting the formulas, images and everything as Excel would do it\.


## Remarks

This overload is useful for inserting and copying in the same sheet\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void InsertAndCopyRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> sourceRange, Int32 destRow, Int32 destCol, Int32 destCount, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceRange**|[TXlsCellRange](../TXlsCellRange/index.md)|The range of cells you want to copy\. If you specify full rows, they will be copied with Row format information and size\. If you copy just a part of a row, Row format will not be copied\.<br />The same applies to columns\. The only way to copy **all** row and columns, is to specify the full \(A:IV\) range\.|
||**destRow**|Int32|Destination row where the cells will be copied\.|
||**destCol**|Int32|Destination column where the cells will be copied\.|
||**destCount**|Int32|Number of times the sourceRange will be copied at \(desRow, destCol\)\.<br />If you make for example destCount=2, sourceRange will be copied 2 times at \(destRow, destCol\)|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the cells on destination will be inserted\. They can shift down or left\.<br />Specifying Row or Col as mode is equivalent to specify a sourceRange including full rows or columns respectively\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode\)
Inserts and/or copies a range of cells from one place to another\.

This method is one of the most important on FlexCel API, and it allows you to copy ranges of cells from one place to another, adapting the formulas, images and everything as Excel would do it\.


## Remarks

This overload version is useful for **inserting** only and not copying\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void InsertAndCopyRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> sourceRange, Int32 destRow, Int32 destCol, Int32 destCount, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, <a href="../TRangeCopyMode.md">TRangeCopyMode</a> copyMode)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceRange**|[TXlsCellRange](../TXlsCellRange/index.md)|The range of cells you want to copy\. If you specify full rows, they will be copied with Row format information and size\. If you copy just a part of a row, Row format will not be copied\.<br />The same applies to columns\. The only way to copy **all** row and columns, is to specify the full \(A:IV\) range\.|
||**destRow**|Int32|Destination row where the cells will be copied\.|
||**destCol**|Int32|Destination column where the cells will be copied\.|
||**destCount**|Int32|Number of times the sourceRange will be copied at \(desRow, destCol\)\.<br />If you make for example destCount=2, sourceRange will be copied 2 times at \(destRow, destCol\)|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the cells on destination will be inserted\. They can shift down or left\.<br />Specifying Row or Col as mode is equivalent to specify a sourceRange including full rows or columns respectively\.|
||**copyMode**|[TRangeCopyMode](../TRangeCopyMode.md)|Which cells on sourceRange will be copied\. If you intend to replace values on the copied cells, you might specify OnlyFormulas\. If you just want to **insert** cells and not copy, specify None\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode, ExcelFile, Int32\)
Inserts and/or copies a range of cells from one place to another\.

This method is one of the most important on FlexCel API, and it allows you to copy ranges of cells from one place to another, adapting the formulas, images and everything as Excel would do it\.


## Remarks

This overload is useful for **copying from another file\.** It is not as fast or complete as the other overloaded versions because it has to do a lot of transforms on the data\. But it is very useful anyway\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void InsertAndCopyRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> sourceRange, Int32 destRow, Int32 destCol, Int32 destCount, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, <a href="../TRangeCopyMode.md">TRangeCopyMode</a> copyMode, <a href="../ExcelFile/index.md">ExcelFile</a> sourceWorkbook, Int32 sourceSheet)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceRange**|[TXlsCellRange](../TXlsCellRange/index.md)|The range of cells you want to copy\. If you specify full rows, they will be copied with Row format information and size\. If you copy just a part of a row, Row format will not be copied\.<br />The same applies to columns\. The only way to copy **all** row and columns, is to specify the full \(A:IV\) range\.|
||**destRow**|Int32|Destination row where the cells will be copied\.|
||**destCol**|Int32|Destination column where the cells will be copied\.|
||**destCount**|Int32|Number of times the sourceRange will be copied at \(desRow, destCol\)\.<br />If you make for example destCount=2, sourceRange will be copied 2 times at \(destRow, destCol\)|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the cells on destination will be inserted\. They can shift down or left\.<br />Specifying Row or Col as mode is equivalent to specify a sourceRange including full rows or columns respectively\.|
||**copyMode**|[TRangeCopyMode](../TRangeCopyMode.md)|Which cells on sourceRange will be copied\. If you intend to replace values on the copied cells, you might specify OnlyFormulas\. If you just want to **insert** cells and not copy, specify None\.|
||**sourceWorkbook**|[ExcelFile](../ExcelFile/index.md)|Workbook from where we are copying the cells\. This might be the same workbook, and you would by copying from another sheet\.|
||**sourceSheet**|Int32|Sheet index on the source workbook\. If sourceWorkbook is the same instance as this, and sourceSheet is the active sheet on the instance, this method is equivalent to the simpler overloaded version\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.InsertAndCopyRange\(TXlsCellRange, Int32, Int32, Int32, TFlxInsertMode, TRangeCopyMode, ExcelFile, Int32, TExcelObjectList\)
Inserts and/or copies a range of cells from one place to another\.

This method is one of the most important on FlexCel API, and it allows you to copy ranges of cells from one place to another, adapting the formulas, images and everything as Excel would do it\.


## Remarks

This overload is useful for **copying from another file\.** It is not as fast or complete as the other overloaded versions because it has to do a lot of transforms on the data\. But it is very useful anyway\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void InsertAndCopyRange(<a href="../TXlsCellRange/index.md">TXlsCellRange</a> sourceRange, Int32 destRow, Int32 destCol, Int32 destCount, <a href="../TFlxInsertMode.md">TFlxInsertMode</a> insertMode, <a href="../TRangeCopyMode.md">TRangeCopyMode</a> copyMode, <a href="../ExcelFile/index.md">ExcelFile</a> sourceWorkbook, Int32 sourceSheet, <a href="../TExcelObjectList/index.md">TExcelObjectList</a> ObjectsInRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sourceRange**|[TXlsCellRange](../TXlsCellRange/index.md)|The range of cells you want to copy\. If you specify full rows, they will be copied with Row format information and size\. If you copy just a part of a row, Row format will not be copied\.<br />The same applies to columns\. The only way to copy **all** row and columns, is to specify the full \(A:IV\) range\.|
||**destRow**|Int32|Destination row where the cells will be copied\.|
||**destCol**|Int32|Destination column where the cells will be copied\.|
||**destCount**|Int32|Number of times the sourceRange will be copied at \(desRow, destCol\)\.<br />If you make for example destCount=2, sourceRange will be copied 2 times at \(destRow, destCol\)|
||**insertMode**|[TFlxInsertMode](../TFlxInsertMode.md)|How the cells on destination will be inserted\. They can shift down or left\.<br />Specifying Row or Col as mode is equivalent to specify a sourceRange including full rows or columns respectively\.|
||**copyMode**|[TRangeCopyMode](../TRangeCopyMode.md)|Which cells on sourceRange will be copied\. If you intend to replace values on the copied cells, you might specify OnlyFormulas\. If you just want to **insert** cells and not copy, specify None\.|
||**sourceWorkbook**|[ExcelFile](../ExcelFile/index.md)|Workbook from where we are copying the cells\. This might be the same workbook, and you would by copying from another sheet\.|
||**sourceSheet**|Int32|Sheet index on the source workbook\. If sourceWorkbook is the same instance as this, and sourceSheet is the active sheet on the instance, this method is equivalent to the simpler overloaded version\.|
||**ObjectsInRange**|[TExcelObjectList](../TExcelObjectList/index.md)|Returns the objects that are in the range to be copied\. This is an optimization so you don't have to find those objects again\. Set it to null to not return any objects|


## See also

* [ExcelFile](../ExcelFile/index.md)

