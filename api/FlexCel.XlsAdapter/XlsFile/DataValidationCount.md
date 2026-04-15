---
uid: XlsFile.DataValidationCount
description: XlsFile.DataValidationCount
---

# XlsFile\.DataValidationCount Property

Returns the number of DataValidation structures in the active sheet\.
There are 2 ways you can access the data validation information on a sheet:
1. If you know the row and column where you want to look, you can use [ExcelFile.GetDataValidation\(Int32, Int32\)](../../FlexCel.Core/ExcelFile/GetDataValidation.md#excelfilegetdatavalidationint32-int32) to return the data validation in the cell\.
2. If you want to find out all data validation structures in the sheet, you can use [ExcelFile.DataValidationCount](../../FlexCel.Core/ExcelFile/DataValidationCount.md),  [ExcelFile.GetDataValidationInfo](../../FlexCel.Core/ExcelFile/GetDataValidationInfo.md) and [ExcelFile.GetDataValidationRanges](../../FlexCel.Core/ExcelFile/GetDataValidationRanges.md) to loop over all existing data validations\.




## Syntax

**Namespace:** [FlexCel.XlsAdapter](../index.md)

<pre><code class="lang-cs hljs">public override Int32 DataValidationCount { get; }</code></pre>

## See also

* [XlsFile](../XlsFile/index.md)

