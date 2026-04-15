---
uid: TRichString.SetFromHtml
description: TRichString.SetFromHtml
---

# TRichString\.SetFromHtml Method

Sets the rich string content from an HTML Formatted string\. **Note: This method is for advanced uses only\. Normally you would just use [ExcelFile.SetCellFromHtml\(Int32, Int32, String, Int32\)](../ExcelFile/SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)**

## Syntax

**Namespace:** [FlexCel.Core](../index.md)

<pre><code class="lang-cs hljs">public void SetFromHtml(String HtmlString, <a href="../TFlxFormat/index.md">TFlxFormat</a> aCellFormat, <a href="../ExcelFile/index.md">ExcelFile</a> aWorkbook)</code></pre>

## Parameters

|<->|Parameter|Type|Description|
|---|---|---|---|
||**HtmlString**|String|String with the HTML data\.|
||**aCellFormat**|[TFlxFormat](../TFlxFormat/index.md)|Initial format of the cell where we want to enter the html string\.|
||**aWorkbook**|[ExcelFile](../ExcelFile/index.md)|ExcelFile where the cell is\.|


## See also

* [TRichString](../TRichString/index.md)

