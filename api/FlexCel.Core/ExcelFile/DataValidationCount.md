---
uid: ExcelFile.DataValidationCount
description: ExcelFile.DataValidationCount
---

# ExcelFile\.DataValidationCount Property

Returns the number of DataValidation structures in the active sheet\.
There are 2 ways you can access the data validation information on a sheet:
1. If you know the row and column where you want to look, you can use [GetDataValidation\(Int32, Int32\)](GetDataValidation.md#excelfilegetdatavalidationint32-int32) to return the data validation in the cell\.
2. If you want to find out all data validation structures in the sheet, you can use [DataValidationCount](DataValidationCount.md),  [GetDataValidationInfo](GetDataValidationInfo.md) and [GetDataValidationRanges](GetDataValidationRanges.md) to loop over all existing data validations\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 DataValidationCount { get; }</code></pre>

## See also

* [ExcelFile](../ExcelFile/index.md)

