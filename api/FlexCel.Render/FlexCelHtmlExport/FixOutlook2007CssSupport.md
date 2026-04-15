---
uid: FlexCelHtmlExport.FixOutlook2007CssSupport
description: FlexCelHtmlExport.FixOutlook2007CssSupport
---

# FlexCelHtmlExport\.FixOutlook2007CssSupport Property

Outlook 2007 renders HTML worse than previous versions, since it switched to the Word 2007 rendering engine instead of Internet Explorer to show HTML emails\. If you apply this fix, some code will be added to the generated HTML file to improve the display in Outlook 2007\. Other browsers will not be affected and will still render the original file\. Turn this option on if you plan to email the generated file as an HTML email or to edit them in Word 2007\. Note that the pages will not validate with the w3c validator if this option is on\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean FixOutlook2007CssSupport { get; set; }</code></pre>

## See also

* [FlexCelHtmlExport](../FlexCelHtmlExport/index.md)

