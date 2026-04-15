---
uid: FlexCelPdfExport.Kerning
description: FlexCelPdfExport.Kerning
---

# FlexCelPdfExport\.Kerning Property

By default, pdf does not do any kerning with the fonts\. This is, on the string "AVANT", it won't compensate the spaces between "A" and "V"\. \(they should be smaller\)  If you turn this property on, FlexCel will calculate the kerning and add it to the generated file\.
The result file will be a little bigger because of the kerning info on all strings, but it will also look a little better\.


## Syntax

**Namespace:** [FlexCel.Render](../index.md)

<pre><code class="lang-cs hljs">public Boolean Kerning { get; set; }</code></pre>

## See also

* [FlexCelPdfExport](../FlexCelPdfExport/index.md)

