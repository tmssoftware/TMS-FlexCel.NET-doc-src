---
uid: ExcelFile.AutofitMarkedRowsAndCols
description: ExcelFile.AutofitMarkedRowsAndCols
---

# ExcelFile\.AutofitMarkedRowsAndCols Method

## Overloads

* [ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double\)](#excelfileautofitmarkedrowsandcolsboolean-boolean-double)
* [ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double, Int32, Int32, Int32, Int32, Int32\)](#excelfileautofitmarkedrowsandcolsboolean-boolean-double-int32-int32-int32-int32-int32)
* [ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double, Int32, Int32, Int32, Int32, Int32, TAutofitMerged\)](#excelfileautofitmarkedrowsandcolsboolean-boolean-double-int32-int32-int32-int32-int32-tautofitmerged)

# ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double\)
Autofits all the rows and columns on a sheet that have been previously marked with the [MarkRowForAutofit\(Int32, Boolean, Double\)](MarkRowForAutofit.md#excelfilemarkrowforautofitint32-boolean-double)  and [MarkColForAutofit\(Int32, Boolean, Double\)](MarkColForAutofit.md#excelfilemarkcolforautofitint32-boolean-double) methods\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AutofitMarkedRowsAndCols(Boolean keepSizesAutomatic, Boolean ignoreStringsOnColumnFit, Double adjustment)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**keepSizesAutomatic**|Boolean|When true, no modifications will be done to the "autofit" status of the rows\. When false, all rows will be marked as "no autofit", so when you open this file in Excel it will not be resized by Excel, and the sizes when printing/export to PDF from Excel will be the same as FlexCel, even when some cells might appear "cut" when printing on Excel\.<br />|
||**ignoreStringsOnColumnFit**|Boolean|When true, cells containing strings will not be autofitted\.|
||**adjustment**|Double|You will normally want to set this parameter to 1, which means that autofit will be made with standard measurements\.<br />If you set it to for example 1\.1, then columns and rows will be adjusted to 110% percent of what their calculated width and height was\.<br />Use this parameter to fine\-tune autofiting, if for example columns are too small when opening the file in Excel\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double, Int32, Int32, Int32, Int32, Int32\)
Autofits all the rows and columns on a sheet that have been previously marked with the [MarkRowForAutofit\(Int32, Boolean, Double\)](MarkRowForAutofit.md#excelfilemarkrowforautofitint32-boolean-double)  and [MarkColForAutofit\(Int32, Boolean, Double\)](MarkColForAutofit.md#excelfilemarkcolforautofitint32-boolean-double) methods\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void AutofitMarkedRowsAndCols(Boolean keepSizesAutomatic, Boolean ignoreStringsOnColumnFit, Double adjustment, Int32 adjustmentFixed, Int32 minHeight, Int32 maxHeight, Int32 minWidth, Int32 maxWidth)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**keepSizesAutomatic**|Boolean|When true, no modifications will be done to the "autofit" status of the rows\. When false, all rows will be marked as "no autofit", so when you open this file in Excel it will not be resized by Excel, and the sizes when printing/export to PDF from Excel will be the same as FlexCel, even when some cells might appear "cut" when printing on Excel\.<br />|
||**ignoreStringsOnColumnFit**|Boolean|When true, cells containing strings will not be autofitted\.|
||**adjustment**|Double|You will normally want to set this parameter to 1, which means that autofit will be made with standard measurements\.<br />If you set it to for example 1\.1, then columns and rows will be adjusted to 110% percent of what their calculated width and height was\.<br />Use this parameter to fine\-tune autofiting, if for example columns are too small when opening the file in Excel\.|
||**adjustmentFixed**|Int32|You will normally set this parameter to 0, which means standard autofit\. If you set it to a value, the row will be made larger by that amount from the calculated autofit\. Different from the "adjustment" parameter, this parameter adds a fixed size to the row and not a percentage\. The final size of the row will be:  FinalSize = CalulatedAutoFit \* adjustment \+ adjusmentFixed|
||**minHeight**|Int32|Minimum final height for the row to autofit\. If the calculated value is less than minHeight, row size will be set to minHeight\.<br /><br />A negative value on minHeight means the row size will be no smaller than the original height\.|
||**maxHeight**|Int32|Maximum final height for the row to autofit\. If the calculated value is more than maxHeight, row size will be set to maxHeight\.<br /><br />maxHeight = 0 means no maxHeight\.<br /><br />A negative value on maxHeight means the row size will be no bigger than the original height\.<br />|
||**minWidth**|Int32|Minimum final width for the column to autofit\. If the calculated value is less than minWidth, column size will be set to minWidth\.<br /><br />A negative value on minWidth means the column size will be no smaller than the original width\.|
||**maxWidth**|Int32|Maximum final width for the column to autofit\. If the calculated value is more than maxWidth, column size will be set to maxWidth\.<br /><br />maxWidth = 0 means no maxWidth\.<br /><br />A negative value on maxWidth means the column size will be no bigger than the original width\.<br />|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.AutofitMarkedRowsAndCols\(Boolean, Boolean, Double, Int32, Int32, Int32, Int32, Int32, TAutofitMerged\)
Autofits all the rows and columns on a sheet that have been previously marked with the [MarkRowForAutofit\(Int32, Boolean, Double\)](MarkRowForAutofit.md#excelfilemarkrowforautofitint32-boolean-double)  and [MarkColForAutofit\(Int32, Boolean, Double\)](MarkColForAutofit.md#excelfilemarkcolforautofitint32-boolean-double) methods\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void AutofitMarkedRowsAndCols(Boolean keepSizesAutomatic, Boolean ignoreStringsOnColumnFit, Double adjustment, Int32 adjustmentFixed, Int32 minHeight, Int32 maxHeight, Int32 minWidth, Int32 maxWidth, <a href="../TAutofitMerged.md">TAutofitMerged</a> autofitMerged)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**keepSizesAutomatic**|Boolean|When true, no modifications will be done to the "autofit" status of the rows\. When false, all rows will be marked as "no autofit", so when you open this file in Excel it will not be resized by Excel, and the sizes when printing/export to PDF from Excel will be the same as FlexCel, even when some cells might appear "cut" when printing on Excel\.<br />|
||**ignoreStringsOnColumnFit**|Boolean|When true, cells containing strings will not be autofitted\.|
||**adjustment**|Double|You will normally want to set this parameter to 1, which means that autofit will be made with standard measurements\.<br />If you set it to for example 1\.1, then columns and rows will be adjusted to 110% percent of what their calculated width and height was\.<br />Use this parameter to fine\-tune autofiting, if for example columns are too small when opening the file in Excel\.|
||**adjustmentFixed**|Int32|You will normally set this parameter to 0, which means standard autofit\. If you set it to a value, the row will be made larger by that amount from the calculated autofit\. Different from the "adjustment" parameter, this parameter adds a fixed size to the row and not a percentage\. The final size of the row will be:  FinalSize = CalulatedAutoFit \* adjustment \+ adjusmentFixed|
||**minHeight**|Int32|Minimum final height for the row to autofit\. If the calculated value is less than minHeight, row size will be set to minHeight\.<br /><br />A negative value on minHeight means the row size will be no smaller than the original height\.|
||**maxHeight**|Int32|Maximum final height for the row to autofit\. If the calculated value is more than maxHeight, row size will be set to maxHeight\.<br /><br />maxHeight = 0 means no maxHeight\.<br /><br />A negative value on maxHeight means the row size will be no bigger than the original height\.<br />|
||**minWidth**|Int32|Minimum final width for the column to autofit\. If the calculated value is less than minWidth, column size will be set to minWidth\.<br /><br />A negative value on minWidth means the column size will be no smaller than the original width\.|
||**maxWidth**|Int32|Maximum final width for the column to autofit\. If the calculated value is more than maxWidth, column size will be set to maxWidth\.<br /><br />maxWidth = 0 means no maxWidth\.<br /><br />A negative value on maxWidth means the column size will be no bigger than the original width\.<br />|
||**autofitMerged**|[TAutofitMerged](../TAutofitMerged.md)|Specifies which row in a merged cell using more than one row, or which column in a merged cell with more than one column will be used to autofit the merged cell\.<br />If you don't specify this parameter, it will be the last row or column in the merged range\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

