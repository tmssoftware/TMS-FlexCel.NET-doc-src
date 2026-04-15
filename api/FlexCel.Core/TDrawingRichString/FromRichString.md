---
uid: TDrawingRichString.FromRichString
description: TDrawingRichString.FromRichString
---

# TDrawingRichString\.FromRichString Method

## Overloads

* [TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingAlignment\)](#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingalignment)
* [TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment\)](#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingrichstring-tdrawingalignment)
* [TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment, Boolean\)](#tdrawingrichstringfromrichstringtrichstring-excelfile-tdrawingrichstring-tdrawingalignment-boolean)

# TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingAlignment\)
Returns a new TDrawingRichString from a TRichString\. Note that the conversion is not perfect since information in both kind of strings is different\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TDrawingRichString/index.md">TDrawingRichString</a> FromRichString(<a href="../TRichString/index.md">TRichString</a> aValue, <a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TDrawingAlignment.md">TDrawingAlignment</a> HAlign)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|[TRichString](../TRichString/index.md)|String that we want to convert\.|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the string\. It will be used to convert indexed colors if there are any\.|
||**HAlign**|[TDrawingAlignment](../TDrawingAlignment.md)|Alignment for the paragraphs\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

# TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment\)
Returns a new TDrawingRichString from a TRichString\. Note that the conversion is not perfect since information in both kind of strings is different\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TDrawingRichString/index.md">TDrawingRichString</a> FromRichString(<a href="../TRichString/index.md">TRichString</a> aValue, <a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TDrawingRichString/index.md">TDrawingRichString</a> origString, <a href="../TDrawingAlignment.md">TDrawingAlignment</a> HAlign)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|[TRichString](../TRichString/index.md)|String that we want to convert\.|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the string\. It will be used to convert indexed colors if there are any\.|
||**origString**|[TDrawingRichString](../TDrawingRichString/index.md)|String used as a template when replacing text\.|
||**HAlign**|[TDrawingAlignment](../TDrawingAlignment.md)|Alignment for the paragraphs\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

# TDrawingRichString\.FromRichString\(TRichString, ExcelFile, TDrawingRichString, TDrawingAlignment, Boolean\)
Returns a new TDrawingRichString from a TRichString\. Note that the conversion is not perfect since information in both kind of strings is different\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TDrawingRichString/index.md">TDrawingRichString</a> FromRichString(<a href="../TRichString/index.md">TRichString</a> aValue, <a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TDrawingRichString/index.md">TDrawingRichString</a> origString, <a href="../TDrawingAlignment.md">TDrawingAlignment</a> HAlign, Boolean splitIntoParagraphs)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aValue**|[TRichString](../TRichString/index.md)|String that we want to convert\.|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the string\. It will be used to convert indexed colors if there are any\.|
||**origString**|[TDrawingRichString](../TDrawingRichString/index.md)|String used as a template when replacing text\.|
||**HAlign**|[TDrawingAlignment](../TDrawingAlignment.md)|Alignment for the paragraphs\.|
||**splitIntoParagraphs**|Boolean|You will normally want this parameter to be true\. If false, returns in the text will be encoded in the same paragraph\.<br />This is needed in some parts in the xlsx file, but normally you want one paragraph per line\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

