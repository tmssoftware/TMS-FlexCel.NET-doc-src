---
uid: PdfWriter.GetFontData
description: PdfWriter.GetFontData
---

# PdfWriter\.GetFontData Property

Use this event if you want to provide your own font information for embedding for a particular instance\.
Note that if you don't assign this event, [GetFontDataGlobal](GetFontDataGlobal.md) will be used instead\.
If GetFontData and GetFontDataGlobal are not assigned the default method will be used, and this  will try to find the font on the Fonts folder\. To change the font folder, use [GetFontFolder](GetFontFolder.md) event

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public <a href="../GetFontDataEventHandler.md">GetFontDataEventHandler</a> GetFontData { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

