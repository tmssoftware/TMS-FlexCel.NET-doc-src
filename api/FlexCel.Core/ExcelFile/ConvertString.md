---
uid: ExcelFile.ConvertString
description: ExcelFile.ConvertString
---

# ExcelFile\.ConvertString Method

## Overloads

* [ExcelFile\.ConvertString\(TRichString, Int32\)](#excelfileconvertstringtrichstring-int32)
* [ExcelFile\.ConvertString\(TRichString, Int32, String\[\]\)](#excelfileconvertstringtrichstring-int32-string)

# ExcelFile\.ConvertString\(TRichString, Int32\)
Converts a string into the best datatype \(a boolean, a number, etc\)

## Remarks

See [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32) for more information\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public Object ConvertString(<a href="../TRichString/index.md">TRichString</a> value, ref Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TRichString](../TRichString/index.md)|RichString to convert\.|
|ref|**XF**|Int32|XF of the cell\. It might be modified, for example, if you are entering a date\.|


## Returns

value converted to the best datatype\.

## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.ConvertString\(TRichString, Int32, String\[\]\)
Converts a string into the best datatype \(a boolean, a number, etc\)

## Remarks

See [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32) for more information\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract Object ConvertString(<a href="../TRichString/index.md">TRichString</a> value, ref Int32 XF, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**value**|[TRichString](../TRichString/index.md)|RichString to convert\.|
|ref|**XF**|Int32|XF of the cell\. It might be modified, for example, if you are entering a date\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## Returns

value converted to the best datatype\.

## See also

* [ExcelFile](../ExcelFile/index.md)

