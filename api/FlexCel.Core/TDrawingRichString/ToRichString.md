---
uid: TDrawingRichString.ToRichString
description: TDrawingRichString.ToRichString
---

# TDrawingRichString\.ToRichString Method

## Overloads

* [TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont\)](#tdrawingrichstringtorichstringexcelfile-tshapefont)
* [TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont\)](#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont)
* [TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>\)](#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont-funcstring-trichstring)
* [TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>, Boolean\)](#tdrawingrichstringtorichstringexcelfile-tshapefont-tflxfont-funcstring-trichstring-boolean)

# TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont\)
Converts this TDrawingRichString into a [TRichString](../TRichString/index.md)\. Note that the conversion is not perfect  as a TDrawingRichString has different information from a TRichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> ToRichString(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeFont/index.md">TShapeFont</a> ShapeThemeFont)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the fonts\.|
||**ShapeThemeFont**|[TShapeFont](../TShapeFont/index.md)|Theme font used by default when no formatting is specified\. Set it to null to use the default\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

# TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont\)
Converts this TDrawingRichString into a [TRichString](../TRichString/index.md)\. Note that the conversion is not perfect  as a TDrawingRichString has different information from a TRichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> ToRichString(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeFont/index.md">TShapeFont</a> ShapeThemeFont, <a href="../TFlxFont/index.md">TFlxFont</a> DefaultFont)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the fonts\.|
||**ShapeThemeFont**|[TShapeFont](../TShapeFont/index.md)|Theme font used by default when no formatting is specified\. Set it to null to use the default\.|
||**DefaultFont**|[TFlxFont](../TFlxFont/index.md)|Font to be used by default\. If left null, the default font for the workbook will be used\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

# TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>\)
Converts this TDrawingRichString into a [TRichString](../TRichString/index.md)\. Note that the conversion is not perfect  as a TDrawingRichString has different information from a TRichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> ToRichString(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeFont/index.md">TShapeFont</a> ShapeThemeFont, <a href="../TFlxFont/index.md">TFlxFont</a> DefaultFont, Func&lt;String, <a href="../TRichString/index.md">TRichString</a>&gt; FieldReplacer)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the fonts\.|
||**ShapeThemeFont**|[TShapeFont](../TShapeFont/index.md)|Theme font used by default when no formatting is specified\. Set it to null to use the default\.|
||**DefaultFont**|[TFlxFont](../TFlxFont/index.md)|Font to be used by default\. If left null, the default font for the workbook will be used\.|
||**FieldReplacer**|Func\<String, [TRichString](../TRichString/index.md)>|Use this lambda function to replace text in fields\. It will take the field name as a parameter, and you need to return the field value in the result\. Set it to null if you don't want to replace fields\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

# TDrawingRichString\.ToRichString\(ExcelFile, TShapeFont, TFlxFont, Func\<String, TRichString>, Boolean\)
Converts this TDrawingRichString into a [TRichString](../TRichString/index.md)\. Note that the conversion is not perfect  as a TDrawingRichString has different information from a TRichString\.


## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public <a href="../TRichString/index.md">TRichString</a> ToRichString(<a href="../ExcelFile/index.md">ExcelFile</a> xls, <a href="../TShapeFont/index.md">TShapeFont</a> ShapeThemeFont, <a href="../TFlxFont/index.md">TFlxFont</a> DefaultFont, Func&lt;String, <a href="../TRichString/index.md">TRichString</a>&gt; FieldReplacer, Boolean UppercaseIfAllCaps)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**xls**|[ExcelFile](../ExcelFile/index.md)|Excel file with the fonts\.|
||**ShapeThemeFont**|[TShapeFont](../TShapeFont/index.md)|Theme font used by default when no formatting is specified\. Set it to null to use the default\.|
||**DefaultFont**|[TFlxFont](../TFlxFont/index.md)|Font to be used by default\. If left null, the default font for the workbook will be used\.|
||**FieldReplacer**|Func\<String, [TRichString](../TRichString/index.md)>|Use this lambda function to replace text in fields\. It will take the field name as a parameter, and you need to return the field value in the result\. Set it to null if you don't want to replace fields\.|
||**UppercaseIfAllCaps**|Boolean|If true and the style of the TDrawingRichString is all\-caps, this will return the string converted to uppercase\. Because a RichString doesn't have information about all\-caps\.|


## See also

* [TDrawingRichString](../TDrawingRichString/index.md)

