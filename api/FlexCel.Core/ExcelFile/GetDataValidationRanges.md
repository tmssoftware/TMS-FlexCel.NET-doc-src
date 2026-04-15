---
uid: ExcelFile.GetDataValidationRanges
description: ExcelFile.GetDataValidationRanges
---

# ExcelFile\.GetDataValidationRanges Method

Returns a list of ranges for which a data validation definition applies\.
There are 2 ways you can access the data validation information on a sheet:
1. If you know the row and column where you want to look, you can use [GetDataValidation\(Int32, Int32\)](GetDataValidation.md#excelfilegetdatavalidationint32-int32) to return the data validation in the cell\.
2. If you want to find out all data validation structures in the sheet, you can use [DataValidationCount](DataValidationCount.md),  [GetDataValidationInfo](GetDataValidationInfo.md) and [GetDataValidationRanges](GetDataValidationRanges.md) to loop over all existing data validations\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract <a href="../TXlsCellRange/index.md">TXlsCellRange</a>[] GetDataValidationRanges(Int32 index)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**index**|Int32|Position in the list of data validations\. \(1 based\)|


## Returns

A list of cell ranges\.

## See also

* [ExcelFile](../ExcelFile/index.md)

