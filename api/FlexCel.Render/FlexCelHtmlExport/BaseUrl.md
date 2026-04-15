---
uid: FlexCelHtmlExport.BaseUrl
description: FlexCelHtmlExport.BaseUrl
---

# FlexCelHtmlExport\.BaseUrl Property

If this property is not null, all hyperlinks stating with this value will be converted to relative links, by removing this string from them\.

Hyperlinks in Excel must be absolute by default, so this property is a way to get relative hyperlinks\.

For example, if BaseUrl is "https://www\.tmssoftware\.com/" and an Excel file has a link "https://www\.tmssoftware\.com/test\.html" the link in the generated HTML file will be "test\.html"

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public String BaseUrl { get; set; }</code></pre>

## See also

* [FlexCelHtmlExport](../FlexCelHtmlExport/index.md)

