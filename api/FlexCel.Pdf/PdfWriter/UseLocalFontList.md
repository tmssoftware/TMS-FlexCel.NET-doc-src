---
uid: PdfWriter.UseLocalFontList
description: PdfWriter.UseLocalFontList
---

# PdfWriter\.UseLocalFontList Property

**This is a setting mostly for testing, do not change unless you have a good reason,**
By default, FlexCel uses a global font list for exporting to PDF, because populating the font list is slow, and keeping it in a cache makes everything faster\. But when testing, we sometimes need to validate specific behaviors in a test, and a shared global font list can make it difficult\.
Setting this property to true will make FlexCel use a local font list for this instance of PdfWriter, so it won't interfere with other tests that might be running at the same time\.
It will also make the exporting slower\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public Boolean UseLocalFontList { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

