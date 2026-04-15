---
uid: ExcelFile.SetCellFromString
description: ExcelFile.SetCellFromString
---

# ExcelFile\.SetCellFromString Method

## Overloads

* [ExcelFile\.SetCellFromString\(Int32, Int32, String\)](#excelfilesetcellfromstringint32-int32-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, TRichString\)](#excelfilesetcellfromstringint32-int32-trichstring)
* [ExcelFile\.SetCellFromString\(String, String, String\[\]\)](#excelfilesetcellfromstringstring-string-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, String, String\[\]\)](#excelfilesetcellfromstringint32-int32-string-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, String\[\]\)](#excelfilesetcellfromstringint32-int32-trichstring-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, String, Int32\)](#excelfilesetcellfromstringint32-int32-string-int32)
* [ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, Int32\)](#excelfilesetcellfromstringint32-int32-trichstring-int32)
* [ExcelFile\.SetCellFromString\(Int32, Int32, String, Int32, String\[\]\)](#excelfilesetcellfromstringint32-int32-string-int32-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, Int32, String\[\]\)](#excelfilesetcellfromstringint32-int32-trichstring-int32-string)
* [ExcelFile\.SetCellFromString\(Int32, Int32, Int32, TRichString, Int32, String\[\]\)](#excelfilesetcellfromstringint32-int32-int32-trichstring-int32-string)

# ExcelFile\.SetCellFromString\(Int32, Int32, String\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, String value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|String|Value to enter into the cell\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, TRichString\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Value to enter into the cell\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(String, String, String\[\]\)
Converts a string into the best datatype \(a boolean, a number, etc\)

## Remarks

See [SetCellFromString\(Int32, Int32, TRichString, Int32\)](SetCellFromString.md#excelfilesetcellfromstringint32-int32-trichstring-int32) for more information\.

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(String cellRef, String value, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**cellRef**|String|Cell reference in A1 notation\. Something like A3, or Sheet1\!$B$5 can be used here\.|
||**value**|String|RichString to convert\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, String, String\[\]\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, String value, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|String|Value to enter into the cell\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, String\[\]\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Value to enter into the cell\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, String, Int32\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, String value, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|String|Value to enter into the cell\.|
||**XF**|Int32|New XF of the cell\. It can be modified, i\.e\. if you enter a date, the XF will be converted to a Date XF\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, Int32\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value, Int32 XF)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Value to enter into the cell\.|
||**XF**|Int32|New XF of the cell\. It can be modified, i\.e\. if you enter a date, the XF will be converted to a Date XF\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, String, Int32, String\[\]\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, String value, Int32 XF, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|String|Value to enter into the cell\.|
||**XF**|Int32|New XF of the cell\. It can be modified, i\.e\. if you enter a date, the XF will be converted to a Date XF\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, TRichString, Int32, String\[\]\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetCellFromString(Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value, Int32 XF, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Value to enter into the cell\.|
||**XF**|Int32|New XF of the cell\. It can be modified, i\.e\. if you enter a date, the XF will be converted to a Date XF\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

# ExcelFile\.SetCellFromString\(Int32, Int32, Int32, TRichString, Int32, String\[\]\)
Converts a string to the best datatype, and the enters it into a cell\.


## Remarks

When using [SetCellValue\(Int32, Int32, Object\)](SetCellValue.md#excelfilesetcellvalueint32-int32-object) to set a cell value, you have to know the datatype you want to enter\.
That is, if you have a string s = "1/1/2002" and call SetCellValue\(1, 1, s\); the cell A1 will  end up with a string "1/1/2002" and not with a date\. The same if you have a string holding a number\.







SetCellFromString tries to solve this problem\. When you call SetCellFromString\(1, 1, s\) it will look:


1. If s contains a valid number: If it does, it will enter the number into the cell, and not the string s
2. If s contains a boolean:      If s equals the words "TRUE" or "FALSE" \(or whatever you define on the constants TxtTrue and TxtFalse\) it will enter the boolean into the cell
3. If s contains a date:         If s is a valid date \(according to your windows settings, or with a list of allowed date/time formats\) it will enter a number into the cell and format the cell as a date\. \(see ['Date cells' in the Api Developer Guide](xref:ApiDeveloperGuide#date-cells)\)
4. In any other case, it will enter the string s into the cell\.




## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public abstract void SetCellFromString(Int32 sheet, Int32 row, Int32 col, <a href="../TRichString/index.md">TRichString</a> value, Int32 XF, String[] dateFormats)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**sheet**|Int32|Sheet where the cell is \(1 based\)|
||**row**|Int32|Cell Row \(1 based\)|
||**col**|Int32|Cell Column \(1 based\)|
||**value**|[TRichString](../TRichString/index.md)|Value to enter into the cell\.|
||**XF**|Int32|New XF of the cell\. It can be modified, i\.e\. if you enter a date, the XF will be converted to a Date XF\.|
||**dateFormats**|String\[\]|A list of formats allowed for dates and times\. Windows is a little liberal in what it thinks can be a date, and it can convert things  like "1\.2" into dates\. By setting this property, you can ensure the dates are only in the formats you expect\. If you leave it null, we will trust "DateTime\.TryParse" to guess the correct values\.|


## See also

* [ExcelFile](../ExcelFile/index.md)

