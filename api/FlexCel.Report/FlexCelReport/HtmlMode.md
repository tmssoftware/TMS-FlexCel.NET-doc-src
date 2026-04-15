---
uid: FlexCelReport.HtmlMode
description: FlexCelReport.HtmlMode
---

# FlexCelReport\.HtmlMode Property

When true, FlexCel will interpret the text as HTML, and honor the tags that it can understand\.
Note that when in HtmlMode, many consecutive spaces will be interpreted as one, and carriage returns will be interpreted as spaces\. To enter real carriage returns you need to enter a \<br> tag \(unless the text is inside \<pre> tags\)\.
Also &amp; symbols need to be escaped\. For more info on HTML syntax supported, see [ExcelFile.SetCellFromHtml\(Int32, Int32, String, Int32\)](../../FlexCel.Core/ExcelFile/SetCellFromHtml.md#excelfilesetcellfromhtmlint32-int32-string-int32)
Note that the \<\#HTML> tag can overwrite the Html behavior on a cell by cell basis\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public Boolean HtmlMode { get; set; }</code></pre>

## See also

* [FlexCelReport](../FlexCelReport/index.md)

