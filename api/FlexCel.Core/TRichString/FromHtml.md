---
uid: TRichString.FromHtml
description: TRichString.FromHtml
---

# TRichString\.FromHtml Method

Returns a new TRichString from an HTML text\. Note that only some tags from HTML are converted, the ones that do not have correspondence on Excel rich text  will be discarded\.**Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.SetCellFromHtml\(Int32, Int32, String, Int32\)](../ExcelFile/SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../TRichString/index.md">TRichString</a> FromHtml(String HtmlString, <a href="../TFlxFormat/index.md">TFlxFormat</a> aCellFormat, <a href="../ExcelFile/index.md">ExcelFile</a> aWorkbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**HtmlString**|String|Html string we want to convert\.|
||**aCellFormat**|[TFlxFormat](../TFlxFormat/index.md)|Original format of the cell where we want to enter the string\. Note that depending on the starting cell, the Rich string will be different\.<br />For example, if you have a cell with Red text and add a "hello \<b> world" string, then resulting RichString will include a RED bold "world" string|
||**aWorkbook**|[ExcelFile](../ExcelFile/index.md)|File where this string will be added\.|


## Returns

A TRichString containing the converted Html\.

## See also

* [TRichString](../TRichString/index.md)

