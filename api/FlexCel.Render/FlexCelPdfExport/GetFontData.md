---
uid: FlexCelPdfExport.GetFontData
description: FlexCelPdfExport.GetFontData
---

# FlexCelPdfExport\.GetFontData Event

Use this event if you want to provide your own font information for embedding\.
Note that if you don't assign this event, the default method will be used, and this  will try to find the font on the Fonts folder\. To change the font folder, use [GetFontFolder](GetFontFolder.md) event

Note that this property applies only to this object\. To change the property for the full application, use [PdfWriter.GetFontDataGlobal](../../FlexCel.Pdf/PdfWriter/GetFontDataGlobal.md)

## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public <a href="../../FlexCel.Pdf/GetFontDataEventHandler.md">GetFontDataEventHandler</a> GetFontData</code></pre>

## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

