---
uid: ExcelFile.GetDataValidation
description: ExcelFile.GetDataValidation
---

# ExcelFile\.GetDataValidation Method

## Overloads

* [ExcelFile\.GetDataValidation\(Int32, Int32\)](#excelfilegetdatavalidationint32-int32)
* [ExcelFile\.GetDataValidation\(Int32, Int32, TXlsCellRange\)](#excelfilegetdatavalidationint32-int32-txlscellrange)

# ExcelFile\.GetDataValidation\(Int32, Int32\)
Returns the validation information for a specific cell\. If the cell has no Data Validation associated, this method returns null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TDataValidationInfo/index.md">TDataValidationInfo</a> GetDataValidation(Int32 row, Int32 col)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row of the cell \(1 based\)|
||**col**|Int32|Column of the cell \(1 based\)|


## Returns

The data validation for a cell, or null if the cell has no Data Validation associated\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetDataValidation\(Int32, Int32, TXlsCellRange\)
Returns the validation information for a specific cell\. If the cell has no Data Validation associated, this method returns null\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TDataValidationInfo/index.md">TDataValidationInfo</a> GetDataValidation(Int32 row, Int32 col, out <a href="../TXlsCellRange/index.md">TXlsCellRange</a> dvRange)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row of the cell \(1 based\)|
||**col**|Int32|Column of the cell \(1 based\)|
|out|**dvRange**|[TXlsCellRange](../TXlsCellRange/index.md)|Range of cells where the data validation is applied\.|


## Returns

The data validation for a cell, or null if the cell has no Data Validation associated\.

## See also

* [ExcelFile](../ExcelFile/index.md)

