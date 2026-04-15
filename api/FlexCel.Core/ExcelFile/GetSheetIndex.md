---
uid: ExcelFile.GetSheetIndex
description: ExcelFile.GetSheetIndex
---

# ExcelFile\.GetSheetIndex Method

## Overloads

* [ExcelFile\.GetSheetIndex\(String\)](#excelfilegetsheetindexstring)
* [ExcelFile\.GetSheetIndex\(String, Boolean\)](#excelfilegetsheetindexstring-boolean)

# ExcelFile\.GetSheetIndex\(String\)
Finds a sheet name on the workbook and returns its index\.
If it doesn't find the sheet it will raise an exception\.
See [GetSheetIndex\(String, Boolean\)](GetSheetIndex.md#excelfilegetsheetindexstring-boolean) for a method that will not throw an exception\.
To change the active sheet by the name, use [ActiveSheetByName](ActiveSheetByName.md)\. See also [GetSheetName](GetSheetName.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Int32 GetSheetIndex(String sheetName)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheetName**|String|Sheet you want to find\.|


## Returns

The sheet index \(1\-based\) if the sheet exists, or throws an Exception otherwise\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.GetSheetIndex\(String, Boolean\)
Finds a sheet name on the workbook and returns its index\.
Depending on the "throwException" parameter, this method will raise an exception or return \-1 if the sheet does not exist\.
To change the active sheet by the name, use [ActiveSheetByName](ActiveSheetByName.md)\. See also [GetSheetName](GetSheetName.md)

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Int32 GetSheetIndex(String sheetName, Boolean throwException)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheetName**|String|Sheet you want to find\.|
||**throwException**|Boolean|When sheetName does not exist, having throwException = true will raise an Exception\. throwException = false will  return \-1 if the sheet is not found\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

