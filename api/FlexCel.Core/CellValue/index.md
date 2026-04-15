---
uid: CellValue
description: CellValue
---

# CellValue Class

Represents a cell, including the row, column and sheet where it was read\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public sealed class CellValue</code></pre>

## Constructors

|Name|Description|
|---|---|
|[CellValue](CellValue.md)|Creates a new CellValue instance\.<br />|


## Properties

|Name|Description|
|---|---|
|[Col](Col.md)|Column where the cell was read\. \(1 based\)|
|[Row](Row.md)|Row where the cell was read\. \(1 based\)|
|[Sheet](Sheet.md)|Sheet where the cell was read\. \(1 based\)|
|[Value](Value.md)|Value of the cell\. The possible objects here are the same as the returned by [ExcelFile.&#8203;Get&#8203;Cell&#8203;Value\(&#8203;&#8203;Int32, Int32, Int32\)](../ExcelFile/GetCellValue.md#excelfilegetcellvalueint32-int32-int32)|
|[XF](XF.md)|Format of the cell\.<br />|


