---
uid: FlexCelHtmlExport.UseContentId
description: FlexCelHtmlExport.UseContentId
---

# FlexCelHtmlExport\.UseContentId Property

When exporting to **MHTML**, some mail clients might have problems understanding the newer "Content\-Location" header to show the images\.
When this property is true, we will use the older "Content\-Id" header that is better supported than Content Location in the mime headers to reference the images\. You are strongly encouraged to keep this property true in order to maximize the number of mail readers compatible\. When Exporting to HTML \(not MHTML\), this property has no effect\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean UseContentId { get; set; }</code></pre>

## See also

* [FlexCelHtmlExport](../FlexCelHtmlExport/index.md)

