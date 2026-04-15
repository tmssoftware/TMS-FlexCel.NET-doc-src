---
uid: TRichString.ToHtml
description: TRichString.ToHtml
---

# TRichString\.ToHtml Method

## Overloads

* [TRichString\.ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding\)](#trichstringtohtmlexcelfile-tflxformat-thtmlversion-thtmlstyle-encoding)
* [TRichString\.ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding, IHtmlFontEvent\)](#trichstringtohtmlexcelfile-tflxformat-thtmlversion-thtmlstyle-encoding-ihtmlfontevent)

# TRichString\.ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding\)
Returns the rich string content as an HTML Formatted string\. **Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding\)](../ExcelFile/GetHtmlFromCell.md#excelfilegethtmlfromcellint32-int32-thtmlversion-thtmlstyle-encoding)**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String ToHtml(<a href="../ExcelFile/index.md">ExcelFile</a> aWorkbook, <a href="../TFlxFormat/index.md">TFlxFormat</a> aCellFormat, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, <a href="../THtmlStyle.md">THtmlStyle</a> htmlStyle, Encoding aEncoding)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aWorkbook**|[ExcelFile](../ExcelFile/index.md)|ExcelFile where the cell is\.|
||**aCellFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format of the cell where this string is\.|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of the html returned\. In XHTML, single tags have a "/" at the end, while in 4\.0 they don't\.|
||**htmlStyle**|[THtmlStyle](../THtmlStyle.md)|Specifies whether to use CSS or not\.|
||**aEncoding**|Encoding|Encoder used to return the string\. Use UTF\-8 for normal cases\.|


## Returns

The string formatted as an HTML string\.

## See also

* [TRichString](../TRichString/index.md)

# TRichString\.ToHtml\(ExcelFile, TFlxFormat, THtmlVersion, THtmlStyle, Encoding, IHtmlFontEvent\)
Returns the rich string content as an HTML Formatted string\. **Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.GetHtmlFromCell\(Int32, Int32, THtmlVersion, THtmlStyle, Encoding\)](../ExcelFile/GetHtmlFromCell.md#excelfilegethtmlfromcellint32-int32-thtmlversion-thtmlstyle-encoding)**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public String ToHtml(<a href="../ExcelFile/index.md">ExcelFile</a> aWorkbook, <a href="../TFlxFormat/index.md">TFlxFormat</a> aCellFormat, <a href="../THtmlVersion.md">THtmlVersion</a> htmlVersion, <a href="../THtmlStyle.md">THtmlStyle</a> htmlStyle, Encoding aEncoding, <a href="../IHtmlFontEvent/index.md">IHtmlFontEvent</a> OnHtmlFont)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**aWorkbook**|[ExcelFile](../ExcelFile/index.md)|ExcelFile where the cell is\.|
||**aCellFormat**|[TFlxFormat](../TFlxFormat/index.md)|Format of the cell where this string is\.|
||**htmlVersion**|[THtmlVersion](../THtmlVersion.md)|Version of the html returned\. In XHTML, single tags have a "/" at the end, while in 4\.0 they don't\.|
||**htmlStyle**|[THtmlStyle](../THtmlStyle.md)|Specifies whether to use CSS or not\.|
||**aEncoding**|Encoding|Encoder used to return the string\. Use UTF\-8 for normal cases\.|
||**OnHtmlFont**|[IHtmlFontEvent](../IHtmlFontEvent/index.md)|Provide this parameter to customize what to do when different fonts are found in the string\.|


## Returns

The string formatted as an HTML string\.

## See also

* [TRichString](../TRichString/index.md)

