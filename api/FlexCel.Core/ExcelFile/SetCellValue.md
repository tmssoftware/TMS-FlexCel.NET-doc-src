---
uid: ExcelFile.SetCellValue
description: ExcelFile.SetCellValue
---

# ExcelFile\.SetCellValue Method

## Overloads

* [ExcelFile\.SetCellValue\(String, Object\)](#excelfilesetcellvaluestring-object)
* [ExcelFile\.SetCellValue\(Int32, Int32, Object\)](#excelfilesetcellvalueint32-int32-object)
* [ExcelFile\.SetCellValue\(Int32, Int32, Object, Int32\)](#excelfilesetcellvalueint32-int32-object-int32)
* [ExcelFile\.SetCellValue\(Int32, Int32, Int32, Object, Int32\)](#excelfilesetcellvalueint32-int32-int32-object-int32)

# ExcelFile\.SetCellValue\(String, Object\)
Sets a cell value given a cell reference\. While this is normally not needed because you can use [TCellAddress](../TCellAddress/index.md) to convert  the cell reference to row and column and then use a standard SetCellValue call, it can be handy if you know the cell reference \(like AX42\) and want a fast way to set the value of the cell\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellValue(String cellRef, Object value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cellRef**|String|Cell reference in A1 notation\. Something like A3, or Sheet1\!$B$5 can be used here\.|
||**value**|Object|Value to set\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellValue\(Int32, Int32, Object\)
Sets the value on a cell\.


## Remarks

This method will enter the datatype of the object you pass to it\. For example, if you set value="1" the string "1" will be entered on the cell\. To convert a string to the best representation \(on this case a number\), use [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32)\.
To enter a HTML formatted string, use [SetCellFromHtml\(Int32, Int32, String, Int32\)](SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellValue(Int32 row, Int32 col, Object value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row, 1 based\.|
||**col**|Int32|Column, 1 based\.|
||**value**|Object|Value to set\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellValue\(Int32, Int32, Object, Int32\)
Sets the value and format on a cell\.


## Remarks

This method will enter the datatype of the object you pass to it\. For example, if you set value="1" the string "1" will be entered on the cell\. To convert a string to the best representation \(on this case a number\), use [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32) To enter a HTML formatted string, use [SetCellFromHtml\(Int32, Int32, String, Int32\)](SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellValue(Int32 row, Int32 col, Object value, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Row, 1 based\.|
||**col**|Int32|Column, 1 based\.|
||**value**|Object|Value to set\.|
||**XF**|Int32|Format to Set\. You normally get this number with [AddFormat](AddFormat.md) function\. Use \-1 to keep format unchanged\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellValue\(Int32, Int32, Int32, Object, Int32\)
Sets the value on a cell\.


## Remarks

This method will enter the datatype of the object you pass to it\. For example, if you set value="1" the string "1" will be entered on the cell\. To convert a string to the best representation \(on this case a number\), use [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32)\.
To enter a HTML formatted string, use [SetCellFromHtml\(Int32, Int32, String, Int32\)](SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellValue(Int32 sheet, Int32 row, Int32 col, Object value, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet number, 1 based|
||**row**|Int32|Row, 1 based\.|
||**col**|Int32|Column, 1 based\.|
||**value**|Object|Value to set\.|
||**XF**|Int32|Format to Set\. You normally get this number with [AddFormat](AddFormat.md) function\. Use \-1 to keep format unchanged\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

