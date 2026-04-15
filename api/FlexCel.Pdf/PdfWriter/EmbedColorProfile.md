---
uid: PdfWriter.EmbedColorProfile
description: PdfWriter.EmbedColorProfile
---

# PdfWriter\.EmbedColorProfile Property

If true, a color profile will be embedded in the generated pdf files\. An embedded color profile can increase the size of the generated file in some kilobytes, and it isn't required or needed, so you'll normally want to  keep this property false\. For PDF/A, it is required, but when you set the PdfType to PDF/A the color profile will always be included anyway, and this property will be ignored\.


## Syntax

**Namespace:** [FlexCel.Pdf](../index.md)

<pre><code class="lang-cs hljs">public Boolean EmbedColorProfile { get; set; }</code></pre>

## See also

* [PdfWriter](../PdfWriter/index.md)

