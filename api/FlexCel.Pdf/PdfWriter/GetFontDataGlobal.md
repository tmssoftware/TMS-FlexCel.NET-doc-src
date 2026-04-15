---
uid: PdfWriter.GetFontDataGlobal
description: PdfWriter.GetFontDataGlobal
---

# PdfWriter\.GetFontDataGlobal Property

Use this event if you want to provide your own font information for embedding for the full application\.
Note that if you assign [GetFontData](GetFontData.md) for a particular object instance it will be used instead\.
**Important:** This event isn't thread safe or guarded by any lock\. You should set it once when your application starts and never modify it\. For changing a particular instance, use [GetFontData](GetFontData.md) instead\. If you aren't sure, use [GetFontData](GetFontData.md)

## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public static <a href="../GetFontDataEventHandler.md">GetFontDataEventHandler</a> GetFontDataGlobal { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

